# 模式与约定

> 项目中反复出现的可复用模式、工程约定与设计权衡。

## Overview

IronVault 严格遵守**零依赖**（仅 Node 内置模块 + 浏览器原生 API）、**安全优先**（内存不存主密码、日志全脱敏、敏感文件收紧 ACL）、**传输无关**（核心引擎可被任意入口复用）三大原则。

## 零依赖

所有功能基于 Node 内置模块（`node:fs` `node:crypto` `node:url` `node:child_process` 等），无运行时 `dependencies`，仅有 `devDependencies`（`@commitlint/*`、`husky`，仅 git 提交校验）。加密用 `webcrypto.subtle`（`src/crypto.js:3-4`）。CSV、JSONC、密码生成、TOTP 均自实现（`src/csv.js:18` 起 `parseCsv`、`src/jsonc.js:4` 起 `stripJsonComments`、`src/util.js:202` 起 `randomIntBelow` / `:218` 起 `genPassword`、`src/totp.js:55` 起 `generateTOTP`）。

## 配置链（优先级 env > json > 默认）

`pick(envKey, cfgKey, defaultVal)` 实现三级覆盖：环境变量 > `config/server.json` > 硬编码默认（`src/config.js:45` 起 `loadUserConfig`、`:51` 起 `pick`）。JSONC 支持 `//` 与 `/* */` 注释（`src/jsonc.js:4`）。解析失败 fail-closed 抛 `BAD_CONFIG`，不静默回退默认（`src/config.js:30-43`）；整数/枚举经 `pickIntChecked` / `pickEnumChecked` 校验范围，非法值写 stderr 并回退（`src/config.js:70`、`:88`）。运行期修改配置从不直接改 `config.js` 常量，而是写 `server.json`（见下「配置写入」）。

## 配置写入（读改写 + 互斥锁 + 原子写）

`iv config` 与扩展设置（NM `app-settings-set`）都经 `config-store.js`：schema 校验 → 取 `server.json.lock`（CLI 与宿主可能并发改同一文件，无锁会静默丢更新）→ 原子写 → 收紧 ACL（`src/config-store.js:1` 起）。备份文件 `server.json.bak` 与锁超时 `IV_CONFIG_LOCK_TIMEOUT_MS` 同在该模块。

## 日志脱敏与审计常开

- `maskId(s)`：SHA-256 短哈希（前 10 位），日志只记标识不记明文（`src/logger.js:7` 起）。
- CLI 审计命令去掉主密码等敏感参数，只留命令骨架（`src/cli.js` 内 `main` 审计）。
- 多实例分文件：CLI 日志 `cli-YYYY-MM-DD.log`、宿主 `host-YYYY-MM-DD.log`，按日轮转清理（`src/logger.js:37` 起 `createLogger`）。
- 审计事件（`vault.write`/`vault.op`/`vault.unlock`/`vault.lock`/`host.*`/配置变更）走 `force` 分支，不受 `LOG_LEVEL` 过滤（`src/logger.js:106-126`）。
- 北京时间中文时间戳（`src/logger.js:16` 起 `beijingNow` / `:28` 起 `timestamp`）。

## 审计钩子单通道

`audit-log.js` 提供进程内单钩子：`setAudit(fn, proc)` 注入落点，`audit(event, fields)` 上报；未设置时 no-op，回调抛错一律吞掉，保证审计失败不影响主流程（`src/audit-log.js:1-22`）。engine 与 vault 只依赖该通道，不直接依赖 logger。

## 串行队列（共享状态线程安全）

NM 主机用 Promise 链把请求串行化，保证任意时刻只有一个 `handle` 在改 engine 状态，且响应顺序与请求一致（`src/native-host.js:45` 起 `enqueue`）。上一条失败也继续下一条，错误已在 `handle` 内通过 `send` 回传（`src/native-host.js:53` 起）。

## 原子写与修订号

`writeFileAtomicSync` 走「临时文件（带 pid + 随机段）→ fsync → rename」，避免并发写互相截断、断电留下全零文件（`src/atomic-write.js:1` 起）。vault 写入统一经 `writeVaultFile`（`src/vault.js:124`）或 `saveEntriesAtomic`（`:332`）；`rev` 单调递增，调用方传 `expectedRev` 做并发冲突检测（`src/vault.js:15-38`）。

## 敏感文件 ACL 收紧

第二秘密、Quick Unlock 策略/缓存、热键映射、`server.json` 等本机敏感文件写入后统一 `enforceFileAcl` / `restrictFilesAcl`：非 Windows 视为良性跳过，Windows 下 whoami 失败按「收紧失败」告警而非静默放过；批量入口只解析一次主体（`src/win-acl.js`、`src/config-store.js`、`src/hotkey-map.js:1`）。

## 填充重试与补种

