---
title: Flutter 弹窗点 Cancel 红屏 _dependents.isEmpty is not true
date: 2026-12-15
tags: troubleshooting, flutter, dialog, controller, dispose
---

# Flutter 弹窗点 Cancel 红屏 `_dependents.isEmpty is not true`

2026-12-15 EBoost Me → Feedback 弹窗点 Cancel 后整屏红屏：

```
framework.dart:6281 _dependents.isEmpty is not true
```

## 根因

```dart
final controller = TextEditingController();
await showDialog(context: context, builder: ...);
controller.dispose();            // ← 错
```

`showDialog` 返回的时机是「路由 pop」而非「退出动画结束」——动画期间 `TextField` 仍挂载，
下一帧读取已销毁的 controller 抛 `A TextEditingController was used after being disposed`，
异常打断路由销毁，进而触发继承元素 deactivate 断言 `_dependents.isEmpty`。

## 修法

把弹窗内容做成 `StatefulWidget`（如 `_FeedbackDialog`），controller 在 `State.dispose()` 中释放
（此时路由已真正卸载）。与 `_DeleteAccountDialog` 保持一致。

## 回归测试

Playwright 式的 widget 测试：点 Cancel → `pumpAndSettle` 无异常；点 Send → 提交 trimmed 文本。
先用旧实现在测试里能复现 `A TextEditingController was used after being disposed`，再修到转绿。
