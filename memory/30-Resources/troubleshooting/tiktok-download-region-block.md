---
title: TikTok 短链打开是「香港停运页」——代理地区问题，不是链接失效
date: 2026-12-14
tags: troubleshooting, tiktok, yt-dlp, clash-verge, mihomo, proxy
---

# TikTok 短链打开是「香港停运页」

## 现象

```bash
yt-dlp --proxy http://127.0.0.1:7897 'https://www.tiktok.com/t/ZPFR9WC5p/'
# ERROR: Unsupported URL: https://www.tiktok.com/hk/about
```

浏览器打开同一条链接，落到 `https://www.tiktok.com/hk/notfound`，页面写着
"We have discontinued operating TikTok in Hong Kong"。

**这不是链接失效，也不是分享码过期** —— 是代理出口在香港，TikTok 对香港直接给停运页。

## 诊断

```bash
curl -s -x http://127.0.0.1:7897 https://ipinfo.io/json
# {"ip":"38.6.219.35","city":"Hong Kong","country":"HK","org":"AS61112 AkileCloud Network", ...}
```

## 修法：把节点切到非香港地区

本机 Clash Verge 的 mihomo 控制口**只在 unix socket**，HTTP 的 9090/9097 都没监听：

```bash
S=/tmp/verge/verge-mihomo.sock
AUTH='Authorization: Bearer set-your-secret'

# 1. 看当前组和节点
curl -s --unix-socket "$S" -H "$AUTH" http://localhost/proxies | jq -r '.proxies | to_entries[] | select(.value.type=="Selector") | "\(.key) now=\(.value.now)"'
curl -s --unix-socket "$S" -H "$AUTH" http://localhost/proxies/Proxy | jq -r '.all[]' | grep -E '美国|日本|新加坡'

# 2. 切换（204 即成功）
curl -s --unix-socket "$S" -H "$AUTH" -H 'Content-Type: application/json' \
  -X PUT http://localhost/proxies/Proxy -d '{"name":"IEPL企业专线-美国01-ss-x4"}' -w '%{http_code}\n'

# 3. 复核出口
curl -s -x http://127.0.0.1:7897 https://ipinfo.io/json | jq -r '.country + " " + .city'
```

下完记得切回用户原来的节点（`IEPL企业专线-香港05-ss-x4`），别留副作用。

## 要点

- `set-your-secret` 是 Clash Verge 配置里的占位 secret，本机就是它，不是真密码。
- mihomo 只有 unix socket 时，普通 `lsof`（无 sudo）看不到监听端口，别以为代理没跑。
- 同类地区性坑：TikTok 在香港/印度等地区会整站下线，看到 `/xx/notfound` 或 `about` 先查出口 IP。

## 2026-12-22：yt-dlp 报 Unexpected response / 香港跳转时的兜底

- `yt-dlp`（2026.12.06）对 TikTok 报 `Unexpected response from webpage request`；补 `curl_cffi` + `--impersonate chrome`、带 Chrome cookie 仍失败，且直连被识别为香港跳 `/notfound`。
- 兜底：用 `tikwm.com` API 取 `hdplay` 直链，curl 下载（`Novice - Baby在吗 ... 7715003225539235124.mp4`，2.7MB HEVC 1080×1920 15.81s）。
- 先查代理出口是否非香港（`curl -x http://127.0.0.1:7897 https://ipinfo.io/json`）。
