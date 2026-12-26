---
title: OpenCode/Orca 多进程与 MCP 去重（pool 共享池 / colna 2026-07-28 / rea-mcp 包装）
date: 2026-12-26
tags: troubleshooting, opencode, orca, mcp, memory, pool, colna, rea
---

# OpenCode/Orca 多进程与 MCP 去重

2026-12-26 排查本机 Orca 常驻 opencode 会话导致 `opencode.exe serve` / MCP 子进程重复时的结论与修复。

## 现象与计数

- Orca 有 9 个常驻 opencode2 session，每个会话：`orca-provider-exec → opencode2 acp → opencode.exe serve` + MCP 子进程（colna×2、rea×2、browse×1）+ opencode-pty。
- 实测 `opencode.exe serve` 9 个（~1.4GB RSS）、colna mcp 19（~103MB）、rea mcp 18（node ~650MB）、browse 9。
- **根因**：`opencode.exe serve` 同时挂两个目录（Bot home + `/Users/colna/WORK/colna-memo`，因为 colna-memo 以 cwd 指定），MCP 按「目录 × server」各起一套 → 9 会话 × 2 = 18 colna / 18 rea。browse 走 session 内 pool 只 1 份。Master Bot 还有配置重复（全局 `~/.config/opencode/opencode.json` 顶层 + `bot-tools.json`），同一目录 colna/hindsight-kb 被连多次。
- 不是进程泄漏；9 个常驻会话本身是大头。

## opencode MCP `pool: true` 共享条件

- 只共享**讲 MCP 2026-07-28 协议**且配置了固定 `cwd` 的本地 server。
- **colna（Rust，`/Users/colna/WORK/colna-memo/src/mcp.rs`）原本是 legacy 2025-11-25**（`server/discover` 返回 -32601）→ opencode 报 `mcp pool ignored: older protocol`，每目录各起一份。
  - 已实现现代协议（commit `a242164a`，已 push main；`cargo test --release` 72 passed，含 4 个新单测）：
    - `server/discover` 返回 `supportedVersions: ["2026-07-28"]` + capabilities；
    - 带现代 `params._meta.io.modelcontextprotocol/protocolVersion` 的请求，结果补 `resultType: "complete"`、`ttlMs: 0`、`cacheScope: "private"`、`_meta.io.modelcontextprotocol/serverInfo`；
    - legacy `initialize` 路径保持不变。
  - 验证：`@modelcontextprotocol/client@2.4.0` pin 2026-07-28 connect / tools/list(13) / tools/call 通过；新会话 opencode 日志不再报 older protocol，两个目录共用 1 个 colna 子进程。
- **rea 反而已经支持 2026-07-28**（`server/discover` 返回 2026-07-28；先前「rea 旧协议」结论是错的，opencode 从没报过 rea older protocol）。资源优化改成包装脚本 `/Users/colna/bin/rea-mcp`：`REA_MCP_OUTPUT_SCHEMA_PROFILE=off` + `REA_MCP_INPUT_SCHEMA_PROFILE=compact`，Master Bot `bot-tools.json` 的 rea 指向它 → tools/list 载荷 3,159,806 B → 220,665 B（-93%），207 个工具仍可用，启动 ~1.5s。
- hindsight-kb / gitlab 是远程旧协议 server，pool 会忽略，改不了。
- pool 是**每进程内**跨目录共享，跨会话仍需各自一份连接。

## opencode.json 配置要点

- `~/.config/opencode/opencode.json` 的 `mcp` 统一成 `servers` 结构：移除全局 `rea`（仅 Master Bot `~/.orca/bots/master-bot/.orca/bot-tools.json` 保留 rea + gitlab）；`colna-memo` 加 `cwd: /Users/colna/WORK/colna-memo` + `pool: true`；hindsight-kb、browse 保留。
- **带 `enabled` 字段的旧式条目会丢 `pool`** → 用 `disabled: false` 或省略该字段。
- Orca `bot-tools.json` **不转发 `cwd` / `pool` / `environment`**（只认 command/args）；旧 opencode 会话需重启后生效。
- 清理过期 Bot 会话可减少常驻进程：关闭 >24h 旧聊天（含 home/self 的保留）；Slack/飞书会话会被 Orca 拒绝关闭（正常保护）。

## 附：v1/v2 旧会话清理后的 opencode.db 体积

- 见 `opencode-db-bloat.md` 「2026-12-26 更新」：3.55GB → 2.45GB（VACUUM）→ 1.58GB（删 30 天前 v1/v2 旧会话再 VACUUM）。
- 排查时误触发 `opencode serve --service` 要 kill 掉。

## 服务启动

- Docker Desktop 未运行 → `open -a Docker`；Hindsight 用 `~/.config/hindsight/start.sh` 起（容器 `hindsight`，镜像 `hindsight:local`，端口 8888/9999，`--restart unless-stopped`，约 28s 就绪，`/health` healthy，`/mcp/kb/colna-memo/` 200）。
