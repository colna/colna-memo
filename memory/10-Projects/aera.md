---
title: Aera（TikTok 爆款视频复刻平台）
date: 2026-12-30
tags: [project, rust, aera, video-replication, tiktok]
---

# Aera

- 仓库：`/Users/colna/WORK/aera`（Rust workspace：`aera-core` 流程引擎/模板/运行时/复刻、`aera-media` ffmpeg 封装/时间线、`aera-speech` Whisper + CAMPPlus、`aera-aigc` 多协议模型适配、`aera-fetch` 内容获取/商品/社媒、`aera-server` + `apps/server` bin；pnpm workspace：`apps/console` Umi、`apps/admin` Vite、`apps/web` 占位、`packages/ui` 紫色主题 `#7C3AED` 对齐 Vela）。有 `origin/main`。
- 起源：从 `ec-op-platform` 复刻「AIGC 流程引擎 / 视频池·商品·内容获取 / 声音与质检」能力，Rust 重写；竞品拆解 `vku1.com`；docs 四件套。
- 本地运行：`cargo build -p aera-server-bin` → `./target/debug/aera-server`（8080，日志 `/tmp/aera-server.log`）；console `pnpm dev`（5173，日志 `/tmp/aera-console-dev.log`）。**内存态 store：重启即丢任务/视频池记录**（文件仍在 `.aera/objects`、`out/`），见 `30-Resources/troubleshooting/aera-server-gotchas.md`。

## 2026-12-30 进展

- **首版落地**（commit `cd9584c`）：cargo/pnpm 测试通过；Store 内存态、CAMPPlus 需 `--features sherpa`、视频模型需真实渠道。
- **复刻工作台**（`6b49580`/`c252954`/`a50ddc4`/`3e694ee`/`b26fbfb`/`0c9031b`）：页面改 vku1 式三步（01 选流程 → 02 素材上传（视频/图片拖拽/多选，单类最多 6 张、全任务 7 张）→ 03 复刻信息）+ 右侧配置栏；四流程 schema `pages/tasks/config.ts`；`/api/v1/upload/video` 加 `DefaultBodyLimit::max(120MB)`；`local_upload` 嵌套 key 建父目录 + 拒 `..`；加 `GET /api/v1/objects/{*key}`（Range 206、防穿越）；任务/视频池返回 `video_url`/`cover_url`。
- **Aera 复刻 V2**（未提交/未重启共享 8080）：
  - `aera-core/replication.rs`（镜头/事件/生成片/台词约束/`ProductProfile`/`product_visible`/安全镜头边界分段 ≤8 段/接缝锚点）、`prompt_seeds.rs`（商品身份特征抽取+时间状态约束+失败修复指令）、`flow.rs`（`swap_product_profile` 节点）。
  - `aera-server/runner/reference.rs` 接通 `swap_source`/`face_scan`/`growth_source_analyze`/`face_prepare|trim`/`qc_frames` 到 `aera-media::measure`；`NodeType::Video` 按 `batch_mode` 逐段截源视频、严格模型不静默降级/裁短、四张身份图与源视频真实提交；`assemble` 按小数秒拼接保留音轨；`qc_gate` 校验哈希/时长/事件/锚点/接缝/商品标记，失败禁止入池，`repair_review` revise 按失败事件/接缝定向重跑（最多 1 次）并复用其余段、验哈希；artifacts 记每段 model/job_id/fingerprint/用量/修复次数；runtime 打回清下游旧输出；`aera-media` `remove_segments`/`mux_segment_audio`。测试 69→77 passed。
  - **真实复跑**（隔离端口 18080/18081，未重启共享）：task_12bb91（香水）→ task_9acc923a 两段 wan-3-0-r2v 生成 17.6s、QC 失败 → repair_review 重跑 1 次仍失败（商品身份/事件节奏/切点）终止于 repair_review，未入池。对照 Popost 4.6.36 原生复刻（`scripts/popost_aigc.py`，12-31 00:07 进一步对照）。
  - **社媒链接获取**：`aera-fetch/social.rs` 支持 14 个来源（TikTok/抖音/小红书/Instagram/X/YouTube/Threads/LinkedIn/Reddit/Bilibili/微博/Lemon8/快手/微信视频号）；yt-dlp + 公开页 OG/JSON-LD 兜底、域名/公网校验、300MB/5min、不内置凭据；`GET /api/v1/fetch/platforms`、`POST /api/v1/fetch/video`（保留 `/fetch/douyin` 别名）；`pages/fetch` 14 平台列表 + 分享文案提链接 + 视频预览 + 「用此视频去复刻」。YouTube 本机无 cookies 需 `AERA_YTDLP_COOKIES_FILE`。
  - 商品保真/事件验收增强：QC 必须给出 `before_at/at/after_at` 真实采样和前后状态、`product_visible` 必须 matched；高质量细节帧 + 商品多角度参考一起给 QC；失败按事件/接缝定向重跑并回写重试提示。
