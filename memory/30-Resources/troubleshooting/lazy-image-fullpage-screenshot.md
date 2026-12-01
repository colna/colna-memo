---
title: 整页截图不触发 loading=lazy，图片显示空白
date: 2026-12-01
tags: [troubleshooting, css, image, screenshot, chromium]
---

# 整页截图不触发 loading=lazy

## 现象

页面里 `<img loading="lazy">` 在正常滚动时都能显示，但用 Chromium 的 fullPage 截图（或 `--window-size` 一次性截长图）时，首屏以下的图片区域全是空白/占位色。

## 根因

`loading="lazy"` 的加载由「图片进入视口附近」触发；整页截图是把渲染表面一次性拉长，不会让页面产生真实滚动事件与视口进入，因此视口外的图片从未发起请求。

## 判定

```js
[...document.querySelectorAll('img')].map(i => [i.src, i.complete, i.naturalWidth])
```

`complete=false` 或 `naturalWidth=0` → 还没加载（截图机制问题）；`naturalWidth>0` 但截图空白 → 是合成器/捕获时序问题，多截一次即可。

## 修法

- 验收时不要只看整页截图：先 `window.scrollTo` 到目标区块再分区截图。
- 或临时注入 `document.querySelectorAll('img').forEach(i=>i.loading='eager')` 后再截。
- 真要首屏就出图，就别给首屏内的图加 `lazy`。
