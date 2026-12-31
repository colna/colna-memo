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

## 2026-12-17 / 18 增量

### 产品/前端大改

- **拆成两个站**：原 `apps/admin`（Umi+Astryx 控制台）更名 `apps/console`（`@vela/console`，`console.vela.makeup`，用户控制台）；新建 `apps/admin`（Vite+React 19+antd 6，`admin.vela.makeup`，内部状态看板，账号密码走 `/v1/internal-admin/login`，token 存内存 12h，账号来自 `VELA_INTERNAL_ADMIN_USERNAME/PASSWORD`）。`admin.vela.makeup` 一度被改成白页保留，后由新 admin 接管；Caddy 挂载 `/srv/console` + `/srv/internal-admin`。
- **UI 仿 Crun 风格**：白底/Poppins/蓝 `#2563eb`/236px 白色侧栏；登录页双栏；console 页面去模型名/供应商名（「阿里云语音合成」→「云端语音合成」，不显示 qwen/deepseek）；侧边栏「账号管理」→「直播间管理」；设置页整页移除；「话术本」下线由独立「脚本管理」页（`broadcast_scripts` 表，migration 0012；`douyin_accounts.script_id`、`push_jobs.script_id`）取代。
- **共享组件**：新增 `packages/ui`（`@vela/ui`，基于 antd 6.7.4 封装原 Astryx API：Theme/Button/Card/Table/Banner/Badge/Input/Selector/Switch/Dialog/HStack/VStack 等）；console 与 admin 用，官网 `apps/web` 仍 Astryx。表格 `scroll={{x:'max-content'}}` + 操作列 `fixed:right`，单元格 `white-space:nowrap`，sticky 列背景 `#fff`（否则滚动透底）。
- **公告**：migration 0015 `announcements`；console 顶部 sticky 公告条从右向左 marquee（70px/s、两端渐隐 mask）；admin 公告管理 tab。
- **Google OAuth 登录**：`/v1/auth/providers`、`/v1/auth/google/start|callback`，migration 0009（`users.password_hash` 可空、`google_sub` 唯一、`oauth_states`）；按 `google_sub`/邮箱关联或创建用户；`VELA_CONSOLE_ORIGIN` 做重跳；Google Cloud OAuth Web 客户端 `Vela Console` 回调 `https://console.vela.makeup/v1/auth/google/callback`。`VELA_ALLOW_REGISTER=false` 时新用户仍拒。
- **邮箱验证码注册**：阿里云 DirectMail（域名 vela.makeup DKIM/SPF/DMARC/MX 验证，发信 `noreply@vela.makeup`），后端 `mail.rs` 手写 SMTP（465），`POST /v1/auth/send-code`（6 位码 10 分钟、60s 限频、24h 20 次），migration 0008。**踩坑**：邮件头缺 `Date`/`Message-ID` 易被判垃圾 → 补上；投递明明 SendOk 但收不到时查对方垃圾箱。
- **Android 壳应用 `apps/mobile`**（Flutter，仅 Android，iOS 目录已删）：登录控制台账号 → 推流任务列表/手动粘贴 m3u8 → just_audio + just_audio_background 后台/锁屏播放、3s 重连、`allowAudioPlaybackCapture=true`。
- **口播语料与 prompt**：监听 11 个抖音直播间 30 分钟用 Qwen3-ASR-Flash 转写（`live-transcripts/douyin-live-20261217-2252.md`），据语料统一优化所有 prompt（15~30 字短句、口语连接词等）；欢迎/感谢/报时改 AI（失败回落模板）；`polish-tone` / `polish-script` AI 润色（**曾短暂扣积分后按要求撤销**）；migration 0014 `usage_records.session_id` 按一次推流/场次聚合。

### 排程与评论回复（A 方案）

- 评论回复不再打断整段口播：`split_spoken_sentences`（单句 ≤24 字 ≈4~6s），脚本行也按短句拆 play_item；`PUSH_SYNTH_RESERVE_MS` 25s→3s；Done 后按执行器队列片段精确推进（`push_wait_for_advance`），一次只预取一句；`enqueue_reply` 只丢执行器未播预取句、保留当前句，回复按句排到队首；push 转发带 `x-item-id` 分段；runner 按 item_id 分段缓冲 + `/drop-pending`（`/flush` 已移除）。
- 房间号可选：不填跳过弹幕采集（`LiveHandle{adapter:"none"}`）；migration 0011 `push_jobs.account_id` 可空 + 前端「链接直播间」开关（关时用补充说明做素材）。
- **音色试听预生成缓存**：migration 0013 `voice_previews`（key `pv:<provider_voice_id 小写>` / `id:<uuid>`）；启动/导入时串行 1.2s 间隔预生成 + 429 退避；`preview_voice` 命中即返回 WAV（`max-age=86400`）。线上 107 个去重音色 89 个预生成成功，18 个旧标识返回 400 不可用。按钮「试听」→「播放」。

