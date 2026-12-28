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

## 2026-12-28 扩展：tt-user-api.js / 用户数据与达人筛选

- `tt-user-api.js`（`assets/tt-user-api.js`）：`window.ttUser.getProfile(username|@|URL)`、`getStats`、`getMe`（主页 SSR JSON + `/passport/web/account/info/?aid=1988`）；集成进 `lib/main.dart` 注入（`AT_DOCUMENT_END` + `onLoadStop` 兜底），单测 `test/tt-user-api.test.mjs` 9 passed。
- `tt-user.mjs`：CLI 直接用 **Orca 内嵌桌面浏览器** 里已登录的 TikTok 标签页（`orca browser tab list` + `eval` 注入 `tt-user-api.js`）查用户，不依赖手机 WebView：`node tt-user.mjs me` / `node tt-user.mjs tiktok @xxx`。
- **达人硬条件筛选**（`data/collect_creators.mjs`、`orca_collect.mjs`、`orca_missing.mjs`、`enrich_links.mjs`；`data/state*.json` 断点）：21 个关键词/标签 → 395 候选 → 119 个在 5k–80k 粉丝区间的账号全部抓完（`data/report.md`、`creators-filtered.csv`、`creators-all.json`）；通过全部硬条件 2 人（@facelesswithtrish、@facelesshelp20）、Batch3 S 级双栖 12 人（stan.store/discord.gg）、near-miss 31 人。
- **对标账号库**（`bench_collect.mjs`、`bench_labels.mjs`、`bench_report.mjs`；`data/bench_report.md/.json/.jsonl`、`bench_state.json`、`bench_labels.json`）：26 个搜索词 → 75 个有效对标账号（redhead 22 / curvy 12 / outfit 7 / hair 11 / beauty 7 / lipdance 10 / lifestyle 11），27 个 Top 账号 80 条视频官方 `diversificationLabels` 与 AIGC 标记；结论写入 `10-Projects/tiktok-benchmark-accounts.md`。
- TikTok「账号流量」近一月 262 条视频调研（43 条字幕全文）核对官方规则：网传「12 月新规 7 条」无官方条文；官方规则 = 推荐系统（safety/recommendation-system）、Community Guidelines Integrity & Authenticity（搬运/无新增价值二创不进 FYF、AI 逼真需标注）、Branded Content Policy（commercial content disclosure）、Music Terms（商用需 CML，无 3 秒规则）、Shop Redirecting Traffic（导流违规）、ToS AI/ML 训练授权条款。详见当日 Daily。
- `@colan378`（Colna_Y）账号数据、15 条视频明细、诊断与 14 天/7 天排期、21 条参考视频下载（`~/Movies/douyin-video/colan378-ref-7days/`，tikwm 走代理 7897）写入 `10-Projects/tiktok-colan378.md`。
- 抓数方法与反爬坑见 `30-Resources/troubleshooting/tiktok-creator-scraping.md`。