- **A/B 对照**（`out/ab-12bb91/`、`.aera/replications/ab-12bb91/`）：同素材同 target，Aera 白描复核 job `19841559-…` vs 原生 Popost 4.6.36 job `1977219c-…`；Aera 分镜 9/9、动作 10/10；Popost 4/9、6/10；Popost compare 综合 0.503 vs 0.437；两组均未达五官细节全通过；用户确认估算合计 ¥42.72（未查到实扣）。
- **相关排错**：`opencode-astra-oauth-service-proxy.md`（GPT Astra 403）、`aera-server-gotchas.md`、`video-gen-prompt-obedience-boundary.md`。

## 2026-12-31 默认流程及本机服务

- 默认爆款复刻 `aigc_popost`：独立 Popost CLI 4.6.36 测量帧边界、每镜联络表；Aera 对齐标注、审核原图与时长费用、一次整片生成。长于 15 秒的源片按模型可用性选 HappyWan；不适配则停止。保留 `aigc_swap` 和需单独确认的 `aigc_popost_face`。不要自动付费修片。
- 8080/5173 已切换重启，6 条流程。旧终止任务及 task_46dc61… 已通过 restore 导入。重启前快照和本轮证据在 `.aera/replications/ab-12bb91/one-pass/`，视频与同时间对照在 `out/ab-12bb91/popost-single*`。内存态限制仍在。Aera 尚未 commit/push。
- 样片的同计划复核：分镜 9/9、动作 9/10、脸部 0/4，商品跨镜头瓶盖不连续。任务自己的 15 区间计划动作 9/11，需保留两个口径，不得据此宣布达标。见 [当日工作日志](../50-Daily/2026-12-31.md)。

## 2026-12-31 更新：灰度引导、脸与发型、aera.uno

- 已修改并部署当前工作区（未提交）。aigc_popost 默认取原生 Popost 的 describe 和 motion-guide。长片按镜头边界拆为 2–15 秒灰度引导，整片一次请求；生成模型不再直接取彩色原片。人物原图指定五官、发量、刘海、分缝、脸侧和肩前头发。审核暴露引导和外观描述，质检按镜头检查发型、商品和身份。aigc_popost_face 仍只修面部。本轮逐帧局部修发是单片后期，不是云端自动功能。
- 已部署吉隆坡轻量机 47.250.210.196 /opt/aera 独立 Docker Compose，https://aera.uno/tasks 控制台，/admin/ 内部后台。AERA_PRIVATE=1，仅本组织内使用；现有渠道已授权同步，勿把配置、会话或素材写入 git。未将历史素材搬至公网。重启前务必保存内存态快照。见 [当天工作日志](../50-Daily/2026-12-31.md)。

## 2026-12-31 19:39 默认流程改为动态分段