### 积分 / 内部看板 / 阿里云账单

- migration 0010 `points_system`（user_points / recharges / usage_records / upstream_keys）；`vela-tts::TtsMetrics` 记 tokens；`QwenTts` 改为上游 Key 池（轮询 + 401/429/5xx 冷却 60s 切换）；`push::create_job` 余额 ≤0 拒；控制台「积分与用量」页。
- admin 多页：概况 / 推流看板 / 积分设置 / 订单 / Token 池 / 公告 / 阿里云账单；`/v1/internal-admin/push-jobs`、`/orders`、`/usage-stats`（`from/to` 北京时间、今日按小时折线）；**`aliyun-usage`**：自实现 ACS3-HMAC-SHA256 签名调用 ModelStudio `GetBillingOverview`/`GetBillingTrend` + BSS `QueryAccountBalance`，`groupBy` 须 JSON 数组 `[{"code":"BASE_MODEL"}]`、`timePeriod` 须 JSON；RAM 需 `AliyunBSSReadOnlyAccess`。阿里云按量付费 **T+1 出账**，当天消耗不会立刻改余额。
- 删 `apps/script-agent`、`VolcengineTts`、`CrunTts`（生产只走 aichat + QwenTts）；管理页脚本模板已下线（`script-agents` 等旧能力保留接口）。

### 故障：云推流「运行中」但没声音（LLM 走 Mac 隧道断）

- 任务 `cb1e8fde` 16:23 启动 16:25 已 stopped，`play_items` 0 条、无 TTS 合成日志 → HLS 全静音。
- 根因：`vela-aichat` 期间所有 `/api/generate` 502；`nacn.presence0.com` 经 Mac 反向隧道（17897→Clash 7897）全部 reset；Mac `/tmp/vela-tunnel.log` 连续 `connect to host 47.250.210.196 port 2222: Operation timed out`。隧道恢复后正常。
- 待改进：LLM 依赖 Mac 隧道太脆弱；LLM 失败时任务仍显示运行中且 `last_error` 为空，用户得不到静音原因。

## 2026-12-19 / 20 增量

- **阿里云账单余额不变**：不是 bug，免费额度（~100 万 token / 90 天）+ 按量付费预占月结，详见 `30-Resources/troubleshooting/aliyun-billing-api-and-directmail.md`。
- **admin 用量页加金额**：`fmtYuan(pointsCost, perYuan)` 按 `points_per_yuan` 折算；顶部统计卡、今日小时图 tooltip、每日用量条、Key 表（今日/累计）、按类型/按用户表都带 ¥；`usage-stats` 的 `key_rows` 增 `today_points_cost`。「阿里云官方账单与账户余额」块移到「今日用量」之前。二进制 sha256 `a67994c8…` 上线。

## 2026-12-22

- vela 未提交改动（公告、用量按场次聚合、云推流短句排程/插队、admin 用量图表）已提交 `9571e24 feat: console announcements, session-grouped usage, and sentence-level push scheduling` 并 push 到 `github.com:colna/vela` main。
- `colna/vela` 与 `colna/aichat-hindsight` 已 clone 到 `/Users/colna/WORK/`；aichat-hindsight（`feat/ember-companion`）11 改 + 3 新文件已本地提交未 push。

## 2026-12-23 CR 修复 + 生产部署（vela `ab3c5be` / aichat-hindsight `a0fdcc0`）

