---
title: TikTok Studio 网页上传/发布接口逆向（tt-studio-api.js）
date: 2026-12-25
tags: troubleshooting, tiktok, tiktok-studio, upload, publish, webview
---

# TikTok Studio 网页上传/发布接口（逆向）

2026-12-25 从 `www.tiktok.com/tiktokstudio/upload` 抓包 + 逆向 JS 得到，写成挂 `window.ttStudio` 的脚本 `/Users/colna/WORK/tt-sp/tt-studio-api.js`（`uploadVideo(file,{onProgress})`、`publish({videoId,text,visibility})`、`post(file,opts)`）。

## 链路

1. `GET /api/v1/video/upload/auth/?aid=1988` → `video_token_v5`（AK/session_token/secret）+ STS。
2. `GET https://www.tiktok.com/top/v1?Action=ApplyUploadInner&Version=2020-11-19&SpaceName=tiktok&FileType=video&IsInner=1&business_tag=tiktok_video_submission_web&X-Amz-Expires=604800&s=<rand>&device_platform=web`
   - 用 `video_token_v5` 做 **AWS SigV4**，但非标准：SignedHeaders 不含 host；GET 为 `x-amz-date;x-amz-security-token`；canonical 规则要和抓包 signature 对得上。
   - 返回 UploadHost / StoreUri / UploadID / SessionKey / Vid。
3. `POST https://<UploadHost>/upload/v1/<StoreUri>?uploadid=<UploadID>&device_platform=web`
   - FormData：`file` + `post_upload_req={sts2_token, sts2_secret, session_key, functions:[]}`
   - 头：`Authorization: <StoreInfo.Auth>`、`X-Storage-U: <userId>`、`X-Upload-With-PostUpload: 1`、`Content-CRC32: <crc32>`
   - 响应 `data.post_upload_resp.results[0].vid` + video_meta。
4. `POST /tiktok/web/project/post/v1/?app_name=tiktok_web&channel=tiktok_web&device_platform=web&tz_name=...&aid=1988`
   - 头 `tt-csrf-token` 取 `__NEXT_DATA__.props.initialProps.$csrfToken`
   - body 关键：`post_common_info{creation_id(21位), enter_post_page_from:1, post_type:3}` + `feature_common_info_list[0]{... vedit_common_info{video_id}, privacy_setting_info{visibility_type:0/1/2, allow_duet, allow_stitch, allow_comment, allow_content_reuse, allow_ai_remix:1}}` + `single_post_req_list[0]{video_id, single_post_feature_info{text, text_extra, markup_text, music_info{origin_volume:"100"}, poster_delay, cloud_edit_*_width/height, video_track_time_range_list:[{start_time_in_ms:0,end_time_in_ms}], has_original_audio,...}}`
   - hashtags 客户端 JS 解析：`/#([^\s#@<]+)/g` → `text_extra{tag_id,start,end,user_id:"",type:1,hashtag_name}`，`markup_text` 用 `<h id="N">#tag</h>` 包裹，换行变 `<br>`。
   - 响应 `project_id` + `single_post_resp_list[0].item_id`。

## 实测

- 6.9KB 视频 → itemId 成功；带 hashtag 成功；30.78MB/15s/1080×1920 OSS 视频 → `itemId=7723190579449974047`。
- 上传单 XHR ~100KB/s，30MB 约 4–5 分钟；`loaded` 停在 98.4% 很久不是卡死，别中途判失败。

## WebView / 壳里跑这套脚本的坑

- **登录态必须手机 WebView**：`www.tiktok.com/login` 在移动 UA 下可账号密码 + TOTP 登录；登录成功后再切**桌面 UA + `viewport width=1280`** 打开上传页（Android app 内 TikTok Studio 上传页才会正常渲染）。
- 判定已登录：Cookie 里有 `sessionid` / `sessionid_ss` / `sid_tt`（非空且非 deleted）。
- 切模式最稳是**重建 WebView** 加载新 URL，避免旧模式注入的 viewport 脚本残留（否则登录页被按 1280 宽度压缩）。
- **TikTok CSP `connect-src` 会拦页面内 fetch 外部视频** → 视频下载由壳（Dart/Kotlin）里做，再分块 base64 注入页面（每块 384KB），调 `window.ttStudio.post`。
- 设备 `pm clear` 后重登同一账号可能触发 `Maximum number of attempts reached. Try again later.`，换账号即可（账号在飞书表里，密码 + 本地 TOTP 脚本登录）。
- 验证过：Flutter 壳 `tt-sp`（`flutter_inappwebview`）和 playbox-android 原生常驻 WebView（挂 `android.R.id.content` 的 GONE overlay，`onRenderProcessGone` 重建）两套实现。
