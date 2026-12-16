---
title: Rust 错误处理小记
date: 2026-06-25
tags: rust, 编程
---

# Result 与 anyhow

在应用层用 anyhow 统一错误类型,库层用 thiserror 定义具体错误。
`?` 运算符会自动做 From 转换,配合 `context` 给错误加上下文。

# 生命周期

借用检查器在编译期保证没有悬垂引用,闭包捕获要注意 move 语义。

# cargo 卡在 `Updating crates.io index`（IPv6 / 网络慢）

- **现象**：`cargo build` 长时间停在 `Updating crates.io index` / `Updating git submodule`，`target/` 都没生成；`lsof -p <cargo pid>` 看到一条 `ESTABLISHED` 到 Fastly IPv6 的 443 连接但无进度。
- **处置**：本次调用临时切 RSProxy 稀疏索引（不改 `~/.cargo/config.toml`）：
  ```bash
  cargo --config 'source.crates-io.replace-with="rsproxy-sparse"' \
        --config 'source.rsproxy-sparse.registry="sparse+https://rsproxy.cn/index/"' \
        build --release
  ```
  （2026-12-16 实测：rsproxy 索引 70ms、crates 下载正常；卡了 20 分钟的索引步骤换源后 2m17s 完成编译。）
- **备注**：`zvec-rust` 这类带子模块的 git 依赖（约 855MB）首次 checkout 本身就慢，别和 crates 索引卡住混为一谈；看 `ps` 的 CPU time 与 `~/.cargo/git/checkouts` 增长判断是否在动。
