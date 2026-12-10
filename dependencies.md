# 依赖

> 项目零外部依赖的硬约束、内置模块使用清单，以及随仓库分发的运行时与源码构建组件。

## Overview

IronVault 的 **npm 运行时依赖为零**：`package.json` 无 `dependencies`，仅有 `devDependencies`（`@commitlint/*`、`husky`，只用于 git 提交校验，不参与运行）。所有能力来自 Node.js 内置模块与浏览器原生 API；AutoHotkey 运行时随仓库分发，Windows Hello 助手只分发源码、二进制由本机构建，两者都是**独立进程**，不属于 npm 依赖（见下文「随仓库分发的组件」）。

## 零依赖硬约束

- `package.json` 无运行时 `dependencies`，声明 `bin: iv → src/cli.js`、`engines: node >= 20`。
- 加密用 Node 内置 `node:crypto`（scrypt、HKDF、WebCrypto、HMAC、randomBytes），不引入 `crypto-js` 等（`src/crypto.js:3-4`）。
- 进程管理用 `node:child_process`：注册表（`src/host.js:29`）、剪贴板与键入（`src/util.js:5`）、DPAPI PowerShell（`src/dpapi.js:3`）、Hello 签名助手（`src/windows-hello.js:7`）、AHK 控制（`src/ahk-control.js:5`）。
- 扩展端仅用 Chrome 原生 API（`chrome.*`、`crypto.subtle`），manifest 无外部库（`extension/manifest.json`）。

## 内置模块清单

| 模块 | 用途 | 引用 |
|------|------|------|
| `node:fs` | 文件读写、原子写、日志 | `src/vault.js:2`、`src/logger.js:2`、`src/atomic-write.js:7` |
| `node:crypto` | scrypt/HKDF、WebCrypto AES-GCM、HMAC、randomBytes | `src/crypto.js:3-4`、`src/engine.js:6` |
| `node:url` / `node:path` | 路径解析、ESM 动态导入 | `src/config.js:3-4`、`bin/native-host.mjs:12-13` |
| `node:child_process` | reg / clip / powershell / icacls / AHK / Hello 助手 | `src/util.js:5`、`src/host.js:29`、`src/win-acl.js` |
| `node:readline` | 交互输入（掩码密码） | `src/util.js:4` |

> 扩展侧另有 `chrome.storage.*`、`chrome.idle`、`chrome.alarms`、`chrome.webNavigation`、`chrome.scripting` 等原生 API，不构成外部依赖。

## 随仓库分发的组件与源码构建项（非 npm 依赖）

| 组件 | 位置 | 许可证/来源 | 作用 |
|------|------|------|------|
| Windows Hello 助手 | 源码 `tools/hello-signer/`；`bin/ironvault-hello-signer.exe` 由 `npm run build:hello` 本机生成 | 本项目自建（Rust，`windows-rs`） | 调用 WinRT `KeyCredentialManager` 创建/打开 Hello 凭据并签名；PowerShell 5.1 无法投影 `IAsyncOperation`，故独立实现（`src/windows-hello.js:1-11`） |
| AutoHotkey v1.1.37.02 | `bin/autohotkey-v1/`（含 license.txt 与源码 zip） | GPLv2，上游 autohotkey.com | 可选全局热键运行时，加载 `assets/hotkey.ahk`；以独立进程启动，不修改其代码 |

两者均为独立程序，与本项目代码不链接；整体许可与第三方声明见仓库根 `LICENSE`（MIT）与 `THIRD-PARTY-NOTICES.md`。Hello 助手二进制**不入库**：它会在编译期嵌入本机构建路径，且在 `.gitignore` 中排除；公开仓库只含源码。

## 为何零依赖

- **安全审计**：密码管理器供应链攻击面必须最小，自实现关键算法（CSV/JSONC/密码生成/TOTP）可控可审（`src/csv.js`、`src/jsonc.js`、`src/util.js:202` 起、`src/totp.js:55`）。
- **可移植**：`node src/cli.js` 即跑，无 `npm install`。
- **Windows 优先**：直接调注册表 / 剪贴板 / Win32 键入，贴合目标平台（`src/util.js:116` 起 `copyToClipboard`、`src/host.js:28` 起 `defaultRunReg`）。

## 外部工具（运行期可选）

- **Chrome / Edge**：仅浏览器扩展自动填充需要（`extension/manifest.json`）。
- **Windows Hello**：仅 Quick Unlock 需要；未配置 Hello 的机器不影响主密码解锁。
- **Rust + VS Build Tools C++ 负载**：仅构建 Hello 助手时需要（`npm run build:hello`）；不启用 Quick Unlock 可不装。

## Related

- [模式与约定](patterns)
- [架构](architecture)
