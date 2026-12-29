---
title: lark-cli 用户身份发视频/文件、中文 markdown 乱码、拉全量聊天记录限流
date: 2026-12-29
tags: troubleshooting, lark-cli, feishu, im, video, markdown
---

# lark-cli 发媒体 / markdown 乱码 / 拉消息限流

2026-12-29 用张峥 user 身份给 p2p（`oc_f3dffe7ec86bc8366ea438fcf61e42fa`）发送成片、汇总飞书聊天链接时踩的。

## 发视频消息（≤30MB）

```bash
lark-cli im +messages-send --as user --chat-id <oc_...> \
  --video <file.mp4> --video-cover <cover.jpg>
```

- 用 ffmpeg 抽一帧当封面即可；<30MB 的 mp4 直接以可播放视频消息发出，不用 zip 或云盘。
- **超过 30MB** 返回 `234006`（视频消息上限）→ 改用 `lark-cli drive +upload --as user` 上传云盘拿 `https://presence.feishu.cn/file/<token>`，再 `im +messages-send --as user --text` 发链接。
- `--as user` 要显式指定。

## `--markdown` 中文乱码

- 现象：`im +messages-send --as user --markdown $'...中文...'` 发出的 post 消息在飞书客户端显示乱码；但 lark-cli 读回 content 是正确 UTF-8（不是 shell 传参问题）。
- 处理：中文说明优先用 `--text` 纯文本发；如必须 markdown 先小号测试。删除消息 `im messages delete` 属 high-risk-write，需带 `--yes`（或用户确认）。

## 拉全量聊天记录（368 会话 / 11 万条）

- `+chat-list --types p2p,group --sort active_time` 翻页拿全部会话；`+chat-messages-list --order asc --no-reactions` 并发翻取。
- **并发限流**：高并发报 `99991400 request trigger frequency limit`，8 并发大量失败；**3 并发 + 指数退避**可跑完。超大工作通知群改用 `+messages-search --chat-id ... --query douyin/tiktok` 复核补齐。
- 用户自己发的视频链接最集中在「张峥」自聊 p2p（`oc_f3dffe7ec86bc8366ea438fcf61e42fa`）。
