---
title: video-prompt
date: 2026-12-29
tags: project, video-gen, prompt-engineering, archive, douyin-video, happywan, wan30
---

# video-prompt（视频提示词历史汇总页）

Prompt 工程的历史交付物归档：把 `~/Movies/douyin-video/` 工作区里做过的所有视频提示词原文，按项目 / 模型 / 阶段 / 版本收拢成**可离线检索的单页 + 来源清单**。不是生成流程本身（那走 [[video-gen-sop]] skill），只是**留档与回看**。

- 路径：`/Users/colna/WORK/video-prompt`
- 无 git，无构建脚本，纯静态三件套
- 数据源：`~/Movies/douyin-video/pre/<project>/prompts/`（SOP v1.2/v1.3 工作区，只读引用）

## 目录结构

```
video-prompt/
├── index.html      392 KB 自包含单页：14 项目 / 54 条版本 / 129 段原文全文
├── 来源清单.csv    161 行（111 份唯一原文 + 50 条同文副本），含源路径与 SHA-256
└── 原文/           14 个项目目录，111 份 TXT（与工作区源文件字节一致）
```

`index.html` 是**全文内嵌**而不是链接抓取：每段原文都在 `<pre>` 里，配「复制」按钮（129 个）、`下载来源清单 CSV` 链接，带 CSP `default-src 'none'`（只允许 inline style/script），可断网打开。

## 页面能力

- 三个筛选维度：搜索框（多关键词空格分隔，匹配项目名 + 全文）、模型（Wan 3.0 / HappyWan / Seedance 2.5）、用途（原片直换 / 白模 / 终片 / 文生白模 / 参考白模 / 换脸换发 / 换脸换装）
- 计数实时刷新；`#none` 空态提示
- 收藏级 `<details class="archive">` 收录「未找回的版本」缺口说明

## 命名与词汇约定（读这些文件前必须知道）

- 文件名 `<模型>-<阶段>-<版本>-<用途>.txt`，例：`HappyWan-换脸换装-r5-负面词.txt`
- 用途五种：`主提示词` / `负面词` / `节拍`（`beats.rN.txt`）/ `分段正文` / `顶部约束`
- 版本 `r1 / r2 / r2b / r2f / r1b / r1c / r2-初稿` 等，字母后缀 = 同一轮内的定向修正
- 来源侧文件更短：`prompts/baimo-prompt.r1.txt`、`prompts/happywan-prompt.r2f.snapshot.txt`、`prompts/wan30-orig-neg.r1.txt` —— CSV 的「原文件相对路径（douyin-video）」列保留这些原始名
- 状态列取值：`生成完成`（调用完成，**不代表验收通过**）、`已备稿`、`存档稿`（未匹配到调用校验值 / 草稿）、`提交日志有原文`

## 核验方式（可重跑）

```bash
cd /Users/colna/WORK/video-prompt
python3 -c "import csv,hashlib,os;rows=list(csv.DictReader(open('来源清单.csv',encoding='utf-8-sig')));..." \
  # 逐行比对 归档文件 == CSV 声明 SHA-256 == ~/Movies/douyin-video 源文件
```

- 2026-12-29 复核：161/161 行三方 SHA-256 全等，缺失 0
- 结构化计数：14 个 `<section class="project">`、54 个 `.entry`、129 个 `pre` / 复制按钮
- 之前一轮还用 `node --check` + Chrome `--headless` 跑了搜索 / 筛选 / 重置 / 复制（模拟剪贴板）

## 已知缺口（页面里已写明，别凭摘要补写）

| 项目 | 缺口 |
|------|------|
| 吐司QaQ · 圣诞原片直换 | 原片直换目录缺失，HappyWan r1 与 Wan 3.0 r2 正文 + Wan 负面词未取回（日志只剩 MD5 前缀 c0c1bccd / 37363c4a / 1ba4b9bc） |
| 起司橙 · 白模 r1 | 现存 r1 文件其实是 r2 初稿（校验值 200015e0 / dd765be7 对不上），按 r2 初稿收录 |
| 圣诞甜妹 · 白模 r1 | 作废初稿校验值不符；按调用记录把 r1b / r1c 的负面词重新配对 |
| 菠萝拌饭 · HappyWan r1 | 主目录已同步为 r3，r2 为草稿；Wan 3.0 r1/r2 同文 |
| 海边樱桃 | 完整快照从 r2f 才开始，r1 与部分中间稿无独立原文；HappyWan r2f 只见内置约束 |

取不回的历史正文（会话全文检索未开启、`gen_video.py --status` 不含输入正文、平台网页只读查询 403）一律标注，不臆造。

## 维护方式

新增提示词时要**三处同步**：`原文/<项目代号>/` 放 TXT → `来源清单.csv` 追加行（源路径 + 字节数 + SHA-256 + 副本关系 + 核对说明）→ `index.html` 对应 `<section class="project">` 里加 `<details class="entry">` 与 `<pre>` 全文。

- **坑**：目录里没有保留生成脚本（当初是临时脚本一次性生成），index.html 是手工可读但体量大（392 KB、4000+ 行）。批量追加时要么补一份生成脚本，要么用 Python 解析既有页面结构后插入。
- 页面 CSP 只放行 inline，新增外链资源会被拦。
- 排除项：其他岗位的场景图提示词、通用空模板、视频素材、任务日志都不入库。

## 相关

- 流程真源：`~/Movies/douyin-video/SOP/video-gen-workflow-sop.md`（v1.3），操作入口 skill `video-gen-sop`
- 经验：`30-Resources/troubleshooting/video-gen-*.md`、`wan3-face-swap-prompt.md`
