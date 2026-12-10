# 扩展自动填充

> MV3 浏览器扩展的捕获链路、填充链路、解锁同步与待保存凭据加密机制。

## Overview

扩展通过 Chrome Native Messaging 连接本机 `native-host`，实现"检测到登录页 → 匹配凭据 → 定向填充"以及"捕获登录 → 加密待确认 → 用户保存"。核心约束：**background service worker 是唯一持有 NM 连接的组件**（`extension/background.js:521` 起注释）。

## 填充链路（frame 定向协议）

```mermaid
sequenceDiagram
  participant Tab as "页面 (content.js)"
  participant BG as "background.js"
  participant RPC as "rpc.js"
  participant Host as "native-host.js"
  participant Eng as "engine.js"
  Tab ->> BG: "onUpdated(complete) / SPA 导航(webNavigation)"
  BG ->> RPC: "query(domain) 锁定态探测"
  RPC ->> Host: "帧协议请求"
  Host ->> Eng: "query (锁定态读明文域名数组)"
  Eng -->> Host: "{locked,hasMatch,count}"
  Host -->> RPC: "响应"
  RPC -->> BG: "响应"
  BG ->> Tab: "DISCOVER {fillId,domain} 广播（无敏感字段）"
  Tab -->> BG: "FILL_FRAME（含密码框且域名层级匹配的 frame 回报）"
  BG ->> Tab: "按 sender.frameId 定向 FILL（退避重试最多 6 次）"
  Tab ->> Tab: "填充后补种 + SPA 导航后再补种（只补空字段）"
```

> 节点来源：DISCOVER 广播 `extension/background.js:109`（设计注释 `:74`）、回报收录与 sender 二次校验 `:618`；400ms 收集窗 `:79` 起 `pendingDiscovers`；定向 FILL 重试 `:115` 起 `sendFill`；SPA 导航监听（`onHistoryStateUpdated` / `onReferenceFragmentUpdated`，仅主 frame）`:267-274`；自动填充条件（`autoFill` 开启且**唯一匹配**才自动填）`:247-251`。content 侧收到 FILL 时做域名层级 fail-closed 校验，不匹配拒填（`extension/content.js:732`）。投递目标由 `extension/fill-target.js` 的 `resolveFillTarget` 决定（content 发起只信 sender、popup 发起才允许落到当前活动页）。

## 捕获链路（登录成功确认制）

捕获只在**确认登录成功后**才提示保存；失败场景（输错密码、失败后刷新重试）静默丢弃。

1. **提交触发**（`content.js` `captureSubmit`，三类触发器，`extension/content.js:265` 起）：
   - 原生 `submit` 事件（捕获阶段）；
   - 点击疑似登录按钮（`closest('button,…')` 匹配不到时，退回登录表单容器兜底识别非标准按钮）；
   - 登录字段上按 Enter（泛微 OA 等 formless SPA 按 Enter 直接调登录接口，页面无 `<form>` 也无按钮点击；仅限已识别的用户名/密码框且非 IME 组合中，防误报）。
2. **成功信号确认**（提交后凭据只暂存闭包 `pendingConfirm`，不立即上报，`extension/content.js:269`）：
   - SPA 路由变化（pushState/replaceState/hashchange/popstate）→ 当场发送；
   - 登录视图被移除/隐藏 → 轮询 500ms×30（15s 窗口）确认，密码框需**连续 2 次**检测消失才判成功，防提交动画短暂隐藏表单造成误判；
   - 整页导航（pagehide）→ 无法当场判断成败，改发 `CAPTURE_STASH` 暂存（`extension/content.js:494`）。
3. **目的页确认（整页导航路径）**：`content.js` 的 `pvNavConfirm`（仅主 frame）在新页面装载后探测登录表单，发 `CAPTURE_NAV_RESULT{hasForm}`（`extension/content.js:507`）；background 处置：仍是登录页（刷新重试/失败重渲染）→ **丢弃暂存**；非登录页（登录成功的目的地）→ 解密晋升为待保存凭据（`extension/background.js:565` 起）。暂存经 AES-GCM 加密存 `storage.session.captureStashes`（按 tabId 持有，TTL 60s，`:549`），`tabs.onRemoved` 清理残留（`:982`）。
4. background `enqueueCapture` 比对密码库判断 mode：`new` / `changed` / `same`（幂等静默丢弃）/ `unknown`（未解锁）；同 `domain+username` 去重后入 `pendingCaptures`（`extension/background.js:863` 起）。
5. 徽标 `?` 落在**捕获来源/确认所在的标签页**（`sender.tab.id`）——用户在确认窗口内切走标签页也不会弹错位置；桌面通知同 `domain|user` 60 秒去重。

## 解锁同步

- popup 经 `sendMessage` 委托 background 调 `rpc('unlock', {password})`，成功后置 `unlocked:true` 并显式重跑当前 tab（`extension/background.js:659` 起 `UNLOCK`、`:661` 起注释）。
- Quick Unlock 走 `QUICK_UNLOCK*` 消息族（查询状态/启用/禁用/设置重认证天数），由 background 转发到 NM 同名请求（`extension/background.js:680-747`）。
- 内存态 `unlocked` 与 `storage.local.unlocked` 一致即视为已解锁，二者同步（`extension/background.js:1003` 起 `storage.onChanged`）。
- 锁定只发 `LOCK` 消息，不主动断开 NM 端口，便于同一次 SW 会话内再次解锁（`extension/background.js:748` 起）。

## 待保存凭据加密

