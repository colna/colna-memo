---
title: Earning Boost 技术方案（Flutter 重写）
date: 2026-12-14
tags: [project, flutter, ios, earning-boost, tech]
---

# Earning Boost 技术方案

> 日期：2026-12-14（Asia/Shanghai）  
> 作者角色：技术架构师  
> 状态：**只出方案，本轮不开发**  
> 目标目录：`/Users/colna/WORK/earning-boost`（当前仅有 `design/`，尚无 Flutter 工程）  
> 功能基线：`/private/tmp/earningapp-1.1.2`（分支 `release/v1.1.2`，提交 `527937a`，`pubspec` `1.1.2+11201`）  
> UI 依据：`design/mockups/v2-01`～`v2-06` + `design/docs/earning-boost-ui-v2.md`；**与用户口述冲突时以用户口述为准**，不以图面或说明里的「待确认」为阻塞。

---

## 0. 本轮范围与硬约束

### 0.1 做 / 不做

| 做 | 不做 |
| --- | --- |
| 产出本技术方案成稿 | 不写 earning-boost 业务代码 |
| 只读功能基线与现有 UI 图/说明 | 不改 earningapp-flutter / `/private/tmp/earningapp-1.1.2` |
| 接口契约、域名可替换、信息架构、工程分层、相似度控制 | 不重新出图、不回头请用户确认 UI |
| 落盘 colna-memo 并 `./colna sync` | 不写飞书、不 commit/push 业务仓 |

### 0.2 用户口述优先于图面（必须落实）

1. **Creation 不要 Dislike、不要 Following**：`v2-01-creation.png` 底部仍画了 Dislike——**实现与方案均去掉**；也不要 Following 顶栏。
2. **Me 入口可以放在商品页右上角**：`v2-02-products.png` 右上角目前没有该入口——**方案按用户这句话安排**（见 §3.2 底栏推荐）。
3. UI 说明中「待用户确认」条目**不阻塞**开发排序；由本方案给出明确默认。

### 0.3 安全

- 不输出、不复制、不落盘任何密钥、token、证书密码、`.env` 内容。
- 接口只记域名形状、路径、字段名与配置键名。
- 基线 `env.dart` 中存在的第三方 App Key 等敏感默认值：**本方案不回显**；落地时用 `--dart-define` / 本地未入库配置注入，且勿把密钥写进仓库。

---

## 1. 目标产品形态

用 **Flutter** 新建独立客户端 **Earning Boost**，**主要支持 iOS**。功能对齐 earningapp-flutter `release/v1.1.2` 的创作/选品/履约主路径，但：

- **视觉与工程全部重写**：粉色主题；UI 按 v2 图 + 用户口述；
- **不沿用**基线的目录、包名、`feature_*` 多包拆分、`Provider` + 自研 `AppNavigation`、组件命名与布局实现；
- **新代码与 earningapp-flutter 相似度必须低于 10%**（见 §9；本方案不声称已测过）。

---

## 2. 功能基线清单（自 527937a 核对）

以下功能点来自现码与 UI 说明交叉核对；「本期」指 Earning Boost 第一期实现范围。

### 2.1 保留（功能契约，不是复制实现）

| 域 | 能力 |
| --- | --- |
| 认证 | 邮箱验证码登录、OAuth 登录、refresh、logout、删号 |
| 账号 | `GET /account/profile`；TikTok 绑定/解绑；Feedback |
| Creation / For you | `GET /pool/feed` 全屏竖滑视频；底部商品卡 + 文案展开 + **Post**；`POST /fulfillment/pool-post` |
| Products | 类目、列表/搜索/筛选、佣金展示、**Create** → `POST /creations/generate`；商品详情可 Create |
| 创作履约 | 草稿 CRUD / regenerate / post；`GET /creations/{id}` 轮询；`GET /my-videos` + `POST /my-videos/read` |
| Me | 账号摘要、Daily quota、Total videos、GMV 摘要与 tips、TikTok Shop、Earnings、Privacy/Feedback/Logout/Delete |
| My videos | Drafts / Posts / Processing 三段状态与操作（从基线 Creations 顶 Tab **迁到 Me**） |

