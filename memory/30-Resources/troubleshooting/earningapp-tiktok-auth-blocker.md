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

## 备注

- 2026-12-07 验证：`/api/v1/earningai2/me` 已部署（401 而不是 404），但只认自己的会话。
- 实体机安装另见：`leo的iPhone 😉` / `象` 在 `devicectl` 里都是 unavailable；`devicectl install` 报 CoreDeviceError 4016，需要插线、解锁、信任、开开发者模式。
