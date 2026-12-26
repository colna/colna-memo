---
title: Orca Bot 团队运维踩坑（创建 / 模型 / skills / MCP / 飞书发文件）
date: 2026-12-22
tags: troubleshooting, orca, bots, opencode, orchestration
---

# Orca Bot 团队踩坑

2026-12-22 搭 15 个 Bot 的虚拟团队时踩出来的。

## 创建 / 配置 Bot 只能走 Web UI

- `orca bots.create` / `settings.update` 用 local-cli caller 会被服务端拒（owner only / "Change the workspace folder from Orca Settings."）。
- 做法：`orca pair` 拿临时 `webClientUrl` → 浏览器自动化创建/改设置 → `orca pair revoke`。同名中文 Bot 的目录名由 Orca 自动生成（bot-5…bot-9、prompt 等），用 `orca bot list` 查。

## 模型 / agent

- `orca bot set --agent opencode2 --model lumosolo_deepseek/deepseek-flash --effort xhigh`；注意 `orca agent models --agent opencode2` 会提示不支持 `--model` at launch，但 `bot set` 保存 launch 配置是成功的（新聊天生效）。
- 改完 `orca bot new-chat` 重置 Home Chat 让新默认启动。
- OpenCode V2 配置只认 `mcp.servers`；`opencode.json` 顶层 v1 风格 mcp 不会自动继承 → 每个 Bot 显式 `orca bot tools add`（hindsight-kb 添加失败时可手写 `~/.orca/bots/<folder>/.orca/bot-tools.json`）。
- `orca bot tools --bot "<名>"` 看 own/inherited 与 problems。

## skills

- Orca 只扫描 Bot `skills/` 下的**真实目录**（句柄符号链接不识别）；Master Bot 是整目录复制 8.9MB，其余 Bot 用软链到 `/Users/colna/agent/skills/<name>`。
- 每个 Bot 的 `SOUL.md` 追加「可用技能」清单便于自动触发。
- 独立 agent `~/.config/opencode/agents/<name>.md`（frontmatter + prompt，V2 自定义 agent）与 Orca Bot 是两套东西：用户要的是 Orca Bot，误建的 agent 文件应清理。

## 团队协作机制

- 群成员限制：不在群里的 Bot 不能直接 handoff（`Group peer requests must address a current member of this group`），需经 Scheduler 转发或群内默认 chat 发送。
- 同一条消息只能 reply 一次；已被 reply 过的会拒绝重复 reply。
- handoff 协议：`orca orchestration send --to bot:<角色名> --type handoff --chat new --subject ... --body-file ...`；`reply` / `question`。
- 视频流水线验收打回时必须把「修法原文」带进 handoff，缺陷归属决定打回谁（Prompt 工程 / 生成执行 / 素材采集 / 素材分析 / 后期制作）。
- 提交生成任务前核对 prompt 文件 mtime / 留快照（`prompts/*.<rN>.snapshot.txt`），防止提交的是中间版旧文件（12-22 踩过一次，r2 作废重跑）。

## 飞书发成片文件

- `orca bot reply --file` 发 mp4 不稳定：30MB 限制（先 ffmpeg 压到 5–8MB），且 Feishu connector 可能拒 mp4（"Feishu / Lark refused …mp4"）→ 打包 zip 可发。
- 超 30MB 原画质文件：`lark-cli` 用户身份 `drive +upload` 分片上传到飞书云盘，再用 `lark-cli im +messages-send --as user --user-id <open_id>` 发链接。

## macOS 权限（macOS 27 改名）

- 「辅助功能」已合并为 隐私与安全性 → 设备控制和数据访问 → 系统与 App 保护覆盖；Orca Computer Use 需 `orca computer permissions --json` 两项 granted。
- 完全磁盘访问：系统设置只能手动点「+」加 Orca（Touch ID），`open x-apple.systempreferences:...` 不能直达子页，用 `orca computer click` 辅助。

## feishu 云盘 / 其它

- 飞书消息附件上限 30MB，视频压缩前先确认；`-c:v copy -c:a copy` 混原声零重编码。

## 在飞书群 @ Bot / 人（orca lark post 的 mention）

- `orca lark post` / `reply` 文本里写 `<@ou_xxx>`，Orca 会把它转成飞书真 mention（显示成 `@名字`）。**但 open_id 是 per-app 的**：必须用**当前 Orca Bot 这个 app** 解析出的 open_id，不能用 lark-cli（张峥账号那个 app）`im +chat-members-list` 里看到的 `member_id`（`ou_...` 同名不同 id）。
- 正确做法：`orca lark find <名字>`（或 `orca lark find @名字`），返回 `lark:<appId>:user:<openId>`，括号里写明「another app's bot; tag it with `<@ou_…>`」的那个 id 才是对的。例：群「Bots联合国会谈」里 lbot 在 lark-cli 下是 `ou_5f069730…`，在 Orca Master Bot 下是 `ou_9ce44697…`。
- 用错 open_id 时，飞书不会报错，只是显示成裸的 `@ou_xxxx`（不是蓝色 @）——看到这个就是 id 不对，删掉重发（`orca lark delete <ref>` 只能删自己 bot 发的）。
- 群成员/机器人列表：bot 身份的 `orca lark find` 只列自己 app 知道的；要看群里有谁可以用 `lark-cli im +chat-members-list --chat-id <oc_...> --as user`，但里面的 member_id 只能给 lark-cli 自己用，不能直接搬给 orca lark。
- 发帖正文用 `orca lark post` 时避免嵌套 markdown：`**粗体里含 `反引号` 或单星号**` 会被渲染乱（飞书 post 转 card），先读回再决定要不要 `orca lark edit <ref>` 修。
- 群里回复某条消息的线程：place 用 `lark:<appId>:<chatId>:<threadId>:<messageId>`（从 `orca lark read` 输出复制）；DM 可能被飞书拒绝（"Feishu / Lark refused to post"）时退回群线程 @ 本人。