### 2.2 明确不做（相对基线或相对图面）

| 项 | 说明 |
| --- | --- |
| 右侧社交轨 | 无头像、点赞、评论、收藏、分享 |
| Following | Creation 顶栏不要 |
| **Dislike 按钮 / 左滑 Dislike** | 用户明确不要；见图面冲突处理 §0.2 |
| **调用 `POST /pool/videos/{id}/dislike`** | 见 §6.4：默认客户端不调用 |
| 购物车 / 角标 | Products 不要 |
| Free shipping / 退货装饰 | 不要 |
| Wallet / PayPal / 提现 | 基线 Me 已无；重写也不做 |
| GMV 涨幅 % / 走势线 | 不要 |
| 沿用基线绿主题与 Inter 作为必须字体 | 改粉色；iOS 用 SF Pro 气质 |

### 2.3 基线有、本期可降级或后置

| 项 | 建议 |
| --- | --- |
| Today’s Top Pick（Products 首页模块） | v2 主图以瀑布流承载选品；**第一期不做独立 Top Pick 模块**，需要时再加 |
| Android 工程 | 基线有 `android/`；**本期主交付 iOS**，Android 仅保留 Flutter 默认可编译骨架，不作为验收重点 |
| Creations 顶栏搜索图标 | 图有搜索；**第一期可保留入口占位**，行为可先跳转 Products 搜索或暂不接深链（标为假设，不阻塞） |

---

## 3. 信息架构与页面

### 3.1 导航总览

```
Shell
├─ Creations（首页，默认 Tab）— For you 全屏视频
├─ Products — 双列瀑布流选品
└─ Me — 账号 / GMV / My videos 入口 / 设置
     └─ My videos — Drafts | Posts | Processing
```

辅线：Auth 门闸 →（可选）TikTok 连接 → 主 Shell。  
Create / Post 产生的任务在 **My videos** 追踪。

### 3.2 底栏与 Me 入口（明确推荐，不待确认）

**推荐：底栏保留三项 `Creations` / `Products` / `Me`；同时在 Products 页右上角增加 Me 快捷入口（person / 头像图标）。**

理由：

1. 用户原话是 Me「**可以**」放在商品页右上角，**不是**「必须去掉底栏 Me」。
2. 「Me 页格局和 earningapp-flutter 一致」——基线 `app_shell.dart` 即三 Tab，Me 为一级入口；去掉底栏 Me 会削弱该一致性，也与 v2-01/02/03 底栏三图冲突更大。
3. 右上角入口满足用户补充；两处进入同一 `Me` 路由/页面实例策略即可（见 §5）。

**不采用**「底栏只留 Creations / Products」作为默认：会把 Me 降成二级页，与「格局一致」和现有三图底栏不一致，且用户并未要求删除。

实现注意：

- Products AppBar/标题行右侧放 Me 入口；`v2-02` 图无此控件时**按口述加**，不必重出图。
- 从右上角进入 Me 时，底栏选中态切到 Me（与点底栏 Me 相同）。

### 3.3 各页结构（对照六图 + 口述修正）

#### Creations — `v2-01-creation.png`（首页）

- 全屏竖向视频（TikTok 视频页信息层级，无社交轨）。
- 顶栏：**仅 For you**（粉下划线）；**不要 Following**。
- 底部（对齐基线 `_CreationBottom` 信息结构，**去掉 Dislike**）：
  1. **商品卡**：左缩略图；中 `TikTok Shop · {rating} / 5`（无评分则仅 TikTok Shop）+ 商品名最多两行；右佣金金额或区间 + `per sale`（无佣金有价格则价格 + `price`）。
  2. **文案**：默认一行，`More` / `Less`。
  3. **按钮**：**仅 Post**（主色胶囊，可带 TikTok 标识）。不可用时禁用/Unavailable。
