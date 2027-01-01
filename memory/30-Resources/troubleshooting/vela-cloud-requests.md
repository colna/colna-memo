---
title: Vela 云端登录及语音请求排查
date: 2027-01-02
tags: vela, oauth, qwen, troubleshooting
---

# Vela 云端登录及语音请求排查

## Google OAuth 发起成功但回调换取令牌失败

杭州迁移后，授权跳转返回 303，回调请求却在访问 Google 时超时。从容器内检查目标域名连通性和 `VELA_GOOGLE_PROXY` 指向的隧道。无效授权码返回上游 400 只证明请求可达，真实登录还需要独立验证。

## Qwen 克隆拒绝长录音

`Audio.AudioLongError` 表示提交的音频超过 60 秒。检查浏览器预处理后的实际文件时长。控制台允许选取 5 分钟的文件，向上游提交时最多保留 60 秒，服务端另校验 WAV 时长。

## 百炼 ASR 误将音频当地址下载

`qwen-audio-3.1-asr-flash` 报 `wget Argument list too long` 时，检查 `input_audio.data`：WAV 的 Base64 前补 `data:audio/wav;base64,`。见[实测记录](../../50-Daily/2027-01-01.md)。
