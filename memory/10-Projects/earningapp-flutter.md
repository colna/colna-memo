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

## 真机装机补充（2026-12-10 下午，付费团队）

- **可复用脚本**（`~/WORK/earningapp-signing/`）：
  - `provision-device.mjs <UDID> [名]`：API 注册设备 → 按设备建独立 profile（`EarningAPP LocalTest Dev <名>`）→ 落 mobileprovision。
  - `install-localtest.sh <UDID> [名]`：provision + 拷 profile 进 Xcode 目录 + 重签 3 个 framework 与主包（`app.entitlements`）+ `devicectl install` + `launch`。
  - `provision-prod-device.mjs <UDID> [名]` + `install-prod.sh <UDID> [名]`（2026-12-11）：prod bundle `com.fenovia.zorvamyra`（resource `26M2HSPYSZ`）的 Development 装机；构建用 `flutter build ios --release --flavor prod --no-codesign`，签名 entitlements 从生成的 profile 直接提取（含 `applesignin`）。
- **profile 策略**：按设备命名、互不覆盖。不要「删旧建新」，否则早先装好的机器会失效（已踩）。
- **坑**：
  - 设备没开开发者模式时装包报 `kAMDMobileImageMounterDiskImageRestricted (0xe800011c)`；`devicectl` 显示 `connected (no DDI)` = 同一件事。开开发者模式并重启后正常。
  - 免费团队 `PD2XGB735Y` 设备位 3/3 已满，且 Apple 不允许自助删设备 → `-allowProvisioningUpdates` 直接报 `maximum number of registered iPhone devices`；Apple Configurator 装旧包报「无法验证完整性」（`0xe8008012`，profile 不含该机 UDID）都是同因。
  - 新建 App ID 时 `bundleIdCapabilities` 传 `SIGN_IN_WITH_APPLE` 会被 API 拒（不在允许值），所以包里没有 Apple 登录，仍用空 entitlements。
