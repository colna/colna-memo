---
title: EarningAPP · Amazon 平台角色与 API 申请结论
date: 2026-12-01
tags: earningapp, amazon, ads-api, sp-api, partnerboost, moras, 结论
---

# EarningAPP · Amazon 平台角色与 API 申请结论

- 日期：2026-12-01（Asia/Shanghai）
- 主体：2creator.ai Inc.（fka: SitIn AI Inc，Delaware，US）
- 产品：EarningAPP（Instagram 达人 + Amazon 品牌，AI 内容 + CPS）
- 当前状态：旧 Developer / LWA / Ads API 均属 AI Fantasy，已停用或待撤回；2creator 的 Developer / LWA / SPP / Ads API 尚未开始；Meta / Instagram 未开始。
- 主体变更：AI Fantasy, Inc. 不再使用；旧 Ads API 申请需撤回，Developer / LWA 停用；SP-API / Ads API 全部用 2creator.ai Inc.（fka: SitIn AI Inc）重新注册，不复用旧凭证。

## 1. 核心结论

- 亚马逊没有「平台」这个官方角色。PartnerBoost / Moras 都是站在亚马逊生态外面的聚合层。
- 平台侧真正需要的官方身份只有两个：**Developer**（技术/API）和**品牌授权**（数据/归因）；Ads Partner / SPN 是背书，不是权限。
- 两条产品线：
  - **PartnerBoost 型**：Amazon 原生品牌–达人 campaign + 归因 + 结算。
  - **Moras 型**：TikTok/Instagram 内容 + Amazon 成交；AI 内容产能 + CPS 分成。
- 两者约 70% 底座重合：品牌、达人、活动、tag、归因、账本、结算；差异在渠道和内容生产。
- 我们的选择：**Instagram 内容 + Amazon 成交 + 品牌 CPS + Attribution**。
- API 优先级：**Ads API（Attribution）> SP-API（订单/财务）> Creators API（商品）> Ads Partner / SPN（背书）**。
- 广告主 ≠ 卖家；同一个主体可以同时是两者，但 API 授权是两条线。
- 店铺 = Seller；店铺绑定的 Ads 账户 = Advertiser；Attribution 需要 **Brand Registry + 商标**。

## 2. 官方合同角色（13 个）

| 类别 | 角色 |
|---|---|
| 交易 | Seller、Vendor、Advertiser、Amazon Pay Merchant |
| 内容/联盟 | Associate、Influencer、Creator Connections 参与者 |
| 服务 | SPN Provider、Ads Partner |
| 技术 | Developer |
| 履约/线下 | Amazon Flex、DSP、Amazon Hub / Locker 合作点 |

Brand Registry、Vine、Amazon Live、Renewed、Handmade、Custom、KDP、Appstore、APS、BRB、Amazon Business 是**官方计划/身份**，不是独立合同角色。

## 3. 申请状态

| 项目 | 状态 | 备注 |
|---|---|---|
| Developer 账号 | ⛔ 停用 | 旧账号 AI Fantasy, Inc.；新开 2creator.ai Inc. 的 Developer 账号 |
| LWA Security Profile | ⛔ 停用 | 旧 `EarningAPP` 在 AI Fantasy 下；新开 2creator 的 LWA，不复用 Client ID/Secret |
| Ads API | ⚠️ 需撤回 | 旧申请主体 AI Fantasy；先撤回，再用 2creator 重新申请，不要重复提交 |
| SPP | ❌ 未注册 | 用 2creator.ai Inc. 的公司信息新注册 |
| SP-API | ❌ 未建应用 | 用 2creator SPP + 卖家授权 |
| Meta / Instagram | ❌ 未开始 | App Review 2–6 周，最长的一条 |
| 店铺 | ❌ 未开 | 建议 2creator.ai Inc. 美国站 Professional |
| Brand Registry | ❌ 未做 | 需商标；Attribution 硬前提 |
| Creators API | ❌ 未做 | 需 Associates 3 笔合格销售 |

## 4. 关键决策与理由

### 4.1 统一主体

用 **2creator.ai Inc.（fka: SitIn AI Inc）** 同时做 Developer、Seller、Advertiser、Brand Registry，材料最一致，后面授权最顺。除非要隔离店铺风险，否则不另设 LLC。

### 4.2 Ads API 为什么是 P0

只有 Attribution 能回答「哪个达人、哪条内容带来了哪笔成交」：

- 按品牌/达人/内容生成 tag，把 `creative_id` 设成 `creator_id_content_id`；
- 14 天 last-click；
- tag 级聚合，无订单号；
- 品牌必须单独授权，平台不能跨广告主混用。

没有 Ads API，CPS 就无法计算，品牌也无法验证 ROI。

