---
title: Xcode 27 没有 Simulator.app，模拟器 GUI 在 Device Hub
date: 2026-12-07
tags: [xcode, ios, simulator, flutter, device-hub]
---

# Xcode 27 没有 Simulator.app，模拟器 GUI 在 Device Hub

## 现象

- `open -a Simulator` 报 `Unable to find application named 'Simulator'`。
- `find /Applications/Xcode.app -name Simulator.app` 找不到；`Contents/Developer/Applications` 目录也不存在。
- 但 `xcrun simctl` 一切正常，能 boot 设备、能截图。

## 根因

Xcode 27 移除了独立 Simulator.app，模拟器和真机统一由 **Device Hub** 管理：

`/Applications/Xcode.app/Contents/Applications/DeviceHub.app`（bundle id `com.apple.dt.Devices`）。

## 做法

1. 无头启动设备：`xcrun simctl boot <UDID>`（或 `xcrun simctl boot "iPhone 18 Pro"`）。
2. 打开 GUI：`open /Applications/Xcode.app/Contents/Applications/DeviceHub.app`，左侧选设备即可看到模拟器画面。
3. 无 GUI 验证：`xcrun simctl io booted screenshot /tmp/sim.png`。
4. Flutter 不受影响：`flutter devices` 能识别 booted 模拟器，`flutter run -d <UDID>` 正常构建、安装、启动。

## 备注

- 若同时装了旧版 Xcode，旧版的 Simulator.app 仍在，`open -a Simulator` 可能打开旧版。
- Device Hub 首次启动会做 Spotlight/Shortcuts 索引，`agent-desktop snapshot` 可能短时报 `TIMEOUT / APP_UNRESPONSIVE`，等索引结束再快照。
- Xcode 27 的模拟器 runtime 通过 `xcodebuild -downloadPlatform iOS` 安装；`xcrun simctl list runtimes` 可确认。
