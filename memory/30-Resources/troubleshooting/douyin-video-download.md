---
title: 抖音视频下载：yt-dlp 403 时用真实 Chrome 取 currentSrc 直链
date: 2026-12-08
tags: troubleshooting, douyin, yt-dlp, video-download, macos, uv
---

# 抖音视频下载：yt-dlp 403 时用真实 Chrome 取 currentSrc 直链

## 现象

`yt-dlp "https://v.douyin.com/<code>/"`（2026.12.06）短链能正常 302 到
`https://www.douyin.com/video/<id>`，但拉 web detail JSON 时稳定失败：

```
WARNING: [Douyin] ...: Failed to download web detail JSON: HTTP Error 403: Forbidden
ERROR: [Douyin] ...: Fresh cookies (not necessarily logged in) are needed
```

`--cookies-from-browser chrome` 能成功导出 3000+ 条 cookie，依旧 403 —— 说明不是缺
cookie，而是详情接口要 `a_bogus` 之类的前端签名参数，风控下直接拒。

同一链接用 curl 带浏览器 UA 访问，返回的是 21KB 的 JS 挑战页（`_$jsvmprt`），
没有 `_ROUTER_DATA`。

## 可行路径（2026-12-08 实测通过）

用真实 Chrome（browse MCP）打开视频页，让页面自己过风控、起播，然后读 `<video>` 的直链：

```js
// browse eval，world: "main"
() => {
  const v = document.querySelector('video');
  return { src: v?.currentSrc, w: v?.videoWidth, h: v?.videoHeight, d: v?.duration };
}
```

拿到的是 `https://v26-web.douyinvod.com/video/tos/...` 的原画直链（本条 1440×2560、
21s、HEVC + AAC、无水印），再用 curl 下载：

```bash
curl -L --compressed -m 120 \
  -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131.0.0.0 Safari/537.36" \
  -e "https://www.douyin.com/" \
  -o "out.mp4" "<currentSrc>"
```

要点：

- 直链带时效参数（`l=2026...`、路径里的 hash 段），**拿到就立刻下**，过期 403。
- 新版详情页没有 `window._ROUTER_DATA`（是 RSC/pace 渲染），`__INITIAL_STATE__` 也没有，
  只能从 `<video>` 或 `performance.getEntriesByType('resource')` 里捞播放地址。
- 前端 JS 挑战页用 curl / 无头轻量抓取过不去，必须是真实浏览器会话。

## 工具安装坑

这台机器 `brew install yt-dlp` 会卡在从 GitHub 下 bottle（28 分钟无输出，`brew.rb` 停在
download_queue）。改用清华镜像 + uv，10 秒装完：

```bash
uv tool install yt-dlp --index-url https://pypi.tuna.tsinghua.edu.cn/simple
# 可执行文件落在 ~/.local/bin/yt-dlp，需要时 export PATH="$HOME/.local/bin:$PATH"
```

注意：即使装好、cookie 也新鲜，抖音 extractor 仍然 403 —— 上面的 Chrome 取直链才是兜底。

## 产物

- 测试文件：`/Users/colna/WORK/douyin-downloads/原一 - 怎么还有第二关.mp4`
- 抖音短链：`https://v.douyin.com/iXcrcCvoBXc/` → 视频 id `7715945646662381814`

## 2026-12-09 复验补充

- 同法对 `https://v.douyin.com/9PIwa1MUaus/`（aweme_id 7389918120334462223）再次成功；yt-dlp 2026.12.06 仍 403，Chrome/Safari cookie 均已过期，证明「浏览器取 `video.currentSrc`」是稳定兜底。
- 网页端只给一档低码率（本例 br=685，1080×1920 仅 734KB/8.3s）。
- **换码率接口已死**：`aweme.snssdk.com/aweme/v1/play/?video_id=...&ratio=1080p`、`api-hl.amemv.com/aweme/v1/play/` 均返回 `200` 但 0 字节。想拿更高码率只能走登录态 detail 接口的 `bit_rate` 列表。

## 2026-12-10 复验补充

- 分享短链 `https://www.iesdouyin.com/share/video/7604866034831317610/` 同法成功：browse 打开 `douyin.com/video/<id>` → `video.currentSrc` → curl 下载，得 2160×3840 HEVC、9.45s、2.6MB（br=2240）。
- 补充两条已死的旧路：`iesdouyin` 分享页的 `_ROUTER_DATA` 只剩壳数据（无 `url_list`）；`www.iesdouyin.com/web/api/v2/aweme/iteminfo/?item_ids=` 返回 `200` 但空体。
