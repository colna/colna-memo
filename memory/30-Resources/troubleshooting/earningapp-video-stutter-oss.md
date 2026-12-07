---
title: EarningAPP 模拟器视频卡顿：OSS US-West 带宽远低于视频码率
date: 2026-12-07
tags: [earningapp, flutter, video, simulator, oss, performance]
---

# EarningAPP 模拟器视频卡顿：OSS US-West 带宽远低于视频码率

## 现象

iPhone 18 Pro 模拟器里 Creations feed 视频播放卡顿、频繁 buffer。

## 测量

第一条视频 `story/m-20261207/2041842.mp4`：

| 项 | 值 |
|---|---|
| 分辨率 / 帧率 | 720×1280 / 30fps |
| 编码 | H.264 High |
| 码率 | **8.48 Mbps**（≈1.06 MB/s） |
| 大小 / 时长 | 13,974,678 B / 12.9s |

从本机直接 curl 同一 OSS：

- 首次完整下载：42.6s，**328 KB/s**（≈2.6 Mbps）
- 另一次 Range 2MB：40s 只收到 425KB，**10.6 KB/s**
- 封面 80KB：4.8s，**16.9 KB/s**

模拟器进程 CPU：Runner 18%，SimRenderServer 14%，SimMetalHost 12% —— 不是解码/渲染打满。

## 结论

`video_player` 走 AVPlayer 网络流，需要持续 ≈1.06 MB/s；当前到 `pwa-assets.oss-us-west-1.aliyuncs.com` 的实际吞吐只有 10–328 KB/s，**低于码率 3–100 倍**，所以必然卡。模拟器只是放大了网络问题，不是主因。

## 处理方向

1. 转码：720p/1.2 Mbps 或 540p/0.8 Mbps，单条 ~2MB；再放 CDN。
2. 换近端 CDN（阿里云中国/香港加速）或 HLS 多码率。
3. 本机 demo：把压缩后的视频放 `assets/videos` 或本地 HTTP，`VideoPlayerController.asset/file` 播放。
4. 预取当前+下一条只能减少二次卡顿，首次等待仍是 14MB/当前带宽；不适合。
