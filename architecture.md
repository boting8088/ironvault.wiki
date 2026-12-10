# 架构

> IronVault 的分层结构、加解密模型、进程间消息契约、域名匹配与去重语义。

## Overview

系统由三层组成，共享一个**传输无关的核心引擎** `engine.js`：任何传输层（CLI 直接调用、Native Messaging 主机、测试）都通过同一引擎读写保险库，引擎本身不依赖 HTTP 或 NM（`src/engine.js:38` 起 `createEngine`，文件共 392 行）。

## 分层结构

```mermaid
graph TD
  subgraph 用户层
    A1["CLI 命令 (src/cli.js)"]
    A2["浏览器扩展 (extension/*)"]
  end
  subgraph 传输层
    B1["native-host.js (stdio 帧)"]
    B2["rpc.js (connectNative 长连接)"]
  end
  subgraph 核心层
    C1["engine.js (解锁/匹配/去重)"]
    C2["crypto.js (scrypt+AES-GCM)"]
    C3["vault.js (原子读写)"]
  end
  subgraph 持久层
    D1["data/vault.enc (密文)"]
    D2["明文域名索引 (同文件顶层)"]
  end
  A1 --> C1
  A2 --> B2 --> B1 --> C1
  C1 --> C2
  C1 --> C3 --> D1
  C3 --> D2
```

> 节点来源：`native-host.js` 定义于 `src/native-host.js:1`（文件共 153 行）；`rpc.js` 定义于 `extension/rpc.js:1`（文件共 70 行）；`vault.js` 原子写 `saveEntriesAtomic` 定义于 `src/vault.js:110`（文件共 147 行）。

## 加解密模型

1. **派生**：主密码 + 随机 salt → scrypt(N=16384, r=8, p=1) → 32 字节原始密钥（`src/crypto.js:12` 起 `deriveKey`、`src/config.js:96` 起 `KDF`）。
2. **导入**：原始密钥导入为 WebCrypto AES-GCM `CryptoKey`，仅持有此密钥，绝不保存主密码明文（`src/crypto.js:31` 起 `importAesKey`、`src/engine.js:3` 注释约定）。
3. **加密**：`crypto.js` 用随机 12 字节 nonce 做 AES-256-GCM，输出 base64；`vault.js` 的 `saveEntriesAtomic` 仅负责把密文组装进文件顶层 `data` 字段并原子写盘（`src/crypto.js:64` 起 `encryptJSONWithKey`、`src/vault.js:110` 起 `saveEntriesAtomic`）。
4. **认证**：GCM tag 失败即主密码错误，映射为 `BAD_PASSWORD` 且不向外泄露原因（`src/engine.js:79` 起 `unlock`）。
5. **完整性**：解密后校验 `MAGIC === 'PV1-OK'`，不符报 `BAD_FILE`（`src/engine.js:79` 起 `unlock` 内校验、`src/config.js:113` 定义 `MAGIC`）。

## 进程间消息契约（Native Messaging）

`native-host.js` 与 `rpc.js` 通过 Chrome stdio 帧协议通信：

| 字段 | 含义 |
|------|------|
| 帧头 | 4 字节小端长度前缀（`src/native-host.js:15` 起 `send`） |
| 请求 | `{ id, type, ...params }`（`extension/rpc.js:46` 起 `rpc`；`id` 为关联字段，业务参数禁用 `id` 键，见 `src/native-host.js:34` 前注释） |
| 响应 | 回显同一 `id`，`{ ok, ... }` 或 `{ ok:false, error, code }`（`src/native-host.js:34` 起 `handle`） |

请求类型共 9 种：`unlock` / `lock` / `list` / `entry` / `match` / `query` / `add` / `setExpiry`（条目过期天数，null 清除）/ `totp`（RFC 6238 动态码，可带 `at` 时间戳）（`src/native-host.js:41-89` `switch`）。
`id` 自增唯一，避免并发请求互相覆盖 pending（`extension/rpc.js:46` 起 `rpc`）。

> 连接断开时 `rejectAllPending` 防止调用方永久挂起（`extension/rpc.js:30` 起）。

## 域名匹配与去重

- **归一化**：去 `www.` 前缀 + 小写，URL 取 host（`src/url.js:5` 起 `normalizeDomain` / `:13` 起 `domainFromUrl`）。
- **严格点分层级比较** `isSubdomainOf`：按 `.` 切分比较末尾段，要求 a 段数 > b 段数，避免 `notevil.com` 以 `.evil.com` 结尾被误判为子域（`src/engine.js:158` 起）。
- **匹配两步**：①HMAC(domain) 精确查 `domainIndex`；②宽松后缀匹配（host===domain 或互为子域），均用严格比较（`src/engine.js:167` 起 `match`）。
- **domainIndex**：`HMAC(原始密钥, 归一化域名)` → 条目引用，不存明文域名（`src/engine.js:62` 起 `hmacDomain` / `:67` 起 `buildDomainIndex`）。
- **锁定态查询**：只读 vault 文件顶层明文域名数组，不解密，返回 `{locked:true,hasMatch,count}`（`src/engine.js:204` 起 `query`、`src/vault.js:24` 起 `readDomains`）。
- **去重键**：同「归一化域名 + 用户名」视为同一条凭据；新提交更新旧记录（保留 id/创建时间），幂等跳过（`src/engine.js:224` 起 `add`）。

## 进程启动链路（bin/）

Chrome 拉起 `bin/native-host.cmd`（`bin/native-host.cmd:1`）→ `bin/native-host.mjs`（`bin/native-host.mjs`，文件共 24 行）从 `config/server.json` 读 `vaultPath` 注入 `IV_VAULT_PATH` 覆盖继承环境，再动态 `import` `src/native-host.js`。此举避免 Chrome 继承的过期 `IV_VAULT_PATH` 指向已删除测试库导致「保险库不存在」（`bin/native-host.mjs:14` 起）。

## Design decisions

- **为何移除 HTTP 服务**：原实现监听端口 + token，攻击面大；改为 Native Messaging 零端口无 token（`src/config.js:113` 起、[gotchas](gotchas) 中记载的迁移）。
- **为何串行队列**：NM 主机与 engine 共享可变状态，并发 `add`+`lock` 会写空库，用 Promise 链串行化（`src/native-host.js:26` 起 `enqueue`）。
- **为何明文域名索引**：支持锁定态"先查后解锁"UX，且不含用户名/密码不泄露敏感数据（`src/engine.js:204` 起 `query` 注释）。

## Related

- [模式与约定](patterns)
- [已知坑点](gotchas)
- [扩展自动填充](extension-autofill)
