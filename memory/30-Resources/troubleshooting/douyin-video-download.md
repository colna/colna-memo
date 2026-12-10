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
- 新增死路：`www.douyin.com/aweme/v1/web/aweme/detail/` 带 Chrome 全量 cookie 仍 `403 Blocked by ArgusSecurityPlugin Uifid Not Found`（Argus 要前端签名字段，不是 cookie 问题）。

## 2026-12-10 已封装成 skill：`douyin-video`

上面这套手工流程现在是一条命令，不用再手搓 browse + curl：

```bash
douyin-video '<链接或整段分享文案>'          # 下载到 ~/Movies/douyin-video
douyin-video '<...>' --url-only              # 只要已验证可公网访问的直链
douyin-video --login                         # 一次性登录专用 Chrome（提高码率/过风控）
```

实现在 `~/agent/skills/douyin-video/scripts/douyin.mjs`（Node 22+，零依赖），关键结论：

- **分享页是唯一稳定入口**：`https://www.iesdouyin.com/share/video/<id>/` 在真实 Chrome 里会自己起播，`<video><source>` 直接给出带签名的 CDN 直链；而 `douyin.com/video/<id>` 直连经常卡在「视频数据加载中」。所以脚本一律先跳到分享页。
- **未登录也行**：全新 profile + `--headless=new` 实测 4~9 秒出地址（同一视频既见过 1080×1920/br=1099 的 `temp=1` 流，也见过 2160×3840/br=2240 原画，看运气）。
- **别读 `currentSrc` 当判据**：播放器 loading 动画本身是个 `<video>`（`lf-douyin-pc-web.douyinstatic.com/.../uuu_265.mp4`），`currentSrc` 会先指到它；必须过滤 `douyinstatic` 再取 `<source>`。
- **驱动方式**：`--remote-debugging-port=0` + 读 user-data-dir 里的 `DevToolsActivePort`（固定端口容易撞），再用 Node 22 内置 `WebSocket` 走 CDP `Runtime.evaluate` 轮询，不需要 puppeteer/playwright。
- **复制 cookie 不管用**：把 Chrome 的 `Local State` + `Default/Cookies` 拷进新 profile，抖音仍是未登录态（DBSC/加密绑定），要登录只能 `--login` 扫码。

## 2026-12-10 补充：想要「公网可读 url」时取 `<source>` 而不是 `currentSrc`

用户可能不是要下载，而是要一个别人/别的程序能直接访问的地址。这时从 `<video>` 的所有 `<source>` 里挑：

```js
[...document.querySelectorAll('video source')].map(s => s.src)
```

同一视频会给出 3~4 个候选，实测差别很大：

| 类型 | 形如 | 免 Referer | 说明 |
|------|------|-----------|------|
| 直连 CDN `v26-web.douyinvod.com/...` | 路径 hash + `l=` | ❌ 403 | 必须带 `Referer: https://www.douyin.com/` |
| 直连 CDN `v11-weba.douyinvod.com/...` | 同上但换了 host | ✅ 200 | 真·公网可读，**优先用这个** |
| 播放接口 `www.douyin.com/aweme/v1/play/?...` | 带 `sign`/`uifid`/`video_id` | ✅ 302 | 302 到 CDN，location 里带 `expire=<ts>`（本例 +3609s ≈ 1 小时），可当「刷新直链」用 |

要点：

- `v*‑web.douyinvod.com` 各 host 的风控策略不一样，同一个视频 `v26-web` 要 Referer、`v11-weba` 不要；**逐个试，别只取 `currentSrc`**。
- `v11-weba` 那条响应头带 `Access-Control-Allow-Origin: *` + `Access-Control-Allow-Headers: range`，即跨域 `<video>`/`fetch` 也能用（能嵌入网页）。
- 时效：详见 `aweme/v1/play/` 的 `expire` 参数，约 1 小时；直连 CDN 链接同理，过期 403。要长期可用只能自己转存。
- 匿名图床上传在 2026-12-10 全部不可用：`catbox.moe` 直接断连（exit 52）、`0x0.st` 回 503（官方说暂停以清理 AI 爬虫滥用）、`tmpfiles.org` exit 35。想给「长期公网链接」只能用自己的 OSS/对象存储或自己起的静态服务。
- 本次产物：`/Users/colna/WORK/douyin-downloads/狮紫 - 不知道 我的脸蛋很曼妙.mp4`（2160×3840 HEVC + AAC，9.45s，2.6MB）。
