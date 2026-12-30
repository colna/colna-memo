---
title: TikTok 网页抓数（用户主页 / 视频列表 / 达人筛选）—— 可用接口与反爬坑
date: 2026-12-28
tags: troubleshooting, tiktok, scraping, webview, orca-browser, creators
---

# TikTok 网页抓数（用户主页 / 视频列表 / 达人筛选）

2026-12-28 用 tt-sp 手机 WebView + Orca 内嵌桌面浏览器（真实 Chrome 登录态）做达人筛选、对标账号库、@colan378 账号体检时摸清。

## 可用路径

- **用户资料**：主页 HTML 内嵌 SSR JSON `__UNIVERSAL_DATA_FOR_REHYDRATION__` → `__DEFAULT_SCOPE__['webapp.user-detail']` → `userInfo.user` + `userInfo.stats`（uid/uniqueId/nickname/signature/verified/privateAccount/region/language/secUid + followerCount/followingCount/heartCount/videoCount 等；`heartCount` 缺失时回退 `heart`）。封装在 `/Users/colna/WORK/tt-sp/tt-user-api.js`（`window.ttUser.getProfile/getStats/getMe`）。
- **当前登录账号身份**：`GET /passport/web/account/info/?aid=1988`（username/screen_name/user_id_str/sec_user_id）；页面 `__NEXT_DATA__.props.initialProps.$user` 兜底。
- **视频列表**：`/api/post/item_list/` 在**真实桌面 Chrome 标签页（Orca 内嵌浏览器）**里带 webmssdk 自动补的头（X-Dynosaur/msToken/X-Bogus/X-Gnarly）可拿到（约 400KB JSON，含 stats/duration/createTime/文案/itemStruct 及 `diversifiableLabels` 官方标签 / AIGC 标记）。
- **不存在/封禁用户**：`webapp.user-detail.statusCode=10221 statusMsg="user banned"`。
- **主页外链**：SSR `bioLink.link` + 简介文本 URL；DOM `[data-e2e=user-link]` 是 `tiktok.com/link/v2?target=` 跳转链接需解 target。

## 不可用接口（2026-12 实测）

- 旧 `/api/user/detail/?uniqueId=|secUid=&aid=1988` → 200 空 body。
- 页内 XHR `/api/post/item_list/`（手机 WebView 内）、`/api/user/list/` → 空或 `bdturing-verify`（whirl 反爬）；`/api/user/info/` → `url doesn't match`；`/node/share/user/@x` → 403。
- 结论：资料走主页 SSR JSON（HTTP GET，不是 DOM 抓），列表要在真实桌面 Chrome 上下文里走页面自带 XHR hook / SPA。

## 坑

- **手机 WebView 伪装桌面时 `sec-ch-ua` 仍是 Android WebView 而 UA 是 Mac Chrome** → TikTok 对 `/api/post/item_list/` 返回 200 空 body。CDP `Emulation.setUserAgentOverride` 带匹配的 `userAgentMetadata` 后正常。
- **软限流**：连续约 7–8 个主页 `item_list` 后返回空 body；需放慢到 ~2–4s/个 + 15s cooldown（脚本里用 `--report-only` / `state*.json` 断点续跑）。
- 手机 VPN（Clash tun fake-ip）偶发 `ERR_TIMED_OUT` / `ERR_CONNECTION_CLOSED`，重新导航即可。
- 用 Orca 浏览器跑：`orca browser tab list --json` 找 `tiktok.com` 标签 → `orca browser eval --page <id> --expression <js>`（可 await Promise）；tt-sp 的 `tt-user.mjs` 就是这么封装成 CLI 的（`node tt-user.mjs me` / `node tt-user.mjs tiktok @xxx`），不依赖手机 WebView。
- 采集结束关闭自己开的标签页并把用户原 TikTok Studio 标签还原到 `tiktokstudio/content`。

## 口径

- ER = (赞+评+转) / 播放（近 10 条汇总）；中位播放取近 10 条；近 7 天按 video createTime 与抓取时刻差。
- 受众 US≥60% 网页端无公开字段（需 TCM/达人广场补）；只能按粉丝数、近 7 天发布数、中位播放、ER 筛。
- 搜索结果先按关键词组 → 候选主页 → SSR 拿粉丝数过滤区间 → 再抓列表；主页不存在会 10221 提前跳过。
- 下载无水印视频：`tikwm` API 走代理 7897 拿直链 curl 并行下（21 条 ~54MB；tikwm 无 hdplay 时最高档即原片 576×1024/720×1280）。

## 2026-12-30 趋势调研可用接口（舞蹈/手势舞/氛围视频/音乐）

- 抖音热榜：`https://www.douyin.com/aweme/v1/web/hot/search/list/` **免签可用**（49 条）。但 `www.douyin.com` 网页/无头浏览器/真实 Chrome 全部跳「验证码中间页」（IP/指纹风控）；`iesdouyin.com/web/api/v2/hotsearch/billboard/music/` 是 8 月旧缓存；`challenge/aweme` 忽略 cid；巨量算数 302 到创作者中心登录。→ 抖音拿不到官方 7 天增长榜。
- TikTok：直连不通，Clash socks5 `127.0.0.1:7897` 约 1/5 成功率，curl 要重试循环；`/api/challenge/detail/?challengeName=` **免签**可拿话题累计播放/视频数；`tokchart.com` 可直连（含 videos/day 与 7-day growth）；Creative Center 旧 `creative_radar_api` 40101、`/creativeCenter/trends` 404；无头 Chrome 首访 `/tag/dance` 可渲染真实视频卡片（多次触发滑块验证）。
- 12-30 发现：TikTok US 榜被圣诞歌占据（Last Christmas、All I Want… +55~80% 7 日增长）；全球 ULTI AGAD / Baila Morena / Sayangku；`/tag/dance` 高频 ultiagad、bailamorena、xigubu/amapiano、aw yea、2 arms up、zip up my fly、tokyodrift、lalisa。抖音热榜挑战：新年将至舞蹈挑战、做我的猫转场挑战、2027 的发财姿势；音乐：周杰伦《摇滚圣徒》。
