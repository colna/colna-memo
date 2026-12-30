---
title: OpenCode 共享服务中 Astra OAuth 刷新报 403
date: 2026-12-30
tags: [troubleshooting, opencode, oauth, proxy]
---

# OpenCode 共享服务中 Astra OAuth 刷新报 403

- **现象**：`opencode run -m openai/gpt-6.3-astra` 报 `Integration.Authorization: Request failed: 403`。本次日志显示发生在 `Credential.refresh`，需要区分凭据刷新、模型请求和后台服务连接三种故障。
- **定位**：仅核对刷新成功/失败时间和代理变量是否存在，不输出凭据、完整服务配置或日志。显式使用本机可用代理运行 `opencode run --standalone --archived -m openai/gpt-6.3-astra '只回复 OK'` 后，日志出现 `credential updated`。终端的环境变量和共享服务的持久环境可能不同。
- **处理**：确认本机代理可用后，用 `opencode service set env HTTPS_PROXY http://127.0.0.1:7897` 设置共享服务代理（地址按本机实际配置）。操作可能重启共享服务，影响其他会话和其他模型。已配置时不要反复设置。
- **验收**：`opencode api get /api/info` 检查服务；再用不带 `--standalone` 的 `opencode run --archived -m openai/gpt-6.3-astra '只回复 OK'` 确认退出码和内容。一次成功只能证明当前能用；要验证长期修复需观察下次自动刷新。其他渠道若因代理失败，按域名检查分流。
