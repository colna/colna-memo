---
title: Gradle 并发测试导致 XML 写入 Kryo Buffer underflow
date: 2026-12-23
tags: [troubleshooting, gradle, kotlin, test]
---

# Gradle 并发测试导致 XML 写入 Kryo Buffer underflow

## 现象

`./gradlew :test --offline --rerun-tasks` 报：

- `Execution failed for task ':test'`：`Could not write XML test results for <TestClass> to file .../build/test-results/test/TEST-<TestClass>.xml`
- 根因堆栈：`TestOutputStore$Reader.doRead` → `java.io.EOFException` → `KryoException: Buffer underflow`
- 部分已生成 XML 为空；`build/test-results/test/binary/` 结果损坏。

## 根因

同一工作树有另一个进程并行跑 Gradle `:cleanTest :test`（`ps aux | grep GradleWrapperMain` 可见），
两边共用 `build/test-results/test/` 和 `build/tmp/test/`，一方清理/覆盖另一方在写的二进制测试结果。

## 修法

1. `ps aux | grep -E "GradleWrapperMain|Gradle Test Executor"` 确认是否有并行构建；等它退出，不要 kill。
2. 单独重跑：`./gradlew :cleanTest :test --offline --no-build-cache --console=plain`。
3. 不要在多个会话/终端对同一 repo 并发执行 clean/rerun 类 Gradle 任务。

## 判定

若失败点仅在 `Could not write XML test results` / Kryo/EOF 且没有用例断言失败，先查并发进程，别当代码失败提缺陷。
