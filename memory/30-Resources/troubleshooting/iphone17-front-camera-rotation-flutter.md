---
title: iPhone 17 / Air 前置相机预览横置 90°（camera_avfoundation 0.11.x）
date: 2026-12-17
tags: [flutter, ios, camera, iphone17, avfoundation]
---

# iPhone 17 / Air 前置相机预览横置 90°

## 现象
- 竖屏 iPhone 17（ATang）上 Flutter `camera` 预览里人脸/房间横着 90°，UI 正常；`lockCaptureOrientation(portraitUp)` 无效。
- 仅前置、仅 iPhone 17 / 17 Pro / Air / 17e（新方形传感器竖装）；iPhone 16 及以前正常。

## 根因
- iPhone 17 前置传感器改为竖装，`AVCaptureConnection.videoRotationAngle` 默认值从 0° 变为 270°（新机型需 `(默认 + 90) % 360 = 0°` 才是竖正）。
- `camera_avfoundation` 0.11.0+2 / 0.11.1 仍把 `.portrait` 硬编码成 `90°`，结果 buffer 仍是 1280×720 横置。上游 issue flutter/flutter#196204，修在 packages PR #13858（未合入 0.11.1）。

## 修法（本地 override）
1. 复制 `~/.pub-cache/hosted/*/camera_avfoundation-0.11.1` 的 `darwin/ lib/ pubspec.yaml LICENSE` 到仓库 `third_party/camera_avfoundation`。
2. `pubspec.yaml` 加 `dependency_overrides: camera_avfoundation: { path: third_party/camera_avfoundation }`（Flutter SPM 会把 `.packages/camera_avfoundation` 链到本地目录）。
3. 改 `DefaultCamera.swift`：按 `ObjectIdentifier(connection)` 记录首次读到的原生 `videoRotationAngle`（在插件改写前），旋转 = `(base + offset) % 360`，offset 映射沿用 `AVCaptureVideoOrientation`（portrait=90, landscapeLeft=0, landscapeRight=180, portraitDown=270）；注意 `CaptureConnection` 是协议类型、函数要标 `@available(iOS 17.0, *)`。`setDescriptionWhileRecording` 建新连接后先记默认值再复制旧角度。
4. Dart 侧 `MediaPipe FaceLandmarker` 的帧旋转：新机型修好后 buffer 直接是竖屏（宽<高），检测旋转应传 0，不能再用 `sensorOrientation=90` 算；按 `image.height >= image.width ? 0/180 : faceFrameRotation(...)`。
5. `lockCaptureOrientation(DeviceOrientation.portraitUp)` 可保留（现在相对默认值计算后得到正确角度）。

## 验证
- `flutter build ios --simulator --debug` 过 Swift 编译；真机 Release 包已装 ATang（预览/录制正向待真机目视确认）。
