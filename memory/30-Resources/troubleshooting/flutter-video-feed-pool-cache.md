---
title: Flutter 全屏视频 feed 的预加载 / 磁盘缓存 / 加载态坑
date: 2026-12-15
tags: troubleshooting, flutter, video, video_player, feed, cache
---

# Flutter 全屏视频 feed 的预加载 / 磁盘缓存 / 加载态坑

2026-12-15 给 EBoost（earning-boost）Creations feed 做 TikTok 式预加载 + 缓存时踩出来的，全部有单测覆盖。

## 1. `coverUrl` 等于 `videoUrl`（.mp4）→ CachedNetworkImage 解 mp4 失败

- 后端 `/pool/feed` 返回 `coverUrl == videoUrl`（`.mp4`）。图片组件把它当图片解码 → 失败 → 粉红占位图标。
- **修法**：`posterImageUrl(coverUrl, videoUrl:)` 在 cover 为空 / 等于 videoUrl / 是视频后缀时返回 `null`；
  无海报时用深色渐变兜底（别用品牌粉占位图）；所有缩略图（Studio / Me）走同一个 helper。

## 2. 加载态不能只放渐变（看起来就是黑屏）

- 有封面先铺封面；无封面铺渐变；**未就绪且未失败时居中放 `CircularProgressIndicator`**（带 Semantics label）。
- 视频 `VideoPlayer` 初始化后保持 `Opacity(0)` 盖在封面/loading 下，直到 `isPlaying && position > 0` 或 350ms 宽限再显示 → 防首帧黑闪。

## 3. 滑动衔接：非当前页预解码首帧

- 预加载（非当前页）视频初始化完、静音暂停后 `seekTo(0)` 预解码首帧再标 ready；
  `_ReelVideo` 对非当前页立即 `opacity: 1`，不再等 350ms 宽限；active→inactive 时也立即显示首帧。
- 否则滑到下一页时先闪一下 loading。

## 4. 池窗口与加载池上限

- 窗口 = 当前 + 后 6 + 前 3 = 10（`kFeedPoolMaxLoaded = 10`，构造断言总窗口 ≤ 10）；
  只有当前视频播放，其余静音暂停；并发初始化最多 3 个。
- **当前页抢占加载槽**：3 个槽被预加载占满时，取消最远的那个预加载让当前页先加载。
- 单页接口只返回 5 条 → `onPageChanged` 连续 `loadMore()` 直到当前页之后凑够窗口；某页没有新增就退出，避免失败死循环；
  `page.exhausted` 时清 cursor（后端可能 exhausted 还带 cursor → 无限请求）。

## 5. 磁盘缓存 `ReelVideoCache`

- 落盘 `reel_videos/<sha256>.mp4`，`.part` 临时文件 + rename；最多 2 并发；
  单文件上限 80MB、总容量 240MB LRU（播放/命中时 touch）；失败 URL 冷却 60s；HLS（.m3u8）不缓存。
- 离开窗口 / 切 tab / 进后台立即取消并清 `.part`；加载优先 `VideoPlayerController.file(缓存文件)`，坏文件删除缓存并回退网络流。
- 缓存目录解析失败返回 null，自动退化为直连流。

## 6. 测试相关

- `test/support/fake_video_platform.dart` 实现 `VideoPlayerPlatform` 假平台，记录 `DataSourceType`（区分 file / network）。
- **widget 测试里对 broadcast stream 的 `sub.cancel()` 不能 `await`**（fake async 下会挂起）→ 改 `unawaited(sub.cancel())`。
- 并发缓存测试的 `_settle` 要用真实延时，否则 flaky。
- 模拟器视频不播先查系统默认输出是否 BlackHole（见 `macos-default-output-blackhole.md`），不是代码问题。
