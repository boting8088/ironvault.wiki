# 测试与验证

> 单元、扩展、真机 E2E 与仓库守卫的完整套件清单、运行方式与已知环境注意事项。

## Overview

日常回归用 `npm test`（63 个套件）；涉及 Windows Hello 的真实签名、真实系统通知与浏览器扩展的真机断言需要手动运行。所有测试仅使用 `tests/` 与 OS 临时目录，不触碰真实保险库（E2E 会临时指向测试库并在结束时恢复）。

## 全部套件

```bash
npm test                    # 运行全部 63 个套件（单元 + 扩展 + 捕获加密 + TOTP + 守卫 + 选择器 E2E）

# 加密与库
npm run test:core           # 加密核心
npm run test:crypto-params  # KDF 参数校验（防被篡改的 N 造成 scrypt DoS）
npm run test:config-corrupt # 配置损坏时 fail-closed（不回退默认库）
npm run test:engine         # 核心引擎
npm run test:rev            # vault rev 乐观锁（并发写入 fail-closed、老库兼容）
npm run test:rekey          # 更换主密码（含宿主旧密钥守卫与 CLI 冒烟）
npm run test:2fa            # 第二因素（真实 DPAPI、恢复包 rebind、v1/v2 兼容）
npm run test:policy         # 主密码/备份口令强度策略
npm run test:audit          # 密码健康审计（弱口令 / 重复 / 过期）
npm run test:csv            # CSV 解析边界（引号内 \r 保真、空字段、裸引号、null 行）

# Quick Unlock、输入与审计
npm run test:quick          # Quick Unlock（fake Hello）
npm run test:quick-resilience # 失败不销毁策略、错误码分类
npm run test:unlock-view    # 解锁视图决策
npm run test:masked-input   # 掩码输入的字符流解析（粘贴 / 退格 / Ctrl+C）
npm run test:echo           # 条目密码不回显
npm run test:audit-log      # 审计日志事件、rev 链与敏感字段脱敏
npm run test:cli-audit-redaction # 命令审计与配置变更日志脱敏
npm run test:clipboard      # 剪贴板自动清空判定（非文本内容不清）

# 写盘、配置与可靠性
npm run test:atomic         # 原子写（顺序 / 失败清理 / 唯一临时名 / mode）
npm run test:config-writes  # 守卫：配置写盘必须走原子写
npm run test:config-validation # 配置 schema 与边界校验
npm run test:fail-closed    # 非法配置 fail-closed
npm run test:durability     # 持久化与恢复守卫
npm run test:config-concurrency # 配置并发写不丢更新
npm run test:logger-fallback # 默认 logger 回退 stderr（不污染 NM 协议）
npm run test:logger-exit    # 进程退出前日志刷盘
npm run test:logger-audit   # 审计事件不受 logLevel 过滤（warn/error 下仍落盘）
npm run test:hardening      # 源码契约：type 超时、install.ps1 不混流
npm run test:config         # config list/set、JSONC、备份、ACL
npm run test:win-acl        # whoami 失败不缓存
npm run test:launcher-env   # 启动器 env/config 保险库路径决策
npm run test:cli-expiry     # CLI 过期支持
npm run test:edit-clear     # iv edit 可选字段 `-` 清除（用户名/网址/备注）
npm run test:cli-exit       # CLI 退出码契约
npm run test:fatal-visible  # 致命错误对用户可见
npm run test:export-guard   # export 防覆盖（已存在需 --force）+ 原子写
npm run test:export-boundary # export・CSV 仅五列提示；完整备份用 --json

# 自动键入
npm run test:type-target    # iv type --target-hwnd（解锁后重激活目标窗口）
npm run test:autotype-guards # AutoType 序列与窗口校验守卫
npm run test:autotype-activation # AutoType 热键激活
npm run test:autotype-sendinput # Windows SendInput 键入后端
npm run test:windows        # 顶层窗口枚举与过滤

# 扩展与传输
npm run test:hotkeys        # iv hotkeys（AHK 解析 / 运行中脚本 / 运行时契约）
npm run test:hotkey-map     # 热键映射读写 / 组合规范化 / 默认分配 / prune
npm run test:ahk-control    # AHK 重启范围 / 失败恢复 / HKCU Run 自启动
npm run test:hotkeys-cli    # iv hotkeys 子命令与 iv add/del 热键集成
npm run test:nm             # Native Messaging 主机
npm run test:nm-frame       # Native Messaging 帧长度与大小上限
npm run test:host           # host 注册表安装/卸载事务性
npm run test:rpc            # RPC 契约（断线重连 / 请求超时 / 关联 id）
npm run test:capture        # 捕获凭据会话加密
npm run test:extension      # 扩展逻辑
npm run test:extension-hardening # 扩展安全加固契约
npm run test:content        # 内容脚本点击捕获
npm run test:overlay-width  # 浮层宽度 CSS 变量契约
npm run test:popup-a11y     # popup 标签页 ARIA 契约（独立 tabpanel / 方向键 / 无死样式）
npm run test:totp-rpc       # TOTP 生成与 RPC 契约
npm run test:fixture-guard  # 测试夹具服务器端口守卫
npm run test:selector       # 选择器 E2E（e2e-extension-browser.mjs）
npm run test:e2e            # 主 E2E 驱动（e2e-browser.mjs，自启 Chrome）
IV_DEBUG_PORT=18722 npm run test:e2e   # 复用共享调试 Chrome（扩展已加载时推荐）

# 仓库与文档守卫
npm run test:no-secrets     # 受控文件里不得出现内网地址
npm run test:repo-guards    # 仓库发布卫生与工具函数守卫
npm run test:doc-command-index # README 命令索引与 package.json 一致性

# 手动 / 构建
npm run probe:hello         # 手动：弹 Windows Hello，验证签名确定性
npm run e2e:quick           # 手动：v2 保险库 + Hello 快速解锁真实端到端
npm run build:hello         # 构建 Rust Hello 助手（需 Rust + VS Build Tools C++ 负载）
```

