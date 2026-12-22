---
title: Orca Bot 多角色团队（Master / Scheduler / 开发流水线 / 视频流水线）
date: 2026-12-22
tags: [project, orca, bots, agents, orchestration]
---

# Orca Bot 团队

2026-12-22 在 Orca 桌面端（`/Applications/Orca.app` v1.4.318，CLI `/opt/homebrew/bin/orca`）里搭了 15 个 Bot 的虚拟公司；工作区目录设为 `/Users/colna/WORK`、关闭 Folder per project。

## Bot 清单（`~/.orca/bots/<folder>/`）

| 角色 | 目录 | 职责 |
|---|---|---|
| Master Bot | `master-bot` | 总入口/路由：app 开发交 `Scheduler`、视频交 `视频生成 Scheduler`、单环需求直派；全部 MCP + 全部 skill |
| Scheduler | `scheduler` | app 开发流水线：产品 → 技术架构师 / UI / 测试（并行）→ 开发 → Code Reviewer → 测试回归 → 交付；打回闭环 |
| 产品 / 技术架构师 / UI 设计师 / 测试 / 开发 / Code Reviewer | `bot-4` / `bot` / `ui` / `bot-3` / `bot-2` / `code-reviewer` | 对应角色；另手/评审允许改码，其余只读输出；Code Reviewer 双模型交叉审 |
| 视频生成 Scheduler | `scheduler-2` | 视频流水线：素材采集 → 素材分析 → Prompt 工程 → 生成执行 → 后期制作 → 视频验收 → 交付；验收不通过按缺陷归属打回 |
| 素材采集 / 素材分析 / Prompt 工程 / 生成执行 / 后期制作 / 视频验收 | `bot-5` / `bot-6` / `prompt` / `bot-7` / `bot-8` / `bot-9` | 抖音/TikTok 原片 → 换脸换装成片 |

- 全部 Bot 统一 `agent=opencode2`、`model=lumosolo_deepseek/deepseek-flash`、`effort=xhigh`；Code Reviewer 另配 OpenCode 子代理 `~/.config/opencode/agents/glm-reviewer.md`（`lumosolo_glm/glm-5.3#xhigh`，只读）做 GLM 交叉复审。
- 每个 Bot 有 `SOUL.md`（职责/调度关系/流水线/handoff 模板/colna-memo 规则/可用 skills）与 `MEMORY.md` + `memory/colna-memo.md`。
- 规则：全部 Bot 完成任务/阶段/修复闭环（含失败/阻塞）必须 `orca orchestration send --to 'bot:Master Bot' --type handoff --chat new` 汇报；Master Bot 汇总向用户汇报。
- 按角色分配 skills（97 个 skill 至少分配到 1 个 Bot，全部软链 `~/.orca/bots/<folder>/skills/<name>` → `/Users/colna/agent/skills/<name>`；Master Bot 拷贝全部 100 个真实目录）。
- 开发流水线用 `orca orchestration run-create / task-create --deps / worker-start / task-update`；handoff 用 `send --type handoff --chat new --subject ... --body-file ...`，question/reply；不轮询 check/status。

## Master Bot 接入

- MCP（自有工具）：colna-memo（`colna --root /Users/colna/WORK/colna-memo mcp`）、rea、crun、hindsight-kb（`http://localhost:8888/mcp/kb/colna-memo/`）；browse 继承 OpenCode 全局。
- Skills：`/Users/colna/agent/skills` 全部复制（Orca 只扫真实目录，软链句柄不识别）。

## 流水线产物落点

- app 流水线：`~/.orca/bots/scheduler/work/<task>/`（PRD/UI/技术方案/测试用例/CR/回归/交付）；证据 `~/.orca/bots/<folder>/evidence/`。
- 视频流水线：`~/Movies/douyin-video/pre/<slug>/`（`refs/`、`prompts/`、`out/`、`check/`、`analysis.md`、`manifest.md`）。
