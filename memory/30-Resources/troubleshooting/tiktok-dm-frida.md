---
title: TikTok 私信自动化：Frida 进程内调用 SendMessageVM.hb3
date: 2026-12-09
tags: troubleshooting, tiktok, frida, android, reverse-engineering, dm
---

# TikTok 私信自动化：Frida 进程内调用 SendMessageVM.hb3

## 现象 / 背景

需要脚本化「用某个 TikTok 账号给指定 id 发私信」。直接调 HTTP 端点不行：

- 私信主机 `im-va.tiktokv.com` / `imapi-16.tiktokv.com`，HTTP 回退 `POST /v1/message/send`（protobuf），主通道 WebSocket `wss://frontier-va.tiktokv.com/ws/v2`。
- 请求带 X-Gorgon / X-Argus 签名，抓包重放会被拒。

可行路径：在 app 进程内调用它自己的发送方法，签名由 app 生成。

## 发信入口（TikTok 48.1.4，包名 com.zhiliaoapp.musically）

```
com.ss.android.ugc.aweme.im.sdk.chat.ui.base.assems.input.sendmsg.SendMessageVM
  hb3(java.util.List, TextContent, SessionInfo, X.0DaS, X.0saO,
      String, String, String, java.util.Map, long): void
```

调用方式（只需第 2、3 个参数有值）：

```java
vm.hb3(null, new TextContent(text, null, null, null), sessionInfo,
       null, null, null, null, null, new HashMap(), 0);
```

`SessionInfo` 可以从已打开的会话里 `Java.choose` 拿到，`getSingleChatFromUserId()` 是对方 uid，
`getConversationId()` 形如 `0:1:<uidA>:<uidB>`。

## 打开会话（含首次会话）

app 自己的深链最省事，会顺带触发会话创建 / message request：

```
snssdk1233://chat/message?uid=<uid>
```

用当前 Activity `startActivity` 后轮询 `SessionInfo` + `SendMessageVM`（约 300ms × 40）再发。

`IMChatService.LJIIIZ(EnterChatParams(ctx,1,uid), true)` 试过，Application context 或任意 Activity
都不跳转，弃用。

## uniqueId → uid

1. 本地库 `db_im_contact-<selfUid>` 表 `IM_USER_BASE_INFO`：`select uid from IM_USER_BASE_INFO where lower(unique_id)=?`。
2. 回退网页 `https://www.tiktok.com/@<uniqueId>`，在 `webapp.user-detail` 段里取
   `\"id\":\"<uid>\"` 和 `\"uniqueId\":\"...\"`（JSON 在 HTML 里是转义的，正则要兼容 `\"`）。

注意官方号（如 @tiktok）uid 是短号 `107955`，别把「15 位以上数字」当硬条件。

## 当前发信账号

`shared_prefs/aweme_user.xml` 的 `current_foreground_uid`、`logged_in_uid_list`（逗号分隔）。
换号只能先在 app 里登录；未登录账号直接报错，不要指望脚本切号。

## 三个踩过的坑

- **`Java.choose` 会拿到已关闭会话的 `SendMessageVM`**：实例还在堆里，但 scope 已销毁，
  `hb3` 静默丢消息且不抛异常，脚本仍返回 `ok:true`。判断活跃态用反射读父类的
  `isCleared`（true 即已关闭），`findChatState` 取 `isCleared=false` 的实例；换会话后
  目标 `SessionInfo` 可以直接复用，`hb3` 按传入的 `si` 路由。
- **`ok:true` + 界面上出现气泡 ≠ 送达**（2026-12-09 复现）：给 `shenshaoss` 发第一条后
  会话里立刻出现气泡（2:07），几分钟后再发一条、退出重进会话，第一条气泡消失、收件箱预览
  也只剩后一条 —— 说明第一条只是乐观 UI，`hb3` 实际丢了。验收别只看"发完立刻截的图"：
  要**退出会话再重进**（或看收件箱里的 last message 预览）确认仍在；首次给某账号发尤其要这样验。
- **`Java.perform(fn)` 不返回 fn 的返回值**（frida-java-bridge 7.x）。RPC 里要拿结果用
  `Java.performNow(fn)`，或者把结果写到外层变量再返回。
