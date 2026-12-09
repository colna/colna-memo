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
