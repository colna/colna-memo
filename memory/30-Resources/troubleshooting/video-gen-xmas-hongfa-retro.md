---
title: video-gen 圣诞手势舞两项目（xmas-qisi / xmas-sweet → hongfa 换脸）复盘与经验
date: 2026-12-24
tags: [troubleshooting, video-gen, happywan, wan30, hongfa, face-swap, rife]
---

# 圣诞手势舞两项目复盘（2026-12-24）

## 一、最终交付（用户指定 30fps 补帧版为最终版）

| 项目 | 原片 aweme | 最终成片（`~/Movies/douyin-video/finished/`） | 规格 |
| --- | --- | --- | --- |
| xmas-qisi-hongfa | 7578079643464562426《预热圣诞啦🎄 圣诞 手势舞 甜妹》 | `7578079643464562426-happywan-hongfa-redknitdress-1080p-30fps-audio.mp4` | 1080×1920 / 30fps / 380 帧 / 12.667s + 原声 12.678s / 19.7MB |
| xmas-sweet-hongfa | 7441135005004287269《今年跟谁一起过圣诞呀 甜妹 手势舞 扭一扭 氛围感 圣诞预热甜甜手势舞》 | `7441135005004287269-happywan-hongfa-whitebandeau-redskirt-1080p-30fps-audio.mp4` | 1080×1920 / 30fps / 411 帧 / 13.700s + 原声 13.698s / 29.3MB |

- 同目录并存 24fps 原件（`…-1080p-audio.mp4`）与 60fps 补帧版（`…-60fps-audio.mp4`）仅作过程/备选，用户确认 **30fps 为最终版**。
- 流程：素材采集 → 素材分析 → Prompt r1（白模 Wan 3.0）+ r2（终片 HappyWan）→ 白模 r1/qisi、r1b/sweet（W1–W6 均未过，用户拍板跳过 W 门槛）→ 终片 HappyWan final-r1（各 1 条，总额度 3/3）→ Leader 代配原声对齐 → 视频验收（不通过项用户接受现状）→ 补帧 30fps → 复验通过 → finished/。
- 用户已接受局限：qisi 服装版型近似（成片连肩长袖针织裙 vs 原片挂脖细肩带+分体袖套+腕部白绒球）+ 长指甲亮面粉甲；sweet 妆面略浓（水光玻璃唇/腮红红晕/鼻尖亮点/眼线重）。
- 留档：`pre/<project>/`（analysis.md、plan.json、prompts/、qa/final-r1 + qa/final-r1-30fps、post/final-r1*.json、call-*.json、jobs.log）、`finished/xmas-{qisi,sweet}-hongfa/{SHA256SUMS,README.md,summary-leader.md}`、`index.csv`。

## 二、白模阶段（Prompt 工程 / 生成执行）教训

1. **白模 prompt 不能出现原片服装的颜色/面料词**（红色、针织、罗纹、毛绒、缎面、蝴蝶结…）→ Wan 3.0 会照抄成红色真实针织衣；只写「同材质同色冷灰白素模分件轮廓」，用几何描述（分件线/轮廓/浅棱线），**最好连服装名（挂脖/连衣裙/袖套）都不写**，改「胸口以下环绕躯干的浅分件线 + 大臂到手腕两道圆柱形分件线」。
2. **加禁止词/堆负面词对 Wan 3.0 白模无效**：qisi r1→r3、sweet r1b→r1c 几轮「写死无彩色/负面 20+ 红色词」仍照抄红色；换策略才行：参考视频去色版 + 几何分件线。
3. **参考视频去色版（可行性已验证、未实际用于提交）**：ffmpeg 对高饱和红（r-g>50 软过渡）替换为亮度中性灰、保留动作/场景，本地约 1 分钟/条；红像素占比 qisi 8.8–12.8%→0%、sweet 17–30.5%→0%。副作用：嘴唇/浅粉过渡区变灰、裙边袖口残留粉色、可能被读成「灰袖套」。产物 `pre/<project>/source/derived/src-1080p30-h264-desat-v3.mp4`。
4. **白模脸部**：写「空白人偶素面：只有浅浮雕上下眼睑弧线，无眼球/眼白/瞳孔/虹膜/眼神光；无眉毛/睫毛/眼线；嘴唇为浅浮雕唇线、闭合、与脸同色无唇色」；删「嘴唇（微张可见）」「微笑/看镜头」；负面补 瞳孔/虹膜/眼白/眼神光/眼线/眉毛/睫毛/唇色/口红/眼影/腮红/妆容/真人肤色。qisi r3 因缺这些出现瞳孔/眼线/红唇回归。
5. **白模节拍**：每段写「X 秒开始 → Y 秒必须结束并进入下一拍」的**硬结束锚点** + 顶部禁止手势超时停留。只写开始时刻，模型会把每个手势拉长顺延（qisi r1 从 2.0s 起整体晚 1–3s、结尾摆手/竖食指/叉腰丢失）。若 Wan 仍压不住，把 20 段压缩成 8–10 个关键锚点。
6. **白模结构会被终片继承**：qisi 白模 r1 生成成连肩红长袖裙，终片也沿用成连肩长袖裙，丢了原片挂脖细肩带+分体袖套+白绒球 → 白模结构不对，终片必偏；白模阶段结构、配饰分件要正确（无分件）。终片 prompt 还要在顶部硬约束+素材分工+必须保持三处复述版型细节。

