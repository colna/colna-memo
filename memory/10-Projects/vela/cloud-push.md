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

## 2026-12-16 增量

### 口播衔接与语气

- **语速/语气**：迁移 `0007_push_tone_speed.sql`（`speech_speed` 0.75~1.35、`tone`）；runner ffmpeg `-af atempo=<speed>`，snapshot 返回 `buffered_ms`/`speed`，服务端按语速折算排程。后台加语速下拉（0.8~1.3）+ 语气输入/5 个快捷按钮。commit `8437e5b`。
- **段间衔接**：`filler_line` prompt 改写为同一场连续说、首句承接上一段、禁开场白/总结，回传 `last_sentence`；`strip_opening_boilerplate` 非首段去掉「家人们，」「大家好…」。
- **LLM 截断/复读**：`split_script_chunks` 全文切段 + `ScriptSegments` 会话级轮换（成功才 advance）；`complete_tts_text` 裁掉最后句末标点后的残尾/补「。」（用于 filler_line 与 reply_line）。maxOutputTokens 768→1024。
- **语气稳定**：`call_aichat_with_temperature`，有语气/上文用 0.6（原 0.8 漂移）；未填语气默认锚点「亲切自然、平稳热情…」。commit 已 push。
- **长文本降本**：filler prompt 100~150 字 → 200~260 字（4~6 句），单条音频 ~48s，TTS 调用降约 40%。

### 故障：一次 TTS 失败后整个会话永久静音

- `AudioEvent::Error` 分支只 `current=None; start_next()`，**漏消费 `pending_filler`**；`maybe_auto_fill` 见 `pending_filler.is_some()` 就 return → 再也不会补词。
- 修法：抽 `advance_after_current()`（有 pending_filler 先 enqueue，否则 start_next），`playback_ended` 与 `Error` 都走它；Assist 模式 TTS 失败自动重试 1 次。

### 评论回复提速与带昵称

- 云推流下 `kind=="reply"` 为 urgent：中止当前合成、当前条标 skipped、发 `PlaybackControl::StopCurrent`、`push::flush_audio` 清 runner 缓冲、`queue.push_front` 立即播。
- 新增 `push::flush_audio`（`POST /jobs/{id}/flush`）与 runner `Job.flush()`；sidecar `BATCH_INTERVAL` 1.2s→0.5s。
- `reply_line` prompt 要求开头称呼观众昵称（25~60 字），`address_nickname()` 兜底强制拼昵称。
- 实测注入 chat → 4.4s 音频就绪（加 HLS 切片 <10s）。注意：评论回复是入队串行，不插队时要等当前 30~50s 口播播完。
- **真实弹幕未验证**：sidecar 连上 WebSocket 但 50~70s 探针只收到 stats/rank 类消息、房间 0 在线观众，无 chat；18:13 是注入事件测的。已加诊断日志（sidecar `[douyin] emit/reported`、`live_events.rs` 跳过原因），待用户开播后评论一次看日志判断。

### 其他

- 云推流任务表按钮排版：地址 + 「复制」「播放页」同一行（HStack，地址 `flex:1;minWidth:0;wordBreak:break-all`，按钮 `flexShrink:0`）。
- **线上 SSH**：用 `~/.ssh/onia_deploy`（root@47.250.210.196，22/2222）而非默认 id_rsa；大二进制过 2222 用 `gzip -c | ssh ... 'gunzip > f'` + sha256 校验，scp 15MB 要 ~3 分钟且易断。
- 服务名是 `push` 不是 `vela-push`（`docker compose restart vela-server push douyin`）。

### vela.makeup 域名与站点

- `vela.makeup` 注册（阿里云 HiChina 2026-12-16 08:54），已加 4 条 A 记录（@/www/admin/api → 47.250.210.196），但 RDAP `serverHold + clientHold`（实名认证前不解析）。
- Caddyfile 增 `vela.makeup, www.vela.makeup`（web）/ `api.`（反代）/ `admin.`（admin + /audio + /v1）三块，保留 onia.asia；`VELA_ADMIN_ORIGIN`/`VELA_WEB_ORIGIN` 未切（audio_url 仍 admin.onia.asia）。
- 官网重构为深色科技风、中/EN 切换（localStorage 记得）；icon 统一 `vela-icon-2d-black.png`（favicon/ico/apple-touch/admin logo）。