- **vela CR V1–V7 + nits**（`fix/cr-v1-v7-nits` @ `97318ab` → 追加 `ab3c5be`，已合 main/push）：
  - V1 音频转发队列改用 `AudioMessage::Chunk / DropPending` 同序控制消息（drop-pending 不再绕过串行队列）；V2 `RuntimeItem.usage_recorded` 防撤回重排重复扣积分；V3 轮询复用静态 1s client + 3 次 miss 回退；V4 `VELA_PUSH_SYNTH_RESERVE_MS` 可配（默认 3000）；V5 `my_usage` 限 90 天 + migration 0016 索引；V6 不改已上线 0014（避免 sqlx checksum 冲突），新增 0017 回填修正；V7 console 公告 delay 取 max(duration_secs, max(4, marqueeSecs))。
  - 跨仓 token：`AICHAT_GENERATE_TOKEN`，vela 调 aichat 带 `x-push-token`，401/503 明确报错；两仓必须同批发布且配同值 token。
- **aichat-hindsight**（`fix/api-generate-cr` @ `a22bbb5` → `0d64284` → `a0fdcc0`）：只恢复通用 `POST /api/generate`（不引入 Ember/companion）；修正文重复（只取 `plainTextParts`）；token 鉴权（未配置 503 fail-closed、错 401、常量时间比较）；`temperature` clamp 0..2 / maxOutputTokens 64..4096 / prompt ≤24000 / system ≤8000 / body ≤256KB(413)；错误统一 `{"error":"..."}`；`catch (Exception)` 前透传 `CancellationException`；默认 persona 统一 `coco`；测试 1803 passed。Ember 已取消，`feat/ember-companion` 分支已删。
- **生产部署（47.250.210.196）**：
  - vela-server sha `4aa03009…`，迁移 0016/0017 success；console 新 bundle `umi.e9a925f0.js`。
  - aichat 大 jar 73MB：SSH 限速 ~20KB/s → 8 分片并行 `rsync --partial --append --inplace` 传完再服务器拼接校验；`docker cp` 替换旧镜像里的 `/app/app.jar` 后 commit 新镜像。
  - **坑**：force-recreate aichat 后 `/api/generate` 502（ConnectTimeout 到 nacn.presence0.com）——服务器 `/opt/vela/docker-compose.yml` 被仓库旧版覆盖，丢了 JVM 代理参数 `-Dhttps.proxyHost=172.20.0.1 -Dhttps.proxyPort=17897 -Dhttp.nonProxyHosts=...`。已线上恢复；**仓库 `deploy/aliyun/docker-compose.yml` 仍缺这组参数，待补**。
  - 回归 PASS：`/healthz` 200、aichat 无/错 token 401、正确 200 不重复；带 console 登录态 `/v1/ai/status|rewrite|reply` 200；内网 admin 凭据（`VELA_INTERNAL_ADMIN_*`）与 console 用户体系不通用（内部 token 只用于 `/v1/internal-admin/*`）。
  - 遗留：启动时 voice preview warm 18 个 qwen TTS 400/411 告警；`/opt/vela/.env` 的 `VELA_ADMIN_ORIGIN` 仍 admin.onia.asia。

## 2026-12-24 / 25 持续优化（多轮，均已 push main + 部署）

- **12-24 白天**（`f109399 -> 4f4e0cd` 合并推送，含 5 轮修复 + live-transcripts）：
  - 评论回复**分句串场**修复：`RuntimeItem.group_id`，`enqueue_reply` 保当前回复组剩余分句在前、新回复接后，超出保留数（`MAX_WAITING_REPLY_GROUPS=2`）的旧回复标 `skipped/superseded_by_reply`（commit `1bac637`）。
  - 自然度：`trim_pcm16_silence` 裁 TTS 首尾静音（留 30ms）；`PUSH_ITEM_GAP_MS` 400→120ms；`PUSH_SYNTH_RESERVE_DEFAULT_MS` 3000→4000；云推流 welcome/follow 低优先级（已有同类或队列≥3 直接丢，避免欢迎语积压）；`SPOKEN_SENTENCE_MAX_CHARS` 24→18。
  - 完整修复：按会话 10s 去重、最多接收 2 条不同问题并保留待答队列（满 4 按相关性替换、60s TTL）；剩余问题进入 `pending_replies`（`60a5b3f`）；`spoken_cut` 不在 ASCII 字母数字中间断开；`strip_model_codes` 去掉型号 code 及「型号是/为」标签；`reply_line` prompt 第 7/8 条（观众更正为准、不报型号价格、无依据说「还没确认」）；`guard_unsupported_reply` 兜底；跳过直播间官方号/「XX直播间」自己的弹幕；同观众 90s 内更正合并为「原问题（观众更正：…）」；匿名观众称呼轮换（这位朋友/新来的朋友/屏幕前的朋友…全局 15s 不重复）；未到句末标点的条目不可被插话重排；`SessionRegistry::wait_for` 缓解开播 welcome 早于会话就绪。
  - `voices.rs` 试听预热只处理 Qwen 支持的系统音色 + clone 音色（消除启动时 18 个 411 告警）；`deploy/aliyun/docker-compose.yml` 补齐 aichat `JAVA_TOOL_OPTIONS` 的 JVM 代理参数（之前只在服务器手改）。
  - **LLM 代理 systemd 加固**（`84cd6ce`）：`deploy/aliyun/forward_proxy.py` + `vela-forward-proxy.service`（Restart=always、开机自启）+ `vela-proxy-health.service/.timer`（30s 探 `http://172.20.0.1:17897` → `https://nacn.presence0.com/v1/models` 任何响应含 401 即健康；失败重启代理；仍不可达写 ALERT 到 `/opt/vela/logs/proxy-health.log` 和 syslog；可选 Feishu webhook `/opt/vela/proxy_alert_webhook`）。链路本质仍是 Mac+Clash SSH 反向隧道（launchd）。
  - `strip_model_codes` 补裸系词残留修复（`6f89fc7` / `0b2480f`）。
  - **soak 结论**（job eca22e3f ~2.2h）：play_items 1557 played / 0 skipped / 0 failed，WARN/ERROR=0；kill -9 代理后 2s 自动拉起直播未断；10s 突发批次回复顺序按 LLM 返回快慢（可接受未修）。
