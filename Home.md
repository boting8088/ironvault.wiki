# IronVault Wiki

> 零依赖 Node.js 密码管理器：CLI（`iv`）+ Chrome/Edge Native Messaging 主机（stdio 帧协议）+ MV3 浏览器扩展。传输无关核心引擎，scrypt + AES-256-GCM，可选第二因素（v2）与 Windows Hello Quick Unlock；零端口、无 token。

## 总览

本 wiki 是随代码库同步演进的"活文档"。技术页均附 `file:line` 行级引用，所有架构图遵循项目约定的 Mermaid 安全规则。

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
  D --> K["totp.js / audit.js"]
  D --> L["second-factor.js + quick-unlock.js"]
  I --> J["data/vault.enc 加密保险库"]
  L --> M["config/ 本机绑定文件 (DPAPI / Hello 密封)"]
```

> 图中节点对应：`engine.js` 定义于 `src/engine.js:44` 起 `createEngine`（文件共 451 行）；`native-host.js` 帧协议见 `src/native-host.js:37` 起 `send`；`rpc.js` 连接见 `extension/rpc.js:56` 起 `getPort`。

## 页面导航

- [安装与部署](installation) — 环境要求、交互/命令行安装、执行策略、升级卸载、扩展加载、换机迁移
- [测试与验证](testing) — 63 套件清单、覆盖范围、真机 E2E 与桌面环境注意事项
- [架构](architecture) — 分层、加解密与 v2 第二因素、Quick Unlock、消息契约、域名匹配、配置链、审计、启动链路
- [模式与约定](patterns) — 零依赖、配置链、日志脱敏、串行队列、原子写与配置锁、SPA 重试、拒绝采样、NM 注册约定
- [威胁模型与锁定态预检](threat-model) — 威胁口径、v2/Quick Unlock 边界、明文域名索引取舍、业界对比、演进路线
- [已知坑点](gotchas) — Windows 路径、MV3 SW、扩展唯一连接、剪贴板清空、文档同步陷阱
- [依赖](dependencies) — 零依赖硬约束、内置模块清单、随仓库运行时与源码构建项
- [扩展自动填充](extension-autofill) — 捕获链路、填充链路、解锁同步、待保存凭据加密

## 关键事实速查

- 引擎：`createEngine`（`src/engine.js:44`，文件共 451 行），不依赖 HTTP / Native Messaging，任何传输层复用同一套解锁/匹配/去重逻辑
- 加密：scrypt(N=32768, r=8, p=1) 派生 32 字节密钥 + WebCrypto AES-256-GCM（`src/config.js:156` 起 `KDF`）
- 第二因素（v2）：scrypt 结果与 32 字节本机秘密再做 HKDF-SHA256；秘密由 DPAPI 绑定当前 Windows 用户，存 `config/second-factor.json`，库内仅记 `sf.type='device-secret'` 标记（`src/crypto.js:49`、`src/vault.js:120`）
- Quick Unlock（v2）：Windows Hello 对固定挑战签名 → SHA-256 PRF → AES-GCM 包裹最终库密钥，密文存 `config/quick-unlock-cache.json`；每次解锁仍需 Hello 解封，明文密钥不落盘（`src/quick-unlock.js:1`）
- 传输：Chrome Native Messaging stdio 帧协议，4 字节小端长度前缀（`src/native-host.js:37` 起 `send`、`src/nm-frame.js`）
- NM 契约：18 种请求类型 `unlock / quick-unlock / quick-unlock-status / quick-unlock-enable / quick-unlock-disable / quick-unlock-set-reauth / app-settings-get / app-settings-set / lock / list / entry / match / query / add / setExpiry / audit / clipcopy / totp`（`src/native-host.js:60-175`）
- 域名匹配：严格点分层级比较，防 `notevil.com` 误匹配 `evil.com`（`src/engine.js:252` 起 `isSubdomainOf`）
- 零端口无 token：已移除原 HTTP 服务（`src/host.js` 仅做 NM 注册，无网络监听）
- 去重键：同「归一化域名 + 用户名」视为同一条凭据（`src/engine.js:320` 起 `add`）
- TOTP：RFC 6238 自实现（HMAC-SHA1、30s 步长、6 位码，`src/totp.js:55` 起 `generateTOTP`；`src/engine.js:439` 仅做包装）
- 条目过期：临期窗口 14 天，`withExpiry` 派生 expired/daysToExpiry 等字段（`src/engine.js:24` 起）
- 配置链：环境变量 > `config/server.json` > 硬编码默认（`src/config.js:51` 起 `pick`）
- 审计：弱口令/重复/过期检查纯本地（`src/audit.js`）；HIBP 泄露库检查仅 CLI `iv audit --breach` 显式触网（`src/breach.js:1`）

## Related

- 项目 README：https://github.com/boting8088/ironvault/blob/master/README.md
- 测试说明：https://github.com/boting8088/ironvault/blob/master/tests/README.md（已对齐 Native Messaging 方案）
