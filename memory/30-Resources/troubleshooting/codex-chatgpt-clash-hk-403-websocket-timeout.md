---
title: Codex/ChatGPT 经 Clash 报 workspace routing discovery failed / request_timeout
date: 2026-12-27
tags: [troubleshooting, codex, clash, chatgpt, orca]
---

# Codex/ChatGPT 经 Clash 报 `workspace routing discovery failed` / `request_timeout`

## 现象

- 2026-12-27 Prompt 工程（codex，model=gpt-6.3-astra）每次 turn 秒失败：`workspace routing discovery failed`（`~/.codex/sessions/.../*.jsonl` 的 task_complete.error）。
- 换节点后变成 `codex_core::responses_retry ... error_kind="request_timeout"` 连续重试。
- Orca 侧表现为 `Side chat failed: ... A turn ... failed and will not auto-retry`。
- 用量并未用尽（quota 正常，不是限额问题）。

## 根因（两层）

1. **Clash Verge 处于 global 模式，GLOBAL 选的是「🇭🇰香港家宽专线」**：ChatGPT 对香港出口返回 Cloudflare 403（`chatgpt.com/backend-api/codex/models` 403，cf-ray `-HKG`，IP `124.244.210.112`；~/.codex/logs_2.sqlite 与 sessions 日志可证）。→ `workspace routing discovery failed`。
2. **Codex 的 Responses WebSocket 不走 macOS 系统代理**：`codex doctor` 显示 `respect system proxy: disabled`，HTTPS reachability 通过但 `Responses WebSocket timed out`；Clash 没开 TUN（tun.enable=false）时 WS 无法连通 → `request_timeout`。

## 修法

1. Clash GLOBAL 换美国节点（非港/台等 ChatGPT 限制区）：
   `curl --unix-socket /tmp/verge/verge-mihomo.sock -X PUT -H 'Authorization: Bearer set-your-secret' -H 'Content-Type: application/json' -d '{"name":"🇺🇸美国ai解锁-0.1倍率"}' http://localhost/proxies/GLOBAL`
   （本次最终设为 `🇺🇸美国ai解锁-0.1倍率`）
2. `~/.codex/config.toml` 加：
   ```toml
   [features]
   respect_system_proxy = true
   ```
   备份：`~/.codex/config.toml.bak-20261227-respect-proxy`。

## 验证

- `codex doctor --network-only`：`websocket connected (HTTP 101 Switching Protocols)`、reachability 通过。
- `codex exec --skip-git-repo-check 'Reply with exactly: OK'` 6.7s 返回 `OK`。
- Prompt 工程 11:19 那条 handoff 重跑成功（11:23 task_complete 无 error）。
- 注意：技术架构师也是 codex，共用同一 fix；若 Clash 再切回香港节点，会复发 403。