- **12-25**（`96871e6` / `5ef8ae1` / `b292cb1` / `f1ee011` / `fca6690` 等）：
  - 九房间语料二次分析（`docs/live-speech`、`scripts/live-style*.mjs`）：语速中位 329.8 字/分、句长中位 19 字；4 角色各选 2 例 few-shot、价格原文核对、称呼/感叹号预算。
  - **语音分层**（`speech.rs` 等）：文案风格与声音指令（`style_prompt`/`tts_instruction`）分离；可选热情/催单音色；语速默认 1.1、推荐按 330/300 估算；分句间隔 150–400ms、首尾 30ms 余量；欢迎/回复动态朗读。
  - **脚本润色**（`f1ee011`，见 `vela-script-polish.md`）独立 system + 分批 ~1500 字并发 2 + 结构/数字/单位/风险词核对；console 取消旧请求、上传新稿清模板。
  - 部署方式：`docker buildx build --platform linux/amd64 --pull=false -t <tag> --load .` → 提取二进制 → gzip/rsync 上传 `/opt/vela/build/vela-server` → `docker compose restart vela-server`（console/web dist 换目录后要 `docker compose restart caddy` 重绑 bind mount）；每轮重启会停旧场，需用 API 新建同参数 job 并换 OBS 地址。
  - 参考 URL：`https://admin.onia.asia/audio/<job_id>/live.m3u8`；ASR 排查用 Qwen3-ASR-Flash 对 HLS 切片转写。
  - 用户「push 然后接着做 直到修到完美」，持续优化循环（第1–4轮 + 12-25 两个批次）由产研Leader/worker 执行并每轮汇报。

## 2026-12-27 直播对播观察与修复

