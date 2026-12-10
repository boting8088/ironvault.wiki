# 架构

> IronVault 的分层结构、加解密与第二因素模型、Quick Unlock、进程间消息契约、配置链、审计通道、域名匹配与去重语义。

## Overview

系统由三层组成，共享一个**传输无关的核心引擎** `engine.js`：任何传输层（CLI 直接调用、Native Messaging 主机、测试）都通过同一引擎读写保险库，引擎本身不依赖 HTTP 或 NM（`src/engine.js:44` 起 `createEngine`，文件共 451 行）。

## 分层结构

```mermaid
graph TD
  subgraph 用户层
    A1["CLI 命令 (src/cli.js, 1472 行)"]
    A2["浏览器扩展 (extension/*)"]
  end
  subgraph 传输层
    B1["native-host.js (stdio 帧, 267 行)"]
    B2["rpc.js (connectNative 长连接, 87 行)"]
  end
  subgraph 核心层
    C1["engine.js (解锁/匹配/去重, 451 行)"]
    C2["crypto.js (scrypt + HKDF + AES-GCM, 116 行)"]
    C3["vault.js (原子读写/rev 防线, 391 行)"]
    C4["totp.js / audit.js / audit-log.js"]
    C5["second-factor.js / quick-unlock.js / dpapi.js / windows-hello.js"]
    C6["config-store.js (扩展侧设置/配置锁/ACL, 521 行)"]
  end
  subgraph 持久层
    D1["data/vault.enc (密文 + 明文域名索引 + rev)"]
    D2["config/server.json / second-factor.json / quick-unlock-cache.json"]
  end
  A1 --> C1
  A2 --> B2 --> B1 --> C1
  C1 --> C2
  C1 --> C4
  C1 --> C5
  C1 --> C3 --> D1
  C3 --> D1
  C5 --> D2
  C6 --> D2
```

> 节点来源：`native-host.js` 定义于 `src/native-host.js:1`（文件共 267 行）；`rpc.js` 定义于 `extension/rpc.js:1`（文件共 87 行）；`vault.js` 原子写 `saveEntriesAtomic` 定义于 `src/vault.js:332`（文件共 391 行）。

## 加解密模型

1. **派生（v1）**：主密码 + 随机 salt → scrypt(N=32768, r=8, p=1) → 32 字节原始密钥（`src/crypto.js:28` 起 `deriveKey`、`src/config.js:156` 起 `KDF`）。解锁时以库文件内记录的 `kdf` 参数为准，旧库不受默认值上调影响；`validateKdfParams` 先校验 N/r/p/keylen 再调用 scrypt，防篡改参数导致巨量内存申请（`src/crypto.js:11`）。
2. **派生（v2 第二因素）**：scrypt 结果再与 32 字节本机秘密做 HKDF-SHA256（`src/crypto.js:49` 起 `deriveVaultKey`、`src/config.js:148` 起 `SECOND_FACTOR_KDF_INFO`）。秘密经 DPAPI 绑定当前 Windows 用户后存 `config/second-factor.json`（`src/dpapi.js:1`），绝不写入保险库；库内只记 `sf.type='device-secret'`（`src/vault.js:120` 起 `needsSecondFactor`）。
3. **导入**：原始密钥导入为 WebCrypto AES-GCM `CryptoKey`，仅持有此密钥与供 HMAC 用的 `rawKey`，绝不保存主密码明文（`src/crypto.js:65` 起 `importAesKey`、`src/engine.js:1-4` 注释约定）。
4. **加密**：随机 12 字节 nonce 做 AES-256-GCM，输出 base64（`src/crypto.js:98` 起 `encryptJSONWithKey`、`src/config.js:166` 起 `AEAD`）；`vault.js` 的 `saveEntriesAtomic` 负责把密文组装进文件顶层并原子写盘（`src/vault.js:332` 起）。
5. **认证**：GCM tag 失败即主密码错误，映射为 `BAD_PASSWORD` 且不向外泄露原因；v2 库缺第二秘密时返回 `SECOND_FACTOR_REQUIRED`（`src/engine.js:105` 起 `unlock`）。
6. **完整性**：解密后校验 `MAGIC === 'PV1-OK'`，不符报 `BAD_FILE`；文件缺 `kdf.salt`/`nonce`/`data` 或 `sf.type` 不受支持同样报 `BAD_FILE`（`src/engine.js:105` 内校验、`src/config.js:173` 定义 `MAGIC`、`src/vault.js:86` 起 `readVaultFile`）。

## Quick Unlock（v2）

