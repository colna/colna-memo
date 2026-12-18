---
title: EBoost（原 earning-boost）项目进展与约定
date: 2026-12-15
updated: 2026-12-15
tags: [project, flutter, ios, eboost, earning-boost]
---

# FlairFolk（原 EBoost / earning-boost）

- 仓库：`/Users/colna/WORK/eboost`（2026-12-15 由 `earning-boost` 改名）；Flutter，主要 iOS；技术方案见 [earning-boost-tech.md](earning-boost-tech.md)。
- App 显示名 **FlairFolk**（2026-12-16 由 EBoost 更名；EBoost 为 12-15 中由 Boost 更名；仓库目录仍 `eboost`，内部类名/文件名不变）；Logo 用 `~/Pictures/Luka- 物料/opencode-image2/boost-logo-01.png`（粉底白 B+上箭头，1024 无 alpha），AppIcon / 官网 / 登录页统一。
- 相似度目标（与 earningapp-flutter 代码）：60 行块 2.19%→0.10%、token 50-gram 0%。

## 域名 / 环境

- dev/test：`https://app-test.earnx7.com/api/v1`（保留 earnx7；earnx9 的 app-test 子域 DNS 不存在）
- prod：`https://api.earnx9.com/api/v1`
- **demo 模式已全部移除**（`BOOST_DEMO` / `demoMode` / 内置 mock / demo 测试），一律真实接口与真实登录。
- 官网静态站 `eboost/website/`（纯 HTML/CSS/JS，Manrope 自托管；品牌粉 `#FF2D6F` / 墨黑 `#111114` / 暖白 `#FFF8FA`；参考 creator.earnx7.com 编辑风）；含 privacy/terms/support/delete-account/childrens-privacy/child-safety/404。生产域名 `earnx9.com` 暂无 A 记录，上线需配 DNS/静态托管。

## Bundle ID 与签名（重要）

- 测试环境按 earningapp-flutter develop 对齐：`PRODUCT_BUNDLE_IDENTIFIER = com.rpc.bundle.app`、team `SN92P56GFG`、Firebase `test-notification-androi-d0eb5`（GoogleService-Info 的 BUNDLE_ID 正好一致）。
- **但本机只有付费团队 `3X82JR7X5X` 的 ASC API key**，查不到 `com.rpc.bundle.app`（属 `SN92P56GFG`），无其证书/profile →
  **真机包只能退回** `PRODUCT_BUNDLE_IDENTIFIER=com.earnx7.earningBoost` + team `3X82JR7X5X` 自签 Development profile（`~/WORK/earningapp-signing/EBoost_*.mobileprovision`，按设备各自命名）。
- 本机 Xcode 只登录免费团队，自动签名不可用 → 始终「不签名构建 + 手工重签 Frameworks + 主包」。
- 设备已注册：ATang（`00008150-00117CD60C0A401C`，profile `EBoost LocalTest Dev ATang`）、沈少的iPhone（`00008150-000128861E87401C`，profile `EBoost LocalTest Dev ShenShao`）。
- 生产 App 版本 0.1.0(1)；TikTok Shop OAuth returnUrl 后端白名单只认 `earningapp://tiktok/return`
  （`earningboost://tiktok/callback` 会 400）→ `oauthReturnUrl` 已改为 `earningapp://tiktok/return`，Info.plist 同时注册 `earningapp` 与 `earningboost`。
  已知冲突：与 EarningAPP 共用 `earningapp://`，同机两者并存时回跳可能被抢 → 彻底解决需后端白名单加 EBoost 专属 scheme。

## 功能与契约对齐（对照 earning-server `feature/server` contracts）

- Wallet：提现走 `POST /wallet/withdraw {amount:"12.50", payoutMethodId}` + `Idempotency-Key`；收款方式走 `/wallet/payout-methods`（bind → PayPal 回调 `earningapp://paypal-oauth/callback` → verify）。月度按 `America/Los_Angeles` 自然月；8 态提现枚举仅 `APPLIED` 可取消；金额字段兼容美元字符串（`"12.50"`）与 `*Cents`。
- `PATCH /account/profile paypalEmail` 与 `/wallet/overview` 后端不联动 → 客户端用 PATCH 返回值兜底填充 PayoutMethod。
- My videos 重试：失败草稿统一 `POST /creations/drafts/{id}/post`；`GENERATION_FAILED` 只给 Regenerate；`/my-videos` 桶为准（PROCESSING 在 drafts 桶），有活跃任务每 4s 轮询，Me 页下拉同时刷 me + studio。
- 契约错误码映射到友好文案（`TIKTOK_NO_SHOWCASE_PERMISSION` / `QUOTA_EXHAUSTED` / `DAILY_PRODUCT_LIMIT` / `WALLET_*` / `ACCOUNT_HAS_FUNDS` 等）。
- Feed：视频池 当前+后6+前3=10，预加载 + 磁盘 LRU 缓存（240MB） + TikTok 式滑动衔接；坑与实现见 `30-Resources/troubleshooting/flutter-video-feed-pool-cache.md`。
- FCM：只上报 FID（`POST /account/push-installations`，`DELETE .../{fid}` 容忍 404），不发 token；iOS `aps-environment=development`（上架前改 production）；Android 未接；未接 develop 新增的通知中心与 route 跳转。
- 法律文书：`docs/legal/`（terms / privacy / app-legal-submission / checklist）；12-15 按飞书指引更新并加入「用户授权人脸生成视频」条款；官网 4 个法务页已替换为定稿。

