---
title: Vela TTS：阿里云百炼 Qwen-Audio TTS + 声音复刻
date: 2026-12-16
tags: [project, vela, tts, qwen, aliyun, voice-clone]
---

# Vela TTS：阿里云百炼 Qwen-Audio TTS + 声音复刻

2026-12-16 统一为单一引擎（阿里云百炼官方 Qwen-Audio），接入流式合成 + 声音克隆；替代火山/Crun。

## 接口（北京，业务空间专属域名 `https://ws-....cn-beijing.maas.aliyuncs.com/api/v1`）

- **合成**：`POST {base}/services/audio/tts/SpeechSynthesizer`，Header `X-DashScope-SSE: enable`，
  body `{model:"qwen-audio-3.1-tts-flash", input:{text, voice, format:"pcm", sample_rate:24000}}`。
  SSE `data:` 行里 `output.type=sentence-synthesis` 的 `output.audio.data` base64 = PCM16/24k/mono；结尾 `output.finish_reason=stop` + `usage`。
- **计费**：12.5 output tokens / 秒音频。45 字 4.56s → input 23 / output 57 tokens；100h ≈ ¥54 输出 + ¥2~3 输入（按 ¥12/百万 output）。
- **声音复刻**：`POST {base}/services/audio/tts/customization` `{model:"voice-enrollment", input:{action:"create_voice", target_model, prefix, audio:"data:audio/wav;base64,..."}}`
  → `output.voice_id`；轮询 `query_voice` 到 `status=OK`；`delete_voice` 可清理；创建免费。
  `max_prompt_audio_length` 默认只取 10s，设 `20.0` 取满 20s。
- **官方录音要求**：10~20s（最长 60s）、采样率 ≥24kHz、安静小房间、距设备约 10cm、连贯不频繁停顿（至少连续 3s）、语速一致、自然情绪；无固定文案。
- **系统音色**：Qwen-Audio-3.1-TTS-Flash 官方 88 个（longanhuan_v3.1 等：龙安/精品中文/英文/童声/推销男…），启动时幂等导入 voices。

## 代码落点（`/Users/colna/WORK/vela`）

- `crates/vela-tts/src/qwen.rs`：`QwenTts`（SSE 流式合成 + clone_voice Base64 上传轮询；6 个 SSE 解析单测 + clone mock + 1 个 ignored 线上冒烟）。
- `vela-server`：`VELA_QWEN_BASE_URL/API_KEY/MODEL/VOICE`；`VELA_TTS_ADAPTER=qwen|silent|mock|voicestudio`；`sessions.rs` 云推流与 `voices.rs` 试听都用 `tts_cloud`；`GET/PUT /v1/settings/tts` 只切默认音色；`POST /v1/voices/clone`（multipart，异步 pending→ready/failed，≤10MB，12MB body limit）。
- admin：音色库「克隆音色」弹窗；`apps/admin/src/hooks/voiceRecorder.ts`（MediaRecorder → AudioContext → OfflineAudioContext 重采样 24kHz 单声道 → 裁首尾静音 → PCM16 WAV）；默认在线录音，2 段直播风格朗读文案，最长 20s 自动停、<5s 拒绝。
- 密钥只写服务器 `/opt/vela/.env`（gitignore），不进 git/对话。

## 部署 / 验证

- 线上已切 `VELA_TTS_ADAPTER=qwen`，healthz `tts_adapter:"qwen"`；启动自动导入 88 音色。
- 真实冒烟：`cargo test -p vela-tts live_synthesize_smoke -- --ignored`；服务器本机 SSE 200。

## 注意

- 17:05 语气风格→TTS `instruction`（风格参数）已上线。
- 云推流 TTS 的先前问题（非流式合成耗时导致断流/乱序等）见 [cloud-push.md](cloud-push.md)。
