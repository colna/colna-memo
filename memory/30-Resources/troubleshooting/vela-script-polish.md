---
title: Vela 脚本润色长文截断与结构保护
date: 2026-12-25
tags: [vela, aichat, llm, troubleshooting]
---

# Vela 脚本润色长文截断与结构保护

- 现象：润色后脚本可能只剩开头、编号消失或凭空多出称呼。将输入上限提高至 24,000 字符之后，aichat 的输出仍最多 4096 token。通用直播 system 还要求去掉标题和编号。
- 修法：润色独立 system，按原文位置分批，保留空白并对 JSON 数组逐行检查。超长行重新拼合后再检查，避免把数量与单位切开导致漏检。前端上传新稿清空模板来源，改稿和关闭时取消旧请求。
- 回归：Vela `cargo test -p vela-server ai::polish`，覆盖 20,000 字、问答互换、批次不全和跨界单位。用 `pnpm exec vitest run scripts/script-polish.test.ts` 复核模板和取消信号。规则不能完全判定同义改写，仍需核对商品与活动条件。