- **不要** Dislike 按钮；**不要**左滑 Dislike / 右滑 Post 的「Dislike」半边手势。上下滑切换视频保留。
- 底栏 Creations 高亮。

#### Products — `v2-02-products.png`

- 标题 Products；**右上角 Me 入口**（口述补充）。
- 搜索；辅助句 `Choose a product to create your personalized video`。
- 类目横滑 + Filter；**双列瀑布流**（TikTok Shop 密度）。
- 卡片：图、名、评分·销量、价格、**佣金 per sale**、**Create**。
- **不要购物车**。

#### Me — `v2-03-me.png`

自上而下（格局对齐基线 Me + 迁入 My videos）：

1. 标题 Me  
2. 账号区：首字母头像、昵称、邮箱  
3. Daily quota（剩余/上限，小字 Deducted after publishing）+ Total videos（Shoppable videos）  
4. GMV 卡：金额；`{orders} · {videos}`；Est. commission；`Check tips to scale your GMV`（无涨幅%、无走势线）  
5. **MY VIDEOS**：三段入口缩略 + See all → 详情页（位置：GMV 与 ACCOUNT 之间，与 v2 图一致；说明里的「待确认」不阻塞）  
6. ACCOUNT：TikTok Shop；Earnings  
7. SETTINGS & LEGAL：Privacy Policy & Terms、Feedback、Log out、Delete Account  

#### My videos

| 图 | 分段 | 状态 / 操作 |
| --- | --- | --- |
| v2-04 | Drafts | Ready to Post → Review & Post；Posting / Awaiting confirmation；Post failed → Retry Post；Generation failed → Retry Generation；可 Delete |
| v2-05 | Posts | Published → View on TikTok |
| v2-06 | Processing | Generating + 进度；失败 → Retry Generation / Delete |

---

## 4. iPhone Duo 左右布局

### 4.1 含义（知识库无既有定义）

colna-memo / 基线中**没有**「iPhone Duo」专有名词定义。按用户原话：

> 左右显示，左边视频，右边商品。

### 4.2 判定条件（假设，落地可调阈值）

**假设**：在 **横屏**，或 **portrait 下 `MediaQuery.size.width >= 700` logical px**（大屏 / 外接扩展场景）时进入 Duo；普通竖屏 iPhone 走单栏 Tab。

- 阈值与是否包含「仅横屏小屏也双栏」可在实现前用真机目视微调；**不阻塞**方案与开工。
- 不依赖未经验证的设备营销名；只用宽高与方向。

### 4.3 双栏行为

| 区域 | 内容 |
| --- | --- |
| 左 | Creation / For you 视频（与单栏同一套 Feed 状态） |
| 右 | Products 瀑布流（与单栏同一套 Catalog 状态） |
| 底栏 | Duo 下可隐藏底栏，改用右侧内或顶栏提供 Me 入口；单栏恢复三 Tab |
| 状态共享 | Session、当前 pool item、选中 productId、进行中的 generate/post 任务、My videos 未读 |

点右侧商品 Create / 点左侧 Post，写入同一履约仓库；完成后 Me / My videos 可见。

---

## 5. 粉色主题与视觉令牌

从 `earning-boost-ui-v2.md` / 图面提取，**不发明新视觉体系**：

| 令牌 | 值 |
| --- | --- |
| 主色 | `#FF2D6F` |
| 文字主色 | `#111114` |
| 次级文字 | `#8A8A93` / `#9A9AA3` |
| 浅粉底 | `#FFF9FB` |
| 卡片圆角 | 14–20；按钮胶囊 999 |
| Creations 主按钮高 | 46 |
| 商品卡缩略图 | ~44×44，圆角 ~10 |
| 瀑布流 | 2 列，间距 ~12 |
| 字体 | iOS：SF Pro 气质；勿强制搬基线 Inter 资源亦可（可用系统字体） |
| 文案语言 | 界面默认英文，对齐 1.1.2 |

Creation 全屏页叠加深色半透明底栏区保证对比度；Products / Me 为浅粉底 + 白卡片。

---