- 线上与本机均更新为 7 个流程。aigc_popost_segments 是默认，aigc_popost 整片、aigc_swap 传统分段与成片局部换脸独立保留。用户明确要求按内容决定段数。2–120 秒、60 镜、单条灰度引导 2–15 秒，完整动作、独立场景和商品出入镜影响切点。人物照按上传顺序共享，纯商品手部演示可不传；当分镜有脸或头发，缺图会阻止生成。每个片段一笔 Studio 订单，独立回执；生成审核需提交 paid_guide 为本次第一条动作引导 key。静音优先 HappyWan；保留末镜转场由平台自动处理。
- 生产 /opt/aera/current → releases/20261231-dynamic，上一版 releases/20261231-cast。应用仍用内存保存任务与视频池，重启前先快照并逐条恢复。

## 2026-12-31 20:14 生产质检兼容修复

生产 current 现为 releases/20261231-dynamic-qc。Debian FFmpeg 5.1 的 select 长表达式需分组，复刻分析实测已覆盖全部 240 帧。香水版从 qc_frames 恢复后验过原成片与订单未变，详见 [排查记录](../30-Resources/troubleshooting/aera-server-gotchas.md)。

## 2026-12-31 20:26 长片尾点校验

生产 current → releases/20261231-dynamic-clock，前一版 releases/20261231-dynamic-qc。保留全部 3 条线上任务，从 swap_parse 恢复洁面源片的帧时钟校验。2–120 秒动态分段兼容 MP4 末尾不足 1ms 的容器取整，Popost 真实帧数和时长、两端指纹仍校验。

## 2026-12-31 生产样片验证

生产默认流程已输出香水、粉晶键盘、洁面三条静音原片，均停在 `repair_review`。平台分镜/事件抽样：香水 15/15、13/14，键盘 43/43、15/23，洁面 17/17、8/11。键盘有连续操作未完成；洁面有标签和数量跳变，部分动作分混入商品判断。成片和订单证据位于 `out/platform-cases/{perfume,keyboard,cleanser}/`，见 [当日记录](../50-Daily/2026-12-31.md)。

## 2027-01-01 02:40 商品结构及独立质检上线

- releases/20270101-structure 是本轮生产版本。默认视频复刻上传商品原图，按商品结构、可见面、核实部件、操作和出镜上限规划，清理动态灰度引导，审批校验 confirmed_product。静音分段检查实际动作尾部及渐暗，快动作连续帧，分镜、动作、商品与人物分开判定。原有 3 个生产任务已经保留，正在执行用户授权的两条新验证，请在发布前确认无运行中任务。

## 2027-01-01 02:57 商品适配与单段重做合并

生产已为 releases/20270101-structure-hands（上版 20270101-clips）。确认保留单段重生成及既有页面，5 条任务快照恢复；取源片手部剪影依赖 uv 离线的 MediaPipe/OpenCV，与已有 face_pass 同版本。改编镜头的动作和事件使用影像证据允许的操作替换，避免原片不兼容操作描述回流。审核可提交 source_sha256 和 annotation 的结构化批注，仍走所有校验，不发起未确认的视频订单。

## 2027-01-01 03:06 当前版本

生产 releases/20270101-structure-clock，保留单段重做与商品规则；按实际视频轨而非容器总时长核验脱敏引导，防止首帧偏移造成误报。

## 2027-01-01 07:16 默认引导和断点恢复

生产 releases/20270101-product-views，上版 20270101-structure-clock。默认流程在已审核视角中选图，区分包装与实物；projection 可将原图可见特写按框与角度写进灰度引导，保留手部和时间，订单回执可查 product_image_indices。修复一帧余量的合成越界，节点级记录任务进度。真实生成中，重启前务必先核对运行任务及完整快照。

## 2027-01-01 07:33 当前线上版本

