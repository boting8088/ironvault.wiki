# 安装与部署

> 从零部署 IronVault：环境要求、安装/升级/卸载、浏览器扩展加载与换机迁移。

## Overview

目标环境是干净的 Windows 10/11 x64，全程**不需要管理员权限**。下文命令中的 `iv` 指项目内的 `bin\iv.cmd`；把 `bin` 加入 PATH（或执行 `npm link`）后可直接使用 `iv`，否则运行 `bin\iv.cmd ...`。

安装器只做部署（写配置、注册 Native Messaging 主机、自检），不执行任何 git 操作；保险库由 `iv init` 创建，主密码始终由用户亲自输入。

## 环境要求

- **Node.js >= 20**（ESM 模块，`package.json` 已声明 `"type": "module"`）。
- **Chrome / Edge**（支持 Native Messaging 与 Manifest V3）。
- **Windows 10 / 11**：Native Messaging 主机通过注册表 `HKCU` 注册，无需管理员权限；剪贴板排除标记与前台窗口键入按 Windows 实现。CLI 的加密与库管理为纯 Node 逻辑，其他平台可部分使用，但完整功能以 Windows 为准。
- **（可选）Rust 工具链 + VS Build Tools C++ 负载**：仅在使用 Windows Hello Quick Unlock 时需要，先运行 `npm run build:hello` 生成 `bin/ironvault-hello-signer.exe`。公开仓库只分发源码、不附带该二进制；未构建时 Quick Unlock 不可用，其余功能不受影响。
- **（可选）AutoHotkey 全局热键**：无需单独安装 AutoHotkey；仓库自带 `bin\autohotkey-v1\AutoHotkeyU64.exe`，运行 `bin\autohotkey.cmd` 即加载 `assets/hotkey.ahk`。安装/更新默认启用 HKCU Run 登录自启动，可用 `iv hotkeys autostart disable` 关闭；AHK 运行时缺失时只影响全局热键，其余功能不受影响。

## 交互式安装

双击 `bin\ironvault-setup.cmd`（或在终端运行）进入菜单：

```
  1. Install    (setup + init + enable 2FA + open extensions page)
  2. Update     (setup + enable 2FA, keep vault, open extensions page)
  3. Uninstall
  4. Exit
```

- **Install**：写配置 + 注册 Native Host + 自检；若 `data/vault.enc` 不存在，进入 `node src\cli.js init` 设置主密码；随后若库仍是 v1，自动运行 `2fa enable` 升级为 v2（会再次要求输入主密码），恢复包固定写入 `<当前用户文档>\IronVault\ironvault-recovery-kit.txt`；完成后尝试打开 Chrome/Edge 扩展页。
- **Update**：重新部署；菜单可输入原保险库路径，默认复制到新项目 `data\vault.enc`，并连带迁移 `second-factor.json`、Quick Unlock 策略/缓存与旧 `server.json` 的非路径设置（目标已存在时逐项询问）；迁移完成后旧项目目录可删除。直接回车则保留当前配置。自动迁移旧 config 仅适用于标准布局 `<旧根>\data\vault.enc`，自定义路径需手动处理。若库仍是 v1，同样自动启用第二因素；已启用 v2 则跳过；完成后打开扩展页。
- **Uninstall**：注销 Native Host、备份并删除 `config/server.json`（保险库永不删除；`config/second-factor.json`、Quick Unlock 策略/密封缓存与恢复包也保留，重装后仍可解锁或 rebind）。
- 每个动作执行前都会先问 Y/N；执行完暂停显示结果再回菜单。

> 自动启用第二因素失败（含恢复包已存在、本机 DPAPI 绑定失败）会使安装/更新返回非零并中止；CLI 会回滚，保险库保持 v1。恢复包已存在时不会覆盖，请先移走旧包再重试。

菜单自动带 `-ExecutionPolicy Bypass`，也可用命令行子命令（不进入菜单、不暂停，退出码原样传播）。子命令与菜单一一对应：

