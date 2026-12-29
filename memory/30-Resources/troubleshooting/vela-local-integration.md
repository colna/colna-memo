---
title: Vela 本地集成测试读取旧服务和迁移
date: 2026-12-29
tags: [vela, rust, sqlx, troubleshooting]
---

# Vela 本地集成测试读取旧服务和迁移

- 现象：本地 `cargo build -p vela-server` 成功，`target/debug/vela-server` 启动后隔离库的 `_sqlx_migrations` 仍只到 17，代码里已经有 20。
- 原因：`crates/vela-server` 是库，`apps/server` 的 `vela-server-bin` 才生成该可执行文件。SQLx 把迁移嵌入构建产物，旧文件可以正常启动。
- 验证：`cargo build --locked -p vela-server-bin`，从空工作目录以明确的本地配置和隔离数据库启动，检查 `select max(version) from _sqlx_migrations`。克隆、试听及推流均走 `tts_cloud`，将 `VELA_QWEN_BASE_URL` 指向本地模拟服务，并隔离 `VELA_AICHAT_URL`、`VELA_PUSH_URL` 和上游凭据。
