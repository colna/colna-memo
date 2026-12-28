---
title: TikTok 对标账号库（红发/颜值/曲线/穿搭 OOTD/发型/对口型手指舞/自拍日常）
date: 2026-12-28
tags: [resource, tiktok, benchmark, creators, colan378]
---

# TikTok 对标账号库（红发 / 颜值 / 曲线 / 穿搭 OOTD / 发型 / 对口型手指舞 / 自拍日常）

> 采集时间：2026-12-28；数据源：TikTok 登录态桌面浏览器（Orca 内嵌 Chrome）SPA 抓取用户搜索结果 + 主页 `/api/post/item_list/` + 主页 SSR；官方视频标签取自视频详情页 `webapp.video-detail.itemInfo.itemStruct.diversificationLabels`。
> 全量报告与原始数据：`/Users/colna/WORK/tt-sp/data/bench_report.md`、`bench_report.json`、`bench_state.json`、`bench_labels.json`；采集脚本 `bench_collect.mjs` / `bench_labels.mjs` / `bench_report.mjs`。
> 关联：[[tiktok-colan378]]（Colna_Y 是本人账号，本库用于给该号选赛道/写简介/排期）。

## 规模与口径

- 26 个搜索词（redhead / red hair / redhead girl / redhair；curvy fashion / curvy outfit / curvy girl style / curvy ootd；beach outfit / ootd / outfit ideas / summer ootd；red hair color / hair color ideas / beauty tips；lip sync / finger dance / hand dance / dance trend；selfie / photo dump / daily life / aesthetic；pretty girl / beauty / model）。
- 抓到 **75 个有效账号**（去重后，部分跨组）：redhead 22、curvy 12、outfit 7、hair 11、beauty 7、lipdance 10、lifestyle 11。
- 27 个头部账号各取 Top3 视频（80 条）读到官方视频标签 `diversificationLabels`；7 个账号 Top 视频无官方标签。
- 指标：F=粉丝；近10中位播放=最近 10 条视频播放中位数；ER=(赞+评+转)/播放；收藏率=收藏/播放；30d/7d=最近 30/7 天发布条数；均长=近 10 条平均时长；账号年龄=注册至 12-28 天数；「首条」仅当抓取条数=作品数时可信（否则标 ≥抓取条数）。
- 注意：搜索词噪声大（如 redhead 会命中美发店/男性红发号，beauty/model 会命中 AI 矩阵号），各组中位只作量级参考。

## 简介写法规律（全库 75 个）