```mermaid
graph TD
  A["content.js 捕获明文密码"] --> B["background.handleCapture"]
  B --> C["encryptCapture: 会话密钥 AES-GCM"]
  C --> D["storage.local.pendingCaptures (仅密文)"]
  E["storage.session.captureKeyRaw (内存态密钥)"] --> C
  F["chrome.alarms 每分钟"] --> G["cleanExpiredCaptures (TTL 60s)"]
```

> 会话密钥存 `storage.session`（浏览器关闭即清），TTL 60 秒由 alarm 主动清理（`extension/background.js:293` 起 `getSessionKeyRaw` / `:319` 起 `encryptCapture` / `:336` 起 `ensureCleanAlarm`）。

## Design decisions

- **为何 background 独占连接**：popup 直接 `connectNative` 会拉起独立 host 进程，background 进程永远锁定，autoFill 的 match 调用失败（`extension/background.js:521-525`）。
- **为何捕获密码加密入队**：明文密码绝不经磁盘，且需用户确认才写库，避免误存（`extension/background.js:841` 起 `handleCapture` / `:863` 起 `enqueueCapture`）。
- **为何捕获要「登录成功确认制」**：提交瞬间无法区分登录成败，直接上报会在输错密码时误弹保存提示（真机踩坑：泛微 OA 输错密码弹"密码已更改"）。SPA 信号当场确认；整页导航无法当场判断——失败后点浏览器刷新重试很常见，直接当成功会误弹，故改暂存 + 目的页确认。
- **为何重复提交按最新凭据覆盖暂存**：连点登录/改密重试是常见操作，若按"首次捕获"锁定会发送旧的错误凭据。
- **为何徽标落在 sender.tab**：确认窗口内用户可能切走标签页，按"当前活动标签页"设徽标会把 `?` 弹在错误标签上，用户永远看不到保存提示。
- **为何复制下沉到主机**：`clipcopy` 由宿主从已解锁引擎直接取凭据并写剪贴板，密码不再经过 popup→background 的消息链；写入带「排除剪贴板历史 / 排除云同步」标记，15 秒后按哈希比对清空（`extension/popup.js:590-595`、`src/native-host.js:141` 起）。

## 字段检测细节

`content.js` 的 `findLoginFields` 按 6 级优先级定位用户名框：autocomplete=username → label[for] → aria-label 关键字 → name/id 关键字 → email/tel 输入框 → 视觉邻近度兜底（密码框上方最近文本框）；支持 Shadow DOM 递归收集（`extension/content.js:112` 起 `findLoginFields`、`:40` 起 `collectInputs`）。填充用 `execCommand('insertText')` 优先（触发真实 input 事件流，SPA 框架可感知），失败回退原生 setter + 合成事件（`extension/content.js:186` 起 `setNativeValue`）；填充顺序**先用户名后密码**（防部分站点 on:blur 预检清空密码框）。

## TOTP 填充、过期与自动上锁

- **TOTP**：`fillForm` 第三参 `totp` 填入 `autocomplete=one-time-code` 或 name/id 含 otp/2fa/totp 关键字的输入框（`extension/content.js:215` 起 `fillForm`）；popup 复制按钮委托宿主 `clipcopy kind='auto'`，条目配了 TOTP 则复制 TOTP、否则复制密码（`extension/popup.js:493` 按钮、`:590` 起委托）。
- **条目过期**：popup 对临期（14 天内）/已过期条目红橙提醒，可逐条目设置/清除过期天数（NM `setExpiry`，需解锁），并有全局 `defaultExpiryDays` 默认值（`extension/popup.js:458` 起条目面板、`:717` 默认值设置）。
- **自动上锁**：`chrome.idle` 检测空闲/锁屏，阈值 `autoLockMinutes`（默认 5 分钟、0 禁用、0-240 可调），阈值经 `app-settings-*` 持久化到 `config/server.json`（`extension/background.js:411-420` 注释、`:425-436` 加载设置）。

## 通知与徽标状态机

`handleTab` 依「表单有无 / 匹配数 / 解锁态 / 填充结果」驱动徽标（`extension/background.js:157` 起）：无表单或无匹配 → 清空；锁定但有匹配 → 橙色锁徽标 + 桌面通知（同 tab 60 秒去重，`:149` `notifiedUnlockTabs`）；解锁 → 蓝色匹配数徽标；填充成功 → ✓ 显示 2.5 秒后恢复。

## 多账号选择浮层

同域名存多个账号时，聚焦账号框触发 `CONTENT_QUERY` 查询匹配，在输入框下方弹出浮层下拉点选填充（`extension/content.js:559` 起 `pvShowOverlay`、`:626` 起 `pvInitAccountOverlay`）。查询对 SW 唤醒竞态做 200/400/800ms 重试，并在展示前复核焦点仍在账号框（`:601` 起 `pvQueryAccounts`）。

## 孤儿 content script 自愈

扩展重载后旧 content script 变孤儿（消息静默丢失），content.js 以 `chrome.runtime.getManifest()` 探活、孤儿世界静默自弃（`extension/content.js:9` 起 `runtimeAlive`）；background 在 `onInstalled` 与 SW 启动时（`storage.session` 的 `pvHealDone` 标记防重扫）遍历完成态标签页，经 `chrome.scripting` 探测 `__pvContentLoaded` 标记后重装载 content.js（`extension/background.js:371`、`:376` 起）。踩坑背景见 [gotchas](gotchas)。

## Related

- [架构](architecture)
- [已知坑点](gotchas)
- [模式与约定](patterns)
