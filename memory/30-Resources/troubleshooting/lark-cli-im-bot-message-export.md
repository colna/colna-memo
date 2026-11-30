---
title: lark-cli bot 身份导出聊天记录的三个约束
date: 2026-11-30
tags: lark-cli, feishu, im, troubleshooting
---

# lark-cli bot 身份导出聊天记录的三个约束

**背景**：只有 bot 身份（`lark-cli auth list` 无 user token）时，想把某个 bot 的全部会话消息拉下来存档。

## 1. `+chat-list --as bot` 只列群，不列 p2p

**现象**：`im +chat-list --as bot` 返回的全是群，私聊会话一个都没有，看起来像「p2p 不可读」。

**根因**：bot 身份的会话列表接口只覆盖群；p2p 会话不会出现在列表里，但消息接口本身支持。

**修法**：p2p 用已知 `chat_id` 直接读：

```bash
lark-cli --profile <p> im +chat-messages-list --chat-id oc_xxx --as bot --page-size 50
```

两个 p2p 的 `chat_id` 可从 `aichat-hindsight/feishu_state.json` 之类的实际状态文件里拿。

## 2. `--page-size` 上限 50

**现象**：传 `--page-size 200` 没报错，但每页只回 50 条。

**根因**：服务端硬上限 50，CLI 不截断也不提示。

**修法**：按 50 翻页，用响应里的 `page_token` 继续，直到 `has_more=false`。

## 3. `--order desc` 翻页会漂移

**现象**：从最新往回翻时，中途新消息进来，`page_token` 对应的窗口后移，导致重复或漏条。

**根因**：`desc` 的游标锚在「最新」，数据在变，窗口跟着变。

**修法**：`--order asc` 从最早开始翻，锚点稳定；导出完成后按需在本地排序。

## 附带结论

- 消息条数用 `message_position` 连续性校验（0~N 无空洞），比只看总数可靠。
- 群聊可能有 `position` 空洞（删过消息／系统事件），`has_more=false` 且总条数对得上即可，不必强求连续。
- 媒体（语音／图片）默认只回占位，要下载得另走资源接口。