- 全库简介中位 54 字符；emoji 47/75；邮箱 6/75；含外链/店铺/折扣码 8/75；尺码/身高/三围 6/75（集中在 curvy 8/12）；collab/business/PR 8/75；空简介 4/75。
- **redhead 红发**：一句话人设 + 合作邮箱/社媒 + 定位。例：`Your favorite redhead 👩‍🦰`（redheadems）、`🔥Best twins on TikTok🔥 Collab/Business 📩Redheadtwinzz@gmail.com📩 📍FL📍 200k soon!🫶`（redheadtwins）、`redhead just living life.`（redhead_kay）、`It's me, Red. All natural redhead. Visit my IG for the 🔗`（redheadvibes）。
- **curvy 曲线/大码**：**必写身高+尺码+三围**，配 shop / 折扣码 / 合作邮箱。例：`5'5 | Size 12-14 | 36DD / For the girls💋 / Bras • Bralettes • Perfect Fits`（paige.sells.it）、`Sharing Affordable Fashion For Fellow Curvy Ladies. Sz 8/M/5'6" SHOP HERE ⬇️`（stacyshinesjoy）、`Helping real women shop smarter / Honest try-ons for curvy bodies / Size 18 | 44DD`（peaceloveandkj）、`For collabs : xxx@gmail.com`（desireecurvyfashion）。
- **outfit 穿搭/OOTD**：关注引导 + 店铺链接/私信。例：`Follow for more outfit ideas✨ / Shop here 👇`（outfit_ideasofficial）、`OOTD & fashion✨ / Live setiap hari 🔥 / Business Inq dm 📩`（ootdhijab.id）、`👆Follow me👆 ⬇️BIG SALE⬇️`（ootd946）、`📌video terbaru ada di YT👇`（ootd_street）。
- **hair 发色/美发**：沙龙地址+WhatsApp 或护发人设。例：`🇲🇾JB hair salon REDS 📍City Square… 011888887643`（jbredscitysquare）、`Ich bin Anna und ich teile mit dir mein Wissen über #Locken 🥰`（redheadhaircare）、`Share secrets to keep your hair bright ❤️`（red.hairmask.karseell）、`24 / they/them / i do makeup sometimes / cosmetologist`（red.hair.rapunzel）。
- **beauty 颜值**：夸赞/涨粉目标型，或 AI 声明、直给卖点。例：`Follow for the best beauty tips on Tik Tok 💄👸 / Help me reach 300k followers 😘`（beautytips）、`💖 Bikini season is all year round here 💖 🔥 Watch, love, repeat! 🔥`（hot_models3）、`🎬 AI-POWERED CONTENT & PRODUCTION…`（model....x）、`Collab-PR : xxx@gmail.com`（kathypascualbeautytips）。
- **lipdance 对口型/手指舞**：极短（中位 22 字符），常只写账号定位/音频/合作状态。例：`Finding audios for the baddies ✊ 🇦🇺 18+`（luv_lipsync24）、`audios4u 😽`（lipsync.audios71）、`işbirliği yok`（=不合作，lipsync.tr）、`Goal 500k / But / Followers are decreasing 💩`（bdfingerdancer）。
- **lifestyle 自拍/日常**：一句品牌/产品/生活态度，或留空。例：`Photobox terbaik kesayangan kita @Selfie Time 📸🔥`（selfietimeshorts）、`let's talk on insta.👑`（shelvisss）、`❤️Thank you for watching video 🤞`（dailylife1976）。

## 起号规律（数据信号）

- **不是新号红利**：75 个账号注册年龄中位 1795 天；注册 <400 天的新号仅 7 个（daily.life.hacks42 152.7k 粉、beautyfindslive 152.1k、dailylifemyanmar 118.4k、luv_lipsync24 113.1k、desireecurvyfashion 112.8k、redhair_thailand 33.3k、itsredhair 16.4k）。多数是老号盘活/长期号。
- **短时长吃量**：各组均长中位——redhead 25s、curvy 25.5s、outfit 16s、hair 31s、beauty 25s、lipdance 13s、lifestyle 48s；涨得快的红发号多是 8–18s（redheadems 15s、redheadtwins 18s、redheadtyrone69 10s、pureredhead683 14s、redhead_kay 14s）；大码新号 desireecurvyfashion 12s。
- **高频更新**：30 天发 8+ 条是常态——curvy 9/12、lifestyle 6/11、lipdance 5/10、beauty 3/7、hair 3/11、outfit 2/7、redhead 7/22；头部号常 16–17 条/30 天。
- **高收藏率来自「可收藏」内容**：>1% 的账号集中在穿搭尺码、护发、发型教程、变装——redheadems 1.58%、redhair_thailand 2.25%、redheadtyrone69 1.54%、luv_lipsync24、beautytips 1.7%、selfie_mobile__ 2.35%、curvystyle.peru 1.24%。纯颜值/对口型靠互动（小号 ER 8–25%）而非收藏。
- **官方视频标签（27 个账号 Top3 视频聚合）**：Beauty & Style 10、Outfit 9、Hair/Beauty & Care 各 3、Daily Life/Lifestyle 各 3、Singing & Dancing/Talents 各 2、Finger Dance & Basic Dance 1、Lip-sync 1、Sport & Outdoor 2、Work & Jobs 2、Random Shoot 2、Others 3；7 个账号无标签。
- **对照组 Colna_Y（@colan378）**：见 [[tiktok-colan378]]。本号 ER 11.3%、收藏率 1.23% 高于各组中位，但播 408 低于对标 → 瓶颈在分配/标签/破圈，不在初始互动。