Windows Hello 对固定挑战签名 → SHA-256 派生 PRF 密钥 → AES-GCM 包裹**最终保险库密钥**，密文缓存在 `config/quick-unlock-cache.json`；解锁时仍必须由 Hello 重新签名解封，明文最终密钥从不落盘（`src/quick-unlock.js:1` 起注释、`src/windows-hello.js:1` 起调用 Rust 助手 `bin/ironvault-hello-signer.exe`；助手源码在 `tools/hello-signer/`，公开仓库不附二进制，需本机 `npm run build:hello` 生成）。策略文件 `config/quick-unlock-policy.json` 只记录是否启用与主密码重认证周期，不含密钥（`src/config.js:120` 起）。v1 库返回 `QUICK_UNLOCK_V1` 拒绝启用（`src/engine.js:152` 起 `quickUnlock`、`:180` 起 `enableQuickUnlock`）。

## 持久层文件格式

`data/vault.enc` 为 JSON：`kdf`（salt 与参数）、`nonce`、`data`（base64 密文）、`domains`（明文归一化域名数组）、`rev`（单调修订号）、可选 `sf`（第二因素标记）。读取时先校验必要字段再解密（`src/vault.js:86` 起）；写入走临时文件 + fsync + rename（`src/atomic-write.js:1` 起）。`rev` 用于并发冲突检测：调用方传入 `expectedRev`，与盘上不一致即抛冲突错误（`src/vault.js:15-38`）。

## 进程间消息契约（Native Messaging）

`native-host.js` 与 `rpc.js` 通过 Chrome stdio 帧协议通信：

| 字段 | 含义 |
|------|------|
| 帧头 | 4 字节小端长度前缀（`src/native-host.js:37` 起 `send`、`src/nm-frame.js`） |
| 请求 | `{ id, type, ...params }`（`extension/rpc.js:67` 起 `rpc`；`id` 为关联字段，业务参数禁用 `id` 键，见 `src/native-host.js:54` 注释） |
| 响应 | 回显同一 `id`，`{ ok, ... }` 或 `{ ok:false, error, code }`（`src/native-host.js:53` 起 `handle`） |

请求类型共 18 种（`src/native-host.js:60-175` `switch`）：

| 分组 | 类型 | 说明 |
|------|------|------|
| 解锁 | `unlock` / `quick-unlock` | 主密码解锁（允许顺带设置 Quick Unlock）/ Hello 快速解锁 |
| Quick Unlock 管理 | `quick-unlock-status` / `quick-unlock-enable` / `quick-unlock-disable` / `quick-unlock-set-reauth` | 查询状态、启用、禁用、设置主密码重认证天数 |
| 扩展设置 | `app-settings-get` / `app-settings-set` | 自动填充、自动上锁、默认过期天数（落 `config/server.json`，`src/config-store.js`） |
| 会话 | `lock` / `list` / `entry` | 锁定；列出条目；按 `key`（id 或标题子串）取单条 |
| 匹配 | `match` / `query` | 解锁态匹配；锁定/解锁态存在性查询（锁定态只读明文域名索引） |
| 写入 | `add` / `setExpiry` | 新增/更新条目（同域+同用户名去重）；设置/清除过期天数 |
| 工具 | `audit` / `clipcopy` / `totp` | 本地密码健康审计；主机侧写剪贴板（15 秒后按哈希清空）；实时 TOTP 码 |

`id` 自增唯一，避免并发请求互相覆盖 pending（`extension/rpc.js:67` 起）；连接断开时 `rejectAllPending` 防止调用方永久挂起（`extension/rpc.js:21` 起）。主机侧用 Promise 链串行化全部请求（`src/native-host.js:45` 起 `enqueue`），stdin EOF 时 `lock` 后退出。

## 配置链与配置存储

- **优先级**：环境变量 > `config/server.json` > 硬编码默认（`src/config.js:45` 起 `loadUserConfig`、`:51` 起 `pick`）。JSONC 注释剥离在 `src/jsonc.js:4`。
- **fail-closed**：`server.json` 解析失败直接抛 `BAD_CONFIG`，绝不静默回退默认——否则自定义 `vaultPath` 的用户会被指向默认空库（`src/config.js:30-43`）。
- **数值/枚举校验**：`pickIntChecked` / `pickEnumChecked` 对 env 与文件同一口径，非法值写 stderr 并回退默认（`src/config.js:70` 起）。
- **扩展侧设置**：自动填充、自动上锁分钟数、默认过期天数经 NM `app-settings-get/set` 读写；`config-store.js` 提供 schema 校验、读改写互斥锁（`server.json.lock`）、原子写与 ACL 收紧（`src/config-store.js:1` 起）。

## 审计与日志

