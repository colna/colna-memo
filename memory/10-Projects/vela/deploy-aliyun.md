---
title: Vela + aichat-hindsight 阿里云部署方案（替换 onia）
date: 2026-12-09
tags: project, vela, aichat-hindsight, aliyun, deploy, onia, caddy
---

# Vela + aichat-hindsight 阿里云部署方案

**目标**：把 Vela（口播平台）与 aichat-hindsight（Agent）部署到现有阿里云轻量实例，停用 onia 服务，域名沿用 `onia.asia`。

**定位**：Vela 读直播间评论 + 口播脚本，由 Agent 生成口播内容，TTS 出声。

---

## 1. 现状（2026-12-09 实测）

| 项 | 值 |
|---|---|
| 实例 | 轻量应用服务器 `d55838ebced4405fab1c8185fe4d1e0d` |
| 地域 | `ap-southeast-3`（吉隆坡） |
| 规格 | `swas.s.c2m2s40b1.linux` → 2C / **2G（可用 1.6G）** / 40G（剩 31G） / 200Mbps |
| 系统 | Debian 12，x86_64，Docker 29.9.3 + Compose v5.7.1 |
| 登录 | `ssh -i ~/.ssh/onia_deploy root@47.250.210.196`（KEX 偶发超时） |
| 云 CLI | `aliyun --profile onia swas-open ...`（轻量不支持 workbench） |
| 防火墙 | 22 / 80 / 443 放行 |

**正在跑**（已运行 2–3 周）：

| 容器 | 镜像 | 说明 |
|---|---|---|
| `onia-server` | `onia-server:latest` | Rust，:8080 |
| `onia-caddy` | `caddy:2-alpine` | 反代 + 自动 TLS，证书在卷 `onia_caddy_data` |
| `onia-postgres` | `postgres:16-alpine` | onia 库 12MB，健康 |

**域名解析**：`onia.asia` / `www` / `api` / `admin` 全部 A → `47.250.210.196`。

**Caddy 现状**：
- `onia.asia, www` → `/srv/web`（SPA）+ `/v1/*`、`/health` → onia-server
- `api.onia.asia` → onia-server 全量
- `admin.onia.asia` → `/srv/admin`（SPA）+ `/v1/*`、`/health` → onia-server

---

## 2. 目标架构

```
                    ┌──────────────── Caddy (80/443, 复用 onia_caddy_data 卷) ─────────────┐
onia.asia / www  ──►│ /srv/web        (vela-web 官网静态)                                  │
admin.onia.asia  ──►│ /srv/admin      (vela-admin SPA) + /v1/* → vela-server:8081           │
api.onia.asia    ──►│ 全量 → vela-server:8081                                              │
                    └──────────────────────────────────────────────────────────────────────┘
vela-server (Rust :8081)  ──► postgres:16 (onia-postgres 容器内新建 vela 库)
                          ──► vela-script-agent (Node :8082) ──► aichat-hindsight (JVM :8080) ──► DeepSeek
                          ──► TTS adapter ──► 见「阻塞项 B」
```

容器清单：

| 容器 | 资源估算 | 用途 |
|---|---|---|
| `vela-caddy` | 30MB | 反代 + TLS（替换 onia-caddy） |
| `onia-postgres`（复用） | 150MB | 新建 `vela` 库 |
| `vela-server` | 80MB | 主服务 |
| `vela-script-agent` | 90MB | AI 话术（改造成转发 aichat） |
| `aichat-hindsight` | 700–900MB（`-Xmx768m`） | Agent |
| `redis` | 20MB | aichat-hindsight 必需 |
| `vela-voicestudio`（可选） | **≥4–8GB** | 见阻塞项 B |

**内存测算**：不含 TTS ≈ 1.1–1.3GB，在 1.6GB 上必然频繁 OOM；含 TTS 需 8GB。

---

## 3. 阻塞项（需决策）

### A. 实例规格

现有 2C2G 跑不动（JVM + PG + Node + Redis 已到上限）。可升级套餐（`ListInstancePlansModification` 返回）：

| 套餐 | 规格 | 够用场景 |
|---|---|---|
| `swas.s.c2m4s50b1.linux` | 2C4G / 50G | 不含 TTS |
| `swas.s.c4m8s70b1.linux` | 4C8G / 70G | 含 CPU 推理 TTS |
| `swas.d.c2m8s120b1.linux` | 2C8G / 120G | 含 TTS，磁盘更宽 |

价格 API 不返回，需控制台确认。升级为不可逆（降配要重装）。

### B. TTS 引擎（决定产品能不能真出声）