## 三、终片阶段（Prompt 工程 / HappyWan）

1. HappyWan 无原生 negativePrompt，禁止项只放 prompt 顶部（5–6 条正向硬约束）+ 相关段复述，**不传 `--negative-prompt`**。
2. 沿用原片服装/场景（无服装图/场景图槽位）时，把服装版型逐项写死并复述：领口/肩带/分体袖套/绒球/飘带/纽扣/卷边；qisi 成片版型偏了主因 = 白模参考带偏 + 条款只在正文出现一次。
3. **妆面/指甲细节用正向句，别写触发词**：写「自然短指甲裸色甲面」「哑光唇不反光、脸颊与肤色同色不泛红、鼻尖无亮点」；不要出现「腮红/高光/水润/玻璃唇/美甲」等词。sweet 仍出现玻璃唇/腮红红晕/眼线偏重（H8 未过，用户接受）。
4. 用户口径（换脸 hongfa/去纹身去配饰/衣服场景沿用原片/脸去脏妆容自然）逐条写进「用户口径复核」行 + 素材分工。
5. 用户临时改口径（指定某条白模带原声版直接出终片、跳过 W 门槛）→ 立即写 `scope.json` confirmed_scope + notes 并同步 Prompt/生成/验收；验收按用户指定参考视频判 H6（不按原片节拍苛责）。

## 四、生成执行（提交 / 上传 / 外网慢）教训

1. **不要复用旧 OSS publicUrl**：sweet r1c 复用 3h+ 前 URL（upload_urls_private: null），对象虽在但下载 ~80KB/s→平台侧可能拉取超时/降级，参考视频没生效 → 动作/景别/服装全变（W4 严重回归）。每次提交都重新 `/api/uploads/sign` 预签名直传 + 上传后 HEAD `ETag == 本地 md5` 校验，call.json 记 `upload_urls_private` 与 verified URL。
2. **慢网上传**：外网出口可能只有 15–25KB/s（27MB 传 21 分钟）。① 两条**并行上传**，谁先传完校验通过就先提交谁，别串行等；② 6 张 refs 很小先传；③ 大视频（>20MB）可用 ffmpeg 降码率压缩后再传：`-c:v libx264 -preset veryfast -crf 28 -vf scale=1080:1920 -r 30 -c:a aac -b:a 96k`（保持帧数/时长/分辨率，sweet 41.5MB→4.3MB、420 帧/14.001s），call.json 注明压缩副本；④ 上传脚本加超时与自动失败判定，不能卡死整个队列。
3. **提交后立刻回报 job id + 时间**给 Leader，让 Leader 能及时回复用户「已开始生成」。
4. 提交结果不明（超时/408/500）先查 `jobs.log`/平台历史，确认不存在前不重复 POST。
5. 群内 `bot:后期制作`/`bot:Master Bot` 不在「视频生成流水线」群时，`orca orchestration send` 报 `Group peer requests must address a current member of this group` → 交 Leader 代转/代办（本次：Leader 代配原声、代转验收、素材采集代补帧）；建议把后期制作拉进群。

## 五、后期（配原声 / 补帧 30fps）

1. 配原声 + 对齐（HappyWan 无音轨）：`ffmpeg -y -i gen.mp4 -i source/src-1080p30-h264.mp4 -map 0:v:0 -map 1:a:0 -frames:v <N> -af "apad,atrim=0:<T>" -c:v copy -c:a aac out.mp4`（24fps：qisi 304 帧=12.6667s、sweet 329 帧=13.7083s；视频流 md5 与生成片截帧流一致，post.json 重放一致）。
2. **补帧 30fps**（RIFE 4.25 MLX `video-enhance/scripts/interp_to_fps.py`）：24fps 304 帧 → 30fps 380 帧；329 帧 → 411 帧；原声 `-map 0:v -map 1:a -c copy` 保证音频流 md5 与原件一致。
   - **坑**：`interp_to_fps.py` 内置 `-shortest` 会按音频截尾（qisi 音频丢 1 帧 0.023s、sweet 视频丢 4 帧 0.13s）→ 修法：先用**无音轨**副本做插值，再 `-map 0:v -map 1:a -c copy` 混回原声。
   - 复验：帧率/帧数/时间轴对齐（30fps 每帧对 24fps 最近帧，相关 ≥0.87）、抽帧无重影变形闪烁、音频流 md5 与原件一致、无 TC260、无黑帧/切镜。迁 finished/（保留 24fps 原件并存），更新 SHA256SUMS/README/index.csv。

## 六、交付 / 验收

