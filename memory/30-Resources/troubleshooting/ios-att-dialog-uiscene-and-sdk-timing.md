---
title: iOS ATT 弹窗不展示/被抢跑 —— UIScene 生命周期 + 系统弹窗重试 + SDK 延迟启动
date: 2026-12-23
tags: troubleshooting, ios, att, appsflyer, uiscene, earningapp
---

# iOS ATT 弹窗不展示 / 被系统弹窗抢跑

2026-12-23 EarningAPP 1.1.3 修 App Store 2.1 打回（1.1.2 已链接 ATT 框架但 iPhone 18 Pro Max / iPad Air iOS 27.x 看不到授权弹窗）。

## 根因 1：UIScene 生命周期下 `applicationDidBecomeActive` 不回调

- 项目已用 UIScene（`Info.plist` 配 `UISceneDelegateClassName = Runner.SceneDelegate`，`SceneDelegate: FlutterSceneDelegate`），
  但 ATT 请求写在 `AppDelegate.applicationDidBecomeActive(_:)` —— **iOS 26+ SDK 的 UIScene 模式下不再回调该方法**。
- 修法：在 `SceneDelegate.sceneDidBecomeActive(_:)` 里触发 `requestTrackingAuthorizationIfNeeded()`；删掉 AppDelegate 里不会触发的重写。

## 根因 2：首次启动系统弹窗压制 ATT，且只调一次不重试

- iOS 27 首次启动会弹「允许使用无线数据」系统弹窗，把 ATT 弹窗顶掉；ATT 若只调用一次且状态仍 notDetermined，就再也不会弹。
- 修法：主线程每秒重试（最多 45 次），只在 `applicationState == .active` 且 `trackingAuthorizationStatus == .notDetermined` 时调用 ATT；拿到非 notDetermined 即停。

## 根因 3：SDK 在 ATT 前就发网络请求（抢跑 + 弹窗顺序乱）

- `AppsFlyerTracker` / `BytePlusTracker` 在 `didFinishLaunching`（Flutter `EventTracker.init`）立刻 `start()` 发请求 → 触发 iOS 27 无线数据弹窗，ATT 后又被重新排队展示，而且 ATT 前已有跟踪流量（审核关注点）。
- 修法：拆分 `_initialized`（只配置）与 `_started`（真正 start）；事件在 start 前排队；**ATT 状态确定前完全不触碰 `AppsFlyerLib.shared()`**（实测只在 initialize 里设 devKey 就会请求 `cdn-settings.appsflyersdk.com`）；`sceneDidBecomeActive` 统一调 `startIfInitialized()`。
- 模拟器验证时 `#if !targetEnvironment(simulator)` 包住 `RangersAppLog` 导入/调用 + Podfile `post_integrate` 排除设备归档（与 develop 一致）；`simctl privacy reset all` 后看 `log stream` 确认 ATT 前零 CFNetwork 请求。

## 验收与真机

- 录屏要含：长按删除 → 重新安装 → 启动 → ATT 弹窗 → 选 Allow → 无线数据弹窗仅一次 → 登录/主流程。放 ASC Review Notes 作 2.1 回复材料。
- 真机未开开发者模式：用 Ad Hoc 签名（Apple Distribution 证书 + Ad Hoc profile）`ios-deploy --no-wifi` 安装（`devicectl` 需 DDI/开发者模式）；但 ATT 弹窗需用户在桌面点图标启动。
- 锁屏时 `devicectl` 安装报 `The device was still locked` (10003)，解锁重试。

## 附带

- 提审 Notes/Description 常滞后于代码：改审核材料前逐项对照当前代码（无 Settings 页、DELETE /account、邮箱+验证码登录、无钱包、是 AppsFlyer+BytePlus 两个 SDK…）；ASC Notes 单文本框限 4000 字符。
- ASC API 走 Clash 代理 7897 常超时/重置 → 直连 + 重试。