| 方案 | 优点 | 代价 |
|---|---|---|
| 服务器自托管 VoiceStudio | 已有 adapter，零代码 | 镜像 17.8GB；PyTorch **仅 CPU**，中文短句 RTF 很可能 >1；AGPL + 模型非商用；需 8G 内存 |
| 阿里云智能语音合成 / CosyVoice | 低延迟、合规、按量付费 | 需新写 Rust `TtsAdapter`（约 150 行，HTTP + 流式 PCM） |
| 先 `VELA_TTS_ADAPTER=mock` 上线 | 最快验证部署链路 | 只有提示音，不能对外称「真口播」 |

### C. onia 的处置

| 选项 | 说明 |
|---|---|
| 只停容器，保留卷与 `/opt/onia` | 可随时 `docker start` 回滚，占约 150MB 内存（若 PG 也停则 0） |
| dump 备份后全停，保留卷 | 回滚需 reload 镜像 + 恢复 dump |
| 删除容器与卷 | 不可回滚，不建议 |

### D. Agent 对接方式

aichat-hindsight 暴露 `/api/agent/run`（会话式），Vela 的 `script-agent` 暴露 `/v1/{generate,rewrite,reply}`。两种接法：

1. **改 script-agent 做适配**（推荐）：保留 `/v1/*` 契约，内部转发 aichat，Vela 主服务零改动
2. 改 Vela 直接调 aichat：要动 Rust 侧协议与鉴权

---

## 4. 执行步骤（决策确定后）

### 阶段 0：备份与镜像构建（本地，不动服务器）

1. 备份 `/opt/onia`（Caddyfile、.env、admin/web）到本地
2. `pg_dump` onia 库 → `onia-20261209.sql.gz` 落 `/opt/onia/backup/`
3. 新增 `vela/Dockerfile`（builder `rust:1.85-bookworm` → `debian:12-slim`）与 `docker/Dockerfile.script-agent`（`node:22-alpine`）
4. `docker buildx build --platform linux/amd64` 构建 3 个镜像（vela-server / script-agent / aichat）
5. 本地 `pnpm --filter @vela/admin build`、`--filter @vela/web build` 出静态包
6. aichat：`gradlew shadowJar` 出 fat jar（需 JDK21，走 Docker builder）

### 阶段 1：规格升级（如选）

`aliyun --profile onia swas-open UpgradeInstance`，重启后核对内存。

### 阶段 2：上传与编排

1. `docker save | gzip | ssh 'gunzip | docker load'`（KEX 不稳时用 `rsync --partial --append` 循环）
2. `rsync` 静态包到 `/opt/vela/{admin,web}`
3. 写 `/opt/vela/docker-compose.yml`、`Caddyfile`、`.env`（`chmod 600`）
4. `docker compose up -d`

### 阶段 3：域名切换与停 onia

1. `docker stop onia-server`（先停上游，Caddy 还未切）
2. 改 Caddyfile 上游 → `restart caddy`（复用 `onia_caddy_data` 卷，证书不重签）
3. `docker stop onia-caddy`（新 Caddy 容器名 `vela-caddy`，占用 80/443）
4. 确认 PG 内 `onia` 库保留

> 顺序不可颠倒：先切 Caddy 再停旧 Caddy 会丢端口；先停 Caddy 会中断 TLS。

### 阶段 4：验收

| 检查 | 期望 |
|---|---|
| `curl -s https://api.onia.asia/healthz` | `{"ok":true,...,"live_adapter":"mock"}` |
| `https://admin.onia.asia` | 登录页 200，可注册 |
| `https://onia.asia` | 官网 200 |
| `cargo`/`e2e` 等价 | 注册 → 建音色 → 建话术 → 开会话 → WS 收到音频 |
| TTS | 按决策 B 验证（真音频或 mock 提示音） |
| aichat | `curl /health` 200，`/v1/ai/reply` 返回非空 |
| 资源 | `free -m` 可用 >300MB，无 OOM（`dmesg | grep -i oom`） |
| 回滚 | `docker start onia-server` + 恢复 Caddyfile 可复原 |

---

## 5. 风险

1. **内存**：JVM 在 1.6G 上必须 `-Xmx768m -XX:MaxRAMPercentage` 并用 swap 兜底；优先升级。
2. **TTS 实时性**：CPU 推理大概率跟不上直播语速，正式对外前必须压测 RTF。
3. **许可证**：VoiceStudio AGPL + 模型非商用，商业发布前必须换引擎或取得授权。
4. **SSH KEX 不稳**：大文件走 rsync 重试；远端操作可用 `aliyun swas-open RunCommand` 兜底。
5. **TLS 证书**：必须复用 `onia_caddy_data` 卷，否则重新签发可能触发 Let's Encrypt 频率限制。
6. **直播平台接入**：本方案不含真实弹幕（Vela 仍是 MockLive），需另做 live bridge。

