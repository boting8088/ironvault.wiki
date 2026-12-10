# 已知坑点

> 非显然、反直觉或易踩的陷阱，及规避方式。

## Overview

记录项目演进中暴露的架构陷阱与历史包袱，帮助后续维护者避免重复踩坑。

## Windows 路径与编码

- 注册表键路径含反斜杠，必须用双引号包裹（`src/host.js:28` 起 `defaultRunReg`、`:76` 起 `regKey`）。
- 源码统一为 **UTF-8**（2026-12 核对 `src/*.js`）：在 GBK 终端查看中文注释可能显示乱码，但文件本身是 UTF-8，修订时勿按终端显示转码。
- 剪贴板清空前先读当前内容，若用户已复制别的内容则跳过，避免覆盖用户操作；自动清空**仅 win32 分支实际生效**（`src/util.js:109` 起 `shouldClearClipboard`、`:116` 起 `copyToClipboard`；win32 用 WinForms `Clipboard.Clear()` 真空置空，`clip.exe` 无法写空剪贴板）。

## MV3 Service Worker 生命周期

- background 是 SW，会被浏览器休眠。Native Messaging 长连接由 background 独占持有（`extension/rpc.js:56` 起 `getPort` 惰性重连），popup 不直接 `connectNative`，否则会拉起独立 host 进程导致 background 进程永远锁定、autoFill 失败（`extension/background.js:521` 起注释）。**这是关键架构约束。**
- 解锁后显式跑一次 `handleTab` 而非仅依赖 `storage.onChanged`，避免 storage 已是 `true` 时不再触发变更事件（`extension/background.js:661` 起注释）。
- 捕获密码的会话密钥存 `storage.session`，SW 休眠不丢、浏览器关闭即清（`extension/background.js:293` 起 `getSessionKeyRaw`）。
- **扩展重载产生孤儿 content script**：`runtime.reload()` / 重装扩展后，已打开页面的旧 content script 所在 JS 世界随旧 runtime 失效（`sendMessage` 静默丢、填充失效，刷新页面才恢复）。三层对策：①content.js 以 `chrome.runtime.getManifest()` 探活，孤儿世界静默自弃（`extension/content.js:9` 起 `runtimeAlive`）；②IIFE + `__pvContentLoaded` 标记幂等防重放；③background 在 `onInstalled` 与 SW 启动时（`storage.session` 的 `pvHealDone` 防重扫）遍历完成态标签页，经 `chrome.scripting` 探测标记后重装载 content.js（`extension/background.js:371`、`:376` 起）。

## 扩展唯一连接约束

- `allowed_origins` 为空时 Chrome 会立即断开 `connectNative`（`src/host.js:59` 起 `writeManifest`）。`install` 在 origins 为空时主动中止并提示先传 `--ext-id`（`src/host.js:89` 起 `install`）。
- HKCU 注册表无需管理员权限（`src/host.js:1-3` 注释、`:21` 起 `BROWSERS` 覆盖 Chrome 与 Edge）。
- `install` 失败不回滚、`uninstall` 全部尝试后汇总：调用方必须按 `written`/`failed` 明细描述当前状态，不能把 `ok:false` 一律当成「什么都没发生」（`src/host.js:4-8` 注释、`:165` 起）。

## 共享状态并发

- NM 主机与 engine 共享可变状态，并发 `add`+`lock` 会写空库——必须用串行队列（`src/native-host.js:45` 起 `enqueue`）。已在 patterns 详述。

## 剪贴板清空定时器

- 宿主 `clipcopy` 的清空 `setTimeout` **必须保持 ref**（不得 `unref()`）：stdin EOF 后它是进程存活到清空完成的唯一句柄。历史 bug 就是 `timer.unref()` 导致 EOF 后进程立即退出、15 秒清空从未执行（`src/native-host.js:141` 起 `clipcopy` 分支注释）。
- CLI 侧同理：调用方必须 `await copyToClipboard()`，否则 `process.exit` 会杀掉定时器，密码无限期留在剪贴板（`src/util.js:112-114` 注释）。

## 域名匹配跨站风险