- **与辉同行 / 交个朋友车厘子 10 分钟双路监听对比（ASR）**：
  - LLM 断链 502（本机 Clash 7897 挂 → Mac SSH 隧道上游死，proxy-health ALERT）时：`filler_line` 静默 `.ok()?` 降级为模板，口播脚本完全不播；`sidecar` websocket 正常关闭后 6 次重试就永久退出、server 无感知会话仍 running；高流量弹幕打满队列（76 queued / 73 queue_full）；模板念昵称/「问到」/复述问题（含 emoji 英文昵称）。→ 已改：sidecar websocket 关闭后循环退避重连；`filler_line` 失败记 WARN；模板兜底保留。
  - 刷屏口令「总裁价到！领消费券拍2单更划算」被当提问：61 次入队、39% reply 在回它；10s 去重窗外反复放行；`auto_fill 8s` 从未触发（reply 占满队列）。→ 修复 `ecb9788`（5 文件 +432/-41）：`live_events.rs::flag_repeated_slogan` 30s 内 ≥3 个不同观众发同一文本（去表情标签/句尾标点、正常疑问句豁免）判刷屏 10 分钟跳过并撤回待答；`answered_recently` 180s 跨窗口去重；`spoken_nickname` 仅保留 2–5 字纯中文昵称，其余用中性称呼轮换；`sessions.rs::PUSH_FILLER_MAX_GAP_SECS=45`（45s 无 auto/script 即使队列有回复也插队首生成）；auto/script 分组保护正在播的组剩余分句；`ai.rs::guard_unsupported_reply` 拦截斤/箱/颗等数值与售后/赔付/退换/运费/发货范围否定结论；`naturalize_reply_language` 把「资料里」等改主播口语。
  - **Vela 口播重做**（Prompt 工程 + 接手，commit `1d5881a`、`e40e8d2`；基于 `99eefc4`）：`speech.rs::gap_ms` 收紧约六成（。180 ？170 ！120 …240，逗号 90、报价 220、催单 110）；`ai/filler.rs` 真人主播口吻提示词、按段轮换 8 个切入角度、主句 12–24 字、每轮带「是不是/对不对/对吧」反问、换句式、禁止「按需选就好」套话、`drop_repeated`（去标点包含/二元组 Jaccard≥0.45）在 `filler_line` 过滤；`recent_lines` 窗口 3→8；`guard_unsupported_reply` 加试吃/品尝与「不安排/不试吃/不提供/暂不/不予」拦截；`ai/facts.rs` 按同场同款脚本原文校验回复、报价、服务声明，按购买疑问续讲、保留数字与新卖点；`sessions.rs` 按句插答保留续讲。
- **部署方式（离线）**：docker 构建 crates 镜像 504 时，复用旧镜像 `vela-server:before-natural` + 本机 cargo registry 缓存离线编译二进制（sha256 校验）→ gzip 管道上传（19MB scp 超时，gzip 4.3MB/32s）→ 备份 `prev-*` → `docker compose restart vela-server`；sidecar.py 拷贝后重启 `vela-douyin`。
- **遗留**：`reply skipped` 来自新回复到达只保留最近 2 组等待回复；LLM 仍走 Mac+Clash SSH 隧道时容易 502；**12-28 已切百炼 deepseek-v4.1-flash 去掉该依赖**（见 12-28 daily）。

## 2026-12-28 增量（LLM 切百炼 deepseek、停顿/笑声、推流预设、手机播放入口）