---

## 6. 待决策

- [ ] A 规格：2C4G / 4C8G / 2C8G
- [ ] B TTS：自托管 / 云 TTS / 先 mock
- [ ] C onia：只停容器 / dump 后全停 / 删除
- [ ] D Agent：改 script-agent 适配 / 改 Vela 直连

---

## 7. 决策更新（2026-12-09，用户确认）

| 项 | 决定 |
|---|---|
| 音色克隆 | **从 Vela 移除**，后续独立成另一个项目；Vela 只管理可直接使用的系统音色 |
| TTS | 用 **火山引擎 Doubao Seed TTS**（`doubao-seed-tts-3.0`），不再部署 VoiceStudio |
| 实例 | 待确认（不含本地 TTS 后，2C4G 足够） |
| onia | **彻底删除容器与数据卷** |
| Agent | Vela **直接调 aichat-hindsight** |

### 7.1 实测事实（2026-12-09）

- **TTS 不在 aichat-hindsight 里**：火山 TTS 的现有实现位于 `wechat-agent-bridge/feishu_bridge.py:synthesize_voice`，协议为 `POST {base}/text-to-speech/{voice_id}/streaming` + JSONL 流（`event=audio` 的 base64 分片）。
- **火山 API 支持直出 PCM**：`output_format={"format":"pcm","sample_rate":24000}`（`bit_rate` 只对 mp3/ogg_opus 有效，带 PCM 会报 `invalid_output_format`）。实测 4s 中文：首包 0.35s、总耗时 0.58s、RTF 0.15。
- **aichat `/api/agent/run` 不能当通用文本生成用**：它绑定 `PromptRouter` 的陪聊 prompt 模块、persona 与 IG hooks（AIPolice/contact deflect），直接用于直播口播会被污染。
- 因此给 aichat 新增 `POST /api/generate`（`{system, prompt, temperature, maxOutputTokens}` → `{text}`），复用其 LLM provider/路由，不走 AgentLoop。实现：`aichat-hindsight/src/main/kotlin/io/presence/aichat/routes/GenerateRoutes.kt`。

### 7.2 已完成的代码改动

**Vela**（`/Users/colna/WORK/vela`）：

- `crates/vela-tts`：新增 `VolcengineTts` adapter（JSONL 流 → PCM16 24k 分片；`clone_voice` 明确报不支持）+ 5 个单测。
- `crates/vela-server`：`VELA_TTS_ADAPTER=volcengine` 分支；`VELA_AI_BACKEND=aichat` 时 `/v1/ai/*` 转调 aichat `/api/generate`；删除 `/v1/voices/clone` 路由与文件上传/对象存储依赖；`POST /v1/voices` 支持可选 `provider_voice_id`。
- `apps/admin`：音色页去掉克隆/录制/上传，改成「名称 + 火山音色 ID」。
- 新增 `Dockerfile`、`.dockerignore`、`deploy/aliyun/{docker-compose.yml,Caddyfile,.env.example,.env.aichat.example}`。
- 验证：`cargo clippy --workspace --all-targets -D warnings` 通过、`cargo test --workspace` 全绿、`pnpm --filter @vela/admin build` 通过。

**aichat-hindsight**：新增 `/api/generate` 路由并在 `Application.kt` 注册，`./gradlew compileKotlin` 通过；`shadowJar` 产出 `build/libs/aichat-hindsight-all.jar`（74MB）。

### 7.3 目标栈（`/opt/vela`）

caddy + postgres + redis + vela-server + aichat-hindsight。内存估算 ≈ 1.0–1.2GB，2C2G（1.6G）偏紧，2C4G 稳妥。

---

## 8. 上线结果（2026-12-09 16:40 完成切流）

| 项 | 结果 |
|---|---|
| 域名 | `onia.asia` / `www` → vela web（Vela 官网）、`admin` → vela admin、`api` → vela-server |
| 证书 | 复用卷 `onia_caddy_data`，`CN=onia.asia` 有效期至 2027-02-14，未重新签发 |
| 容器 | `vela-caddy` / `vela-server` / `vela-aichat` / `vela-postgres` / `vela-redis`，全部 `restart: unless-stopped` |
| onia | 容器、网络、`onia_pgdata`、`onia_caddy_config`、`/opt/onia` 全部删除；数据库 dump 留在 `/opt/vela/backup/onia-20261209-153211.sql.gz`（1.1MB，sha256 `87b46e5b…3076d5`） |
| 磁盘 | 40G 用 7.5G（21%） |
| 内存 | 5 容器常驻约 960MB / 1676MB，available ~700MB |

