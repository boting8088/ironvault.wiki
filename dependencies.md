# 依赖

> 项目零外部依赖的硬约束与内置模块使用清单。

## Overview

IronVault 是**零依赖**项目：`package.json` 无运行时 `dependencies`，仅有 `devDependencies`（`@commitlint/*`、`husky`，仅用于 git 提交校验，不参与运行）。所有能力来自 Node.js 内置模块与浏览器原生 API，确保可移植、易审计、无供应链风险。

## 零依赖硬约束

- `package.json` 无运行时 `dependencies`，声明 `bin: vault → src/cli.js`、`engines: node >= 20` 与仅用于提交校验的 devDependencies（`package.json`）。
- 加密用 Node 内置 `node:crypto`（scrypt + webcrypto），不引入 `crypto-js` 等（`src/crypto.js:3` 起）。
- 进程管理用 `node:child_process`（注册表、剪贴板、前台窗口键入）（`src/host.js:6`、`src/util.js:5`）。
- 扩展端仅用 Chrome 原生 API（`chrome.*`、`crypto.subtle`），manifest 无外部库（`extension/manifest.json`）。

## 内置模块清单

| 模块 | 用途 | 引用 |
|------|------|------|
| `node:fs` | 文件读写、原子写、日志 | `src/vault.js:2`、`src/logger.js:2` |
| `node:crypto` | scrypt 派生、WebCrypto、HMAC、randomBytes | `src/crypto.js:3` 起、`src/engine.js:6` |
| `node:url` / `node:path` | 路径解析 | `src/config.js:4` 起 |
| `node:child_process` | reg / clip / 键入 | `src/host.js:6`、`src/util.js:5` |
| `node:readline` | 交互输入 | `src/cli.js:3`、`src/util.js:4` |

## 为何零依赖

- **安全审计**：密码管理器供应链攻击面必须最小，自实现关键算法（CSV/JSONC/密码生成）可控可审。
- **可移植**：`node src/cli.js` 即跑，无 `npm install`。
- **Windows 优先**：直接调 `clip`/`reg`，贴合目标平台（`src/util.js:75` 起 `copyToClipboard`、`src/host.js:47` 起 `regAdd`）。

## 外部工具（运行期可选，非项目依赖）

- **Chrome / Edge**：仅浏览器扩展自动填充需要（`extension/manifest.json`）。

## Related

- [模式与约定](patterns)
- [架构](architecture)
