---
title: Kotlin `catch (e: Exception)` 吞掉 CancellationException
date: 2026-12-23
tags: troubleshooting, kotlin, coroutines, android, aichat
---

# Kotlin `catch (e: Exception)` 会吞掉 `CancellationException`

2026-12-23 Code Reviewer 复审 aichat-hindsight `/api/generate` 时抓出的 major：

- `CancellationException` 继承自 `IllegalStateException`（属 `Exception`）。协程取消/断连/停机时，Ktor 路由 handler 里
  `catch (e: Exception)` 会接住它，然后误记 ERROR 日志、对已取消的协程 `respond`，破坏结构化并发。
- 修法：每个 `catch (e: Exception)` 前加 `catch (e: CancellationException) { throw e }`（`kotlinx.coroutines.CancellationException`）。
- 同日另一个问题：拼响应文本时 `response.textParts + response.plainTextParts` 两处都写入正文导致内容重复两遍 → 只取 `plainTextParts` 拼一次。
- 写测试要覆盖：取消路径、非有限 `temperature`（JSON 解码器会先以 400 拒绝 `1e999`，数值兜底是防御分支）、`module()` 级 503/401。
- Gradle 并行跑同一 build 目录会 XML 写入失败（Kryo Buffer underflow），见 `gradle-concurrent-test-xml-write-failure.md`。