- **LLM 上游切百炼**：新建百炼 API Key `vela-deepseek`（业务空间 `ws-l19u0hxxay0zreuq`，ID 10009496），`/opt/vela/.env.aichat` 改 `DEEPSEEK_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1`、`DEEPSEEK_MODEL=deepseek-v4.1-flash`、换新 key；`deploy/aliyun/docker-compose.yml` 去掉 aichat 的 JVM 代理参数（`-Dhttps.proxyHost` 等）；停用服务器 `vela-forward-proxy.service`/`vela-proxy-health.timer` 与 Mac `launchctl bootout com.vela.llm-tunnel` → aichat 不再依赖 Mac/Clash 隧道；`/api/generate` 200（model=deepseek-v4.1-flash）。百炼真实模型名是 `deepseek-v4.1-flash` / `deepseek-v4.1-flash-1214`，**没有「deepseek-flash」**；RAM 用户 colna 无 `modelstudio CreateApiKey` 权限。
- **停顿压短（`fa29975`）**：`speech.rs::gap_ms` 再收紧约一半（。90 ？95 ！70 …150，报价 130、催单 60、逗号 50）；`trim_pcm16_silence` 改 1ms 窗 RMS 阈值 −38dBFS、`PCM_SILENCE_PAD_MS` 30→15；新增 `compress_internal_pauses`（内部 ≥180ms 静音段压到 110ms）；验证 50s 音频 ≥0.12s 停顿 19→3 处、总 5.36s→0.39s，有声比 84.7%→91.9%。根因：Qwen TTS 本身在逗号插 0.3–0.5s 停顿。
- **笑声修复（`2dd266a`）**：`speech.rs` welcome/follow 声音指令去掉「笑意」（TTS 会笑出哈哈声）改「吐字清晰」；`ai/filler.rs` SYSTEM 禁写 哈哈/嘿嘿/嘻嘻 等笑声拟声词。
- **推流预设**（migration `0019_push_presets.sql`、`push_presets` 表 + `/v1/push/presets` CRUD + `CreateJobRequest.preset_id` + `apply_preset` 合并显式字段优先）：console 加「推流预设」选择器/保存/另存/删除；手机端 `apps/mobile` 加预设列表一键「按预设开播并播放」（`POST /v1/push/jobs` 只带 `preset_id`）。「按情绪切换音色」折叠项改 Switch（关时不传 warm/close voice）。
- **Console 支持 iOS 手机模式**（`/mobile` + 统一音频单例 `velaAudioPlayer.ts`）：iOS Safari 原生 HLS 优先、hls.js 兜底；0.5s 静音 WAV 占位解锁自动播放；断流重连（1.5s 起退避、12s watchdog）；Media Session/Wake Lock；mobile 屏幕底部 Tab 栏、输入框 16px 防放大；`.umirc.ts` 加 manifest/apple-mobile-web-app meta。页面：预设一键开播播放、运行中任务播放/停播、手动地址播放；`/play-audio` 改用统一播放器；`login` 在 iOS 下默认 redirect `/mobile`。
- **官网与 console 三平台说明/下载**：vela.makeup 加「下载与入口」「使用说明」区块（PC/iOS/Android tab，中英）；console 加 `/guide` 三 tab + 登录页入口 + 底部下载；Android release APK（54.8MB）放 `apps/web|console/public/downloads/vela-android.apk`；apps/web|console 加安卓下载二维码 `qr-android-apk.{png,svg}`（编码 `https://console.vela.makeup/downloads/vela-android.apk`）。SSH 22 被阻改 2222/`aliyun swas-open RunCommand`，scp 瘦包 + rsync --partial --append 传 APK。
- **admin**：菜单改独立路由（`/overview /push /points /orders /tokens /announcements`，`history.pushState`/`popstate`，未知回退 `/overview`，`8a6e60b`）；usage-stats 增加 `all_models`（TTS+LLM 全模型消耗）与 `model_usage`（按模型每日 + today，admin「模型消耗」卡片 tab 切 `deepseek-v4.1-flash` / `qwen-audio-3.1-tts-flash`）；**LLM 用量**：aichat `/api/generate` 返回 promptTokens/completionTokens/totalTokens；vela migration `0018_llm_usage.sql` 表 `llm_usage_records`，`points::llm_pricing`（app_settings `deepseek_input_price_per_1m=0.5`、`deepseek_output_price_per_1m=2.0` 元/百万 token，可调）+ `record_llm_usage`（不扣用户积分）；`/v1/internal-admin/usage-stats` 返回 `llm{...}`；admin Token 池页「DeepSeek 消耗（LLM）」卡片。
- **Git 卫生**：全部未提交改动拆 6 个 commit push 后发现 APK（52MB×2）与 structured_analysis.json（72MB）超 GitHub 50MB 推荐 → `.gitignore` 加 `**/public/downloads/`、`*.apk`、`*.aab`，重写历史为 4 个 commit 并 `git push --force-with-lease`（新 main `0bd28f6`）；APK 本地保留并线上由 `/opt/vela/*/downloads` 提供。

## 2026-12-29 增量（口播风格/克隆录音 prosody、手机端 HLS 重连、直播伴侣方案）

