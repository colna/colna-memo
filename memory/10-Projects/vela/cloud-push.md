---
title: Vela 云推流 MVP（服务器直推抖音）
date: 2026-12-10
tags: [project, vela, push, rtmp, ffmpeg, douyin]
---

# Vela 云推流 MVP

目标：后台填直播间 → 服务器合成画面 + 音频直推抖音，不再依赖本机 OBS / 虚拟声卡（见 `deploy-aliyun.md` §8.3 的本机方案）。

## 组成

- **新容器 `vela-push`**：`deploy/push-runner/`（`python:3.11-slim` + ffmpeg）。每任务一个 ffmpeg，输入 = 背景图 + FIFO 裸 PCM；
  pacer 每 100ms 写 4800 字节（24k mono）保音画时钟，队列空补静音。
- **新表**：`douyin_accounts`（name / room_ref / push_url / push_key）、`push_jobs`（account / 背景 / 分辨率 / 码率 / status / pid / last_error）。迁移 `0003_cloud_push.sql`。
- **新 API**：`/v1/accounts` CRUD（密钥只回 `****后4位`）；`/v1/push/jobs` 列表 / 新建 / 详情 / 停播；server 用 `VELA_PUSH_URL` + `PUSH_RUNNER_TOKEN` 调执行器。
- **后台**：新增「云推流」「账号管理」两页 + 侧栏入口。**umi 是显式 routes，`apps/admin/.umirc.ts` 不加路由就白屏**（踩过一次）。

## P3：AI 台词进云端流

- `AppState.tts_cloud`：线上适配器是 `silent`（本机播放器用），另存一份真实火山 TTS，云推流会话用它。
- `CreateSessionRequest.push_job_id`；会话 `on_synth` 每块 PCM 调 `push::forward_audio` → 执行器 `/jobs/{id}/audio`。
- `spawn_session` 抽成可复用入口（HTTP 路由与云推流共用）；建 push 任务时顺带建会话并回填 `session_id`；停播同时 `stop_by_id`。
- 启动时把残留 `push_jobs` 标 stopped、账号标 idle（重启后 ffmpeg 已不在）。

## 验证

- 容器内起 `ffmpeg -listen 1` 当 RTMP 接收端：API 建账号 → 建任务 → 收到 h264 720×1280@30 + AAC 44.1k stereo，10.6s 内容；停播/删账号 200。
- 拉回 90 秒流：`silencedetect` 显示 17 秒后出现人声，句间 2–5 秒，整段 mean −31.9dB / max −8.2dB。

## 坑

- 背景图落盘用 `.img` 时 ffmpeg 无法从扩展名推断格式，任务起不来 → 必须 `.png`。
- 会话要 WS 客户端发 `Start` 才进 `running`；云推流没有客户端 → 会话卡在 starting、55 秒不出台词。改成绑定推流任务时自己发 `Start`。

## 限制 / 待优化

- 推出去只有背景图（无摄像头/素材流）；AI 音频已接。
- 开播前 17 秒静音（LLM + TTS 首包）、句间 2–5 秒空档。
- ffmpeg 掉线缺主动健康检查。
- 并发：2C2G 约 3–4 路；地域仍在马来西亚。
