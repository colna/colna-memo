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

## 连带坑：默认输出为 BlackHole 时 iOS 27 模拟器视频全播不了（2026-12-15）

- **现象**：iPhone 18 Pro 模拟器（iOS 27.0 运行时）Flutter feed 视频全部失败，`AVPlayerItem` 初始化 `OSStatus -12746`，日志持续刷 `HALC_ProxyObjectMap::_CreateSystemObject: there is no system object`；而 iOS 27.2 的 Duo 模拟器同包正常。
- **根因**：模拟器音频 HAL 无法为 BlackHole 虚拟设备创建 system object；代码层无法绕过。**「同包一台能播一台不能播」的判据就是查系统默认输出**。
- **修法**：把默认输出切回「MacBook Pro扬声器」（`AudioObjectSetPropertyData kAudioHardwarePropertyDefaultOutputDevice`，或直接 `~/bin/vela-switch off`），重启模拟器 → 视频恢复，`-12746`/HAL 报错消失。
- 顺带：模拟器上播放不了时先确认没被别处的 `vela-switch on` 改回 BlackHole；真机不受影响。