## 覆盖范围

测试覆盖加密、引擎 CRUD、Native Messaging 帧协议、扩展匹配与填充、内容脚本提交捕获（submit / click / Enter 三类触发 + 登录成功确认制 + 导航暂存确认）、TOTP 生成与过期派生字段、v2 第二因素（真实 DPAPI 往返 / 恢复包 / v1-v2 兼容）、主密码策略与 Quick Unlock（fake Hello）。此外还覆盖：CSV 解析往返（含引号内 `\r`）、vault `rev` 乐观锁的并发拒绝、原子写与配置写盘守卫、掩码输入逐字符解析、仓库涉密守卫（受控文件不得含内网地址）。

Quick Unlock 的真实 Windows Hello 创建/签名需手动运行 `npm run probe:hello` 并在系统弹窗中完成验证；`npm run e2e:quick` 进一步跑通「v2 保险库 → 启用 Quick Unlock → 锁定 → Hello 快速解锁 → 条目一致」全链路（同样需人工在弹窗中完成验证）。`e2e-browser.mjs` 另有 12 项真机断言，覆盖锁定徽标、解锁、四标签默认安全概况、密码库网址显示、搜索跳转、自动填充、浮层仅账号名、无账号不出现浮层、匹配徽标、改密捕获 `?` 徽标与待保存「更新」。

## 环境注意事项

> 隔离 Chromium（默认 18999）在部分 Chrome 版本会为 `--load-extension` 产生幽灵扩展 ID（popup `ERR_FILE_NOT_FOUND`）；本机推荐先启动共享调试 Chrome（端口 18722），确认 `chrome-extension://dfeb…/background.js` 已出现后再用 `IV_DEBUG_PORT=18722` 运行。E2E 会临时把 `config/server.json.vaultPath` 指向测试库，结束后务必核对已恢复真实库路径。

- 锁屏（LogonUI）或 Session 0 下没有前台窗口，键入类测试会显式跳过（`IV_TEST_NO_DESKTOP=1` 可强制），不要把环境缺失误判为失败。
- 真实通知是否可见受系统通知开关/勿扰模式影响；扩展图标角标不受影响。

更多断言规范与真机取证细节见仓库 [`tests/README.md`](https://github.com/boting8088/ironvault/blob/master/tests/README.md)。

## Related

- [安装与部署](installation)
- [已知坑点](gotchas)
- [威胁模型与锁定态预检](threat-model)