生产 releases/20270101-paired-camera，拍摄几何按每镜一图三排 SRC/OUT 对照，回传时钟可校验，任务在独立线程按原信号量运行。原 6 条任务保留，两条新的实拍结构引导已同轮提交，不能在运行时切换版本。

## 2027-01-01 09:33 生产手持校验及细节图

发布版本 releases/20270101-grip-legends，上版 20270101-paired-camera，保留全部 6 个旧任务。默认方案 projection.grip 绑定商品上的手持接触点，额外检查 support、occlusion，detail_of 指回整件商品原图，legends/readback 顺序和原文不符时拦截；不对成片补字或覆盖。正在运行 guard-v3 两个生产任务，不能动 paid.lock 或重启服务。

## 2027-01-01 11:55 智能并行生产上线

current 为 releases/20270101-smart-parallel，上一版 20270101-grip-legends。生产 Compose 默认 2 条任务同时推进、全站 3 个在途生成名额，分别由 AERA_MAX_RUNNING_TASKS 和 AERA_MAX_VIDEO_JOBS 控制；高负载本地媒体处理另限 1 个。AERA_MAX_VIDEO_COST_CENTS 可选，限制智能分段单次确认的预估视频费（分），默认不设数值上限。依赖按上一段的实际场景参考窗口判断，失败时暂停同批新单并继续收集已付订单。旧站点和八个任务均已恢复。回滚先核对队列空闲和最新任务快照，上一版 Compose 备份在本次发布目录的 compose.before.yml。

## 2027-01-01 12:54 平台默认流程与香水回归约定

用户要求全程使用 Aera 真实平台流程验证平台通用生成效率与正确率，不能靠单片修补。每次升级后必回归香水 task_0b4692ccbb5e40688c7e912b9c1914af 的原片、6 张人物图及 1 张商品图；仅复用原始输入，不携带 review_note 或覆盖旧任务。管理后台“智能分段 · 首轮表现”统计来自 /api/v1/admin/overview.replication，首轮包含模型请求和平台处理时间，不含人工审批及任务入队等待；已人工介入的历史 8 任务不计为自动成功。首轮结果以 artifacts.first_run 为准，后续重做不能覆盖。

## 2027-01-01 13:07 独立拟定源片与目标实物

生产 current 指向 releases/20270101-auto-3，上一版 20270101-auto-2。默认分镜先只看源片再按镜号匹配实物，step-swap_shotlist-output_observation 可查原观察；实物匹配和四项独立质检共享 2 个并发许可。生产回归香水 task_4224427aebf34b978e0a380ca6d6b73b、洁面 task_3a61e6418e77409c837357b8e6526bf7、键盘 task_d5645ceb83cd44af9c5c20e2eafc5334，均使用原素材，无历史批注。

## 2027-01-01 13:17 通用动作与遮挡修正上线

生产 releases/20270101-auto-4，上一版 auto-3。保留 16 任务及 54 条订单记录，162 Rust、12 Vitest、9 Python、lint/type-check、Docker 构建和站点校验通过。引导仅在可验证的情况下投影目标实物，动态人像遮挡和接取动作优先原生灰度轨迹，继续校验实物图和部件；一个镜头内的不同事件不再统一改成同一展示动作。回归任务：香水 task_a1dfe4938d024cc9ab297786bfde36cc、洁面 task_f3ebc03d45704b4aa1809a500b63bb78、键盘 task_bdac8c88f3854e7c899bda60d12e7f2d。

## 2027-01-01 13:29 auto-5 版本及回归

生产 current 为 releases/20270101-auto-5（bd8ac1ae48cc2403），上一版 auto-4。香水 task_191b30058fc04bf0a1c68ceb8f404a85 已确认无修改原始生成；同版洁面 task_47ac1130bd5e48db8a5680c96bc80114、键盘 task_77e5910a20fa4358ab5fe2cfc53c9247。任务数超过 20，今后发布快照必须分页取全，临时发布脚本已改一次最多 100 条且校验 total。