```powershell
bin\ironvault-setup.cmd install -DryRun     # 等价菜单 Install（自动带 -Init，库不存在时初始化）
bin\ironvault-setup.cmd install
bin\ironvault-setup.cmd update -DryRun      # 等价菜单 Update（保留库，v1 时自动启用 2FA）
bin\ironvault-setup.cmd update
bin\ironvault-setup.cmd uninstall -DryRun   # 等价菜单 Uninstall
bin\ironvault-setup.cmd uninstall
```

## 命令行安装

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File bin\install.ps1 -DryRun   # 预演：只打印将执行的操作
powershell -NoProfile -ExecutionPolicy Bypass -File bin\install.ps1 -Init      # 部署 + 库不存在时初始化
powershell -NoProfile -ExecutionPolicy Bypass -File bin\install.ps1            # 仅部署
# 可选参数：-VaultPath <path>  -ExtensionId <id>  -RunTests  -NoBrowser
```

`install.ps1` 会备份并更新 `config/server.json`、按 `extension/` 目录自动计算扩展 ID、注册 Chrome/Edge 的 Native Messaging 主机，并运行 `status` 自检。它**不会**创建保险库（除非显式加 `-Init`，主密码仍由你亲自输入），也不会执行任何 git 操作。Install/Update 检测到 v1 库时会自动启用第二因素；恢复包固定写入 `<当前用户文档>\IronVault\ironvault-recovery-kit.txt`，已存在则中止且不覆盖。

部署成功后会**自动打开 Chrome/Edge 的扩展页**；自动化或无桌面环境可加 `-NoBrowser` 关闭该行为。首次部署可加 `-Init`：保险库不存在时，在打开扩展页之前进入 `iv init`。

> **Chrome 156 及以上的行为变化**：Chrome 会忽略命令行传入的 `chrome://` URL，脚本改为打开一个带唯一标题的临时窗口并在地址栏键入目标地址；若系统禁止模拟按键/自动聚焦失败，会打印需要手动打开的地址。Edge 的 `edge://` URL 同样会被忽略。

## 执行策略说明

Windows 客户端默认的 PowerShell 执行策略是 `Restricted`，漏掉 `-ExecutionPolicy Bypass` 会报「在此系统上禁止运行脚本」（`UnauthorizedAccess`）。`-ExecutionPolicy Bypass` 只对本次 `powershell` 进程生效，不修改系统策略，也不需要管理员权限。

- 不想每次写长命令：先执行 `Set-ExecutionPolicy -Scope Process Bypass`，再运行 `.\bin\install.ps1`；窗口关闭即失效。
- 从 GitHub 下载 zip（Code → Download ZIP）解压后，文件可能带「来自 Internet」标记；若改用 `RemoteSigned` 策略，需要先执行 `Get-ChildItem . -Recurse -File | Unblock-File`。
- 域环境若由组策略（GPO）强制限制，命令行 Bypass 会被覆盖，需联系 IT 放开，或手工执行等价步骤：修改 `config/server.json`（`vaultPath`、`extensionId`），再运行 `iv host install --ext-id <扩展ID>` 与 `iv status`。
- 卸载脚本同样受执行策略限制，需带 `-ExecutionPolicy Bypass`。

## 升级

1. 用新版本覆盖项目目录（保留 `data/vault.enc` 与 `config/server.json`）。
2. 运行 `bin\ironvault-setup.cmd` → **Update**，或 `powershell -NoProfile -ExecutionPolicy Bypass -File bin\install.ps1`。
3. 在 `chrome://extensions` 点击 IronVault 的「重新加载」，使新的 `content.js` / `background.js` / `overlay.css` 生效。
4. 若扩展页未自动打开，手动访问 `chrome://extensions` 或 `edge://extensions`。