MV3 下 SW 与页面装载时机不稳，重试分三层：定向 FILL 指数退避最多 6 次（`extension/background.js:115` 起 `sendFill`）；DISCOVER 广播后 400ms 收集窗等各 frame 回报（`:79` 起 `pendingDiscovers`）；SPA 导航（webNavigation `onHistoryStateUpdated` / `onReferenceFragmentUpdated`）触发补填（`:267-274`），content 侧再按延迟梯度补种、只补空字段不覆盖用户输入（`extension/content.js:685` 起 `pvArmRefill`）。多账号浮层查询对 SW 唤醒竞态做 200/400/800ms 重试并复核焦点（`extension/content.js:601` 起 `pvQueryAccounts`）。

## 填充目标安全解析

`extension/fill-target.js` 的 `resolveFillTarget` 决定凭据投递到哪个 frame：content script 发起时只信 `sender`（必须填回发起 tab，且发起页是条目域的本身或子域）；popup 发起才允许退到当前活动页。反向不匹配一律拒绝，避免父域页面拿到子域凭据。

## 威胁模型与密钥管理

- 解锁后仅持有 `aesKey`/`rawKey`（派生密钥），不保存主密码（`src/engine.js:1-4` 注释、`:105` 起 `unlock`）。
- `lock()` 清空内存态（`src/engine.js:207` 起）。
- 扩展捕获的网页密码用一次性会话密钥 AES-GCM 加密后才写 `storage.local`，会话密钥仅存 `storage.session`（MV3 内存态，浏览器关闭即清、永不落盘）（`extension/background.js:293` 起 `getSessionKeyRaw` / `:319` 起 `encryptCapture`）。
- 待保存凭据 TTL 60 秒，`chrome.alarms` 每分钟主动清理（`extension/background.js:336` 起 `ensureCleanAlarm`）。

## 第二因素与 Quick Unlock 的数据分离

- 第二秘密 32 字节随机值，DPAPI 绑定当前 Windows 用户 + 固定 entropy 后存 `config/second-factor.json`，与 `vault.enc` 分目录；离线恢复包为 base32 文本（`src/second-factor.js:1`、`src/dpapi.js:1`）。
- Quick Unlock 策略文件只记录开关与重认证周期；密封缓存只含 Hello PRF 包裹后的密文；两者都不含明文密钥（`src/config.js:120-138`、`src/quick-unlock.js:1`）。
- v1 库拒绝启用 Quick Unlock（`QUICK_UNLOCK_V1`），启用前必须完成 v2 迁移（`src/engine.js:152`、`:180`）。

## 拒绝采样密码生成

`randomIntBelow` 用 CSPRNG 单字节 + 拒绝采样消除 `% max` 取模偏差；`genPassword` 保证每类字符至少一位，Fisher-Yates 无偏洗牌（`src/util.js:202` 起 `randomIntBelow`、`:218` 起 `genPassword`）。

## 源码仓库与保险库隔离

项目源码仓库只保存代码；保险库文件 `data/vault.enc`（明文/密文均）与 `config/second-factor.json`、`quick-unlock-cache.json` 经 `.gitignore` 排除，永不入库。跨设备迁移保险库请自行经可信通道拷贝加密后的 `vault.enc`（详见 README「保险库文件与跨设备迁移」）。威胁模型与锁定态预检的完整取舍见 [威胁模型与锁定态预检](threat-model)。

## Native Messaging 注册（host 命令）

`iv host` 子命令管理 NM 主机注册（`src/host.js`）：
- `install --ext-id <id>` 写 manifest（type=stdio）并写入 Chrome/Edge 的 HKCU `NativeMessagingHosts`（无需管理员），`allowed_origins` 为空时主动中止（`src/host.js:89` 起 `install`、`:59` 起 `writeManifest`、`:21` 起 `BROWSERS`）；
- 安装失败**不回滚**（回滚会毁掉本来可用的注册），返回已写入/失败明细；卸载则两个浏览器键全部尝试后汇总（`src/host.js:4-8` 注释、`:165` 起 `uninstall`）；
- `status` 显示已注册源（`src/host.js:207` 起）；
- 扩展 ID 持久化到 `config/server.json` 的 `extensionId`，后续 `install` 无需重复传参（`src/host.js:42` 起 `persistExtensionId`）。

## Design decisions

- 同一网站同账号只保留一条记录（产品级决策），用不同 username 区分多账号（`src/engine.js:320` 起 `add`）。
- 捕获凭据只加密入队，用户 popup 确认后才 `rpc('add')` 写库（`extension/background.js:863` 起 `enqueueCapture`）。
- 配置值「env 由宿主继承」：扩展侧设置改 `server.json` 后需重启 Chrome / 重载扩展才生效（`config/server.example.json` 注释）。

## Related

- [架构](architecture)
- [已知坑点](gotchas)
- [依赖](dependencies)
