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

## 2026-12-23 iOS 1.1.3 ATT 修复 + 提审

- **打回原因**：1.1.2 (11201) 被 Guideline 2.1 打回——ATT 框架已链接但 iOS 27 真机看不到授权弹窗。详见 `30-Resources/troubleshooting/ios-att-dialog-uiscene-and-sdk-timing.md`。
- **修复**（分支 `release/ios-1.1.3`，从 `release/v1.1.2` 切出）：`SceneDelegate` 实现 `sceneDidBecomeActive`；ATT 重试（最多 45 次/1s）避开无线数据弹窗；AppsFlyer / BytePlus SDK 拆 initialized/started，ATT 确定前不启动；模拟器用 `#if !targetEnvironment(simulator)` + Podfile 排除设备归档。提交 `9c5f500`、`6306f5c`、`99ed03f`（版本 1.1.3+11301），已推送。
- **MR !2** 到 develop 曾创建后被用户要求关闭；主工作区已切到 `release/ios-1.1.3`（原未提交的 prod.xcscheme/pubspec.lock 差异保留）。
- **验证**：ATang（iPhone 17 iOS 27.2.1）Development profile + 重签安装通过；Keira's iPhone（未开开发者模式）用 Apple Distribution 证书 + Ad Hoc profile `EarningAPP Prod AdHoc Keira` + `ios-deploy --no-wifi` 安装成功；模拟器确认 ATT 前零网络请求。
- **提审材料**：飞书文档 wiki `AqdvwkFxriS6b6kqPgPc2x4fnSd`（docx `BTTPdYREcoq6msxwD0pccqDlnjb`）：审核背景/根因/英文回复草稿/Notes（3963 字符，基于 1.1.1 Notes 重写并逐项对照 1.1.3 代码）/录屏附件（`~/Downloads/飞书20261223-172926.qt` 81.5s）/Description 修正草稿；ASC 已改版本 1.1.3、关联 build 11301（`usesNonExemptEncryption=false`）、whatsNew、demo 密码 987110、录屏，19:00 回复已发；**20:35 用户手动提交 → WAITING_FOR_REVIEW**。
- **待办**：Info.plist 缺 `ITSAppUsesNonExemptEncryption` 应在后续版本补上；国内 zh-Hans 推广文本仍是英文、描述旧文案已修正同步 ASC；等审核结果。

## 2026-12-24 / 25 iOS 1.1.3 跟进 + 新版本线

- 12-24 `157172a fix(ios): request ATT from scene lifecycle and defer analytics SDK start`：把 1.1.3 的 ATT 修复（SceneDelegate 触发 + 重试 + SDK 延迟）合入 `develop`（只移植 ATT 相关改动，基于 `aab6820`）。1.1.3 已提交审核（WAITING_FOR_REVIEW）。
- 版本线：`develop` 已合入大量 V5.8/V5.9 改动（见 `ilittle7-prd.md`）；新分支 `feature/v1.2.0`（固定英文 / V5.9 Me / live-vmo）、`ilittle7/fix`、`luoxianzhi/dev`。
- GitLab git HTTP 曾报 `403 Too many failed authentication attempts from this IP`，用 API 重建缺失提交（见 `gitlab-sitinai-access.md`）；`git -c http.version=HTTP/1.1 push` 解决 HTTP/2 卡住。
- iOS 上架仍待办：Info.plist 补 `ITSAppUsesNonExemptEncryption`；`~/.swiftpm/configuration/mirrors.json` 清理后失效。
