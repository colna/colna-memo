---
title: Vela 本地集成测试读取旧服务和迁移
date: 2026-12-29
tags: [vela, rust, sqlx, troubleshooting]
---

# Vela 本地集成测试读取旧服务和迁移

- 现象：本地 `cargo build -p vela-server` 成功，`target/debug/vela-server` 启动后隔离库的 `_sqlx_migrations` 仍只到 17，代码里已经有 20。
- 原因：`crates/vela-server` 是库，`apps/server` 的 `vela-server-bin` 才生成该可执行文件。SQLx 把迁移嵌入构建产物，旧文件可以正常启动。
- 验证：`cargo build --locked -p vela-server-bin`，从空工作目录以明确的本地配置和隔离数据库启动，检查 `select max(version) from _sqlx_migrations`。克隆、试听及推流均走 `tts_cloud`，将 `VELA_QWEN_BASE_URL` 指向本地模拟服务，并隔离 `VELA_AICHAT_URL`、`VELA_PUSH_URL` 和上游凭据。

## 构建发布版和兼容回滚版

- 两份同名同版本 crate 各自来自不同源码快照，共用同一 `CARGO_TARGET_DIR` 时曾命中旧产物：第二次 `cargo build --release` 仅 0.32 秒，两个文件 SHA256 完全相同。两份源码分别用独立容器或独立 target 编译，再核对功能特征、迁移、哈希及实际 API 响应。
- `sqlx-core 0.8.6` 默认校验已应用的迁移是否存在于二进制。生产执行 v20 后，原 v19 二进制启动可能报 `VersionMissing`。本次可空列变更用旧业务代码带上 v20 编译兼容回滚版，隔离 PostgreSQL 依次运行新版、兼容回滚版、再次运行新版，确认旧音色和新写入的风格均保留。