## 卸载

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File bin\uninstall.ps1 -DryRun   # 预演
powershell -NoProfile -ExecutionPolicy Bypass -File bin\uninstall.ps1            # 注销 Native Host，备份并删除 server.json
# 可选参数：-KeepConfig 保留配置  -RemoveBackup 连备份一起清理
```

卸载脚本会注销 Chrome/Edge 的 Native Messaging 主机、备份 `config/server.json` 为 `server.json.bak` 后删除配置；**保险库 `data/vault.enc` 永远不会被删除**。`config/second-factor.json`、Quick Unlock 策略/密封缓存与恢复包也会保留并在结束时列出，供重装后解锁或 rebind；如确认不需要，需自行删除。浏览器扩展无法脚本化移除，请在 `chrome://extensions` 手动移除。

## 初始化保险库

```bash
iv init
# 按提示设置主密码（至少 8 位，务必牢记，丢失无法恢复）
```

## 浏览器扩展

```bash
# 注册 Native Messaging 主机（install.ps1 已自动完成；手工安装时使用）
iv host install --ext-id <扩展ID>

# 查看注册状态（含 2FA / Quick Unlock 汇总）
iv status

# 卸载
iv host uninstall
```

然后在浏览器加载 `extension/` 目录为「已解压的扩展程序」，点击工具栏图标，输入主密码解锁即可在登录页自动填充。解锁后默认进入「安全概况」，顶部为**密码库 / 待保存 / 安全概况 / 设置**四标签；搜索框常驻标签栏下方，任意标签输入都会跳回密码库筛选。

修改扩展源码后，需要在 `chrome://extensions` 点击该扩展的「重新加载」才会应用新的 `content.js` / `background.js` / `overlay.css`（`popup.html` 由扩展页实时读取，但建议一并重载）。

## 保险库文件与跨设备迁移

- **保险库文件永不入库**：`data/vault.enc`（明文/密文均）在 `.gitignore` 中，项目源码仓库只保存代码，不保存任何凭据数据。
- **跨设备迁移**：自行经可信通道拷贝加密后的 `vault.enc` 到目标机器（放回相同路径，或用 `config/server.json` 的 `vaultPath` 指向新位置）；主密码与 KDF 参数都记录在文件内，拷贝后可直接解锁。
- 项目源码本身用常规 git 工作流管理（提交前确认没有敏感文件被跟踪即可，`.gitignore` 已覆盖保险库、配置、日志与恢复包）。

**换机器要做什么（除拷贝 `vault.enc` 外）**：

| 事项 | 必须？ | 怎么做 |
|---|---|---|
| 第二因素重新绑定 | **必须**（v2 库） | 第二因素的 DPAPI 绑定是本机的，新机器必然失效。`iv 2fa rebind "<恢复包路径>"` |
| Hello 凭据重建 | 用了 Quick Unlock 就需要 | Hello 凭据（TPM 内的密钥）是本机生成的，新机器上不存在，首次使用会返回 `NotFound` 并自动关闭策略——在扩展设置里**重新启用一次** Quick Unlock 即可；密封缓存随凭据失效，换机后不要拷贝 |
| Windows Hello 助手 exe | 用了 Quick Unlock 就需要 | 公开仓库不附带二进制；首次部署先运行 `npm run build:hello`（需 Rust + VS C++ 工具链）。产物只依赖 Windows 自带 DLL（静态 CRT），构建后可跨机器拷贝使用 |
| Rust 工具链 | 构建 Hello 助手时需要 | 仅用于 `npm run build:hello`；不启用 Quick Unlock 可不装 |
| 移动项目目录 / 换安装路径 | 会破坏 Native Messaging 注册 | 扩展 ID 按 `extension/` 的绝对路径计算，目录一变 ID 就变。重跑 `bin\install.ps1` 重新注册，并在 `chrome://extensions` 重新加载扩展；若浏览器里已是新 ID，用 `-ExtensionId <实际ID>` 指定 |

## Related

- [架构](architecture)
- [模式与约定](patterns)
- [已知坑点](gotchas)
- [测试与验证](testing)
