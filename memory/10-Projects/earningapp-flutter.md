---
title: EarningAPP Flutter（earningapp-flutter）
date: 2026-12-10
tags: [project, flutter, ios, android, signing]
---

# EarningAPP Flutter

- 仓库：`/Users/colna/WORK/earningapp-flutter`（EarningAPP 电商 app 的 Flutter 重写，模块结构对齐旧 Android 工程）
- 分支约定：`develop` 为日常开发主线（用户口中的「developer 分支」= `develop`）
- Flavor：`dev`（Debug/mock，包名 `dev.alder.falcon`）/ `localtest`（Release/live，`test.notification.app`）/ `prod`（Release/live，`com.fenovia.zorvamyra`）

## iOS 签名约定（2026-12-10 起，用户明确要求）

- **统一使用付费团队 `3X82JR7X5X`（BINGKISAN PERDANA (M) SDN BHD）**，不再用免费个人团队 `PD2XGB735Y`。
- 已把 `ios/Runner.xcodeproj/project.pbxproj` 里所有 `DEVELOPMENT_TEAM` 从旧团队 `39CFYH6W55`（证书已撤销）改成 `3X82JR7X5X`。
- 免费团队保留的旧约束仅作历史：3 台设备上限（沈少的iPhone / 狗宝包子 / ATang），`com.colna.earningapp` 那批包只对这些机器有效。
- 本机自签 Development 包装真机的完整步骤、证书/Profile/设备清单见 `~/WORK/earningapp-signing/README.md`「本机 Development 签名」一节（p12 密码 `earning2026`）。
- 已注册设备：赵媚儿的iPhone `00008160-00100C6201080036`，App ID `com.fenovia.zorvamyra.localtest`，profile `EarningAPP LocalTest Development`（UUID `ef2c85c4-9a6e-4115-b8b0-5e13ff7a4c06`，到期 2027-12-10）。
- 注意：这台 Mac 的 Xcode 只登录了免费团队账号，付费团队没登录 → Xcode GUI / `flutter run` 的自动签名不可用；用 App Store Connect API Key（`~/WORK/earningapp-signing/AuthKey_SJ2XH3784G.p8`）在命令行建证书/设备/profile，再「不签名构建 + 手工 codesign」。
- 坑：`xcodebuild` 全局传 `PROVISIONING_PROFILE_SPECIFIER` 会打到 Pods / SPM 目标报 `does not support provisioning profiles`；建证书的 CSR 必须 RSA 2048（EC 被 API 拒）；OpenSSL 4 导 p12 要加 `-legacy -descert` 才能 `security import`。

## 相关

- [EarningAI / workspace 相关排错](../30-Resources/troubleshooting/earningapp-apple-login.md)
