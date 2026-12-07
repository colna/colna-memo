---
title: EarningAPP 真实 TikTok 授权被 earningai2 会话挡住
date: 2026-12-07
tags: [earningapp, tiktok, oauth, backend, auth]
---

# EarningAPP 真实 TikTok 授权被 earningai2 会话挡住

## 现象

想把 workspace 里的「Connect demo account」换成真实 TikTok Shop 授权，按 `earningai-demo/CLIENT-INTEGRATION.md` 的 live 合同调用：

```http
POST https://app-test.earnx7.com/api/v1/earningai2/creators/authorize
Authorization: Bearer <EarningAPP accessToken>
{"scopes":["creator.video.write","creator.showcase.write","creator.affiliate_collaboration.read"]}
```

结果：

- 不带 token → 401 `UNAUTHENTICATED`
- 带 EarningAPP 登录 token → 401 `SESSION_REVOKED`

用全新 `providerUserId` 立刻登录再调用也一样，不是 token 过期或 session 被挤掉。

## 根因

`earningai2` 是独立的会话体系，EarningAPP 的 JWT（`aud: earning-app`）不被它接受。真实 TikTok OAuth 还依赖 `earningai2` 的 `/creators/authorize` 返回 `authorizationUrl`，所以客户端单独改 UI 解决不了。

## 可选方案

1. 后端让 `earningai2` 接受 EarningAPP 的 Bearer token（或做网关映射）。
2. 在 EarningAPP 后端新增 TikTok 授权端点：`POST /api/v1/tiktok/authorize` 返回 authorizationUrl，`GET .../callback` 绑定后回跳；客户端用 WebView 打开并拦截回调。
3. 若必须直接用 `earningai2`：App 内要额外登录 EarningAI2 账号（独立 email/password），不推荐。

## 2026-12-07 后续：已切换客户端到 earningai2

Flutter 端已改成：

- 主登录改为 `POST /api/v1/earningai2/auth/login`（email/password），token 存 `earningai.access_token`；不再用 EarningAPP 的 Apple/provider 登录。
- `GET /me` 恢复 user + creator；Connect TikTok 走真实 `POST /creators/authorize`，返回 `authorizationUrl` 后用 WebView 打开，回调后重新 `/me`。
- 旧的 demo 连接、「Connect demo account」、Wallet 入口已从 workspace 移除。

剩下的是账号：EarningAI 账号由团队开通/内部接口预创建，`ALLOW_REGISTRATION` 关闭时不能自助注册。

## 2026-12-07 进一步：TikTok 接口返回的真实原因

用桌面 Chrome 打开授权 URL 后抓 `shop.tiktok.com` 的接口：

```text
GET /api/auth/creator/app?app_key=6m09vig6qbabi
→ 200 {"code":36003010,"message":"Your are not register in any region",
       "data":{"app_name":"EarningAI","company_name":"AI Fantasy, Inc. ",
               "redirect_url":"https://app-test.earnx7.com/api/v1/earningai2/callback/ttshop"}}

GET /api/auth/creator?app_key=6m09vig6qbabi
→ 200 {"code":36004005,"message":"can not find related auth record"}
```

`/api/auth/app/scopes` 正常返回 3 个权限（Showcase 管理、Affiliate Collaboration 读取、Content Posting），说明 **app_key、scopes、回调地址都没问题**。

- 桌面 Chrome 已登录 TikTok，页面因此显示「No permission — You haven't enrolled as a TikTok Shop creator yet」；
- App 的 WKWebView 没有 TikTok 登录态，`/api/auth/creator/app` 拿不到 creator 数据，页面退化成「No data retrieved — This app does not support data access through APIs」。

结论：不是 state 随机性、不是 app_key、不是 Flutter；是 **TikTok 账号没有 TikTok Shop Creator 入驻**，且 **WebView 没有 TikTok 会话**。

## 备注

- 2026-12-07 验证：`/api/v1/earningai2/me` 已部署（401 而不是 404），但只认自己的会话。
- 实体机：用户后来插上的是一台 **iPhone X（iPhone10,3，ECID 6277734796118074）**，`devicectl` 显示 `Pairing State: unsupported`、无 OS/名称、DDI 不可用，`devicectl install` 报 CoreDeviceError 4016/1014。iPhone X 最高 iOS 16.7，Xcode 27 的设备开发支持已不覆盖它。
- 签名：项目 `DEVELOPMENT_TEAM = 39CFYH6W55`，本机唯一有效开发证书是 `Apple Development: richardzhang1999@163.com`（team `PD2XGB735Y`）；`flutter build ios --debug` 报 couldn't code sign。需要换 team/重新登录对应 Apple ID，或改用 `PD2XGB735Y` + 新 bundle id。
- `leo的iPhone 😉`（iPhone 13）和 `象`（iPhone 17 Pro）在 `devicectl` 里仍是 unavailable（需插线/解锁/信任/开发者模式）。
