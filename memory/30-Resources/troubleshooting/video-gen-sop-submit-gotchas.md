---
title: video-gen-sop v2 提交脚本/批量生成踩坑（传错参考视频、上传超时、找片、平台审核）
date: 2026-12-30
tags: troubleshooting, video-gen-sop, submit_aigc, video-gen, douyin
---

# video-gen-sop v2 提交/批量踩坑

2026-12-30 批量原片直换（爪琊 9 条重生成 + 山猫无名 3 条 9 版本）时踩的。

## 1. `submit-all.py` 把所有 Wan 3.0 传成了同一个参考视频

- 现象：用户问「为什么 wan3.0 的都是一个视频」——7 个不同项目的 Wan 3.0 成片全是「别一直看」的画面（hongfa 脸、室内黑背心牛仔短裤）。
- 根因：临时批量脚本 `.tmp/submit-all.py` 里 `if model.startswith("wan"): cmd += ["--video", str(trimmed)]`，`trimmed` 是只给 `zhuaya-bieyizhikan`（17.99s 超 15s）裁的 `ref15s.mp4`，被所有 Wan 提交复用；HappyWan 走 `cfg[code]["video_url"]` 所以是对的。prompt 没写错。
- 排查法：每条成片抽帧与原片比对（不要只看自检脸对没对）；核对每个项目 `call-*.json` 里的 `video` sha 与该项目 `source` sha。
- 修：重生成时用各自项目 `source/src-1080p30-h264.mp4` 转 1080p30 H.264 上传，每项目独立 `aigc-uploads.json`；批量脚本禁止共享跨项目裁剪路径。
- 连带：已进 `finished/` 的合格片也要复查（发现 10-萤火虫 Wan30 也是错片，替换正确 r3 + 原声，旧片移 `finished/作废/`）。

## 2. `submit_aigc.py` 的坑（已修）

- `uploaded_urls` 覆盖 `video_arg` 的代码原本在 `cmd` 构造之后 → 改完变量但 cmd 还带旧本地路径；挪到 `cmd` 构造前。
- `collect_images` 原来把 refs 下混入的 `check.jpg`（900×150）也当参考图上传 → 上游 400；只取 `^\d{2}[-_]` 编号槽位。
- `collect` 没有 `--round` 参数 → 用 `submit-config.json` 的 round 选最新；轮询请求偶发 `RemoteDisconnected` 要加重试。
- `--force-quota` 用于超额度重跑（项目第 N 条），不自动重跑。

## 3. 上传 / 直链

- `/api/uploads` 传 8–9MB 1080p H.264 参考视频超时（`urlopen write operation timed out`，重试也挂）→ crf25 压到 3–5MB 再传（动作零改动）；或 `/api/uploads/sign` 预签名 PUT 直传 OSS，用 `uploaded_urls` 透传。
- AIGC 全站 TLS 中断时（`aigc-studio.sitinai.com`/`sitinai.com` curl http 000，Clash fake-ip 198.18.0.103）：提交报 `SSL: UNEXPECTED_EOF_WHILE_READING`、无 job id → 不会扣费/不重复提交；恢复后换新 cookie，改用视频公开直链透传（`gen_video.py` 对 http(s) 参数直接透传，不经 `/api/uploads`）；参考图 6 张先传一次复用 OSS URL。
- 抖音直链 ~1h 过期、同一天再取常掉到低码率 576p（br 200–900）→ 优先复用 1h 内抓到的高码率直链；`--refresh-url` 依赖 douyin-video 的 Chrome，风控时会失败。

## 4. 找片（分享文案 URL 被抹）

- 抖音分享文案 token 化没有 URL：按「作者+标题」搜 `douyin.com/search` 的 `li` 卡片；搜索页搜不到（冷门/旧片/「海岛日记」）→ 打开作者主页（从 `webapp.user-detail` 或搜索结果拿 secUid）滚屏收全部作品比对标题；或**在作者主页内搜索框**填标题（比全站搜索页准，如「海岛日记」命中 1 条）。
- 拿 1080p：`douyin.mjs` 给的常是 576×1024，用 browse 取分享页全部 `<source>` 按 `br` 取最大档。

## 5. 平台审核 / 生成失败

- `failed: <500> InternalError.Algo: Could not process with this prompt.`（HappyWan，如 midatui）→ prompt 触发了敏感词/被拒，改写 prompt 去掉敏感描述后可重提（需用户确认）。
- `Green net check rejected text (input)`（Wan 3.0，如「人生这么短」）→ 文本审核拒。
- Wan 3.0 偶发全黑废片（1080×1920/30fps 但 bitrate ~173kbps、0.2MB、抽帧全黑）→ 平台生成问题，重跑。
- 提交不明（无 job id / submission_unknown）先查平台历史，确认没建成功才重试。

## 6. 额度与验收口径

- 原片直换 3 模型比对时，每项目额度 白模 1 / HappyWan 2 / Wan 3.0 2 / 总 3；超了要 `--force-quota` 并获用户同意；用户审片后通过/作废按目录归档（`finished/<批次>/通过/`、`finished/作废/`），原始产物留在 `pre/<项目>/out/`。
- 成片交付：`video-post/scripts/post.py --audio-from <原片>` 混原声 + `lark-cli drive +upload` + p2p `--text` 发链接（见 `lark-cli-send-media-and-markdown.md`）。