## 2027-01-01 14:11 智能分段 auto-7

current 为 releases/20270101-auto-7（4fbd48e178706251），上版 auto-6。公开站点、鉴权、25 个旧任务和管理端首轮统计已验证。支持首轮标注阶段短暂错误、缺漏镜号的定向复核，接触关系保留，连续两个审核关直接切换，不排入视频队列。全新默认任务香水 task_dcb6aecf226c4044879b313e30c0791d、洁面 task_46c6a370ba39416d9de6c083f1f10a5f、键盘 task_fda7d54e38104118846defa027638083。

## 2027-01-01 15:06 auto-9 正式版本

current 为 releases/20270101-auto-9（062898046e1a0205），上一版 auto-8。部件操作按已确认的视图、部件和 operations 编号选择，保留旧原文。首镜商品揭示、人物是否入画切换等情况跳过上一段场景图，历史订单保持旧输入。商品事件缺 motion / support 时复读相关原片页，只补白名单值，不能改时钟。管理后台 https://aera.uno/admin/ 的“首轮表现”展示新任务的真实初次结果。

## 2027-01-01 15:39 原生人物接触与缺失报告复核

current 为 releases/20270101-auto-10（78fd12775860158b），上一版 auto-9，任务备份恢复为 35 条。人像与单件整体展示同时出现时自动规划采用原片灰度运动及位置清理，保留商品图、操作校验和读回；非人像的投影仍校验支点。手指动作与实物运动单独建模，整份动作报告只有摘要或漏 ID 时只再读对应证据一次。首轮保持原始结论，质检重跑单独计数。

## 2027-01-01 15:51 auto-11 发布

current 为 releases/20270101-auto-11（16e56b70e3f25990），上一版 auto-10。对逐帧读取的短片动作，源片可选 peak_at 恰等于排他终点时保留整个时间窗口、删除无效源提示；OUT 质检仍要求视觉实际读回峰值。初标与复核共享原生首帧时钟。无实际可验证 grip 的手持整件不贴商品照片。平台香水 task_155d6d15c14042e59b978a74e1ae6df4 / 同输入复测 task_64d44c53de3e42aba8d891dea622abf7，洁面 task_f781e3eece9b4f5fbdeb2430ca71573a，键盘 task_f9c96da2ca884b498c93c1cbde09d070。

## 2027-01-01 17:22 auto-12

生产 releases/20270101-auto-12（2681ffe13490143f，前版 auto-11）根据本镜 setting 编排场景。香水 task_f5f2b7490f4e41a29073c727edfa9019，洁面 task_b51320acd7ce469cb553da6adb0d732a，键盘 task_b42a38f485ef4b17a62b3893683a9745 均未付费。需隔离事件复核、修正承托状态与件数减少时的适配。

## 2027-01-01 17:53 auto-13

生产 releases/20270101-auto-13（64f624703165f2f9，前版 auto-12）。按 ID 重读事件时间证据和承托，保留 initial_observation、timing_evidence 和 motion_evidence；原片计件和商品适配独立核对，增加 retained_support、ProductView.legends。香水 task_fc4bd0194dd54bdc83ca6e19d811feba，洁面 task_35b40684565b4f64baf8cf3f0e6ae42c，键盘 task_69bc3da697a14543add32110e5ff5e2e。

## 2027-01-01 18:31 auto-14

生产 releases/20270101-auto-14（edf8cb07625ad697，前版 auto-13）。平台任务香水 task_db3a800187a5436ebdf40e9da2276730，独立复测 task_43f5dcbf6a7740e38a6be0ba470ffe2d，洁面 task_a0aa3c26d49747e983d115039214ae29，键盘 task_ff3dcd8dd4844645be624c85e2a4fd59。只有香水复测已确认付费。

## 2027-01-01 18:50 auto-15

