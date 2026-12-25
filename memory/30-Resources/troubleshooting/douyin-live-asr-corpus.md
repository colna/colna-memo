---
title: 抖音直播间口播监听 + Qwen3-ASR 转写做语料
date: 2026-12-17
tags: troubleshooting, douyin, live, asr, qwen, corpus, vela
---

# 抖音直播间口播监听 + ASR 转写

2026-12-17 监听 11 个直播间 30 分钟（10 个在播）给 Vela 做口播语料。

## 链路

1. `live.douyin.com/webcast/room/web/enter/` 拿房间信息与 flv 拉流地址（`live.douyin.com/<room>` 页里 roomId 可能是另一串，按接口返回为准）。
2. `ffmpeg` 拉流 → PCM 16k；每 16s 切片。
3. 百炼 **Qwen3-ASR-Flash** 转写：`/services/aigc/multimodal-generation/generation`（用 Vela 的百炼 API key）。
4. 断流 15s 自动重连；结果写 `results_<rid>.jsonl`。
5. LLM（qwen-plus）批量标注：内容类型（商品推销/价格促销/欢迎问候/感谢致谢/互动引导/福利活动/售后说明/闲聊）、语气、话术角色、CTA；numpy 算语速（字/分）、F0、RMS、发声占比、停顿占比、句长。

## 坑

- **百炼账号欠费（Arrearage）** 时标注失败 → 用关键词规则兜底并标注说明。
- `DEEPSEEK_API_KEY` 在 `.env` 里可能已失效（401 invalid），别再指向它。
- 百炼**兼容模式** chat 接口是 `https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions`；业务空间专属 maas 域名没有 `chat/completions`。
- 弹幕流里昵称多为打码形式（`s***`）。

## 产出

- `vela/live-transcripts/douyin-live-20261217-2252.md` + `structured.json`。
- 语料结论：语速中位 319 字/分（P10~P90 255~386）、句长中位 24 字；商品推销 49%、价格促销 28%；CTA 41%；高频词 来/我们/咱们/姐妹们/是不是/抓紧/宝贝们/对不对/感谢/家人们。

## 2026-12-24 Vela 评论回复的核验方法

- 独立 runner 会在音频耗尽时补零。服务重启后，即使 m3u8 为 200 且序列号递增，旧场仍可能全静音。先核对 push_jobs 和 live_sessions，再用 ffmpeg volumedetect、silencedetect 查切片，只有有声内容才需 ASR。
- 同一问句会重复上报。用时间、会话和问题文本把收到、限频、reply ready、play_items 各分句、ASR 对齐。单条 skipped 日志不能判定漏回，单个 failed 也不能判定整条没播。纯表情脱敏名或独立句号可能合成失败，正文仍已发声。

## 2026-12-24 九直播间 2h 采集（第二轮，规模更大）

- 9 个直播间 22:11–00:10（16.07h 音频、322,286 字口播、8,477 条弹幕；语速中位 ~330 字/分、句长中位 7–28 字）；报告 `vela/live-transcripts/douyin-live-20261224-2h.md`（6.7MB）+ `20261224_capture/data/structured_analysis.json`。
- 成本：主转写 `qwen-audio-3.1-asr-flash` 3,629 次 / 966,155 tokens（约 12.5 input tok/s）在 100 万免费额度内未出账；情感标注 `qwen3-asr-flash` ¥6.69（97%）；分析 `qwen-flash` ¥0.03；合计当天 ¥6.85。
- 坑：被杀时截断的 wav（头部 nframes 损坏）会让 duration 变 134217s → 按文件大小重算 duration；0 字节 wav 会卡住进程（移到 `data/bad_wav/`）；续采不带 `--reset` 可跳过已处理 wav。
