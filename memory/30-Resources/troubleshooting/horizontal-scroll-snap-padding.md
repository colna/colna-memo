---
title: 横滑轨道被 scroll-snap 吃掉 padding
date: 2026-12-01
tags: [troubleshooting, css, scroll-snap, carousel]
---

# 横滑轨道被 scroll-snap 吃掉 padding

## 现象

横向滚动的卡片轨道（`.rail`）用 `padding-left: 140px` 对齐容器左边缘，但页面加载后首张卡片仍然贴到屏幕左边，`rail.scrollLeft === 140`。

## 根因

轨道设了 `scroll-snap-type: x proximity|mandatory`，卡片设了 `scroll-snap-align: start`。snap 对齐按「卡片起始边对齐滚动容器起始边」计算，**不把 padding 算作可视区起点**，浏览器首帧就把 `scrollLeft` 设成 padding 值，看起来像 padding 没生效。

## 修法

任选其一：

1. 去掉 `scroll-snap-type` / `scroll-snap-align`（拖拽滚动足够时最省事）。
2. 保留 snap，给轨道加 `scroll-padding-left: <同 padding 的值>`，让 snap 计算时把 padding 算进去。
3. 把 padding 换成首尾 spacer 元素，snap 对齐卡片本身。

## 排查命令

```js
getComputedStyle(rail).paddingLeft
rail.scrollLeft          // 与 paddingLeft 相等就是踩了这个坑
```
