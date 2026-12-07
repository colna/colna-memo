---
title: 跑完 flutter test integration_test 后直接装 Runner.app 会白屏
date: 2026-12-07
tags: [flutter, ios, simulator, integration-test, xcode]
---

# 跑完 flutter test integration_test 后直接装 Runner.app 会白屏

## 现象

在 `earningapp-flutter` 跑完：

```bash
flutter test integration_test/workspace_flow_test.dart -d <UDID>
```

之后把 `build/ios/iphonesimulator/Runner.app` 用 `xcrun simctl install` 装进模拟器并 launch，App 只有白屏 + 状态栏；进程和 Flutter VM Service 都正常，日志没有异常。

## 根因

`flutter test integration_test/...` 会把 `build/ios/iphonesimulator/Runner.app` 覆盖成测试宿主/测试入口产物，不再是正常的 `main.dart` App。装这个包当然渲染不出页面。

## 修法

重新产出正常 App 再装：

```bash
flutter build ios --simulator --debug
xcrun simctl install booted build/ios/iphonesimulator/Runner.app
xcrun simctl launch booted <bundle-id>
```

或直接用 `flutter run -d <UDID>`。

## 备注

- `simctl install` 覆盖安装会保留 App 数据（SharedPreferences/session），所以先登录再装正常包，仍会直接进登录后的页面。
- `flutter test` 结束后 App 可能被卸载；需要重新装。