- **口播风格 + 克隆录音 prosody（上线）**：`apps/console/src/audio/voiceProsody.ts` 浏览器分析前 20s 录音/上传；`voices`/`push` 接同稿试听、语速、手机端布局；migration `0020_voice_prosody.sql` 按音色保存限定声学统计量（`voices.prosody` 可空）；`ai.rs`/`ai/filler.rs`/`speech.rs`/`sessions.rs` 按音色选指令与 PCM 停顿，保留事实/报价校验。学习默认开、旧音色保留默认风格；普通主音色自动 1.1×，已学习 1.0×可手动覆盖。`pnpm test` 156 通过、lint/type-check/console build 通过。上线：离线构建 `vela-server-bin`（注意是 `apps/server` 的 bin，`cargo build -p vela-server` 是库，见 `vela-local-integration.md`），sha `ba7284a2…`，只重启 vela-server；迁移 1–19 校验和核对，无在播任务；`/opt/vela/build/prosody-20261229-*/` 存 dump/旧 index/旧 server/兼容回滚版（带 v20 编译，防 sqlx `VersionMissing`）。
- **Vela 音频 App（`apps/mobile`）HLS 断流不自动重连修复**：`just_audio` 0.10.6 的播放器错误（含 `BehindLiveWindowException`）在 `player.errorStream` 而非 `playbackEventStream` 的 onError → 原代码只在 playbackEventStream onError 里重连永远不触发。修：订阅 `_player.errorStream` → `_handleFailure`（3s 重连）；`_loadAndPlay` 加 `_reloading` 防 idle 误判；`_syncFromPlayer` idle 分支兜底重连；`resume()` 仅 `ready` 时直接 play，否则重载直播流。构建 release APK 54.8MB 装小米手机。
- **小米手机直播伴侣（安卓直播伴侣 40.0.0）用 Vela 音频开播**：手机「Vela 音频」选推流预设 →「按预设开播并播放」；直播伴侣底部「开直播」→ 顶部选 **手游** 标签（不是视频）→ 申请录屏权限（秒过）→「开始手游直播」→ 系统录屏弹窗 SHARE SCREEN；「音画 → 音量调节」把**麦克风音量调到 1**（防外放叠音），内录音量 100，扬声器音量 ~60。验证：`dumpsys media_session` 有 `com.vela.vela_mobile PLAYING`，`dumpsys media.audio_flinger` 出现 livepro `AudioIn_40E` / `AUDIO_SOURCE_REMOTE_SUBMIX`。没声音先查 `dumpsys audio`：`STREAM_MUSIC` 被静音 / streamVolume 0 会导致 REMOTE_SUBMIX 采不到。提示「观众听不见声音」是直播伴侣按麦克风音量 1 判断的启发式，内录 100 不影响。
- **停推流**：手机 adb 断开时可走服务器 API `POST /v1/push/jobs/<id>/stop`（临时 auth_sessions 插入 10 分钟会话后删除）。
- **scripts/video-gen-sop & video-post**（见 `orca-bots.md`）：改动涉及 `~/agent/skills/video-gen/scripts/gen_video.py` 加 `kling-4-0-omni-pika` 等，不在 vela 仓。

## 2026-12-30 00:27 console「高级选项」（未部署）

- `apps/console/src/pages/push/index.tsx` 把「按情绪切换音色」「文案风格 + AI 润色」「声音指令 + 快捷声音」折叠进默认收起的「高级选项」面板（应用含这些字段的预设时自动展开）；typecheck/build/vitest 通过。
- **未部署**：线上 console 仍是 `umi.4f52ea34.js`，且线上已含 12-29 未提交的语音风格/同稿试听（`push` chunk `b3353ed6`、`voices` chunk `95d88348`），本地 `main` 仅 `0bd28f6` 无这些源码；本机缺 `~/.ssh/onia_deploy` 私钥、SSH 22/2222 KEX 阶段被断、无 aliyun CLI → 直接覆盖会回退线上 12-29 功能。部署前先对比线上 `umi.*.js` hash 与本地产物；等用户提供 12-29 源码位置或部署方式。

## 2026-12-31 16:45 迁移到阿里云杭州 ECS `vela-server-2`

- 新机：`i-bp1j6mekvi6creqigiss` / `120.26.129.151`，杭州，`ecs.e-c1m2.large` 2C4G，Ubuntu 24.04，40G ESSD Entry，公网 10Mbps 按使用流量，包年包月到 2027-01-31。登录：`ssh -i ~/.ssh/onia_deploy root@120.26.129.151`（22 端口，已加 onia_deploy 公钥）。
- 迁移方式：旧机（47.250.210.196，吉隆坡轻量）`/opt/vela` 整包 + 4 个 docker 镜像 + `onia_caddy_data` 卷 + `pg_dump` 导入；新机装 docker.io + docker-compose-v2 后 `docker compose up -d`。数据行数核对一致。
- 域名：onia.asia / vela.makeup 共 9 条 A 记录已改到 120.26.129.151（TTL 600），Caddy 复用原证书。
- 验证：`https://onia.asia/healthz` ok（live_adapter=douyin, tts_adapter=qwen）；console.vela.makeup / admin.vela.makeup / vela.makeup / api.* 全 200；aichat `/api/generate` 正常（dashscope 直连，不再用 Mac Clash 反向隧道）。
- 旧机仍运行作回滚；确认无误后停旧机并停掉 Mac launchd `com.vela.llm-tunnel`。

- 2026-12-31 16:55 旧机 47.250.210.196 已停用：`docker compose down`（卷保留）、disable vela-forward-proxy / vela-proxy-health；旧机释放给其他应用。新机继续承载 Vela。
