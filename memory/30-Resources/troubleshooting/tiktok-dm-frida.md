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

## 两个踩过的坑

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
```
