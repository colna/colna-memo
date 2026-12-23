---
title: video-gen 三模型 prompt + 负面词适配（Wan 3.0 / HappyWan / Seedance 2.5）
date: 2026-12-22
tags: troubleshooting, video-gen, wan, happywan, seedance, prompt
---

# 三模型 prompt + 负面词适配

已同步到 `~/agent/skills/video-gen/SKILL.md` §4.2 与 `scripts/gen_video.py`（2026-12-22）。

同一套六段骨架（**素材分工 → 人物 → 镜头与场景 → 动作 → 必须保持 → 肤质与妆面**），
换模型只改「素材指代」和「禁止项放哪」：

| 维度 | Wan 3.0 `wan-3-0-r2v-aliyun`（AIGC-Studio） | HappyWan `happywan-r2v-aliyun`（AIGC-Studio） | Seedance 2.5 `bytedance/seedance2-5-r2v`（Crun） |
| --- | --- | --- | --- |
| 素材指代 | `VIDEO 1` / `IMAGE 1–5`，也认「视频1/图片1」 | **不认占位符**：位置描述「参考视频 / 前五张参考图 / 第六张服装参考图」 | **必须用占位符**：`[Video1]`、`[Image1]`–`[Image10]`、`[Audio1]` |
| 禁止项 | 原生 `--negative-prompt` 字段（`negativePrompt`） | 无 `negativePrompt` → prompt 最顶部「【最高优先级 · 禁止出现（先读这一段，逐条严格遵守）】」+ 相关段再写一次 | 无 `negativePrompt` → prompt 顶部「【禁止项（最高优先级）】」+ 结尾复述 |
| 语言 / 模式坑 | 中文 | 中文 | 中文；英文 `edit video/add/remove/modify/replace/change` 会触发 edit 模式，显式 `task_type=reference` |
| 分辨率 | 大写 `480P/720P/1080P` | 大写 `480P/720P/1080P` | 小写 `480p/720p/1080p/4k` |
| 时长 / 输出 | 2-30s；参考视频单条 ≤15s；30fps | 2-45s；参考视频 ≤45s；**24fps 无音轨** | 4-30s；参考视频单条 2-30s 合计 ≤30s；audio 默认 true；1080p/11s ≈ 1408 credits |
| 素材上限 | 图 ≤10、视频 ≤5 | 图 ≤50、视频 ≤10 | 图 ≤10、视频 ≤10 |

## 脚本改动

- `gen_video.py --negative-prompt`：
  - Wan 3.0 / 可灵系 → 继续写 `negativePrompt` 字段；
  - HappyWan → 自动把负面词拆分（`、,，;；\n`）并置顶为 `【最高优先级 · 禁止出现（先读这一段，逐条严格遵守）】` 段，不传 `negativePrompt`；
  - 其他不支持负面词的模型 → 仍报错（rc=2）。
- Seedance 2.5 不在 AIGC-Studio，走 Crun（`POST https://api.crun.ai/api/v1/client/job/CreateTask`，key `~/.crun/api_key`），不进 `gen_video.py`。

## 已验证（dry-run）

- HappyWan + `--negative-prompt "油光、脏脸；两枚戒指"` → prompt 顶部出现合并段，无 `negativePrompt` 字段。
- Wan 3.0 → `negativePrompt` 字段原样保留。
- Umbreon 2.5 → 仍报「不支持负面提示词」。

## 写法要点

- HappyWan 禁止项只放顶部、5–6 条，正文时间线/服装段会被淹没；多段服装要写「服装时间线」逐秒。
- Seedance 2.5 用 `[ImageN]`/`[VideoN]` 显式点名素材角色，禁止项用中文「不要/去掉/改为/换成」。
- 三模型通用：素材分工写最前（只取五官头发，不取背景硬光服装）、脸部参考顺序 front→low→side→top→back、追加需求（去纹身/保留发饰/去唇钉/去首饰）单独成句并进禁止项。

## 2026-12-23 用户反馈：HappyWan 更真实，默认优先 HappyWan

- 用户实测观感：眼下 **HappyWan 出片比 Wan 3.0 更真实**（与 12-16 当时「Wan 更好」的结论相反，模型/素材/prompt 已变化）。
- 调整：换脸换装/白模转真人等需求**默认主用 `happywan-r2v-aliyun`**；Wan 3.0 作为对照或 HappyWan 跑偏时的备选。
- HappyWan 使用要点：无原生 negativePrompt（禁止项 5–6 条置顶）；不认占位符（用位置描述）；输出 24fps 无音轨（后期混原声/按需补帧）；参考视频 ≤45s；图 ≤50、视频 ≤10。验收重点仍是：脸完全来自参考图、发色、配饰/手腕残留、转场时机、肤质油光腮红。

## 2026-12-23 r蓉-hongfa 实战补充（SOP v1.2 首次全流程）

- 白模（Wan 3.0 r2v，不传参考图，中性灰底）先锁动作/机位/景别，再作为参考视频喂 HappyWan 终片 → 动作对齐一次过（H6 PASS）。
- HappyWan 无 negative：顶部硬约束 + 服装段 + 必须保持段三处复述同一描述，反例写具体。
- 小面积颜色属性（短裤浅灰卷边）与去饰品（美甲/戒指/耳饰）约束力弱，r2 只能做到翻边但同色深蓝；优先级低的可考虑后期调色而非重生成。
- 妆容「脏」→ 写淡：自然柔和、干净通透、淡眉、极淡眼线、不烟熏、不重腮红、不脏不暗沉 + 不取参考图浓妆感。
- 头发照抄角色卡固定文本（莓果红），不要自编色名。
- 详见 `10-Projects/r蓉-hongfa.md`。