## 分组账号清单


### 红发 / 红发颜值 (redhead / red hair)（22 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@reds.jbsalonksl](https://www.tiktok.com/@reds.jbsalonksl) | 174,300 | 418,800 | 0.22 | 0.02 | 1/0 | 55s | 1031d | 200401003253 (641756-V) 📍JB CS / KSL / JBCC / Paradigm Mall WA:011 8888 7643 | Hair, Beauty & Care, Beauty & Style |
| [@redheadtwins](https://www.tiktok.com/@redheadtwins) | 201,500 | 279,900 | 12.3 | 0.65 | 8/0 | 18s | 552d | 🔥Best twins on TikTok🔥 Collab/Business 📩Redheadtwinzz@gmail.com📩 📍FL📍 200k soon!🫶 | Finger Dance & Basic Dance, Singing & Dancing, Talents |
| [@redheadtyrone69](https://www.tiktok.com/@redheadtyrone69) | 139,300 | 200,250 | 13.02 | 1.54 | 3/2 | 10s | 1819d | Insta/ sc / Redheadtyrone -This is my only account- | - |
| [@off.trail.redhead](https://www.tiktok.com/@off.trail.redhead) | 141,200 | 170,250 | 1.11 | 0.15 | 0/0 | 20s | 1443d | Hi it’s me! Tweet me ❄️ i s l a m o o n 9 8 | Comedy, Performance, Lip-sync, Fishing, Hunting & Camping, Outdoor Activities, Sport & Outdoor |
| [@jbredscitysquare](https://www.tiktok.com/@jbredscitysquare) | 27,300 | 106,700 | 0.18 | 0.02 | 6/2 | 71s | 1229d | 🇲🇾JB hair salon REDS 📍City Square📍KSL📍KOMTAR JBCC 📍Paradigm 011888887643 200401003253 (641756-V) | Street Interviews & Social Experiments, Society, Hair, Beauty & Care, Beauty & Style, Work & Jobs, Daily Life, Lifestyle |
| [@itsredhair](https://www.tiktok.com/@itsredhair) | 16,400 | 21,950 | 4.7 | 0.73 | 0/0 | 45s | 285d | hi my name is hanif https://youtube.com/@geochronicles10 | - |
| [@momma2both](https://www.tiktok.com/@momma2both) | 161,700 | 16,500 | 7.62 | 0.15 | 16/2 | 23s | 2944d | Look good, feel good, be you! Cashapp: ArkDiamondVolley https://www.amazon.com/hz/wishlist/ls/2NTZMKVWF41DF?ref_=wl_share | - |
| [@redheadems](https://www.tiktok.com/@redheadems) | 395,200 | 15,400 | 8.24 | 1.58 | 4/1 | 15s | 1489d | Your favorite redhead 👩‍🦰 | - |
| [@redhair_thailand](https://www.tiktok.com/@redhair_thailand) | 33,300 | 10,430 | 14.61 | 2.25 | 5/3 | 27s | 315d | 🇹🇭 | - |
| [@redhairedguy1](https://www.tiktok.com/@redhairedguy1) | 10,700 | 9,178 | 4.63 | 0.49 | 0/0 | 68s | 1953d | Official RHG Account yt: RedHairedGuy | - |
| [@_redhead_89](https://www.tiktok.com/@_redhead_89) | 182,100 | 4,695 | 6.63 | 0.88 | 0/0 | 100s | 2472d | Efímeros como la sakura 🌺 Eternos como la luna 🌙💫. | - |
| [@redhead7e](https://www.tiktok.com/@redhead7e) | 205,700 | 2,272 | 4.04 | 0.84 | 12/4 | 500s | 2949d | ࿇Жизнь, ♖♛🅚🅐🅚 Ш🅐🅧🅜🅐🅣Ы ♚♖, чуть не в ту сторону шаг, сразу 🅜🅐🅣...࿇ | - |
| [@redheadsh0](https://www.tiktok.com/@redheadsh0) | 8,266 | 2,263 | 3.71 | 0.47 | 7/1 | 18s | 1876d | вещи в ТГК: REDHEADSH | - |
| [@red_headed_doodlebug](https://www.tiktok.com/@red_headed_doodlebug) | 189,700 | 2,255 | 12.08 | 0.9 | 2/0 | 34s | 2844d | I make characters n stuff ✝️ Christian,Star Wars nerd, actress, time traveler. | - |
| [@pureredhead683](https://www.tiktok.com/@pureredhead683) | 104,500 | 1,617 | 11 | 0.31 | 16/9 | 14s | 1437d | Just a girl sharing a little more of her life 💋 💕 Insta:pureredhead | - |
| [@redhair1609](https://www.tiktok.com/@redhair1609) | 166,300 | 1,474 | 25.39 | 1.33 | 0/0 | 13s | 2031d | สะใภ้ตระกูลหวัง WYBทั้งใจ 💚❤️ | - |
| [@redhead_kay](https://www.tiktok.com/@redhead_kay) | 75,300 | 1,315 | 18.93 | 0.41 | 16/8 | 14s | 1609d | redhead just living life. | - |
| [@redheadhaircare](https://www.tiktok.com/@redheadhaircare) | 81,300 | 1,278 | 3.39 | 0.37 | 0/0 | 54s | 1795d | Ich bin Anna und ich teile mit dir mein Wissen über #Locken. 🥰 #lockenroutine | - |
| [@redheadvibes](https://www.tiktok.com/@redheadvibes) | 57,900 | 744 | 13.55 | 0.34 | 16/11 | 14s | 1004d | It’s me, Red. All natural redhead. Visit my IG for the 🔗 - pureredhead | - |
| [@red_head5](https://www.tiktok.com/@red_head5) | 3,580 | 600 | 3.95 | 0.06 | 0/0 | 40s | 2466d | plz subcribe to my youtube channel @red head | - |
| [@verrxni](https://www.tiktok.com/@verrxni) | 39,400 | 521 | 16.6 | 1.15 | 16/8 | 18s | 3126d | Иду к 100к♥️ 7938190784 ТГК ВЕРОНИКА БОГДАН🎀 | - |
| [@redhead____](https://www.tiktok.com/@redhead____) | 2,379 | 242 | 3.46 | 0.05 | 0/0 | 30s | 2645d | No puedes juzgar algo que no entiendes. 🖤♉️ ⚧️ | - |

### 曲线 / 大码穿搭 (curvy)（12 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@curvygirl111](https://www.tiktok.com/@curvygirl111) | 151,500 | 121,700 | 4.18 | 0.34 | 0/0 | 45s | 1172d | ချစ်လားပြော ❤️ | Dance, Singing & Dancing, Talents |
| [@curvystyle.peru](https://www.tiktok.com/@curvystyle.peru) | 14,000 | 8,213 | 4.44 | 1.24 | 16/6 | 28s | 730d | TALLAS PLUS EN TRUJILLO 📱930983157 Jr Grau 665 (Stand 20-21 Neo Center) L-S: 10am a 8pm // D: 10am a 2pm | Advertisement, Others, Outfit, Beauty & Style |
| [@paige.sells.it](https://www.tiktok.com/@paige.sells.it) | 8,437 | 1,591 | 0.14 | 0.09 | 16/16 | 37s | 618d | 5'5 / Size 12-14 / 36DD For the girls💋 Bras • Bralettes • Perfect Fits | Outfit, Beauty & Style |
| [@stacyshinesjoy](https://www.tiktok.com/@stacyshinesjoy) | 84,800 | 1,425 | 0.72 | 0.11 | 16/3 | 31s | 2365d | Sharing Affordable Fashion For Fellow Curvy Ladies. Sz 8/M/5’6” SHOP HERE ⬇️ | Outfit, Beauty & Style, Family, Family & Relationship |
| [@curvyqueen.fashion](https://www.tiktok.com/@curvyqueen.fashion) | 32,600 | 1,419 | 0.37 | 0.06 | 0/0 | 17s | 1169d | Comfort&Confidence💃 Love your body❤️‍🔥 Look and feel your best🥰 | - |
| [@curvypetitefashion](https://www.tiktok.com/@curvypetitefashion) | 133,900 | 908 | 4.74 | 0.22 | 1/1 | 17s | 2130d | 5"0 /Wife💍 / 🐶 Mum 🛍️Outfits /Fashion👗 BOOHOO CODE - LIZZIE | - |
| [@peaceloveandkj](https://www.tiktok.com/@peaceloveandkj) | 34,300 | 746 | 1.19 | 0.19 | 16/14 | 34s | 2376d | Helping real women shop smarter Honest try-ons for curvy bodies Size 18 / 44DD More shoes: @Kelsie Jo / Wide Foot Finds 👟 Kelsiejocollabs@gmail.com | - |
| [@curvyoutsizestyle](https://www.tiktok.com/@curvyoutsizestyle) | 9,338 | 598 | 1.06 | 0.02 | 16/3 | 8s | 1844d | Livestream Werbung/Anzeige Kleidung und mehr Gr.38-54 | - |
| [@fashionnovacurve](https://www.tiktok.com/@fashionnovacurve) | 235,900 | 450 | 3.42 | 0.47 | 16/12 | 11s | 2901d | 🌎Plus-Size Fashion brand 📸Tag Us To Be Featured Shop Our Sale ⤵️ | - |
| [@cocoscurvycloset](https://www.tiktok.com/@cocoscurvycloset) | 35,100 | 359 | 6.28 | 0.3 | 15/4 | 29s | 2448d | 🧿 Style at any size Los Angeles Fashion / Beauty / Home | - |
| [@desireecurvyfashion](https://www.tiktok.com/@desireecurvyfashion) | 112,800 | 220 | 5.53 | 0.15 | 17/8 | 12s | 364d | For collabs : desireesantiagougc@gmail.com | - |
| [@curvygirl_essentials](https://www.tiktok.com/@curvygirl_essentials) | 66,800 | 42 | 4.53 | 0 | 16/15 | 23s | 1725d | Plastic Surgery information, postoperative supplies and aftercare services. Our Surgery page: @cgehealthcare | - |

### 穿搭 / OOTD (outfit)（7 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@ootd_street](https://www.tiktok.com/@ootd_street) | 158,000 | 64,850 | 7.35 | 0.52 | 0/0 | 81s | 1466d | 📌video terbaru ada di YT👇 | Random Shoot, Others, Outfit, Beauty & Style |
| [@ootd946](https://www.tiktok.com/@ootd946) | 140,700 | 22,700 | 9.93 | 0.22 | 0/0 | 15s | 1918d | 👆Follow me👆 😎😎😎 ⬇️BIG SALE⬇️ | Outfit |
| [@d3fosummer](https://www.tiktok.com/@d3fosummer) | 69,500 | 7,730 | 8.42 | 0.45 | 1/0 | 32s | 943d | 🎀 ｡𖦹° adopt me cc / ytber! ༄˖°.☁️.ೃ࿔*:･ she // her 💭 ₊˚ෆ | Video Games, Games, Entertainment, Random Shoot, Others |
| [@summerdaniels888](https://www.tiktok.com/@summerdaniels888) | 24,900 | 7,362 | 2.4 | 0.17 | 0/0 | 13s | 2318d | Homestead hottie 🐓 Birmingham, AL 📍 summerdaniels888@gmail.com | Animals, Nature |
| [@outfit_ideasofficial](https://www.tiktok.com/@outfit_ideasofficial) | 360,500 | 2,978 | 4.03 | 1.2 | 16/7 | 1s | 2692d | YOU CAN DM ME FOR ASSISTANCE Follow for more outfit ideas✨ Shop here 👇👇 | - |
| [@ootdhijab.id](https://www.tiktok.com/@ootdhijab.id) | 142,900 | 705 | 0.97 | 0.23 | 16/4 | 49s | 1916d | OOTD & fashion✨ Live setiap hari 🔥 Business Inq dm 📩 | - |
| [@ootd_my](https://www.tiktok.com/@ootd_my) | 113,800 | 128 | 0.2 | 0.06 | 0/0 | 16s | 1679d | （空） | - |

### 发色 / 美发护理 (hair / hair color)（11 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@reds.jbsalonksl](https://www.tiktok.com/@reds.jbsalonksl) | 174,300 | 418,800 | 0.22 | 0.02 | 1/0 | 55s | 1031d | 200401003253 (641756-V) 📍JB CS / KSL / JBCC / Paradigm Mall WA:011 8888 7643 | Hair, Beauty & Care, Beauty & Style |
| [@jbredscitysquare](https://www.tiktok.com/@jbredscitysquare) | 27,300 | 106,700 | 0.18 | 0.02 | 6/2 | 71s | 1229d | 🇲🇾JB hair salon REDS 📍City Square📍KSL📍KOMTAR JBCC 📍Paradigm 011888887643 200401003253 (641756-V) | Street Interviews & Social Experiments, Society, Hair, Beauty & Care, Beauty & Style, Work & Jobs, Daily Life, Lifestyle |
| [@kathypascualbeautytips](https://www.tiktok.com/@kathypascualbeautytips) | 273,000 | 44,800 | 1.58 | 0.1 | 0/0 | 31s | 2409d | Collab-PR : micatiapascual@gmail.com | Hair, Beauty & Care, Beauty & Style |
| [@beautytips](https://www.tiktok.com/@beautytips) | 230,100 | 40,700 | 14.51 | 1.7 | 0/0 | 38s | 2824d | Follow for the best beauty tips on Tik Tok 💄👸 Help me reach 300k followers 😘 | - |
| [@beautytips4.0](https://www.tiktok.com/@beautytips4.0) | 275,700 | 30,000 | 0.28 | 0.03 | 16/13 | 109s | 3395d | ForWork: kieulanbeauty@gmail.com 0339.067.548 Trợ lý : 0378.954.384 ( Phương Linh ) | - |
| [@redhair_thailand](https://www.tiktok.com/@redhair_thailand) | 33,300 | 10,430 | 14.61 | 2.25 | 5/3 | 27s | 315d | 🇹🇭 | - |
| [@red.hairmask.karseell](https://www.tiktok.com/@red.hairmask.karseell) | 118,500 | 2,485 | 1.54 | 0.28 | 16/5 | 21s | 509d | Share secrets to keep your hair bright.❤️❤️❤️ | - |
| [@red.hair.rapunzel](https://www.tiktok.com/@red.hair.rapunzel) | 344,300 | 1,647 | 7 | 0.35 | 0/0 | 14s | 4084d | 24 they/them i do makeup sometimes cosmetologist | - |
| [@redhair1609](https://www.tiktok.com/@redhair1609) | 166,300 | 1,474 | 25.39 | 1.33 | 0/0 | 13s | 2031d | สะใภ้ตระกูลหวัง WYBทั้งใจ 💚❤️ | - |
| [@redheadhaircare](https://www.tiktok.com/@redheadhaircare) | 81,300 | 1,278 | 3.39 | 0.37 | 0/0 | 54s | 1795d | Ich bin Anna und ich teile mit dir mein Wissen über #Locken. 🥰 #lockenroutine | - |
| [@glam_haircolors](https://www.tiktok.com/@glam_haircolors) | 28,600 | 222 | 3.89 | 0.13 | 16/10 | 25s | 2474d | Santa Cruz 🇧🇴🇳🇬 Lunes a sábado 9:00 a 20:00 📲 75751166 Estilista | - |

### 颜值 / 美女 (pretty girl / beauty / model)（7 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@models674](https://www.tiktok.com/@models674) | 240,400 | 180,550 | 1.65 | 0.1 | 0/0 | 41s | 1161d | （空） | Outfit, Beauty & Style |
| [@model....x](https://www.tiktok.com/@model....x) | 120,000 | 57,650 | 4.14 | 0.45 | 0/0 | 60s | 2993d | 🎬 AI-POWERED CONTENT & PRODUCTION مسلسلات • أفلام قصيرة • قصص • محتوى• إعلانات Original Stories. Powered by AI. | Traditional Sports, Sports, Sport & Outdoor |
| [@modeloxx](https://www.tiktok.com/@modeloxx) | 339,100 | 40,650 | 3.44 | 0.08 | 0/0 | 18s | 2107d | Models Fashion X 💓 ☝️☝️☝️👇👇 suscribete a nuestro canal 💓 | Work & Jobs, Daily Life, Lifestyle, Outfit |
| [@hot_models3](https://www.tiktok.com/@hot_models3) | 323,000 | 17,400 | 1.55 | 0.24 | 0/0 | 40s | 1296d | 💖 Bikini season is all year round here 💖 🔥 Watch, love, repeat! 🔥 | Outfit, Beauty & Style |
| [@beautyfindslive](https://www.tiktok.com/@beautyfindslive) | 152,100 | 15,450 | 0.21 | 0.01 | 16/16 | 19s | 353d | The #1 Beauty Channel Live Luxury beauty LIVE | - |
| [@prettygirl2229](https://www.tiktok.com/@prettygirl2229) | 115,200 | 430 | 4.7 | 1.01 | 19/10 | 20s | 1579d | Be the change you want to see in the World 🌎 🤍 You are Blessed 💕 CA $junelovesyoufor Insta : June_star_lifestyle | - |
| [@africa_models](https://www.tiktok.com/@africa_models) | 87,000 | 280 | 4.08 | 0.37 | 13/5 | 25s | 1137d | agence de modèles pour pub - clip - défilé - ciné ! joins us on the link 👇 | - |

### 对口型 / 手指舞 / 唱跳 (lip-sync / finger dance)（10 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@lipsync.audios71](https://www.tiktok.com/@lipsync.audios71) | 62,200 | 59,600 | 2.65 | 0.65 | 2/0 | 0s | 1109d | audios4u 😽 | - |
| [@lipsync.tr](https://www.tiktok.com/@lipsync.tr) | 64,500 | 32,650 | 3.74 | 1.79 | 0/0 | 0s | 1073d | işbirliği yok | - |
| [@hand_dance47](https://www.tiktok.com/@hand_dance47) | 5,227 | 3,459 | 2.7 | 0.31 | 16/16 | 3s | 639d | （空） | - |
| [@greencade](https://www.tiktok.com/@greencade) | 10,100 | 3,168 | 2.61 | 0.01 | 0/0 | 9s | 2073d | Here are what you like | - |
| [@luv_lipsync24](https://www.tiktok.com/@luv_lipsync24) | 113,100 | 2,655 | 8.13 | 1.09 | 16/16 | 11s | 316d | Finding audios for the baddies ✊ 🇦🇺 18+ ‼️ TYSM FOR 100k ‼️ 🩵 follow for more lip syncing content 🩵 | - |
| [@handdance..93](https://www.tiktok.com/@handdance..93) | 3,714 | 1,519 | 8.11 | 0.24 | 0/0 | 15s | 2486d | Freestyle 🤟 🇹🇭🇬🇧 | - |
| [@mrlipsync_](https://www.tiktok.com/@mrlipsync_) | 140,500 | 774 | 13.31 | 1.14 | 16/3 | 58s | 2897d | “You 🫵🏾 are the greatest. No one can do you better than YOU. Never compete with someone else when you were created to be one of a kind." 👑👸🏽 | - |
| [@lipsync_lisa](https://www.tiktok.com/@lipsync_lisa) | 94,400 | 548 | 17.14 | 0.88 | 15/4 | 25s | 2596d | Just a wanna be Rockstar Transitions and Effects GenX ❤️LOVE YOURSELF♥️ | - |
| [@yeanhanddance](https://www.tiktok.com/@yeanhanddance) | 11,100 | 444 | 16.08 | 0.75 | 0/0 | 28s | 1479d | 承蒙厚爱❤️感谢支持🌹 作品和文案与生活无关 | - |
| [@bdfingerdancer](https://www.tiktok.com/@bdfingerdancer) | 377,000 | 170 | 3.84 | 0.1 | 16/4 | 16s | 2524d | Goal 500k But Followers are decreasing 💩 | - |

### 自拍 / 日常 / 生活 (selfies / daily life / lifestyle)（11 个）

| 账号 | 粉丝 | 近10中位播放 | ER% | 收藏率% | 30d/7d | 均长 | 账号年龄 | 简介（原文） | 官方视频标签 |
|---|---|---|---|---|---|---|---|---|---|
| [@selfietimeshorts](https://www.tiktok.com/@selfietimeshorts) | 376,500 | 1,500,000 | 3.42 | 0.26 | 0/0 | 170s | 2015d | Photobox terbaik kesayangan kita @Selfie Time 📸🔥 | Scripted Drama, Performance |
| [@dailylife9212](https://www.tiktok.com/@dailylife9212) | 143,600 | 425,600 | 1.01 | 0.05 | 0/0 | 63s | 506d | CLIPSTERGG 091264 | Oddly Satisfying, Daily Life, Lifestyle |
| [@daily.life.hacks42](https://www.tiktok.com/@daily.life.hacks42) | 152,700 | 136,150 | 4.58 | 0.66 | 10/0 | 93s | 354d | （空） | Outfit, Beauty & Style |
| [@shelvisss](https://www.tiktok.com/@shelvisss) | 261,000 | 26,450 | 12.02 | 0.03 | 0/0 | 13s | 2690d | let's talk on insta.👑 | - |
| [@selfie_mobile__](https://www.tiktok.com/@selfie_mobile__) | 283,100 | 14,200 | 3.48 | 2.35 | 16/3 | 31s | 2364d | SelfieMobile Տարբերակներից լավագույնը Նաև անկանխիկ գնման Հնարավորություն | - |
| [@weekit7.health](https://www.tiktok.com/@weekit7.health) | 257,100 | 5,281 | 0.13 | 0.01 | 16/12 | 48s | 1260d | WeeKit7 Official Shop | - |
| [@dra_selfie](https://www.tiktok.com/@dra_selfie) | 151,900 | 1,830 | 2.22 | 0.17 | 16/2 | 20s | 1760d | 📲+5535112218 IG: dra_selfie 📍🇲🇽 R3 Maxillofacial surgery💀💉 Esp. Armonización Orofacial 1391180-22 UNINGÁ | - |
| [@dailylifemyanmar](https://www.tiktok.com/@dailylifemyanmar) | 118,400 | 1,655 | 7.27 | 0.52 | 16/0 | 1024s | 170d | There is no information you should not know. (သင်မသိသင့်တဲ့ သတင်းစကားဆိုတာမရှိ) | - |
| [@dailylife1976](https://www.tiktok.com/@dailylife1976) | 145,800 | 537 | 3.66 | 0.14 | 0/0 | 131s | 1299d | ❤️Thank you for watching video 🤞 | - |
| [@selfietrioduk](https://www.tiktok.com/@selfietrioduk) | 382,600 | 388 | 0.52 | 0 | 0/0 | 11s | 1618d | Digital Accessories Shop Bluetooth Selfie Stick photography essentials &digital accessories Fast dispatch from UK local warehouses | - |
| [@reemabousamra](https://www.tiktok.com/@reemabousamra) | 371,300 | 388 | 6.01 | 0.42 | 16/10 | 43s | 2560d | Official TikTok | - |
