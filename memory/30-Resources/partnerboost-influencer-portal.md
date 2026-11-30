---
title: PartnerBoost 达人端（Influencer Portal）功能与使用流程
date: 2026-11-30
tags: partnerboost, influencer, affiliate, reverse-engineering
---

# PartnerBoost 达人端（Influencer Portal）功能与使用流程

**背景**：在已登录的 Influencer 账号里逆查 `app.partnerboost.com/partner/*`，梳理达人端的功能地图、使用流程和后端接口。只读操作，没有提交申请、绑定支付或提现。

## 账号现状

- 新注册的 partner 账号，只有一个 primary 网站频道，状态 `Pending`。
- 首页 `/partner/dashboard` 空白；接口 `dashboard_basic` 返回 `"Channel none valid"`，说明是**服务端按频道状态做准入**，不是前端渲染问题。
- 侧边栏只显示 Home 和 Settings；频道未通过前，Brands / Campaign / Links / Payments 等模块不出现。
- 站点 HTML 里没有 `partnerboostverifycode` meta 标签，所以频道一直停在 Pending。要先在 `<head>` 加验证标签，再点 Verify。

## 信息架构（来自 `/i18n.php` 的 NAV_TYPE，共 10,210 条文案）

| 一级 | 二级 |
|---|---|
| Dashboard | 昨日/周/月点击、销售额、转化率、预估/已付佣金、最近交易 |
| Brands | Featured Brands、Find New Brands、My Brands、Invites |
| Campaign | Overview、Available For Proposal、Pending Proposal、In Progress、Completed |
| Reports | Performance、Transactions、Amazon Reports |
| Links | Banners、Text/Emails、Coupons、Products、Brand Datafeeds、Amazon Product Link、Amazon Product List、Amazon Commission Changes |
| Tools | API（Transaction / Click Report / Monetization / Commission Validation / Commission Details / Datafeed / Coupon / Payment Summary / Payment Detail）、Global Postback、Link Generator、Broken Links |
| Payments | Summary、Details、Transaction Inquiries |
| Settings | Basic Info、Company Info、Channel、Payment Method、Payment Password |
| Amazon Offers | Amazon Products、AI+、Hot |
| 其他 | Browser Extension、Multi-Network Manager |

## 使用流程

1. **完善资料**：头像、Bio、语言、目标地区、姓名/展示名、性别、生日、所在地、Media Kit（≤10MB）、Auto-Reply。
2. **Company Info**：公司名、法律实体类型、所在地。
3. **加频道**：Website / Social Media / App。网站要加 `partnerboostverifycode` meta 标签验证所有权；审批通过后 URL 不可改。
4. **收款设置**：PayPal 或 Bank wire；设置 6 位字母+数字的 Payment Password。
5. **找品牌**：Featured / Find New / My Brands / Invites；可按品牌名、campaign、关键词搜索。
6. **申请 campaign**：选频道、填期望佣金率、写 1000 字以内的申请理由、同意 Program Agreement；支持勾选多个品牌批量申请。
7. **拿到合作**：状态从 Pending Proposal → In Progress；通过后点 “Get Link and Start Earning!” 取跟踪链接。
8. **发内容**：按任务要求（平台、内容形式、数量、review/post 截止时间、hashtag、caption）发布，回填帖子链接，等品牌审核。
9. **看数据与结算**：Performance / Transactions / Payments；佣金在每月 10 日和 20 日支付，按品牌的支付币种结算。

## 关键机制

- **Channel 是准入门槛**：没有有效频道，dashboard 和 campaign 全部不可用；频道还分 primary，审批后 URL 锁定。
- **Campaign 合作模型**：CPS（百分比）、Flat Fee、Gift Card、Free Product；支持 Coupon Attribution 和自定义 coupon。
- **Creator Boost**：亚马逊 Associates CPS 已退役，升级为 Creator Boost（仅美国）。品牌在 Tools > Commission Rules 配置增量佣金，叠加在 Creator Connections 基础佣金之上；品牌每月 20 日前要上传交易报告，逾期 10 天会暂停 Creator Boost、下架商品。
- **支付**：每月 10/20 日两次；PayPal / Bank wire；提现要 Payment Password。
- **防作弊**：频道域名冲突校验、TM+ 竞价违规会导致 campaign 被禁用、审批后 URL 不可改。

## 技术侧观察

- 前端是 Vue 2 + Ant Design Vue（`data-v-*`、`ant-*`），后端是传统 PHP 接口。
- 主要接口：
  - `GET /api_admin.php?a=channel_list` → 频道列表、verify_list、can_add、is_tm_bidding
  - `GET /api_admin.php?a=dashboard_performance&startdate=&enddate=&site_id=` → clicks / sales / amount / comm
  - `GET /api_admin.php?a=dashboard_basic` → 无有效频道时返回 `Channel none valid`
  - `GET /a/payments/payments_summary?payment_currency=USD` → available / progress / paid / pending / declined + 月度明细
  - `GET /a/amazon_datafeed/active_events` → 当前 Amazon 活动（如 Black Friday）
  - `GET /i18n.php?lang=en` → 10,210 条前端文案
- 请求头：`Authorization`、`current-user-id`、`Running-Mode: partner`、`Lang`；登录态在 cookie 里。
- CDN：Tencent EdgeOne；有 CSP/NEL 上报。
- 页面准入在服务端：`dashboard_basic` 直接返回频道无效，前端只负责渲染空白。

## 限制

- 频道未验证，无法看到 Brands / Campaign / Links / Payments 的真实页面，只能从 i18n 和接口推断。
- 没有点 Submit / Apply / Add Payment，未验证这些写操作。
- 站点是 SPA，部分页面在直接导航时会短暂空白，需要等前端渲染。