当前 releases/20270101-auto-15（0340485b047a7750）。211 测试及 lint、类型、构建通过。香水 task_647f4fa032274cfcb52adac437826c51、SK-II task_007d0800af1445cd989364e868b26454、雷蛇 task_2a59c3cb5dcb44dba142c79c11613ffe。观察：短镜头跨镜取帧已在香水第 3 镜实证解决；动作峰值仍未复用首帧精度规则，复读镜头选择范围未完全覆盖承托校验。

## 2027-01-01 23:20 视频换脸改为模型成片直出

- `aigc_popost_face` 的 `video` 节点由 `face_pass_compose` 改为 `face_pass_finalize`：直接采用 Wan 3.0 donor 成片，保留模型输出帧率/画幅，铺回底片原声（`apad` 防短音轨截视频）。QC 改为核对目标人物五官/发型并检查动作、镜头、服装、商品、手部、场景和声音保留；`coverage.mode=donor`，时长按计划校验。`scripts/face_pass.py` 同步修复孤立双脸误检。
- 生产已发布 `releases/20270101-face-donor`（前版 auto-20），75 条任务已恢复，容器 `/app/scripts/face_pass.py` 已更新；无付费调用。

## 2027-01-01 23:40 auto-21 已部署，回归暂停

- 最新发布 `releases/20270101-auto-21`，保留换脸直出，支撑复核复用原片连续帧，缺失视角的非人物展示允许一次安全的单件动作重排。恢复 78 条任务和 98 份视频回执。用户要求停回归，仅部署，本轮无新增订单。见[当日记录](../50-Daily/2027-01-01.md)。

## 2027-01-02 00:35 七阶段复刻本地完成

默认 aigc_popost_segments 增加 source_story、action_script、product_keyframes。商品部件操作要求接触位置及有证据的前提、手势和结果。第一次白描审核通过须携带 confirmed_script + keyframe_count，按出镜镜头各 1 张；生成后独立核验，灰度引导保留原图比例并按核验位置调整重排镜头；第二次视频审核仍用 confirmed_product + paid_guide。R2V 附图不保证硬锁时间，最终仍核对原图和真实 OUT。已用本地模型替身、Popost/FFmpeg 和 Chrome 验证；线上仍是 auto-21，未部署或恢复实单回归。

## 2027-01-02 22:26 profile-marks 单独上线

现网 releases/20270102-profile-marks（前版 20270101-auto-21）仅包含商品视图 marks 字符串数组兼容及提示字段澄清。原有任务、回执、站点及流程保持。发布 Linux SHA 02c51c19c51c111e378e494ee589016a6a70548a75d458789ac5cda5022796af；隔离构建目录 aera-profile-jb9c6rrr/hotfix，服务器任务备份 /opt/aera/backups/20270102-profile-marks。七阶段仍仅本地。task_4276ebf0623e4c208c6425a9a75e9999 已续跑到分镜审核，解析通过，第 43 镜操作映射待核实。详见 [当天工作日志](../50-Daily/2027-01-02.md)。

## 2027-01-02 23:16 分镜审核证据与复核记录

后端及控制台发布到 `releases/20270102-relabel-review`（接替 profile-marks，保留 22:51 的控制台改动）。Linux SHA 96be5674b505a80dcff647d029d6ca062aacaeed8cf0e0cf932393372f3c4528；隔离目录 aera-relabel-ejrdrh_l/{backend,frontend}。`/opt/aera/backups/20270102-relabel-review` 是发布时的 79 条任务备份，此后已有新的人工打回，不可直接覆盖运行中的任务。仍是原分段流程。`popost_relabel` 仅允许 revise/kill，普通文字批注返回 swap_shotlist，完整重标并校验；分镜校验通过后进入 whiteboard_review，视频另需 requirement_review 确认。切换预览镜号不会限制处理范围。用户要求具体任务只通过平台正式审核，不代为决策、打回、续跑或付费。详见 [当天工作日志](../50-Daily/2027-01-02.md)。
