# IronVault Wiki

> 零依赖 Node.js 密码管理器：CLI + Chrome Native Messaging 主机（stdio 帧协议）+ MV3 浏览器扩展。传输无关核心引擎，scrypt + AES-256-GCM 加密，零端口无 token。

## 总览

本 wiki 是随代码库同步演进的"活文档"。每页技术陈述均附 `file:line` 行级引用，所有架构图遵循项目约定的 Mermaid 安全规则。

## 架构分层

```mermaid
graph TD
  A["用户 / 浏览器扩展"] --> B["CLI (src/cli.js)"]
  A --> C["MV3 扩展 (extension/)"]
  B --> D["engine.js 核心引擎"]
  C --> E["background.js service worker"]
  E --> F["rpc.js Native Messaging"]
  F --> G["native-host.js (stdio 帧协议)"]
  G --> D
  D --> H["crypto.js 加解密"]
  D --> I["vault.js 读写"]
  I --> J["data/vault.enc 加密保险库"]
```

> 图中节点对应：`engine.js` 定义于 `src/engine.js:38` 起 `createEngine`（文件共 392 行）；`native-host.js` 帧协议见 `src/native-host.js:15` 起 `send`；`rpc.js` 连接见 `extension/rpc.js:9`。

## 页面导航

- [架构](architecture) — 分层、加解密模型、消息契约、域名匹配、去重语义、bin/ 启动链路
- [模式与约定](patterns) — 零依赖、配置链、日志脱敏、串行队列、SPA 重试、拒绝采样、host 注册约定
- [威胁模型与锁定态预检](threat-model) — 威胁口径、明文域名索引取舍、业界对比、演进路线
- [已知坑点](gotchas) — Windows 路径、MV3 SW、扩展唯一连接、文档同步陷阱
- [依赖](dependencies) — 零依赖硬约束与内置模块清单
- [扩展自动填充](extension-autofill) — 捕获链路、填充链路、解锁同步、待保存凭据加密

## 关键事实速查

- 加密：scrypt(N=16384) 派生 32 字节密钥 + WebCrypto AES-256-GCM（`src/config.js:96` 起 `KDF`）
- 传输：Chrome Native Messaging stdio 帧协议，4 字节小端长度前缀（`src/native-host.js:15` 起）
- NM 契约：9 种请求类型 `unlock/lock/list/entry/match/query/add/setExpiry/totp`（`src/native-host.js:41-89`）
- 域名匹配：严格点分层级比较，防 `notevil.com` 误匹配 `evil.com`（`src/engine.js:158` 起 `isSubdomainOf`）
- 零端口无 token：已移除原 HTTP 服务（`src/host.js` 仅做 NM 注册，无网络监听）
- 去重键：同「归一化域名 + 用户名」视为同一条凭据（`src/engine.js:224` 起 `add`）
- TOTP：RFC 6238 自实现（HMAC-SHA1、30s 步长、6 位码，`src/engine.js:319` 起 `generateTOTP`）
- 条目过期：临期窗口 14 天，`withExpiry` 派生 expired/daysToExpiry 等字段（`src/engine.js:20` 起）

## Related

- 项目 README：https://github.com/boting8088/ironvault/blob/master/README.md
- 测试说明：https://github.com/boting8088/ironvault/blob/master/tests/README.md（已对齐 Native Messaging 方案）
