---
title: tt-sp / playbox-android TikTok Studio WebView
date: 2026-12-25
tags: [project, tiktok, tiktok-studio, webview, flutter, android]
---

# tt-sp（TikTok Studio 壳）与 playbox-android 接入

## tt-sp

- 路径：`/Users/colna/WORK/tt-sp`（Flutter 工程，android/ios，非 git 仓库）。
- 组成：
  - `tt-studio-api.js`：逆向的 TikTok Studio 上传/发布脚本（见 `30-Resources/troubleshooting/tiktok-studio-upload-api.md`）。
  - `lib/tiktok_flow.dart`：纯规则 — 移动/桌面 UA（Pixel 8 Chrome 159 / macOS Chrome 159）、viewport meta、Cookie 登录判定、`decideRoute`、viewport 注入脚本。
  - `lib/main.dart`：`flutter_inappwebview` 单 WebView：无会话→手机模式 `/login`；检测到 `sessionid` → 切桌面 UA + 1280 viewport → 上传页；被踢回 `/login` → 清全部 Cookie 回手机登录。
  - `lib/tiktok_post.dart`：`__ttBegin/__ttChunk/__ttSubmit/__ttResult` 桥，384KB 分块；Dart `HttpClient` 下载视频再注入页面调 `window.ttStudio.post`。
  - `third_party/flutter_inappwebview_android` 本地补丁：AGP 9 移除的 `proguard-android.txt` → 换 `proguard-android-optimize.txt`（dependency_overrides）。
- 验证：`flutter analyze` 无问题、`flutter test` 15 passed；Pixel 4 真机用测试账号（手机登录页账号密码+TOTP）登录成功、注入 `Post demo` 发布成功（itemId 7723197830768119071）。

## playbox-android 接入（原生 Java 移植）

- 仓库：`/Users/colna/WORK/playbox-android`（`gitlab.sitinai.com/e-commerce/playbox-android`，main @ 4d18ca5）。
- 分支 `feat/tiktok-studio-webview` @ `311c1f2`（已 push；未建 MR）。
- 新增：`TikTokStudioFlow.java`（UA/viewport/登录 Cookie/路由）、`TikTokStudioScripts.java`（__ttPost 桥/分块/evaluateJavascript 解码）、`TikTokStudioSession.java`（单例常驻 WebView 挂 `android.R.id.content` 覆盖层，GONE 不销毁，`onRenderProcessGone` 重建，Cookie 轮询，`postVideo`/`postFromUrl`）、`TikTokStudioReceipts.java`（`tiktok_login` / `tiktok_post` 回执：logcat + `files/tiktok_receipts.jsonl`）、`NativeDownloader.java`（原生下载：内存/落盘缓存、SHA-256 文件名、重定向手动跟随 5 跳、超时 30s/300s、上限 256MB、进度回调）；`assets/tt-studio-api.js`；`scripts/tiktok_receipts.mjs list|wait <login|post>`。
- `TikTokConnect.java` Authorize 入口改为 `studio.show(listener)`，登录 Cookie 检测后 `setLinked(true)`。
- 单测 40 passed（`TikTokStudioFlowTest`、`TikTokStudioScriptsTest`、`NativeDownloaderTest`）；真机登录成功、回执可读；
- 踩坑：`gitlab` HTTP/2 卡住 → `git -c http.version=HTTP/1.1 push`；基线 `assets/warclans/*` 缺失导致 Guest/首页崩溃（未修）；修改 `MainActivity.image` 缺图降级。
- 状态：未合入、无 MR；`postFromUrl` 真机发帖回执因 Pixel 4 USB 断连未取到。

## 相关

- Vela 的 TikTok 发帖/发布不在这里；这是给 EarningAPP 生态的 TikTok Studio 自动发帖通道调研。