## 2026-12-24 / 25 Bot 运维新坑

- **「model not found: lumosolo_deepseek/deepseek-flash」整批子 Bot 唤醒失败**：`opencode.json` 里 provider 还在、CLI `opencode2 run --model ...` 也正常，但 Orca 的 `agent-model-catalog.db` 最新探测记录已不含 lumosolo 自定义 provider。修法：逐个 `orca bot set --bot <角色> --model lumosolo_deepseek/deepseek-flash` 重存默认模型（视频验收偶发校验失败/HTTP 550 就重试），再 `orca bot new-chat` 重置 Home Chat；发一条测试 question 确认能唤醒。
- **Codex custom provider 残留导致 401 / 「Codex couldn't start」**：`~/.codex/config.toml` 若残留 `[model_providers.custom]`（base_url=api.deepseek.com），Orca 传 gpt-6.2-sol 会发到 DeepSeek 401。修：重建 config.toml（model、model_reasoning_effort=ultra、approvals_reviewer=auto_review、disable_response_storage=true，移掉 custom provider）；还需把 `~/.codex/state_5.sqlite` 的 threads 表 `model_provider='custom'` 改为 `openai`，并改对应 rollout jsonl 的 session_meta/thread_settings/turn_context；否则旧 Home Chat 仍报 "provider no longer configured"。
- **GPT 额度兜底自动化**：master-bot `skills/gpt-fallback/check.py` + Orca automation 每 10 分钟检查 codex usage limit / 额度 100% / 未登录，自动把仍用 codex 的 Bot `orca bot set` 到 `opencode2 + deepseek-flash + xhigh`。2026-12-25 全部 15 个 Bot 最终统一到 opencode2 + lumosolo_deepseek/deepseek-flash + xhigh（Prompt 工程也从 codex gpt-6.2-sol 切过来）。注意 `--effort max` 不被 opencode2 接受，最高 xhigh。
- **Orca runtime 整体超时**（12:03–13:30 `runtime_timeout` / `runtime_unavailable`，`orca status` 也连不上，daemon.log 有 async-io-stalled）：等恢复后补发/重试即可，期间 handoff 写入本地文件留底。
- **共享工作区/共享设备多会话并发**：同一 bot 多个会话同时操作同一 git 工作区（出现 detached HEAD、`git stash pop` 吞入、并发构建）或同一台 Pixel 4（`uiautomator` 报 `UiAutomationService already registered`、截图串页）→ 派单必须写清「单写者」或让测试让出设备；发现冲突先停自己的进程、别删对方文件。`evidence/` 目录也按会话分开。
- **空闲 agent 进程清理**：`orca worktree ps` 取 session working/idle，按 opencode2 acp 进程环境变量 `ORCA_AGENT_SESSION_ID` 匹配，只杀 idle ≥30 分钟；同机的内置 `opencode.exe serve` 多进程可能占十几 GB（见 macOS 内存）。
- **汇报层级**：14 个 Bot 的 SOUL.md 改为子 Bot 只向直属 Leader 汇报（`产研Leader` / `视频生成 Leader`），Master Bot 只接收 Leader 汇报。
- 2026-12-23 起 `Scheduler` 改名 `产研Leader`、`视频生成 Scheduler` 改名 `视频生成 Leader`（`--to bot:<名>` 用新名）。

## 2026-12-26 Orca 重启后旧会话 `ModelUnavailableError: lumosolo_deepseek/deepseek-flash`

- 现象：重启 Orca 后自动恢复的旧会话报 `SessionRunnerModel.ModelUnavailableError: Model unavailable: lumosolo_deepseek/deepseek-flash`，模型选择器里也没有 lumosolo。
- 根因：Orca 重启后在 `~/Library/Application Support/orca/acp-instructions-folders/<id>` 给这两个会话新建的配置目录**只有 AGENTS.md**（没链 `~/.config/opencode/opencode.json` 等 22 个条目）→ opencode 没加载 provider；同时 Orca 的 `agent-model-catalog.db` 该条目只缓存了 35 个内置模型。
- 修复：给会话配置目录补齐 23 个软链（`opencode.json` 等，链到 `~/.config/opencode/` 下的条目）→ opencode 热重载（日志 provider.updated + mcp connected）；删掉 `agent-model-catalog.db` 里只含 35 个模型的 opencode2 缓存行；新会话测试 lumosolo deepseek-flash 正常回复。新开会话正常（Orca 会正确建链），只有重启自动恢复的部分旧会话会踩。

## Orca 群组被停止后汇报发不出

- 现象：Orca 群组「视频生成流水线」成员 `stoppedThroughSequence=47`（群已被停）后，`orca orchestration send --to bot:视频生成 Leader`（含 `--chat new` / Home Chat / `--from`）报 `The original group request is stopped or cannot be verified` / `consumer_fenced`；`reply --id <msg>` 对个别消息仍能成功。
- 处理：把汇报写入本地文件留底（如 `~/Movies/douyin-video/.tmp/<job>/report_*.md`），等群恢复或由用户/Leader 重收；不要反复重发。