## 6. 接口与可替换域名

### 6.1 现码核对结论（以 `527937a` 为准）

与 Colna Bot 提供的清单**一致**，来源：

- 域名与基址：`packages/core_network/lib/src/env.dart`
- 路径：`live_auth_repository.dart` / `live_account_repository.dart` / `live_catalog_repository.dart` / `live_fulfillment_repository.dart` / `live_gmv_repository.dart` / `api_client.dart`（refresh）

| 项 | 现码 |
| --- | --- |
| 生产 origin | `https://api.earnx7.com` |
| 非生产 origin | `https://app-test.earnx7.com` |
| API 基址 | `{apiOrigin}/api/v1` |
| 覆盖方式 | `--dart-define=API_ORIGIN=...`（非空则优先生效） |
| Flavor | `FLAVOR`：`prod` → 生产 origin，否则非生产（在未设 `API_ORIGIN` 时） |
| TikTok 授权页 | `https://shop.tiktok.com/alliance/creator/auth`（公开页 URL） |

**差异说明**：Colna Bot 口述清单与现码路径一致；本方案**以现码为准**。另：基线还有 `API_MODE` / mock 资产——新工程**第一期可只做 live**，mock 非必须（假设：本地可用 test origin）。

### 6.2 新工程配置要求

- 独立 `AppConfig` / `BoostEnv`（**不要**复制 `AppEnv` 类名与文件布局）。
- 必须支持编译期替换：`API_ORIGIN`；建议同时支持 `FLAVOR=prod|dev` 选择默认 origin。
- `apiBase = '$apiOrigin/api/v1'`。
- 后续换域名：只改 define / 配置，不改调用方路径常量。
- TikTok 相关敏感配置（若有 App Key 等）**仅**通过 dart-define 或本地未跟踪文件注入，**禁止**把密钥写入 git。

### 6.3 主路径接口表（均在 `/api/v1` 下）

**认证 / 账号**

| 方法 | 路径 |
| --- | --- |
| POST | `/auth/email/send-code` |
| POST | `/auth/email/login` |
| POST | `/auth/oauth/login` |
| POST | `/auth/refresh` |
| POST | `/auth/logout` |
| GET | `/account/profile` |
| DELETE | `/account` |
| POST | `/tiktok/oauth/url` |
| POST | `/tiktok/unbind` |
| POST | `/feedback` |

**商品 / Feed**

| 方法 | 路径 |
| --- | --- |
| GET | `/products/categories` |
| GET | `/products` |
| GET | `/pool/feed` |
| POST | `/pool/videos/{id}/dislike` ← **见 §6.4，默认不调用** |

**创作 / 履约 / GMV**

| 方法 | 路径 |
| --- | --- |
| POST | `/fulfillment/pool-post` |
| POST | `/creations/generate` |
| GET | `/my-videos` |
| POST | `/my-videos/read` |
| GET | `/creations/{id}` |
| GET | `/creations/drafts/{id}` |
| PATCH | `/creations/drafts/{id}` |
| POST | `/creations/drafts/{id}/regenerate` |
| POST | `/creations/drafts/{id}/post` |
| DELETE | `/creations/drafts/{id}` |
| GET | `/fulfillment/gmv/summary` |
| GET | `/fulfillment/gmv/videos` |

字段与分页：对齐基线 live repository 的 JSON 键（如 feed 的 `nextCursor` / `empty`）；**只复用契约，不复制解析代码**。

### 6.4 Dislike 接口策略（明确）

现码：`CatalogRepository.dismissClip` → `POST /pool/videos/{id}/dislike`；仅在用户点 Dislike / 左滑时由 `creations_controller` 调用。`GET /pool/feed` **不依赖**先 dislike。

**默认（本期）**：

- UI 无 Dislike、无 dislike 手势；
- **客户端不调用**该接口；
- 仓库层可不暴露 `dismissClip`，或保留空实现但无引用。

若日后产品要「减少再见」再加入口与调用。当前**不假设** feed 过滤依赖 dislike。

