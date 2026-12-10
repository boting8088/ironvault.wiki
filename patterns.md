# 模式与约定

> 项目中反复出现的可复用模式、工程约定与设计权衡。

## Overview

IronVault 严格遵守**零依赖**（仅 Node 内置模块 + 浏览器原生 API）、**安全优先**（内存不存主密码、日志全脱敏）、**传输无关**（核心引擎可被任意入口复用）三大原则。

## 零依赖

所有功能基于 Node 内置模块（`node:fs` `node:crypto` `node:url` `node:child_process` 等），无运行时 `dependencies`，仅有 `devDependencies`（`@commitlint/*`、`husky`，仅 git 提交校验）。加密用 `webcrypto.subtle`（`src/crypto.js:3` 起）。CSV 解析、JSONC 解析、密码生成均自实现（`src/cli.js:49` 起 `parseCsv`、`src/config.js:21` 起 `stripJsonComments`、`src/util.js:131` 起 `randomIntBelow` / `:145` 起 `genPassword`）。

## 配置链（优先级 env > json > 默认）

`pick(envKey, cfgKey, defaultVal)` 实现三级覆盖：环境变量 > `config/server.json` > 硬编码默认；旧 `pv.config.json` 兼容但优先级最低（`src/config.js:60` 起 `loadUserConfig`、`:73` 起 `pick`）。JSONC 支持 `//` 与 `/* */` 注释（零依赖剥离实现，`src/config.js:21` 起 `stripJsonComments`）。

## 日志脱敏

- `maskId(s)`：SHA-256 短哈希（前 10 位），日志只记标识不记明文（`src/logger.js:7` 起）。
- CLI 审计命令去掉主密码等敏感参数，只留命令骨架（`src/cli.js:74` 起 `main` 审计）。
- 多实例分文件：CLI 日志 `cli-YYYY-MM-DD.log` 与系统服务日志隔离，按日轮转清理（`src/logger.js:37` 起 `createLogger`）。
- 北京时间中文时间戳（`src/logger.js:16` 起 `beijingNow` / `timestamp`）。

## 串行队列（共享状态线程安全）

NM 主机用 Promise 链把请求串行化，保证任意时刻只有一个 `handle` 在改 engine 状态，且响应顺序与请求一致（`src/native-host.js:26` 起 `enqueue`）。上一条失败也继续下一条，错误已在 `handle` 内通过 `send` 回传（`src/native-host.js:34` 起）。

## 原子写

`saveEntriesAtomic` 先写临时文件再 `rename` 覆盖，避免写一半崩溃损坏保险库（`src/vault.js:110` 起，tmp+rename）。`writeDomains` 同样走临时文件 + rename（`src/vault.js:37` 起）。

## 填充重试与补种

MV3 下 SW 与页面装载时机不稳，重试分三层：定向 FILL 指数退避最多 6 次约 9 秒（`extension/background.js:108` 起 `sendFill`）；DISCOVER 广播后 400ms 收集窗等各 frame 回报（`:72` 起 `pendingDiscovers`）；SPA 导航（webNavigation `onHistoryStateUpdated` / `onReferenceFragmentUpdated`）触发补填（`:216` 起），content 侧再按延迟梯度补种、只补空字段不覆盖用户输入（`extension/content.js:657` 起 `pvArmRefill`）。

## 威胁模型与密钥管理

- 解锁后仅持有 `aesKey`/`rawKey`（派生密钥），不保存主密码（`src/engine.js:3` 注释、`src/engine.js:79` 起 `unlock` 内部派生）。
- `lock()` 清空内存态（`src/engine.js:120` 起）。
- 扩展捕获的网页密码用一次性会话密钥 AES-GCM 加密后才写 `storage.local`，会话密钥仅存 `storage.session`（MV3 内存态，浏览器关闭即清、永不落盘）（`extension/background.js:239` 起 `getSessionKey` / `:253` 起 `encryptCapture`）。
- 待保存凭据 TTL 60 秒，`chrome.alarms` 每分钟主动清理（`extension/background.js:276` 起 `ensureCleanAlarm`）。

## 拒绝采样密码生成

`randomIntBelow` 用 CSPRNG 单字节 + 拒绝采样消除 `% max` 取模偏差；`genPassword` 保证每类字符至少一位，Fisher-Yates 无偏洗牌（`src/util.js:131` 起 `randomIntBelow`、`:145` 起 `genPassword` 内洗牌注释）。

## 源码仓库与保险库隔离

项目源码仓库只保存代码；保险库文件 `data/vault.enc`（明文/密文均）经 `.gitignore` 与 `.zcodeignore` 双层排除，永不入库、不入 AI 上下文。跨设备迁移保险库请自行经可信通道拷贝加密后的 `vault.enc`（详见 README「保险库文件与跨设备迁移」）。威胁模型与锁定态预检的完整取舍见 [威胁模型与锁定态预检](threat-model)。

## Native Messaging 注册（host 命令）

`vault host` 子命令管理 NM 主机注册（`src/host.js`）：
- `install --ext-id <id>` 写 manifest（type=stdio）并写入 HKCU 注册表 `NativeMessagingHosts`（无需管理员），且 `allowed_origins` 为空时主动中止（`src/host.js:64` 起 `install`、`:25` 起 `writeManifest`）；
- `uninstall` 删注册表与 manifest（`src/host.js:95` 起）；
- `status` 显示已注册源（`src/host.js:104` 起）。
- 扩展 ID 持久化到 `config/server.json` 的 `extensionId`，后续 `install` 无需重复传参（`src/host.js:14` 起 `persistExtensionId`）。

## Design decisions

- 同一网站同账号只保留一条记录（产品级决策），用不同 username 区分多账号（`src/engine.js:224` 起 `add`）。
- 捕获凭据只加密入队，用户 popup 确认后才 `rpc('add')` 写库（`extension/background.js:590` 起 `enqueueCapture`）。

## Related

- [架构](architecture)
- [已知坑点](gotchas)
- [依赖](dependencies)
