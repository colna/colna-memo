---
title: 火山引擎 Doubao Seed TTS 接入要点
date: 2026-12-09
tags: troubleshooting, tts, volcengine, vela
---

# 火山引擎 Doubao Seed TTS 接入要点

2026-12-09 为 Vela 接入 `doubao-seed-tts-3.0`（`crates/vela-tts` 的 `VolcengineTts`）时实测。

## 请求

```
POST https://voice.cn-beijing.volces.com/api/v3/text-to-speech/{voice_id}/streaming
Header: X-Api-Key: <key>
Body: {"user":{"uid":"vela"},"req_params":{
  "text":"...","speaker":"<voice_id>","audio_params":{
    "format":"pcm","sample_rate":24000,"speech_rate":0}}}
```

- `voice_id` 与 `speaker` 都要填；用 `multi_female_huoliyingxiao_nv_v3_uranus_bigtts` 这类 bigtts 音色。
- **PCM 不能带 `bit_rate`**：带了会报 `invalid_output_format`（`bit_rate` 只对 mp3/ogg_opus 有意义）。
- 响应是 JSONL：逐行 `{"event":"audio","data":"<base64 pcm>"}`，末尾 `event=...` 结束事件；直接按行解析、base64 解码拼 PCM 即可。

## 性能（实测，4s 中文）

| 指标 | 值 |
|---|---|
| 首包 | 0.35s |
| 总耗时 | 0.58s |
| RTF | 0.15 |

## 播放

- 浏览器播放：把 PCM16 24k 单声道包一层 44 字节 WAV 头（`pcm16_to_wav`），`<audio>` 可直接播。
- WS 实时流保持裸 PCM16，前端用 `AudioContext.createBuffer(1, frames, 24000)` 播放；采样率必须用服务端 `audio_start` 下发的值，别写死 16k。

## DeepSeek 整段复读

- 现象：`deepseek-flash` 走通用 `POST /api/generate` 时，稳定把整段口播重复输出两遍。
- 处理：在 Vela 侧 `strip_trailing_repetition` 折叠「结尾重复的大段内容」（阈值 16 字符以下不折叠，避免误伤「好的好的」这类短重复）。
- 没有改 aichat 的通用生成接口，避免影响其它调用方。