---

## 7. 工程架构（全新 Flutter，不沿用基线骨架）

### 7.1 现状

`/Users/colna/WORK/earning-boost` **仅有** `design/`（mockups / docs / prompts），**尚无** `pubspec.yaml` / `lib/`。方案落地时应 `flutter create` 新工程于该目录（保留 `design/`），而不是把 earningapp 工程拷进来改。

### 7.2 推荐模块划分（单仓 `lib/`，避免照搬 packages/feature_*）

```
lib/
  main.dart
  app/           # BoostApp、主题、路由根
  config/        # API_ORIGIN / FLAVOR
  core/
    network/     # HttpClient、auth refresh、DTO
    session/     # 登录态
    models/      # 与 UI 无关的数据类（独立命名）
  features/
    auth/
    feed/        # Creations For you（勿用 creations_page 等基线文件名）
    catalog/     # Products
    profile/     # Me
    my_videos/
    publish/     # Post / Review 流程
    tiktok/
  shared/        # 按钮、商品卡原子组件（按新视觉重写）
```

命名空间建议：`boost_*` 前缀或无前缀的业务名（`FeedPage`、`CatalogPage`、`ProfilePage`），**禁止**直接复用 `CreationsPage` / `ForYouView` / `_CreationBottom` / `AppNavigation` / `core_network` 等基线类型名与路径。

### 7.3 状态与导航（有意不同于基线）

| 基线 | 新工程建议 |
| --- | --- |
| `provider` + 多 `ChangeNotifier` | **`flutter_riverpod`**（或等价，二选一写死：**推荐 Riverpod**） |
| 自研 `AppNavigation` tab int | **`go_router`** StatefulShellRoute 做三 Tab + 子路由（My videos、详情） |
| `packages/feature_*` 多包 | **单包 `lib/features`**，降低结构相似与复制诱惑 |

### 7.4 视频播放

- 使用官方 `video_player`（或同类）**自行**封装 `FeedPlayer`：单实例/邻近预加载策略重写，勿移植 `for_you_view.dart`。
- 生命周期：Tab 不可见 / Duo 左侧离屏时暂停。

### 7.5 商品与履约数据

- `FeedRepository` / `CatalogRepository` / `FulfillmentRepository`：**新接口形状可相似于 HTTP 契约**，Dart API 命名与文件布局重做。
- Create：`POST /creations/generate` → 进 Processing。  
- For you Post：`POST /fulfillment/pool-post`。  
- 本地可存 taskId 与 poolVideoId 的映射（基线有 `PoolPostStore` 需求背景）；**重写存储键与类名**，勿拷文件。

---

## 8. 发布与兼容

| 项 | 策略 |
| --- | --- |
| 主平台 | **iOS**（真机 / 模拟器验收） |
| Android | 基线有完整 Android；本期不作为主验收，保留 Flutter 默认 android 目录即可 |
| 域名切换 | 编译期 `API_ORIGIN`；后续换域不改路径 |
| 深链 | TikTok 回跳等需新 bundle id 与 URL scheme（**待定**，见 §11）；勿照抄基线 `earningapp://` 除非产品要求 |
| 签名 / 装机 | 不在本方案展开；沿用用户既有 iOS 签名流程到新 bundle 时另开任务 |

---

## 9. 相似度低于 10%：如何做到与如何测量

### 9.1 如何做到

1. **禁止**从 `earningapp-1.1.2` / `earningapp-flutter` 拷贝源文件、widget、主题、路由表。  
2. UI **按 v2 图 + 口述**重写布局与组件。  
3. 工程骨架、状态管理、路由、目录、类型命名与基线刻意不同（§7）。  
4. 允许对齐的只有：**HTTP 路径与 JSON 字段含义**、产品规则（配额、状态文案英文）。  
5. Code review 拒绝「先粘贴再改名」的 PR。

### 9.2 事后如何测量（可执行，本方案不编造已测结果）

建议在仓库加 `scripts/simcheck.sh`（落地阶段实现）：