- `audit-log.js` 是共享钩子：engine 与 vault 上报 `vault.write` / `vault.op` / `vault.unlock` / `vault.lock`，宿主与 CLI 各自注入落点；未设置钩子时 no-op（`src/audit-log.js:1` 起）。
- 宿主写 `logs/host-*.log`，CLI 写 `logs/cli-*.log`，零跨进程 append 竞争（`src/native-host.js:13` 起、`src/logger.js:37` 起）。
- 审计级别不受 `LOG_LEVEL` 过滤（`write` 的 `force` 分支，`src/logger.js:106-126`）；标识一律 `maskId` 短哈希（`src/logger.js:7`）。
- 密码健康审计为纯本地纯函数，engine 与 CLI 共用（`src/audit.js:1`）；HIBP 泄露库检查独立在 `src/breach.js`，只由 CLI 显式 `--breach` 调用。

## 域名匹配与去重

- **归一化**：去 `www.` 前缀 + 小写，URL 取 host（`src/url.js:5` 起 `normalizeDomain` / `:16` 起 `domainFromUrl`）。
- **严格点分层级比较** `isSubdomainOf`：按 `.` 切分比较末尾段，要求 a 段数 > b 段数，避免 `notevil.com` 以 `.evil.com` 结尾被误判为子域（`src/engine.js:252` 起）。
- **匹配两步**：①HMAC(domain) 精确查 `domainIndex`；②宽松后缀匹配（host===domain 或互为子域），均用严格比较（`src/engine.js:261` 起 `match`）。
- **domainIndex**：`HMAC-SHA256(原始密钥, 归一化域名)` → 条目引用，不存明文域名（`src/engine.js:77` 起 `hmacDomain` / `:82` 起 `buildDomainIndex`）。
- **锁定态查询**：只读 vault 文件顶层明文域名数组，不解密，返回 `{locked:true,hasMatch,count}`（`src/engine.js:304` 起 `query`、`src/vault.js:51` 起 `readDomains`）。
- **去重键**：同「归一化域名 + 用户名」视为同一条凭据；新提交更新旧记录（保留 id/创建时间），幂等跳过（`src/engine.js:320` 起 `add`）。

## 自动键入与全局热键

- **AutoType**：模板 token `{USER}` `{PASSWORD}` `{TOTP}` `{TAB}` `{ENTER}`，字面特殊字符统一 `{}` 包裹转义；含 CR/LF/TAB 的密码直接拒绝构建，防注入按键流（`src/autotype.js:1-20`）。
- **发送**：Windows 优先 `SendInput`/`KEYEVENTF_UNICODE`；目标窗口高于本进程完整性级别（UIPI）时拒绝并回落剪贴板通道（`src/util.js:485` 起 `typeIntoActiveWindow`、`:637` 起 `copyClipboardSensitive`）。
- **热键**：`config/hotkeys.txt` 存「AHK 组合<TAB>条目 ID」，明文映射不含标题/密码（`src/hotkey-map.js:1`）；`assets/hotkey.ahk` 由随仓库分发的 AutoHotkey v1.1.37.02 加载（`bin/autohotkey-v1/`，GPLv2，见 THIRD-PARTY-NOTICES）；`ahk-control.js` 负责重启 AHK 实例与 HKCU Run 自启动（`src/ahk-control.js:1`）。

## 进程启动链路（bin/）

Chrome 拉起 `bin/native-host.cmd`（`bin/native-host.cmd:1`）→ `bin/native-host.mjs`（文件共 68 行）按条件注入 `IV_VAULT_PATH`：仅当父进程值为空、或其指向的文件不存在时才用 `config/server.json` 的 `vaultPath`，避免破坏「env > config」优先级链，也避免 Chrome 继承的过期路径指向已删除测试库（`bin/native-host.mjs:1-10`、`src/launcher-env.js`）。启动器记一行 `host.launch` 审计后动态 `import` `src/native-host.js`（决策逻辑 `bin/native-host.mjs:32-48`、审计与导入 `:54-68`）。

## Design decisions

- **为何移除 HTTP 服务**：原实现监听端口 + token，攻击面大；改为 Native Messaging 零端口无 token（`src/config.js:178` 起、[gotchas](gotchas) 中记载的迁移）。
- **为何串行队列**：NM 主机与 engine 共享可变状态，并发 `add`+`lock` 会写空库，用 Promise 链串行化（`src/native-host.js:45` 起 `enqueue`）。
- **为何明文域名索引**：支持锁定态"先查后解锁"UX，且不含用户名/密码不泄露敏感数据（`src/engine.js:304` 起 `query` 注释）。
- **为何 v2 秘密与库分离**：`vault.enc` 可能随备份/网盘流出，第二秘密由 DPAPI 绑定本机用户并放 `config/`（已 gitignore），两者分开才不会一起被拷走（`src/config.js:109-118`）。
- **为何 Quick Unlock 只缓存密文**：Hello PRF 绑定 Windows 凭据，缓存被拷到别机/别用户无法解封；主密码重认证周期默认 7 天（`src/quick-unlock.js:1-20`）。

## Related

- [模式与约定](patterns)
- [已知坑点](gotchas)
- [扩展自动填充](extension-autofill)
