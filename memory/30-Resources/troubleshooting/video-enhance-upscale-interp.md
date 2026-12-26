---
title: 本地视频增强：RIFE 补帧 60fps + Real-ESRGAN CoreML 超分 4K
date: 2026-12-16
tags: troubleshooting, video, rife, real-esrgan, coreml, mlx, video-enhance
---

# 本地视频增强（补帧 / 超分）

2026-12-16 给换脸成片（1080×1920）出 60fps 和 4K 时跑通；已封装为 skill `~/agent/skills/video-enhance/`（工具常驻 `~/.local/share/video-enhance/`）。

## 补帧：rife-mlx（RIFE 4.25 Apple MLX）

- `xocialize/rife-mlx`（MIT），权重自动下 `mlx-community/RIFE-4.25`（22MB fp32）；M4 24GB 1080×1920 每帧插值约 0.5s → 10s 视频约 5–8 分钟。
- **内置 CLI 只支持整数倍 `--multi`**；24→60（2.5x）/ 30→60（2x）要按源时间轴任意 timestep 插值（自写 `interp_to_fps.py`：PyAV 解帧 → 任意 timestep 插值 → 管道给 ffmpeg libx264 crf16 + 原音频 stream copy）。

## 超分：Real-ESRGAN x2plus CoreML

- `hanxiao/real-esrgan-coreml`，模型 `RealESRGAN_x2plus_522_fp16_flexbatch.mlpackage`（CoreML ALL 计算单元），uv sync 安装。
- 自写 `upscale_video.py`：ffmpeg 解帧管道 → 12 tile/帧 × 512 → h264 crf16 + 原音轨 copy。
- 1080p→4K（2160×3840）约 **2.4–2.6s/帧**，598 帧 ≈ 24 分钟/条；先测单帧确认比 Lanczos 2× 发丝/睫毛更清且不改脸再整片跑。
- 顺序：**先补帧再超分**。
- 坑：`model_size = tile + 10`、文件名含空格、输出勿与输入同名。

## 原片音轨 / 裁剪注意

- 生成片（Wan r2v）常无音轨：`ffmpeg -i gen.mp4 -i src.mp4 -map 0:v:0 -map 1:a:0 -c:v copy -c:a copy -shortest`
  抽帧/裁剪后验证解码 md5 与原片同段一致。
- 剪掉开头 1s 但音乐从头播：`ffmpeg -ss 1 -i F -i F -map 0:v:0 -map 1:a:0 -c:v copy -c:a copy -t <video_dur>`（视频流 copy，帧数减 1s）。
- 横屏转竖屏用户确认「直接旋转」而非裁切：`-vf "transpose=1"`（顺时针 90°）。
- 横屏裁 9:16 封面：抽多帧对比选稳定正脸时刻，`crop=<w>:<h>:<x>:<y>,scale=1080:1920:flags=lanczos`。

## 2026-12-17 补充实测

- **只超分不补帧**（24fps 视频出纯 4K）：`upscale_video.py --model x2plus` 直接跑 354 帧 24fps 约 822s（13.7 分钟），2160×3840 / 24fps / 75MB，音频 md5 不变。
- **先补帧再超分**（24fps→60fps→4K）：补帧 883 帧约 585s（~10 分钟）+ 超分约 2054s（34 分钟）；`upscale_video.py` 内部 ffmpeg `-shortest` 会按音频长度收口，输出帧可能比输入少 5 帧（~0.08s），需对齐时留意。
- **去音轨**：`ffmpeg -i in.mp4 -map 0:v:0 -c:v copy -an -movflags +faststart out.mp4`（视频流零重编码）。

## 2026-12-26 补充：离线权重 / -shortest 丢帧补齐 / 速度 / 源片颗粒归因

- **`interp_to_fps.py` 首次启动可能卡在 huggingface_hub 联网检查**（进程 0% CPU，lsof 显示 SYN_SENT 到 HF 443），本机已有缓存时加：
  ```bash
  HF_HUB_OFFLINE=1 RIFE_MLX_WEIGHTS_DIR=~/.cache/huggingface/hub/models--mlx-community--RIFE-4.25/snapshots/<hash> \
    python interp_to_fps.py in out 60
  ```
  立即正常（权重约 22.6MB）。
- **`upscale_video.py` 内置 `-shortest` 会少 1 帧**（637 帧变 636）：修复 `ffmpeg ... -vf "tpad=stop_mode=clone:stop=1" -frames:v <N> -c:v libx264 -crf 16 -preset medium -c:a copy` 克隆末帧补齐并保留完整 AAC。
- 60fps 全片 1080×1920→4K（637 帧）：Real-ESRGAN x2plus CoreML 约 4.1s/帧（约 2693s），加 RIFE 508s 总约 54 分钟；可重放校验整文件 sha256 应逐字节一致。
- 先补帧到 60fps 再按帧数裁齐（`-frames:v 637 -c:v copy -an` = 10.616667s）比按秒裁更稳。
- **源片颗粒/塑料感归因**：60fps 补帧不是源头——24fps 直出已有细颗粒（Rec709 灰度 σ=1.5px 差 0.34–0.77，背景 0.14–0.30）；鼻唇亮点跟参考图妆面一致。需要修时从 24fps 直出做轻度局部降噪/柔化反光再补帧，别靠 RIFE 修。量测用 `magick -grayscale Rec709Luma -blur 0x1.5 -compose difference`。