- 验收不通过且额度用尽 → 停止报 Leader/用户拍板（本次用户选「接受现状交付」）；报告写清通过项/FAIL 项/证据帧/归属/修法，`index.csv` 备注局限。
- 交付：清 TC260 复核（`ffprobe` tags + `strings | grep -i aigc`）→ 规范命名 `finished/` → 交付包 `SHA256SUMS`（`shasum -a 256 -c` 全 OK）+ `README.md` + `index.csv`。
- 额度口径：单项目总 ≤3（白模 1 + 终片 ≤2）；重跑白模占终片额度（qisi：白模 r1 + 白模 r3 重跑 + 终片 r1 = 3/3）。

## 2026-12-25 追加（三条新原片 / 原片直换变体）

- **原片直换路线（不出白模）**：用户要「只换脸换发、去纹身/耳饰/首饰，其余不动」时可直接拿原片作 HappyWan 参考视频（不传 negative，顶部 6 条正向硬约束）。实测 r蓉 基本一致通过，zhuzhu/tusi 服装被模型改了（抹胸→黑高领长袖、兔耳发箍消失）——**原片直换容易把原片带饰品的复杂服装/配饰「抽象化」**，需要保服装版型时仍需白模或三处复述。
- **公开 play 302 链接作 VIDEO 1**：`aweme.snssdk.com/aweme/v1/play/?video_id=<vid>&ratio=1080p&line=0` 平台能跟随 302 拉取，省去 OSS 上传（上传前仍先 `curl -L` 实测 + sha256 校验，并留本地裁好黑帧的 src 作回退）。
- **白模 r2/r3 反复踩的坑**：加更多负面词/禁止词对 Wan 3.0 去红裙红袖套无效，反而引入脸部回归（瞳孔/红唇）；参考视频做「选择性去红」去色版（ffmpeg `format=gbrp,geq`）可行但非充分；节拍要写「开始 + **结束**」硬锚点、段数压到 8–10；白模 prompt 里不要写服装名/颜色/面料。
- **用户口径**：可以接受带瑕疵的成片（记录为「用户已知情接受项」写进验收报告），终片额度 3/3 用尽后不自动重跑；「验收只出报告、不要重新生成」要严格遵循。

## 2026-12-26 追加：原片尾部可能自带黑帧（验收必查）
- 现象：`christmas-boluo` 原片 f632–f636（10.533–10.600s，60fps）= 纯黑帧（平均亮度 0.0，包 160–310B），但 `analysis.md` 记为「无黑场」；成片按原片总时长/帧数裁齐后，同段延续定格合十画面（亮度≈100.7）。
- 查法：`ffmpeg -i <片> -vf scale=54:96 -f rawvideo -pix_fmt gray -` 逐帧求均值，找 `mean<5` 的尾帧；`ffprobe -select_streams v:0 -show_entries packet=pts_time,size` 可见黑帧包极小。
- 口径：成片与 accepted 内容一致、总时长/帧数对齐、无多出段落时判通过并在报告标 △（原片末 5 帧黑帧 vs 成片延续定格 0.083s）；若用户要求逐帧一致，再由后期把尾部对应帧置黑。素材分析阶段应显式记录原片首/尾黑帧，避免后期裁齐时误判。

## 2026-12-26 追加：原片直换 Wan 3.0 vs HappyWan（r1/r2）与收尾

- 用户要「不出白模、原片直接当参考视频，只换脸换发 + 去纹身/耳饰/首饰，其他都不动」时，可先试 HappyWan（r1），但实测：
  - **HappyWan 无 negative 会被参考图里的黑色高领/长袖带偏**（zhuzhu 红格抹胸外多黑高领长袖打底+白过膝袜缺失；tusi 黑高领长袖连衣裙替代挂脖无袖+兔耳发箍/白夹子丢失；r蓉 红戒未去）。
  - **Wan 3.0 r2（原生 negative）明显更好**：r蓉 红戒/耳钉/吊坠全去、服装主体一致（仅多一枚白色 X 胸针 4–13s）；tusi 兔耳发箍/白尖角领/黑挂脖无袖/黑丝袜袜带/超长美甲全保留、白手镯已去（仅指尖甲面钻饰歧义）；写法 = 正面四处复述服装版型（无袖露肩/抹胸/挂脖无袖）、负面写全 黑色高领/高领/毛衣/长袖打底/参考图服装 + 各项目首饰 + 纹身，正文零否定句；zhuzhu 白过膝袜写死「不是光腿」。
- **ali-oss 平台超时**：11.2MB 原片两次（attempt1 `6e5051b6`、attempt2 `a9d820f1`）都在 ~20 分钟后 `failed`：`Response timeout for 300000ms ... ali-oss#responsetimeouterror`；同批 6.3MB/6.5MB 成功 → 大参考视频疑似平台拉取超时，重试前可 crf28 压到 2–3MB。call 分 attempt 文件留档不覆盖（`call-*-attempt2.json`）。
- 用户口径「验收只出报告、不要重新生成」→ 所有 r1/r2 只出 H1–H12 报告未重跑；最后用户「就这样吧」：不再重试/不做后期交付，三条项目只留 pre/ out/ 与 qa/ 报告，未落 finished/。
- 「接受瑕疵」按用户拍板记录为「用户已知情接受项」；原片直换的 HappyWan/Wan 试错成本低（每项目 1–2 条），复杂服装/头饰多的原片优先直接上 Wan 3.0 原生 negative。
