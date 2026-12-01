---
title: 隐藏 <br> 会把两边的单词粘在一起
date: 2026-12-01
tags: [troubleshooting, css, typography, responsive]
---

# 隐藏 `<br>` 会把两边的单词粘在一起

## 现象

桌面用 `<h1>Your AI Team Turns<br>Instagram Content Into<br>Amazon Commissions</h1>` 控制三行；移动端加 `h1 br{display:none}` 让它自然换行，结果渲染成 `TurnsInstagram`、`IntoAmazon`——两个单词之间没有空格。

## 根因

换行是 `<br>` 产生的，HTML 源码里 `<br>` 两侧**没有空白字符**。`display:none` 后元素消失，相邻文本节点直接拼接。

## 修法

在 `<br>` 前补一个空格（行尾空格会被折叠，桌面端无副作用）：

```html
<h1>Your AI Team Turns <br>Instagram Content Into <br>Amazon Commissions</h1>
```

或者用 `<span class="line">` 包行 + `display:block`（移动端再改 `display:inline` 并补 `&nbsp;`）。
