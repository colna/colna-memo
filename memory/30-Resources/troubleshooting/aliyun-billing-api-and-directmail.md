---
title: 阿里云 Model Studio 账单 API（ACS3 签名）+ DirectMail 发信踩坑
date: 2026-12-17
tags: troubleshooting, aliyun, billing, directmail, smtp, vela
---

# 阿里云 Model Studio 账单 API + DirectMail 发信

2026-12-17 给 Vela 内部看板接「阿里云官方账单/余额」、给控制台接邮箱验证码时实测。

## Model Studio 账单（百炼）

- 接口：
  - `GetBillingOverview`（按 `groupBy` 分组）— 模型费用按 model 分组的 `code` 是 `BASE_MODEL`；
  - `GetBillingTrend`（每日趋势）；
  - BSS `QueryAccountBalance`（账户余额）。
- 签名：ModelStudio 走 **ACS3-HMAC-SHA256**（ROA），BSS 走 **HMAC-SHA1**。
- **参数格式坑**：
  - `groupBy` 必须是 JSON 数组字符串 `[{"code":"BASE_MODEL"}]`，传 `MODEL` 报 `groupBy code illegal`。
  - `timePeriod` 必须是 JSON 字符串 `{"start":"YYYY-MM-DD","end":"YYYY-MM-DD"}`，且也要带 groupBy。
- 权限：RAM 用户需系统策略 `AliyunBSSReadOnlyAccess`（含 `bssapi:Query*`、`modelstudio:GetBilling*`）；授权后生效。
- **计费 T+1**：阿里云按量付费次日才出账。当天消耗不会立即反映在余额/趋势里（当天 trend 为空属正常）。
- 趋势响应取 `r.total.amount`，period 为 `yyyyMMdd`。

## DirectMail（邮箱验证码）

- 开通 DirectMail → 域名（如 `vela.makeup`）加 DKIM/SPF/DMARC/MX 记录 → 发信地址 `noreply@<domain>`（触发邮件）→ 设 SMTP 密码；`smtpdm.aliyun.com:465`。
- **投递查证**：控制台「发送详情」数据源是内部接口 `/directmail/operator/listStatisticsDetail.json`（需浏览器主账号会话）；Status=0 / SendOk / `250 Send Mail OK` 表示已交付对方 MX，收不到多半在对方垃圾箱（如 presence.email 指向飞书邮箱）。
- **邮件头缺 `Date` 和 `Message-ID` 容易被判垃圾/隔离** → 手写 SMTP 要补上。
- 验证码策略：6 位、10 分钟有效、60s 限频、24h 20 次、已注册邮箱拒绝。

## 2026-12-19 补充：为什么「有 token 消耗但阿里云余额没变」

- 不是计费 bug。阿里云百炼有**新人免费额度**：首次开通自动给每个模型约 100 万 Token、90 天有效，仅华北2（北京）生效（Vela 业务空间 `ws-l19u0hxxay0zreuq` 就在 cn-beijing）。12-18 约 371k token 在免费额度内 → 应付 0。
- 另外按量付费是「**预占 + 月结**」，次月初出最终账单；BSS `QueryBillOverview` 当天查不到扣费行、`QueryInstanceBill` 的「百聆语音模型」当日 0 条属正常。
- 核对方法：百炼控制台「免费额度」页看余量；BSS `QueryBillOverview` / `QueryInstanceBill` 按产品维度查不到就别当漏记，先看免费额度是否覆盖。
- 自己系统内的积分（`user_points.balance`）是另一套账，会实时扣；两者别混。