### 4.3 SP-API 为什么是 P1

Attribution 只有聚合销售额，不处理退款、取消、佣金、FBA 费用。SP-API 用来：

- 拉订单、财务事件、结算、退货报表；
- 用真实费用和退款校准 Attribution；
- 计算净佣金，避免多付/坏账。

SPP 注册 + 视频验证周期长，所以业务优先级是 P1，启动时间要跟 Ads API 并行。

### 4.4 Creators API 为什么是 P2

只给商品、变体、图片、价格；不给订单、佣金、归因。MVP 可以用品牌 feed 或 SP-API 商品接口替代；而且需要被正式接受的 Associates 账号 + 3 笔合格销售，是瓶颈。

### 4.5 Ads Partner / SPN 为什么是 P3

- Ads Partner 是广告代理/工具商目录，不给 Ads API 数据权限；
- SPN 是卖家服务商目录，不给 SP-API 权限；
- 两者都是获客/背书，不影响 MVP 跑通。

### 4.6 店铺作为第一个广告主

先开 2creator.ai Inc. 美国站 Professional 卖家账户，上 1 个测试 ASIN，开 Ads 账户，作为 Ads API 的第一个 advertiser，解决「没有广告主」的冷启动。

## 5. 关键限制

| 限制 | 影响 |
|---|---|
| Attribution 需 Brand Registry + 商标 | 没有商标做不了 14 天归因，只能先用 Associates 24 小时 |
| Attribution 是 tag 级、无订单号 | 结算要留 holdback，用 SP-API 对账 |
| Amazon 没有达人内容发布 API | Storefront / 视频 / Live 只能达人手动发 |
| Creator Connections 无公开 API | 不能平台化接品牌 campaign |
| Associates 链接无公开生成 API | 链接手动或自建跳转 |
| 无跨品牌订单/用户级归因 | 只能 tag 级聚合 + 自建账本 |
| 一个站点一个卖家账户 | 已有店铺不要重复开 |
| Individual 计划不能申请 SP-API 私有应用 | 必须 Professional |

## 6. 下一步

0. 撤回 AI Fantasy 的旧 Ads API 申请；停用旧 Developer / LWA。
1. 用 2creator.ai Inc. 新开 Amazon 账号 + Developer 账号 + 新 LWA（新 Client ID/Secret）。
2. 用 2creator.ai Inc. 开美国站 Professional 卖家账户，上 1 个测试 ASIN。
3. 用这个卖家账户开 Amazon Ads，作为第一个 advertiser。
4. 办商标 + Brand Registry（Attribution 前提）。
5. SPP 注册（2creator）→ SP-API 私有应用（自授权）→ 订单/财务/报表。
6. 用 2creator + 新 LWA 重新提交 Ads API。
7. Meta App + Instagram 权限 + App Review（并行，最长）。
8. 找 1 个品牌 / 1 个 ASIN / 10 个达人 / 14 天 pilot。
9. 把 LWA Return URL 改成专用回调路径，例如 `https://app.earnx7.com/oauth/amazon/callback`。

## 7. 相关文档

- [路线 B：平台聚合素人方案](earningapp-route-b-platform.md)
- [亚马逊官方合同角色（13 个）](https://presence.feishu.cn/wiki/CgPAwU32YiHj7bkdNd5cVbyHnZf)
- [Amazon SPP 与 SP-API 申请材料清单](https://presence.feishu.cn/wiki/WKrgwtBjKi6dySkHinLcm1vbnWe)
- [Amazon Ads API 申请流程与材料清单](https://presence.feishu.cn/wiki/O7FbwXfiuijYBOkS2dncqEWPnFg)
- [亚马逊开店流程与资料清单](https://presence.feishu.cn/wiki/K713wagwyiyIE9kOfeAc4Dv4nYe)

## 8. 待确认

- 店铺主体是否改为香港公司？2026-12-02 开店文档已按香港公司改写，与 4.1「统一主体 2creator.ai Inc.」冲突；若确定，需同步第 3 节店铺状态、4.6 和下一步第 2 步。
- 旧 Ads API 申请是否已撤回/取消？撤回前不要提交新申请。
- 2creator.ai Inc. 的 EIN、银行账户、W-9、网站、隐私政策是否齐备？
- 2creator.ai Inc. 是否已有美国站卖家账户；如有，不要重复开。
- 新 LWA 的 Return URL 是否改为专用回调路径。
- 商标状态与持有人。
- Meta App 是否已创建。
- 渠道范围：当前只确认 Instagram，TikTok 是否同期做。

## 9. 一句话

**Ads API 决定「哪条内容值得付钱」，SP-API 决定「到底该付多少钱」；店铺负责卖，Ads 账户负责投，Brand Registry 负责归因资格。**
