---
title: 得物（dewu）商品图抓取：短链 → 手机版页面 HTML 正则
date: 2026-12-15
tags: troubleshooting, dewu, 得物, scraping, images
---

# 得物（dewu）商品图抓取

2026-12-15 抓 ELYWOOD / LOUISA BALLOU 两条裙子商品图时跑通的套路。

## 步骤

1. 短链 `https://dw4.co/t/A/<id>` 先 `curl -sLI` 看 302 → `spuId=<spuId>&skuId=<skuId>`。
2. 用 iPhone UA 拉手机版页面：

```bash
curl -sL -A '<iPhone UA>' "https://fast.dewu.com/router/product/ProductDetail?spuId=<spuId>&skuId=<skuId>"
```

3. 在 HTML 内嵌 JSON 里抓：
   - `"spuImage"` → 主图（5 张，`cdn.poizon.com/...`，2000×2000）
   - `"imageAndTextMap"` 里的 `spuDetailSpread` → 细节图（2 张）+ 物流条图
   - 正则抽 `cdn.poizon.com` 的 url 后下载。
4. 去重：detail 图与主图 md5 相同就删掉。

## 落盘约定（本机）

素材统一放 `~/Pictures/tt-素材/<类别>/<商品标题去掉品牌前缀>/`
（macOS「图片」就是 `~/Pictures`，**不是** `~/WORK/图片`）。
线条/分类：衣服、人脸、饰品等；商品档案（货号、发售价格、面料、品牌故事）可另记。