1. **分母**：新仓 `lib/**/*.dart` 的token 总数（或非空行总数）；排除 `*.g.dart`、`*.freezed.dart`、生成文件。  
2. **对照集**：基线 `lib/**` + `packages/**/lib/**` 同源排除规则。  
3. **工具**：`jscpd`（token clone）或 `clonedigger` / 基于词法 token 的克隆检测；输出克隆百分比。  
4. **阈值（验收）**：  
   - 整体克隆率 **&lt; 10%**；  
   - 且不存在「单文件与对照集任一文 &#x2265; 30% 行级相似」的命中（阈值可在首次跑工具后微调，但不得放宽到整体 ≥ 10%）。  
5. **排除**：`build/`、`.dart_tool/`、`ios/Pods`、第三方 package 缓存。  
6. 报告写入 CI 或发布前检查清单；**未跑测量前不得宣称已达标**。

---

## 10. 建议实现顺序（本轮仍不开发）

1. `flutter create` 工程骨架 + 粉色 `ThemeData` + `go_router` 三 Tab 空页  
2. `BoostEnv`（`API_ORIGIN`）+ 网络层 + 登录门闸  
3. Feed（无 Dislike）+ pool-post  
4. Products 瀑布流 + 右上角 Me + Create  
5. Me 格局 + GMV + My videos 三段  
6. Duo 断点双栏  
7. TikTok 绑定与深链  
8. 相似度脚本与 iOS 装机验收  

---

## 11. 风险、假设、待确认（不阻塞开工的默认已给）

### 11.1 假设（已给默认）

| # | 假设 | 默认 |
| --- | --- | --- |
| A1 | Duo 断点 | 横屏或 width≥700；见 §4.2 |
| A2 | 底栏 | 三项保留 + Products 右上角 Me；见 §3.2 |
| A3 | Dislike API | 不调用；见 §6.4 |
| A4 | Top Pick | 第一期不做 |
| A5 | 第一期网络 | 直接 live（test/prod origin），可不做基线级 mock 资产 |
| A6 | Creation 搜索图标 | 可先进入 Products 或占位 |

### 11.2 风险

| 风险 | 缓解 |
| --- | --- |
| 为赶工拷贝基线 widget 导致相似度超标 | §9 流程；CR 拒绝拷贝 |
| 域名/字段细微差异 | 以 527937a live repository 为准做契约测试 |
| TikTok 深链与新 bundle 不一致 | 单独配置 URL scheme；联调前不写死旧 scheme |
| 无 Dislike 后 feed 重复内容变多 | 接受产品取舍；服务端若有其它去重仍生效 |
| Duo 在小屏横屏拥挤 | 阈值可调；可改为仅 `width≥700` |

### 11.3 真正待产品/账号侧拍板（非 UI）

- 新 App 的 bundle id、显示名、TikTok 回跳 scheme  
- 正式替换域名的时间表（配置已预留）  
- OAuth 使用哪些提供方（基线支持的集合需在落地时对现码再列一次，**勿把密钥写进文档**）

---

## 12. 参考路径

| 用途 | 路径 |
| --- | --- |
| 本方案 | `colna-memo/memory/10-Projects/earning-boost-tech.md` |
| UI 说明 | `earning-boost/design/docs/earning-boost-ui-v2.md` |
| UI 图 | `earning-boost/design/mockups/v2-01`～`v2-06` |
| 功能基线 | `/private/tmp/earningapp-1.1.2` @ `527937a` |
| 基线域名 | `packages/core_network/lib/src/env.dart` |

---

## 13. 结论

Earning Boost 以 Flutter/iOS 新建独立工程，按粉色 v2 视觉与用户口述重做 Creation / Products / Me / My videos；接口暂时复用 earnx7 `/api/v1` 契约且域名可 `API_ORIGIN` 替换；**不做 Dislike UI 与 dislike 调用**；**底栏三 Tab + Products 右上角 Me**；Duo 为左视频右商品的响应式双栏。本轮只交付本方案，不开发、不改业务仓。