### 8.1 验收记录

- `GET /healthz` → `{"live_adapter":"mock","ok":true,"tts_adapter":"volcengine"}`
- `GET /v1/system/status` → `tts_healthy: true`
- `POST /v1/voices/:id/preview` → 200，WAV PCM16 24k 单声道（试听 4s 音频 192KB，服务器侧 0.76–1.25s，跨公网 2.5s 首包）
- `POST /v1/ai/reply` / `/v1/ai/generate` → 200，走 aichat，无整段复读
- WS `/v1/sessions/:id/stream?ticket=` → 101；mock `enter` 事件 → `item_upsert(queued→synthesizing→ready)` → `audio_start 24000Hz` → 6 个二进制分片共 96180 字节（≈2.00s）→ `audio_end` → `played`
- 首个管理员：`admin@onia.asia`（`VELA_ALLOW_REGISTER=false`，密码见交接，需尽快改）

### 8.3 真开播音频出口（2026-12-10）

- **结论**：不要用服务端推 PCM。Mac ↔ 阿里云 `ap-southeast-3` 晚高峰实测 **9–15 KB/s**，而 PCM16/24k 单声道要 48 KB/s，一条 20 秒口播要 90 秒才到，播放端整段缓冲 → 听感是「说 6 秒停 50 秒」。
- **现方案**：服务端 `VELA_TTS_ADAPTER=silent`（只下发台词 `audio_start`/`audio_end`，不推音频）+ Mac 本地播放器 `~/vela-live/player.mjs`（`~/bin/vela-live` 启动）：WS 收台词 → 本机直连火山 TTS（首音 0.4–0.6s）→ `ffplay` 裸 PCM 推系统默认输出 → **BlackHole 2ch** → 直播伴侣麦克风。
- **会话**：`ffdfa5cb-4518-4122-97da-a1476a7e14d3`，play_key `0bfddf9d-6308-44d1-8de6-d78fad0a90ff`，`auto_fill_secs=0`（不自动口播）、`auto_reply=true`（只回弹幕）。
- **弹幕回复**：`POST /internal/douyin/events`（token = `VELA_INTERNAL_TOKEN`）→ `live_events.rs` chat 分支 → `ai::reply_line` → 入队 → 本机播放。`auto_reply=false` 或 AI 失败时回退 `templates.reply`。
- **设备坑**：系统默认输出会被别的 app 改走（扬声器/耳机/聚合设备 `Vela 直播输出`），播放器每次播放前跑 `~/bin/vela-switch on` 兜底；代价是播放时 Mac 本机听不到自己的声音，要兼顾需把默认输出换成聚合设备并把直播伴侣「扬声器」改成内置扬声器（否则会自己收自己）。
- **验证**：注入 chat → `play_items` 生成 `reply` → 播放器 0.5s 内出声、7 秒播完；真实 `welcome` 事件证明旁车在正常上报。
- **后续**：2026-12-10 晚已加「云推流」MVP（服务器 ffmpeg 直推抖音，脱离本机 OBS），见 [cloud-push.md](cloud-push.md)。

### 8.2 遗留

- `vela-live` 只有 `MockLive`，真实直播间评论 adapter 未实现。
- 2C2G 偏紧，建议升 `swas.s.c2m4s50b1.linux`（2C4G）。
- 服务器 SSH 22 端口在异常网络下会被中间设备按协议特征阻断；已额外开 2222 端口兜底。

## 2026-12-27 10 路云推流国内服务器选型估算

- 现行「只出 AI 音频 HLS + 客户 OBS 自推」：每路 = 1 ffmpeg（AAC 96k，~1% 单核 / ~45MB RSS）+ push-runner 缓冲（上限 12MB/路，典型几 MB）+ 1 TTS 会话（百炼远程）+ aichat JVM（~320MB，Xmx640m）。线上 2C2G 基础 ~650MB，10 路增量 ~500–600MB → 合计约 1.2–1.8GB，瓶颈在内存。
- 阿里云轻量应用服务器 SWAS（cn 地域同价，CNY 月付）：2C4G/50G/200Mbps ¥70；2C8G/120G ¥260；4C8G/70G/200Mbps ¥220（推荐）；4C16G/80G ¥300；8C16G/300G ¥800；年付 85 折。200Mbps 不限流量（峰值带宽）。
- 国内节点 80/443 绑域名需 ICP 备案（无备案用高端口/IP）。