- **`URL.$new(url).openConnection()` 返回 `java.net.URLConnection`**，没有 `getResponseCode()` /
  `getInputStream()` 之外的方法。要状态码得 `Java.cast(conn, Java.use('java.net.HttpURLConnection'))`；
  只读正文直接 `conn.getInputStream()` 即可（异常即失败）。

## 命令

```
cd /Users/colna/WORK/tiktok-dm
./node_modules/.bin/frida-compile dm.js -o dm.bundle.js
./.venv/bin/python dm.py colan378 "hello"
./.venv/bin/python dm.py --whoami
./.venv/bin/python dm.py --resolve dirrector82

# Agent Skill：封装体检/发送/批量任务（自动 forward、拉起 frida-server、重编译 bundle）
python3 ~/.agents/skills/tiktok-dm-send/scripts/tiktok_dm.py doctor
python3 ~/.agents/skills/tiktok-dm-send/scripts/tiktok_dm.py send colan378 "hello"
```

## 纯 HTTP（不依赖手机 / root）

已验证可用的组合：Node 22 + `tca-js` + 一次浏览器登录。

```
node login_manual.mjs --as colan378     # 有头 Chrome 手动登录，导出 creds-colan378.json
node dm_http.mjs --as colan378 <id> "text"
```

三个必须知道的点：

1. **IM 主机不能用新加坡节点**。tca-js 默认 `im-api-sg.tiktok.com` / `im-ws-sg.tiktok.com`，
   对美区账号（`store-country=us`、`vdc=useast5`）所有 IM 请求返回 `status 200005`
   （库把它映射成 `SESSION_EXPIRED`，极易误判为 cookie 过期）。手动登录的浏览器实际请求的是
   `im-api.tiktok.com`，改过去立刻正常。`patch-tca.mjs` 做了这个替换。
2. **发消息必须有 ticketGuard**（2026-12-11 起）。它是 web 端 `security-sdk` 存在 IndexedDB
   `secure-store/cryptvalues` 里的一对 P-256 密钥 + AES-GCM 加密的 ticket，解码后是
   `{privateKey, publicKey, tsSign, ticket}`。只有 cookie 能读会话，发送会被网关拦
   （`status_code 7` → `SESSION_BLOCKED`）。只能从浏览器登录态里取，所以纯 cookie 复制不够。
3. **wid 有时不在 `getContext()` 里**。`/api/v1/web-cookie-privacy/config` 用 cookie 请求，
   正则 `"wid":"(\d+)"` 补一次即可。

能力边界：只有 `/v1/message/send`，没有 conversation/create，**不能给没聊过的人发第一条**。

## 首次会话：/v2/conversation/create

之前只能发已有会话。web 端建 1:1 会话走 **IM cmd 609**：

```
path = /v2/conversation/create
body = RequestBody{ 609: CreateConversationV2RequestBody }
CreateConversationV2RequestBody:
  1 conversation_type   int32   (ONE_TO_ONE_CHAT = 1, GROUP_CHAT = 2)
  2 participants        repeated int64   ← 客户端发的是 [对方 uid, 自己 uid]
  3 persistent          bool
  4 idempotent_id       string
  11 biz_ext            map<string,string>
```

会话已存在时服务端返回同一个会话，所以这条也能当「取会话」用（比翻收件箱快）。
响应 `CreateConversationV2ResponseBody{ 1 conversation(ConversationInfoV2), 2 check_code, 3 check_message, 4 extra_info, 5 status }`，
`ConversationInfoV2` 的 1 = conversation_id 字符串、2 = conversation_short_id、6 = first_page_participants。

拼 protobuf 时注意：uid 在 int64 范围内（< 9.2e18），19 位 uid 也能放下；
generic `RequestBody` 里各 body 的字段号 = cmd（如 609 → 4874 = 609*8+2），
所以只要把 `{ 609: <body> }` 塞进 envelope 的 field 8。

## envelope status = 0 不代表发出去了

`/v1/message/send` 被风控拦时，envelope 仍然是 status 0，真正的结果在
响应 `body.f6`（**字符串 JSON**）：

