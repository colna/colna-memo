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

## 2026-12-28 复发两种形态（节点/系统代理被改）

- **形态 1：macOS 系统代理被关**（Clash Verge 还在跑、`enable_system_proxy: false`，`scutil --proxy` 全 0）→ codex `respect_system_proxy=true` 读到 direct 直连被墙：`codex doctor` 报 `system proxy direct`、websocket timeout、reachability ✗。
  - 修：`networksetup -setwebproxy / -setsecurewebproxy / -setsocksfirewallproxy 'Wi-Fi' 127.0.0.1 7897` + bypass `localhost,127.0.0.1,*.local,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12`；或在 Clash Verge 打开「系统代理」开关（否则重启/点 Clash 会再关）。
  - 验证：`codex doctor --network-only` websocket connected(101)、`codex exec ... OK` 8.4s。
- **形态 2：rule 模式下所选节点失效被路由到 HK** → `403 ... cf-ray: ...-HKG`；额度正常（primary 49%/secondary 8%/rate_limit_reached_type null），不是额度问题。
  - `一分机场` 组的 `🇺🇸美国ai解锁-0.1倍率` delay Timeout → 切到 `🇺🇸美国ai解锁`（169ms）；`curl -x http://127.0.0.1:7897 https://chatgpt.com/backend-api/codex/models` 返回 401 即出口可达、IP 非 HK。
  - 节点会时不时失效：稳一点用 Clash 的「自动选择」或切回 GLOBAL 美国节点；排查先看 `codex doctor` 的 proxy/出口、再查额度（`~/.codex/...` 状态或错误里的 rate_limit 字段）。

## 2026-12-30 lumosolo DeepSeek (`nacn.presence0.com`) 代理路由故障

- 现象：OpenCode `opencode2 run --model lumosolo_deepseek/deepseek-flash` 报 `provider.transport / ECONNRESET`（模型可发现、不是配置/密钥失效）。`HTTPS_PROXY=http://127.0.0.1:7897` 时 `curl https://nacn.presence0.com/v1/models` TLS 握手 ~5s 失败；`curl --noproxy '*'` 立即 401（可达）。无代理跑 `opencode2 run --standalone --archived` 返回 ok。
- 修：Clash Verge 订阅 `一分机场` 规则增强文件 `profiles/roQw25BAlR5C.yaml` 加 prepend `DOMAIN,nacn.presence0.com,DIRECT`，GUI「订阅 → 重新激活订阅」生效（运行时 `/rules` 首条该域名 DIRECT）；验证带代理 `opencode2 run --standalone` 返回 ok，`curl -x 7897 nacn.presence0.com/v1/models` 立即 401，`api.openai.com` 仍走代理 401（未改 GPT 路由）。
