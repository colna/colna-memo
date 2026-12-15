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

## 2026-12-15 增量（功能 + 音频流修复）

### 音色库 / 试听

- 启动时把 `settings::QWEN_VOICES`（18 个）幂等插入每个用户 `voices`（按 `provider_voice_id` 去重）；新增 `POST /v1/voices/import-qwen`。
- `preview_voice` 改用 `tts_providers` 里当前选中的引擎（线上 `silent` 适配器合成必空 → 报「合成结果为空」）。
- 前端试听：点击瞬间在同一 `<audio>` 播静音 WAV 解锁自动播放策略 → 合成完换 src；按钮状态「合成中/播放中/重播」；blob URL 按 voiceId 缓存。Crun 非流式要 5~15s。

### 三项竞品功能（commit `6daab73`）

- **违禁词屏蔽**：`safety.rs`（规则表 + `sanitize`/`hits`），`SessionActor::enqueue` 与 `start_next` 各过滤一次，空文本丢弃。
- **自动感谢关注**：sidecar `_parseSocialMsg` 解析 `SocialMessage`（action 0/1，忽略分享），去重后 emit `follow`；`live_events.rs` 加 follow 分支 + 8 秒限频；`AssistTemplates.follow`。
- **定时自动关播**：迁移 `0006_push_stop_at.sql`（`push_jobs.stop_at`）；`duration_minutes` 1~1440 → spawn 定时器到点 `stop_runtime`。限制：只停音频流，客户自己推抖音要手动停。

### HLS 音频播放页 `/play-audio`

- `apps/admin/src/pages/play-audio/index.tsx`：`/play-audio?src=<audio_url>`，hls.js（原生 HLS 兜底），自动播放、断流重连、`&quiet=1`；`.umirc.ts` 加无布局路由。
- 推流任务行加「播放页」按钮；OBS 用「浏览器源」并勾选「控制音频通过 OBS」；新增 `hls.js@1.6.15`。

### 音频卡顿 / 错乱（已定位并修）

- `forward_audio` 每块 PCM `tokio::spawn` 并发 POST → 乱序；改每 job 一个 mpsc 队列单 worker 顺序 POST（满 1024 块丢弃）。
- `AudioEvent::Done` 的推进公式两条：先看到 `wait = duration - (synth_elapsed + 1.5s)`，但真正乱序根因是
  **`runner.py` 的 `_take()` 把剩余 PCM 放回队尾**（`buf.put(rest)`）→ 改 `deque`，只取部分时 `self.buf[0] = chunk[need:]`。
- 服务端 `Done` 改成自适应：`remaining = max(runner.buffered_ms, 本条音频时长)`，`wait = remaining - (synth_ms + 600ms)`；新增 `push::buffered_ms` 查 runner `/jobs/{id}` 避免缓冲膨胀（曾见 78s）。commit `b937bb1`。
- **SSH 反向隧道**（Mac → 服务器，LLM 走它）一天断两次导致 502 假静音：已用 launchd `~/bin/vela-tunnel.sh` + `~/Library/LaunchAgents/com.vela.llm-tunnel.plist` KeepAlive 守护。
