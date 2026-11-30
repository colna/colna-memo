---
title: 亚马逊联盟/达人归因可用 API 盘点
date: 2026-11-30
tags: amazon, api, affiliate, attribution, partnerboost
---

# 亚马逊联盟/达人归因可用 API 盘点

**背景**：调研 PartnerBoost 后，确认「品牌 → 达人/内容 → 亚马逊成交 → 佣金结算」这条链路，亚马逊官方 API 能不能支撑，以及各自边界。

**结论**：没有任何一个 API 能覆盖闭环，必须拼 4 套：

| 能力 | API | 能给 | 给不了 |
|---|---|---|---|
| 站外点击 → 亚马逊成交归因 | Amazon Attribution API（Ads API 3.0） | tag 模板；按 campaign/adgroup/creative/publisher 的日报：点击、DPV、加购、购买、销量、销售额、BRB 返点 | 订单号、用户级路径、多触点；只有 14 天 last-click 聚合 |
| 品牌授权 / 广告账户 | Amazon Ads API（LWA + advertiser authorization） | 品牌 profile，代其读数据 | 无授权无数据；API 需申请审核 |
| 订单 / 退款 / 费用对账 | SP-API Orders / Finances / Reports | 订单、退款、结算、佣金、FBA 费用 | 不知道订单来自哪个达人，只能按 SKU+时间窗口校准 |
| 商品数据 / 选品 | Creators API（PA-API 5 已废弃） | 商品、变体、图片、价格 | 不含订单/佣金 |
| 达人自己的佣金报表 | Creators API Reports（Associates 账号级） | 自己账号的报表元数据 + 下载链接 | 不能跨达人聚合；Amazon 直接付给 Associate |
| 官方达人计划 | Associates / Influencer / Creator Connections | Amazon 代付佣金，24h 归因 | 无公开订单级 API；Creator Connections 无公开 API |
| 品牌补贴 | Brand Referral Bonus | 平均 ~10% 销售额返还；Attribution 报表有 `brb_bonus_amount` | 按品类/价格上限，非所有站点 |

## 关键限制

1. **Attribution 3.0 公开 spec 只有 5 个端点**：`GET advertisers`、`GET publishers`、`GET tags/macroTag`、`GET tags/nonMacroTemplateTag`、`POST report`。没有 campaign CRUD；tag 里的 `aa_campaignid` / `aa_adgroupid` / `aa_creativeid` 由调用方填（≤255 字符），所以可以把 `creative_id` 直接设成 content_id / 达人 ID，再按 creative 聚合报表。
2. **官方 spec 仍写 beta**：US/CA/UK/DE/FR/IT/ES + Brand Registry 的 vendor / professional seller；其他站点和资格以 Ads API 开通为准。
3. **Attribution 是 14 天 last-click**，且只到 tag 级，不是订单级。退款/取消滞后，结算要留 holdback（建议 10–15%），月末用 SP-API settlement/returns 校准。
4. **Associates / Creator Connections 是 24 小时窗口**，Amazon 直接付给达人，平台拿不到订单级明细，不能用来做统一结算。
5. **PA-API 5 已废弃**，继续调用返回 403 `AccessDeniedException`，要迁 Creators API。
6. **Creator Connections 无公开标准 API**：只有 Seller Central / Ads console 功能；Levanta、Wayward 这类集成靠账号授权或人工流程，需向 Amazon 确认 partner 资格。
7. **Ads API 和 SP-API 都要审核**：Ads API 要 LWA app + 申请 approval；SP-API 公共应用也要过审。每个品牌都要单独授权。

## 三种接入模式

- **A. 品牌侧 Attribution（推荐）**：品牌（Brand Registry + 广告账户）授权 → 平台生成 tag → 达人带 tag 发布 → 拉 Attribution 报表 → 平台自己算佣金并结算。能抽 override，数据最全。
- **B. 平台自己当 Associate**：所有流量走平台自己的 `tag=`，用 Creators API Reports 拉自己账号的佣金报表，Amazon 付给平台，平台再分给 SP。问题是账号/条款风险，且拿不到「哪个 SP 带来哪单」的官方明细。
- **C. Creator Connections**：Amazon 代付、24h、无 API，适合品牌自己跑，不适合平台级结算。

## 最小验证闭环

一个 Brand Registry 品牌 + 一个 ASIN + 10 个达人 + 14 天：跑通「tag → Attribution report → 佣金计算 → 结算」后再谈平台化。

## 来源

- Amazon Attribution API 3.0 OpenAPI：<https://dtrnk0o2zy01c.cloudfront.net/openapi/en-us/dest/AmazonAttribution_prod_3p.json>
- Attribution 指南：<https://advertising.amazon.com/API/docs/en-us/guides/amazon-attribution/overview>
- SP-API：<https://developer-docs.amazon.com/sp-api/>
- Creators API：<https://affiliate-program.amazon.com/creatorsapi/docs/en-us/onboarding>
- PA-API 5 废弃说明：<https://affiliate-program.amazon.com/creatorsapi/docs/en-us/paapiv5-deprecation>
- Creator Connections 归因 24h：<https://advertising.amazon.com/help/GPARAL6JVGFEJKG2>
- Brand Referral Bonus：<https://sell.amazon.com/blog/brand-referral-bonus>
