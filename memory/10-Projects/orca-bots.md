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

## 2026-12-23 视频流水线 SOP（v1.2）

- 真源：`~/Movies/douyin-video/SOP/video-gen-workflow-sop.md`（v1.2）+ `templates/`（角色卡、prompt-happywan/wan30/baimo、call.json/qa.csv/scope.json/plan.json/post.json/index.csv、示例填法）+ `tools/{frames.py,plan_check.py}`；指针 `~/.orca/bots/scheduler-2/work/README.md`。
- 四件套输入：角色卡（14 格资产卡 + `characters/<id>/card.md` + refs 6 脸/6 身材）+ 原视频 + 衣服商品链接 + 场景图（1–3 张，缺失先问，可沿用原片）。
- 流程：输入 → 白模（`wan-3-0-r2v-aliyun` 原生负面词，只传原片、不传任何图，1 条额度；W1–W6 全 PASS 才继续）→ 终片（默认 `happywan-r2v-aliyun`，参考视频=白模，6 脸+服装 2–4+场景 1–3，不传 negative，≤2 条）→ 后期配原声（`-frames:v N -af "apad,atrim=0:<len>"`，先补帧再超分）→ 验收 H1–H12。总生成 ≤3 条。
- 已登记角色卡：`hongfa` = `~/Pictures/red-hair-character-card/out/red-hair-character-card-B.png`。
- 留档规范 §11：`calls/<stage>/call.json`（prepared→submitted→done + sha256 + job）、`qa/<stage>/qa.csv`（实际秒/帧证据）、`plan.json` 单源台本、`post.json` 可重放后期、`scope.json` 冻结范围、提交结果不明不重复 POST。
- 用户 12-23 反馈 **HappyWan 比 Wan 3.0 更真实**（覆盖 12-16 的「Wan 更好」口径）→ 终片默认 HappyWan；白模用 Wan 3.0（负面词控制更稳）。
- SOP 已同步到 6 个视频生成 Bot + scheduler-2 的 SOUL.md（2026-12-23）。
- 注意：同一需求可能被并行派单（素材采集被重复 handoff 生成了两套报告/图）→ 看到已有输出先取消重复链、以最新口径报告为准并备份旧图。
- 视频流水线每棒产物落 `~/Movies/douyin-video/pre/<slug>/`，报告与场景在 `analysis/`、`scenes/`、`characters/`、`SOP/`。

## 2026-12-24 / 25 变化

- 两个 Scheduler 改名：`Scheduler` → **产研Leader**，`视频生成 Scheduler` → **视频生成 Leader**；汇报层级：子 Bot 只向直属 Leader 汇报，Master 只收 Leader 汇报。
- 新增视频流水线 Bot（素材采集/分析/Prompt 工程/生成执行/后期制作/视频验收）后共 15 个 Bot；2026-12-25 全部统一 `opencode2 + lumosolo_deepseek/deepseek-flash + xhigh`（含 Prompt 工程从 codex 切过来）。
- 视频工作区收敛：`~/Movies/douyin-video/` 下只有 `original/ pre/ finished/ assets/{characters,scenes}/ SOP/ .tmp/`；pre 子目录只剩 `refs/ prompts/ source/ qa/ out/`（SOP v1.3）。
- 视频 SOP 已登记角色卡 `hongfa`（`assets/characters/hongfa/`）。
- 定时/自动化：`GPT 额度兜底切 DeepSeek Flash 极高`、`Prompt 工程 额度恢复检查` 等用 Orca automation。

## 2026-12-29 skill 体系更新

- `video-gen-sop` 升 v2.0（一条龙：开工三问 → douyin-video → frames.py → LLM prompt → `submit_aigc.py` 提交 → 验收 → 后期交给 `video-post`），白模降为附录 A 可选分支；SOP 原文未改，skill 为本轮执行口径。模板 `submit-config.example.json`、`references/prompt-playbook.md`。
- 新 skill `video-post`（`~/agent/skills/video-post/`）：混原声 / 配乐 ducking / 补帧 / 超分四项独立或组合，`scripts/post.py` 自动 audio→interp→upscale，写 `post-*.json`，`--replay` 校验视频流 md5。已给 7 个视频 Bot（bot-5/6/7/8/9、prompt、scheduler-2）补软链。
- Prompt 工程历史提示词汇总管到 `~/WORK/video-prompt/`（`index.html` + `来源清单.csv` + `原文/`），项目笔记 `10-Projects/video-prompt.md`；另有 `飞书聊天记录-抖音TikTok视频链接.md`（46 抖音 + 30 TikTok 链接）。
