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
