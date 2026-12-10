---
title: Mac 音量正常但没声音：默认输出被 BlackHole 虚拟声卡接管
date: 2026-12-10
tags: troubleshooting, macos, audio, blackhole, vela
---

# Mac 音量正常但没声音：默认输出被 BlackHole 接管

2026-12-10 用户报「电脑播放不出声音」。

## 判别（30 秒）

```bash
osascript -e 'get volume settings'        # 音量 50、未静音 → 不是音量问题
system_profiler SPAudioDataType | grep -A3 "Default Output"
```

若 `Default Output Device = BlackHole 2ch`（或 BDByteCast 等虚拟声卡），
声音就写进了一个没人收的环回设备 —— 播放器照常返回成功，用户听不到。

## 根因

`~/vela-live/player.mjs` 每次启动都跑 `~/bin/vela-switch on`
（= `~/bin/vela-audio BlackHole2ch_UID`），把系统默认输出切到 BlackHole 给直播伴侣当麦克风输入。
进程重启后切过去就再没切回来 → 本机所有声音都没了。

## 修法

```bash
~/bin/vela-switch off          # 内部 setout BuiltInSpeakerDevice
system_profiler SPAudioDataType | grep -A3 "Default Output"   # 应回到 MacBook Pro扬声器
afplay /System/Library/Sounds/Glass.aiff                       # 听声验证
```

## 注意事项

- 直播中要同时「本地听得到 + 推流有声音」，用**聚合设备**（内置扬声器 + BlackHole），
  而不是只切 BlackHole；否则要么本机哑，要么直播伴侣收不到。
- 播放器每次播放前都 `vela-switch on` 是刻意的兜底（默认输出会被别的 app 改走），
  所以「用完没切回来」是这套设计的已知副作用，收工时要 `off`。
- 判断「是不是虚拟声卡」优先看 `system_profiler`，不要先怀疑音量/静音/输出端口。