- 用 `endsWith` 判断子域会误判 `notevil.com` 为 `evil.com` 的子域，必须用严格点分层级比较 `isSubdomainOf`（`src/engine.js:252` 起；扩展侧同口径实现见 `extension/content.js:657`、`extension/fill-target.js:5`）。

## 桌面会话依赖

- 键入类测试依赖前台窗口：锁屏（LogonUI）或 Session 0 下 `GetForegroundWindow` 为 0，`SendInput` 无接收方。`tests/test-type-target.mjs` 在无桌面时显式跳过（`IV_TEST_NO_DESKTOP=1` 可强制），避免把环境缺失误判为功能失败。

## 文档同步陷阱

- 项目已从「HTTP 服务（端口 + token + `/api/*` 路由）」迁移到「Native Messaging 零端口方案」。任何描述 `serve` / 端口 / `/api/match` / `/api/add` / `http.server` 的文档均已过时，须对照 `src/host.js`（仅做 NM 注册）、`src/native-host.js`（stdio 帧）、`src/cli.js` 的 `host` 子命令核对。旧配置键 `PV_DOMAIN` / `PV_HOST` / `PV_PORT` 已不存在于源码，文档勿再记载。
- `tests/README.md` 曾长期描述已移除的 HTTP 测试方案（端口 7701、`http server`、扩展填 `http://127.0.0.1:7701` 解锁），与当前原生 Messaging 方案矛盾——2026-07-27 已重写；2026-09-21 再次更新捕获断言规范：早期 `data-pv-*` DOM 探针已在安全整改中整体移除（页面可读一切 `data-*`，会泄露凭据前缀），断言改用「徽标 ? 轮询 / popup 待存项 / background 日志」三信号。后续维护勿回退。
- `sync` 子命令的历史：曾名为「加密保险库 git 同步」（误导——实际同步的是**项目仓库**源码，2026-09-21 修正描述），v0.3.0 起**整体移除**，源码备份回归常规 git 工作流；`vault.enc` 永不入库由 `.gitignore` 保障，跨设备迁移指引见 README「保险库文件与跨设备迁移」。

## 真机 E2E 与 CDP 取证

- **过期 NM host 进程服务旧配置**：host 进程（`bin/native-host.mjs`）启动时即读完 `server.json`，运行期改写配置不生效。e2e 把库指向测试库后，活着的旧 host 仍服务真实库——真实库若有同 domain+username 且密码相同的条目，捕获判 `same` 静默丢弃、徽标永不变 `?`，表现为"捕获功能坏了"的假象。`tests/e2e-browser.mjs` 的 `killStaleHosts()` 在 setup 后与 finally 还原后各清一次。
- **`--load-extension` 在全新 profile 被 Chrome 忽略**：脚本自启 Chrome 的路径不可靠，复用已装扩展的共享调试 Chrome（`PV_DEBUG_PORT` 环境变量）。
- **content.js 装载时机竞态**：CDP `createPage` 只等 `load` 事件，content.js 在 `document_idle`（load 之后）才注册捕获监听——立刻派发点击会静默丢失；autoFill 是 SW 侧带重试的（徽标正常），更具迷惑性。测试脚本须等 content script 就绪再派发表单事件。
- **CDP `rawKeyDown` Enter 不触发原生 form 默认提交**：React 等页面自己的 keydown 监听不受影响；要测原生提交需点击提交按钮。
- **chrome.action 徽标的 tabId ≠ CDP targetId**：前者是 chrome.tabs 体系的小整数，后者是 hex 字符串，按 URL 匹配标签页再读徽标。
- **徽标断言勿用固定 sleep**：捕获经确认窗口 + 消息往返才置 `?`，机器繁忙时固定 2s 会误判，轮询等待（上限 15s）。
- **共享调试 Chrome 是用户在用浏览器**：扩展可能被重装导致 `chrome.storage.local` 被清，取证时先核对存储状态再下结论；测试会话仅清理目标站点的 cookie，勿动其他站点登录态。
- **扩展 ID 因 profile 而异**：诊断脚本不再硬编码旧 ID，统一经 `IV_EXTENSION_ID` 或 `config/com.ironvault.host.json` 解析（`tests/diag-*.mjs` 的 `resolveExtensionId()`）。

## Related

- [架构](architecture)
- [模式与约定](patterns)
- [扩展自动填充](extension-autofill)
