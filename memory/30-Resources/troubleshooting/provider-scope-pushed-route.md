---
title: Provider 放在 home 路由里，push 出来的页面找不到它
date: 2026-12-07
tags: [flutter, provider, navigation, error]
---

# Provider 放在 home 路由里，push 出来的页面找不到它

## 现象

`WorkspaceSettingsPage` 里 `context.read<WorkspaceStore>()` 报：

```
Error: Could not find the correct Provider<WorkspaceStore> above this
WorkspaceSettingsPage Widget
```

同一页面从 shell 内打开正常，从 Me 页 `Navigator.push` 打开就崩。

## 根因

Provider 的查找是沿 widget 树向上找，而 **Navigator 在 MaterialApp 里、在 home 路由之上**。把 Provider 放在 `home` 的 widget 树里（例如 `WorkspaceShell` 的 build 中），push 出来的新路由是 home 路由的兄弟节点，不在 Provider 子树里，所以找不到。

## 修法

1. 把 Provider 提到 `MaterialApp` 之上（`EarningApp` 外层），所有路由都能读到；或者
2. 给 push 的页面显式传依赖（本次做法）：

```dart
final store = context.read<WorkspaceStore>();
Navigator.push(context, MaterialPageRoute(
  builder: (_) => WorkspaceSettingsPage(store: store),
));
```

不要用「在 push 前再包一层 Provider」绕过，那只是把作用域缩到那个路由，其他路由仍然读不到。

## 备注

- 同类问题也适用于 `InheritedWidget`/`Bloc`/`Riverpod` 的 scope：路由边界就是 scope 边界。
- 本项目 `AppScope` 包在 `MaterialApp` 外层，所以 push 页面读 `AppScope` 一直没问题；只有 `WorkspaceStore` 是在 shell 内创建的，才踩坑。
