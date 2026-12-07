---
title: EarningAPP Flutter 接 Apple 登录（provider=APPLE）
date: 2026-12-07
tags: [earningapp, flutter, ios, apple-signin, auth]
---

# EarningAPP Flutter 接 Apple 登录（provider=APPLE）

## 结论

- 客户端：`sign_in_with_apple: ^8.2.0`；`AppScope.appleLogin()`。
  - prod：`SignInWithApple.getAppleIDCredential(scopes: [email, fullName])`，取 `userIdentifier` 作为 `providerUserId`。
  - dev / localtest：沿用模拟身份 `debug-apple-<deviceId>`，不弹 Apple 面板。
- 后端：`POST /api/v1/auth/login` 的 `provider` 传 `APPLE` 即可。2026-12-07 用 curl 对 `app-test.earnx7.com` 验证返回 200 + accessToken/refreshToken。
- iOS：`ios/Runner/Runner.entitlements` 写入 `com.apple.developer.applesignin = [Default]`；`project.pbxproj` 的 8 个 Runner 配置加 `CODE_SIGN_ENTITLEMENTS = Runner/Runner.entitlements`。
- 真机 / App Store 还需要在 Apple Developer 的 App ID 上勾选 Sign in with Apple 并更新 provisioning profile；否则签名会失败。
- Android 没做 Apple 登录：`sign_in_with_apple` 在 Android 需要 Apple 的 web flow + redirect URI，当前 manifest 没有回调配置。若要支持，需补 Service ID / Return URL。

## 坑

1. 原 `googleLogin` 只是 debug 模拟（`debug-google-<deviceId>`），prod 直接抛错；换成 Apple 时保持同样的 dev 模拟策略，避免误用假身份打生产。
2. 只加 `sign_in_with_apple` 依赖不加 entitlement，编译能过，但真机点按钮会失败；entitlement 是必须的。
3. 模拟器上验证真实 Apple 面板需要模拟器登录 iCloud + Apple ID；日常开发用 dev 模拟身份更快。
