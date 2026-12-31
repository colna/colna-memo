---
title: Aera 本地服务/console 踩坑（内存态任务、BodyLimit 2MB、umi 代理吞前缀、AUTH_SECRET）
date: 2026-12-30
tags: troubleshooting, aera, rust, axum, umi, sqlite
---

# Aera 本地服务 / console 踩坑

2026-12-30 开发 Aera（`/Users/colna/WORK/aera`）时踩的，都在当天修掉。

## 1. 内存态 store：重启即丢任务/视频池

- `aera-server` 任务、视频池记录都在内存（migration SQL 已备但未接）。重启 server 修 bug 后 `task_48d83b3e…` 消失（对象文件仍在 `.aera/objects`、成片 `out/`）。
- 处理：从 `.aera/objects` 找回素材用 curl + admin token 重建任务；商品名/描述/价格等原输入无持久化只能按图推断。
- 教训：别在跑任务时重启；后续先落持久化。

## 2. 上传 >2MB 报 500/413（axum 默认 BodyLimit）

- `/api/v1/upload/video` 用 `axum::body::Bytes`，axum 默认 2MB 上限 → PNG >2MB 直接拒（浏览器显示 500，服务端日志 413）。
- 修：路由加 `DefaultBodyLimit::max(120MB)`（前端已有 100MB 视频 / 10MB 图片校验）；单测改上传 3MB。

## 3. umi dev 代理 `"/t"` 吞掉 `/tasks` 前缀

- `.umirc.ts` 写 `proxy: { "/t": ... }` 会把 `/tasks` 当目标转发到 8080 → 直访 `/tasks` 404。
- 修：改成 `"/t/"`。

## 4. 重启后「未登录或登录已过期」401

- `state.rs` 里 `AUTH_SECRET` 未配置时每次启动随机 uuid → 重启后旧 token 验签失败。
- 修：`.env` 写固定 `AUTH_SECRET=...`（本地 dev 值即可，不要提交真密钥）。

## 5. 大文件上传/直链

- `/api/uploads` 传 8–9MB 1080p H.264 参考视频会超时（`urlopen write operation timed out`），重试也挂 → 压 crf25/crf27 到 3–5MB 再传；或先走 `/api/uploads/sign` 预签名直传 OSS 复用 `uploaded_urls` 透传。
- 上传单测/接口 `local_upload` 的嵌套 key 父目录不存在会保存失败（已修：建父目录 + 拒 `..` 与空段）。

## 6. 其它

- Aera 前端详情页依赖后端返回 `video_url`/`cover_url`，之前从未提供 → 页面看不到成片；`GET /api/v1/objects/{*key}` 支持 Range 206 + 路径穿越校验。
- 临时隔离端口（18080/18081）跑真实复跑避免重启共享 8080；任务快照写文件（内存态随隔离服务停止而丢掉）。
- 12-30 `opencode run -m openai/gpt-6.3-astra` 403 是 OAuth 刷新问题，见 `opencode-astra-oauth-service-proxy.md`。

## 7. 2026-12-31 切换服务时恢复任务且不触发下单

- 任务仍在内存。停机前确认无运行中任务，逐条保存 `GET /api/v1/aigc/tasks/{id}` 的 data，另查视频池、商品、短链、提示词版本及配置。任务详情省略 input，可从 context 的 input_* 字段还原，剔除流程批注 input_review_note；保留原 context、artifacts、id、时间和状态。
- 先用相同对象目录的临时端口验证，再切换；登录后 `POST /api/v1/aigc/tasks/restore` 可恢复快照，不会启动 worker。该路由会覆盖同 ID，先查重，禁止用新建、resume 或 review 代替恢复。再逐条比对详情、订单号、成片 SHA、视频 Range 及视频池条数。此次两条记录完全还原，库为空；不代表已实现持久化。
- Popost 分镜联络表可能带相邻镜的过渡画面。按索引和帧区间绑定，露脸证据越界要退回标注。检查首次露出应逐帧区分部分可见与完整展示；自动 QC 也可能把 SRC 水印归到 OUT。原始结论与逐帧复核分开保留。

