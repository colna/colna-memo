---
title: EarningAPP · 东南亚市场准入框架（主体与资质）
date: 2026-12-03
tags: earningapp, 东南亚, 出海, 主体, 资质, 合规, 调研
---

# EarningAPP · 东南亚市场准入框架

- 日期：2026-12-03（Asia/Shanghai）
- 主体：2creator.ai Inc.（Delaware）
- 业务：IG 达人 + Amazon 品牌 + AI 内容 + CPS
- 状态：调研框架，未做最终市场选择；具体注册/牌照/税率需当地律师与会计师复核。

## 1. 核心结论

「做东南亚」分三种打法，主体和资质完全不同：

| 打法 | 做什么 | 主体 | 关键资质 |
|---|---|---|---|
| A. 达人出海 | 招 SEA 达人，给 Amazon 美国站/新加坡站品牌带货 | 2creator.ai Inc. 即可 | 无当地公司；达人合同、税、payout、KYC、广告披露 |
| B. 本地电商 CPS | 接本地 Shopee/Lazada/TikTok Shop 品牌，本地成交本地结算 | 当地主体或本地 partner | 外资准入、电商平台注册、支付牌照 |
| C. 卖 SaaS/代运营 | 把 EarningAPP 卖给 SEA 品牌/卖家 | 建议新加坡 Pte Ltd | 一般无需牌照；代收代付走持牌通道 |

## 2. Amazon 硬约束

- Amazon 在东南亚只有新加坡站（amazon.sg）；印尼、泰国、越南、菲律宾、马来没有本地 Amazon 站点。
- Amazon Attribution 按站点和品牌授权，覆盖市场以官方列表为准；没有本地站点就没有本地归因。
- 新加坡站是否开放 Attribution，公开资料有版本差异，需向 Amazon 确认。
- Brand Registry 按站点商标：美国站要美国商标，新加坡站要新加坡商标（或 Madrid 指定）。
- Amazon Ads Partner Network 是全球性背书，不按国家；SEA 扩张不改变提审材料。

## 3. 模式 A：不用当地主体，但要补四件事

1. **合同/税务**：独立承包人合同，写明自负所得税；用 Deel/Remote/Wise/Payoneer 发钱，不形成资金池。
2. **收款**：PayPal/Wise/Payoneer 或本地钱包（GCash、GoPay、DANA、TrueMoney、ShopeePay）；批量代付用持牌 payout 伙伴。
3. **数据合规**：KYC 收集身份证/护照，触发新加坡 PDPA、马来 PDPA、印尼 PDP Law、泰国 PDPA、菲律宾 DPA、越南 Decree 13；隐私政策分国附录，数据最小化。
4. **广告披露**：达人披露广告/佣金关系；美妆/食品/保健过当地 BPOM/FDA；AI 内容按 Meta/TikTok 规则打标。

## 4. 模式 B：逐国门槛

| 国家 | 主体 | 关键点 |
|---|---|---|
| 新加坡 | Pte Ltd | 100% 外资；广告营销无需牌照；代收代付需 MAS PSA 或 Stripe/Airwallex 等持牌通道；需 1 名常住董事 |
| 马来西亚 | Sdn Bhd | 广告 100% 外资；SSM 注册；数字服务 SST |
| 泰国 | Thai Co., Ltd. | 广告属 FBA List 3，外资原则上 ≤49%，要 FBL 才能控股；最大坑 |
| 印尼 | PT PMA | 广告可 100% 外资；实缴 IDR 2.5B、投资计划 >IDR 10B/KBLI（BKPM 5/2025）；电商有本地化/准入规则 |
| 越南 | 本地公司 | 2026-07-01 新《电子商务法》：外国 intermediary platform 有下单功能必须在越设实体、向 MOIT 注册、缴 VND 20B 保证金；广告服务可 100% 外资 |
| 菲律宾 | 本地公司 | 广告 100% 外资；零售有最低实缴资本；电商需 SEC/DTI/BIR 注册 |

共性红线：平台代收品牌佣金再分给达人，可能构成支付/汇款业务。不要自己碰资金池，用 Stripe Connect / Airwallex / Xendit / 2C2P 做 split payout，平台只做账本和结算指令。

## 5. 如果客户是东南亚品牌

- 美国主体收 SEA 品牌的钱会被预扣服务税：印尼 20%、泰国 15%、越南 FCT 约 5% VAT + 5% CIT、菲律宾约 25%，具体看税收协定；品牌财务也更愿意和新加坡公司签。
- 建议架构：2creator.ai Inc. → 新加坡 Pte Ltd（SEA 区域总部）→ 各国本地 partner/子公司。
- 资金流：品牌 → 持牌支付/escrow → 达人；平台只收服务费/差价。
- 税务：新加坡 GST 9%（本地销售超 S$1M 注册）；印尼 PMSE、泰国 VAT 7%、马来 SST、菲律宾 12%、越南 FCT；跨境数字服务按客户所在国注册。

## 6. 建议顺序

1. 先跑 A：不改主体，补达人合同 + payout + 数据附录 + 披露模板；选菲律宾/马来做 10 个达人测试。
2. 有单量后，设新加坡 Pte Ltd 做区域签约/收款主体。
3. 只有当地品牌/团队/结算真正跑起来，才考虑泰国/印尼/越南本地实体；优先 partner 模式。

## 7. 待确认

- 目标是「SEA 达人带 Amazon 美国站」还是「SEA 本地 Shopee/TikTok Shop 品牌」。
- 是否已有 SEA 品牌客户/达人供给。
- 是否接受新加坡 Pte Ltd 的维持成本（注册 + 挂名董事 + 记账 + 审计豁免）。

## 8. 澄清：中国工厂/卖家 → 东南亚（2026-12-03）

用户澄清：服务中国工厂/卖家，把他们的产品卖到东南亚，沿用「达人内容 + CPS」模型。关键变化：

- 东南亚除新加坡外没有 Amazon 本地站，Amazon Attribution 用不上；成交平台变成 Shopee / Lazada / TikTok Shop，归因换成平台 affiliate 体系。
- 先定角色：**服务商**（不碰货权/资金池，推荐）vs **经销**（买断/代销，承担库存/合规/退货）vs **平台**（卖家上架 + 结算）。三者资质差一个量级。
- 服务商主体：2creator.ai Inc.（全球合同）+ 新加坡 Pte Ltd（SEA 区域总部、平台 partner、本地银行）+ 香港/内地主体（中国合同/发票/团队）+ 各国本地 partner（先合作，后 SPV）。
- 2creator 侧资质：营销/广告经营范围、TikTok TAP/TSP、Shopee Affiliate/AMS、Lazada Affiliate/Partner、PDPA/PDP Law/DPA/Decree 13、KYC/AML、达人合同、广告披露、持牌 payout。
- 中国卖家侧资质：营业执照/进出口权/海关备案/出口退税；产品认证（SNI/SIRIM/TISI/BPOM/NPRA/FDA/HSA/PS/ICC）；本地语言标签；商标；跨境店或本地店；进口商/IOR；VAT/GST/SST；售后。
- 归因：TikTok Shop Affiliate、Shopee Affiliate/AMS、Lazada Affiliate；专属链接/优惠码 + 平台报表；last-click/cookie；holdback 10–15%；不承诺订单级归因。
- 落地：0–30 天 1 国 + 1 品类 + 3–5 卖家 + 手动达人；30–90 天设新加坡公司 + 申请平台 partner + 接 payout；90 天后复制/本地 SPV。
- 待确认：服务商 vs 经销；先做哪些国家；品类（美妆/食品/3C/家居等，决定认证）。
