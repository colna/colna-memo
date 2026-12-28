---
title: ilittle7-prd / EarningAPP V5.3 原型仓
date: 2026-12-23
tags: [project, flutter, earningapp, prd, prototype]
---

# ilittle7-prd（EarningAPP 新版本原型）

- 仓库：`/Users/colna/WORK/ilittle7-prd`（branch `ilittle7/prd`）；PRD：`prd/EarningAPP-V5.3/02-产品Spec.md`；Flutter 3.50.x（本机默认 3.47.9 不够，测试装了 `~/development/earningapp-tools/flutter-3.50.2`）。
- **2026-12-23 V5.3 video / me / onboarding 流水线（Orca APP 开发 Scheduler）**：
  - 先做缺口审计（不推倒重写）：`~/.orca/bots/scheduler/work/earningapp-v53/01-product-gap-audit.md`，P0=0 / P1=6（G-VID-01/02/03、G-ME-01/02、G-ONB-01）/ P2=8（含 D6 既定偏差）；UI 设计 `03-ui-design.md`、技术方案 M1–M4 `02-tech-design.md`、测试 `test-plan.md`。
  - 开发 M1–M4 在 `ilittle7/prd` 工作区（未 commit）：平台导出通道（Android MediaStore / iOS Photos addOnly）、AI twin 1+3 上传与 `TwinLifecycleBridge`、mock 账号持久化/重登恢复、终稿 `Video` 行与 Organic 提示、_showFixSheet 三态。`flutter analyze` 0 issue、`flutter test` 487 passed。
  - CR 打回两处：B1 twin 轮询死锁、B2 Android systemTemp；修后复审通过，进入双端回归（iOS 模拟器 iPhone 18 Pro Max `0C548743-6D84-4FF9-A2DD-22D4FC17E626`、Android Pixel 4 `98071FFAZ0027V`）。
  - 产出的 mock 契约缺口登记：`docs/missing-apis.md`（twin.*）。
- 约束：额外接口可留空 + mock；双端真机/模拟器验收；本轮不 commit/push。

## 2026-12-24 / 25 进展（V5.3 收尾 → V5.8 → V5.9 → feature/v1.2.0）

- **V5.3（ilittle7/prd）**：1:1 样式整改（D1–D10/D14 + 裁决 D4/D11，D12=Display P3 色管非代码、D15/D16 保留），commit `79a97fc`+`9d600d2`、D1 修复 `9c2382a`，合入 develop `58047d6`；用户 12-24 17:30 暂停测试后 12-25 起保持暂停。
- **V5.8**（`/Users/colna/WORK/develop` 与 `/Users/colna/WORK/feature-v1.2.0`）：Me/Settings/Showcase/My AI twin 对齐 V5.8（`be31faa`，12-24）；Videos 页先后改成 PRD UI（仅移除 Schedule tab）/ 注入 mock / 动画 spinner / live 接 `/my-videos`；`f8baf38`（109MB PRD V5.8 目录，推送约 20 分钟）。
- **earning-server public OpenAPI 7332a4f 同步（12-25）**：服务端新增 V5.8 全量契约（public 操作 57→66→135，40 个无 gateway 路由，仅契约未实现）→ 用户拍板基于 `origin/develop` 改 videos/me/onboarding，不切 Live；worktree `/Users/colna/WORK/contract-sync-7332a4f` 分支 `feat/openapi-7332a4f-sync`（4 commits，20 文件 +1377/-116；16 个新错误码 + TWIN_REVOKED；survey reportedRange 双向映射、twin 适配、wallet/work 模型容错）→ 用户「push 合并到 develop」：rebase 到 `7aba16c` 后合入 `origin/develop = 85ca867`。
- **live-vmo（V5.8 三块页面切 Live）**：用户方案 A 以 develop `36db114`（纯 API 层）为基线重落页面接线（`/Users/colna/WORK/live-vmo-36db114`，`7fecf23`→`b15b864`→`1eb10eb`），CR/测试通过后合入 `feature/v1.2.0` = `983168f`（GitLab git HTTP 被限流时用 API 建提交）。41 个契约端点：通 5 / 没通 36（gateway 405/404/无 handler）。
- **V5.9 Me**：`0fd1879`→`46a2ebd`→`c6ce29a`→`dcb5050`（14 文件 +1069/-136）落在 `origin/feature/v1.2.0`，全量 888 passed；**固定英文**（去语言切换、App 固定英文，PRD v2 只做 Android 真机回归）`0afb21a`，CR 通过。
- **12-25 19:00/19:07**：用户「把 EarningAPP 的任务都先暂停」→ 后改为「终止 EarningAPP 所有 bot 的任务」——item 25/16 cancel，工作区/产物/证据原样保留（`origin/feature/v1.2.0 = dcb5050`），不再自动动作，等用户恢复指令。
- **工程坑**：
  - 必须用 Flutter 3.50.2（`~/development/earningapp-tools/flutter-3.50.2/bin/flutter`）；PATH 3.47.9 编不过 / `xml 7.2.0` 需 Dart 3.14。
  - 共享 worktree `/Users/colna/WORK/feature-v1.2.0` 曾被多个 bot 会话并发 checkout/stash/reset 搞乱（detached HEAD、stash 被吞、15 条假失败）→ 并发会话用隔离 worktree 构建/测试。
  - 同机装 dev (`dev.alder.falcon`) 与 localtest (`test.notification.app`) 两个 EarningAPP 时 SharedPreferences 隔离，强杀误启另一图标会被误判「登录态未持久化」；测试前卸载 dev。
  - `pubspec.lock` 会被 `flutter pub get` 改写镜像 URL，构建后 `git checkout -- pubspec.lock`。
  - iOS 构建前需临时移走 `~/.swiftpm/configuration/mirrors.json`（指向已删缓存），见 `flutter-ios-spm-offline-mirrors.md`。

## 2026-12-28 拉取新分支

- `earningapp-flutter` fetch 成功：新增 `origin/feat/fix-120`、`origin/feat/social-proxy-ws`；`origin/feature/v1.2.0` 推进 `03ff87e..8348fcd`（V6.0 PRD、social-proxy WS、TikTok WebView Post auth、AppsFlyer af_purchase 等 27 提交）。本地 `/Users/colna/WORK/feature-v1.2.0` ff 到 `8348fcd`；用 Flutter 3.50.2 构建 localtest release APK（97M）装 Pixel 4（`test.notification.app`），注意先备份/恢复原有未提交 `pubspec.lock` 修改与 docs 改动。