```json
{"status_code":7195,
 "status_msg":{"msg_type":1006,"msg_content":{"tips":"This message may be in violation of our Community Guidelines, and has not been sent ..."}},
 "decision_type":"","raw_check_code":2,"decision_detail":"ban","decision_rule_id":"70070"}
```

`7195` = sending ban（账号被临时禁止发送），表现为：接口返回成功、会话里没有气泡。
tca-js 的 `sendMessage()` 不解析这段，会误报成功；自己拼请求并检查 `status_code` 才可靠。
封禁通常是行为触发（短时间给陌生人大量发消息），解除前换号或等风控冷却。

## 「发了但没发出去」：message request 限额（2026-12-10 实测）

**现象**：UI 模式连发几十条后，发送动作照常成功（输入框清空、Send 点中、`ok:true`），
但会话里气泡旁是**红色感叹号**，会话底部有一行系统提示：

```
You've sent message requests to too many chats. Try again later.
```

**根因**：TikTok 对「首次给陌生人建会话」有单独限额（message request），
和 sending ban（`status_code=7195`）不是一回事：这个限额只拦**新会话**，
已有会话照常能发；接口层可能仍返回成功，只有 UI 里有感叹号。

**怎么发现**：不能只看发送返回值。逐条打开会话、`uiautomator dump`，
在页面 text 里找 `too many chats` / `too many message requests` / `try again later`。
本仓库实现：`outreach/audit.py`（读 CSV 的「已发」行 → 深链开会话 → dump → 命中就改「退信」并写备注）。

**实测节奏**（298 条美区达人，账号 Colna_Y）：
- 21:34 起发，22:20 左右开始被拦；之后限流窗口内**偶发**成功（约 1 成），大部分被拦。
- 结论：`ok:true` 只能算「点了发送」，批量首触必须配审计，不能拿返回值当送达。

**规避**：
- 首触按小时限额发（实测 40 分钟内约 30 条新会话就会触发），发一批停一段时间。
- 发完立刻抽查 5–10 条会话有无感叹号，别等全量跑完才发现。
- 触发后继续发只会浪费配额与加深风控，应停手等窗口过期。

## uniqueId → uid 不要在手机上解析

手机端 `resolve` 依赖 app 内网页兜底（`httpGet`），TikTok 侧经常直接
`SSLHandshakeException: connection closed`，一批 handle 全解析失败。
可靠做法是在电脑上走代理抓 `https://www.tiktok.com/@<handle>`，
从 `webapp.user-detail` 片段里正则取 `"id":"<uid>"` 与 `"uniqueId"` 做校验
（本仓库 `outreach/resolve_uids.py`，结果落 `outreach/uids.json`，发送器优先读它）。
解析出的 uid 直接喂深链 `snssdk1233://chat/message?uid=<uid>`，绕开手机端网页。

## 判失败的唯一可靠标志：红色感叹号，不是限额横幅（2026-12-10 补测）

限额横幅（`too many message requests…`）会**残留在已送达会话里**，拿它判失败会成批误报。
真正失败是气泡左侧的红色感叹号，`uiautomator dump` 里对应：

```xml
<node class="android.widget.ImageView" content-desc="More info" ... />   <!-- 小尺寸、可点 -->
```

`tiktok_dm.py` 的 `rate_limited` 检测已改成认这个标记，`audit.py` 同步。

## 发送前 precheck：先开会话查重，再决定发不发

`runner.py` 每行发送前先打开会话 dump 一次，比对是否已有这条文案：

| dump 结果 | 动作 |
|---|---|
| 没有这条文案 | 正常发送 |
| 有，且带红 `!` | 标「需人工重发」，**不自动重发**（否则重复打扰） |
| 有，且正常 | 标「已发」 |
| dump 失败 / 超时 | `abort`，**不发送**（早期退化逻辑会照发，导致同一人连发多次） |

配套 `OUTREACH_SKIP_NOTES`（默认 `message request limit,需人工重发,不要发送`）：
备注命中的行不参与自动发送，留给人工。

## 实测节奏更新

- 120–145s/条（约 27 条/小时）连发 23 条后仍被拦 → **真实上限更接近 20–25 个新会话/小时**。
- 已有会话不受 message request 限额影响，能发。
- 测试固定用 `colna_y`（@colan378，uid 7647821315571024910），不拿真实达人试。