## 验证现状

- `flutter analyze` 0 issue，`flutter test` 208+ passed；模拟器三台（iPhone 18 Pro / Duo / iPad A16）可跑；
  **SPM 拉 Firebase 超时的绕过**见 `30-Resources/troubleshooting/flutter-ios-spm-offline-mirrors.md`。

## 待办 / 已知缺口

- 上架：隐私/条款公开 URL 未上线（先配 earnx9.com DNS）；市场图 6 张方案未出图；提审前 14 项待办；APNs 改 production。
- 真机：`com.rpc.bundle.app` 需 `SN92P56GFG` 团队证书/profile 才能签真机包；TikTok OAuth 回跳与 EarningAPP 抢 scheme 需后端加专属 scheme。
- 后端 `/pool/feed` 的 `coverUrl == videoUrl` 老问题客户端已兜底，最好后端改真封面。

## 2026-12-16 更新

- **更名 FlairFolk**：App（Info.plist CFBundleDisplayName / MaterialApp.title / 登录页 / legal / withdraw / tiktok_connect_sheet / pubspec description / 测试）与官网 8 页 + app.js + styles.css 全部 EBoost/Boost → FlairFolk；`docs/legal/*` 同步，清单文件改名 `app-function-checklist-flairfolk.html`；飞书《FlairFolk 提审物料》(docx `RHVdgTboqoxR4VxuNNTcUgShnic`, revision 62) 33 处同步改名，TikTok 回跳 scheme 记为实际使用的 `earningapp://tiktok/return`。
- **iOS 移除 Google 登录**：删 `google_sign_in` 依赖、`_google()`/clientId、登录页 Google 按钮与 `_GoogleMark`；`SocialProvider` 只留 `apple`；保留 `GoogleService-Info.plist`（FCM 用）。`flutter test` 205 passed。苹果登录仍需真机/模拟器授权实测（未在无头模拟器点过）。
- **Apple 登录测试环境 entitlement**：bundle `com.rpc.bundle.app` 属团队 `SN92P56GFG` 本机无证书，模拟器构建 entitlements 被清空导致 Apple 登录失效；在 `project.pbxproj` Runner target 三个配置加 `DEVELOPMENT_TEAM[sdk=iphonesimulator*] = 3X82JR7X5X;`（保留 device 的 `SN92P56GFG`），模拟器产物 `__entitlements` 含 applesignin/aps-environment。真机仍只能退回 `com.earnx7.earningBoost`（Team `3X82JR7X5X`）签。
- **官网**：TikTok 回跳/提审状态说明更新；公开 URL 仍待部署（earnx9.com DNS）。

## 2026-12-17 / 18 更新

- **仓库**：目录现为 `/Users/colna/WORK/flairfolk`；已初始化 git 并推到 GitLab `https://gitlab.sitinai.com/e-commerce/flairfolk.git`（`260d275 feat: initial import…`，后续 `0c2f4d6` 含 avatar/预热/域名等，未 push）。`design/gen_mockup.py` 含网关 key 已 `.git/info/exclude` 不入库。
- **API 域名切 flairfolk.com**：dev `https://api-test.flairfolk.com`，prod `https://api.flairfolk.com`，`API_ORIGIN` 可覆盖；README/ARCHITECTURE/TASKS/website 同步。**当时 DNS 尚未配置**（旧 api.earnx9.com 仍 200）；部署前需配 DNS/反代。
- **AI 数字人（AI Avatar）**：从 earningapp-flutter 重写迁移（`features/avatar/*`、`digital_avatar.dart`、契约 5 接口 + 预签名 OSS 直传）；`camera` + `mediapipe_vision`（`EXCLUDED_ARCHS[sdk=iphonesimulator*]=i386 x86_64` 必须写在 `Debug/Release.xcconfig`，xcconfig 不能写 `#` 注释）；Me 的 AI TOOLS 入口、Post 前 `ensureAvatarReadyForCreate` 门禁；录制去镜像 + 压缩到 ≤10MB（`flairfolk/media` MethodChannel + Swift H.264/AAC 按码率递减重试）；法律条款已写入 face 生成相关。
- **相机旋转修复**：iPhone 17 前置横置根因是 `camera_avfoundation` 0.11.1 硬编码 portrait=90°（上游 PR 未发版）→ `third_party/camera_avfoundation` 本地副本 + dependency_overrides 改按连接原生 `videoRotationAngle`；前置不再镜像。见 `30-Resources/troubleshooting/iphone17-front-camera-rotation-flutter.md`。
- **Feed**：登录/注册阶段匿名预热首屏前 10 条视频（`feed_prewarm.dart`）；磁盘预下载队列自动补满 10（`kFeedDiskPrefetchCount`）；进搜索页暂停视频/停下载、返回续播（`app_route_observer.dart` + `RouteAware`）。
- **其他**：Shop 头部去除结果数；iOS 移除 Google 登录（已在 12-16 记）；bundle 仍 `com.rpc.bundle.app`，真机仍退回 `com.earnx7.earningBoost` + Team `3X82JR7X5X` 重签；verify：`flutter test` 232 passed。
