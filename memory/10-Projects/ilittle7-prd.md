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