## 2026-12-31 生产 FFmpeg 5.1 select 解析报 Cannot allocate memory

- 症状：视频各段生成并合成后，qc_frames 的 FFmpeg select 报 Error while parsing expression / Failed to inject frame into filter network: Cannot allocate memory。生产容器 memory.events 里 oom/oom_kill 都是 0，drawtext 可用。Debian 5.1.9 通过 99 项，101 项及以上平铺的 eq(n,k) 相加失败，macOS 新版可通过。
- 修法：aera-media/src/timeline.rs 的 frame_selector 每 16 项加括号分组，再把各组相加。相同生产镜像和实片实测，原 240 项平铺失败，分组输出全部 12 张 5×4 联络表。Rust 集成测试同时断言表达式深度和 240 个原始 PTS 完全一致。不要减采样或改计费输入。
- 运行恢复：UI stage 是当前执行批次入口，失败后应核对 context._flow.next。若 done 已有 video、next 是 qc_frames，先保存完整任务 JSON、成片和订单并核对指纹。版本更新前确认无运行中任务，内存态丢失时通过已授权 restore 恢复原 task id 与对应 input，再由 resume 仅执行未完成的质检。

## Popost 最后一段时序不符：容器尾点四舍五入

- 生产 Debian FFprobe 读同一 MP4 时，format.duration 33.634，视频轨 1009 帧/30 fps=33.633333…，Popost motion-guide 在轨道尾点自动截断，proof.to 与请求的 --to 差 0.667ms。源片及灰度引导 SHA 都正确，仍报“第 6 段动作引导来源或时序不符”。
- runner/popost.rs 的 guide_end_matches 保持中间边界、起点、素材和引导摘要严格相等。仅允许片尾时间早于容器不足 1ms 且与实测 frames/fps 一致（浮点误差 <1e-8）。验证精确尾帧、错误轨道、伪造时间、错中间切点与无时间；从 swap_parse 续跑只重制引导，没有付费视频单。

## 2027-01-01 引导首帧偏移与 FFmpeg 5.1 容器时长

- 第五段清理失败的另一个原因：Popost 按 44.067–56 秒生成引导，首帧时间 0.041016，286 帧，视频轨时长 11.916667。服务器 FFmpeg 5.1.9 计入前置空时间，format.duration=11.959；重新编码归零后 format.duration=11.917。macOS 两次均显示 11.916667，光在本机测难以发现。
- aera-media/guide.rs 使用 ffprobe 独立校验视频轨时长、解码帧数、编码帧数与 24fps，不比较跨封装的 format.duration；按首帧偏移修正轮廓时钟。偏移超过一帧或丢帧仍失败。真实第五段和手部轮廓回放 286→286，服务器从 swap_parse 重做尚未确认的引导。

## 2027-01-01 原始素材只多一帧：合成越界且 running 不结束

- 视频 N 帧只有 N−1 个相邻运动样本，quiet_skips 需读取 i−1 和 i。候选末点是 min(keep, motion.len().saturating_sub(1))；多一帧且视觉要求保留末帧时不能访问 motion[keep]。
- 旧服务未监管任务的 tokio::spawn，panic 后中间状态未保存，会长时间显示在执行入口。核对 docker logs、原订单回执、完整素材及 SHA，确认后台没有活动任务后恢复原断点，不删除 .popost 订单锁。新版本保存每个节点和逐段回执，worker 中断标失败，核对后可续跑。

## 2027-01-01 单 worker 遇到同步 FFmpeg 导致控制台超时

生产仅一个 Tokio 工作线程时，连续抽帧会让登录和详情请求超过 30 秒无响应。spawn_media_run 先由外层获取 task_limit 许可，再 spawn_blocking 内用当前 Handle.block_on 推进媒体工作流，HTTP 与异步定时器仍由原运行时负责。复现用 TOKIO_WORKER_THREADS=1、本机真实原片与假生成端点，核验执行中 task GET 延迟及节点推进。
