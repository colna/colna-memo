---
title: uv tool install 卡在 PyPI 下载（国内网络）
date: 2026-12-10
tags: [troubleshooting, python, uv, pypi, network]
---

# uv tool install 卡在 PyPI 下载

## 现象

`uv tool install --force "remove-ai-watermarks[video]"`：

- 前 2 分钟正常 `Resolved 21 packages`，开始 `Downloading ...` 后彻底不动；
- `ps` 看进程 `%CPU 0.0`、`RSS 10MB`，`lsof` 显示一条
  `-> 151.101.x.x:443 ESTABLISHED`（Fastly，PyPI 的 CDN），连接在但没数据；
- 因为没有 `--verbose`，输出被 `| tail` 缓冲，看起来像「没输出 = 还没开始」。

## 根因

PyPI 官方 CDN 到国内这条路径被限速/丢包，TCP 连上但传输停滞；uv 不会主动超时重试，
进程就那么挂着（实测挂 30 分钟以上，`~/.local/share/uv/tools/<name>/lib` 只有 12K）。

## 修法

换镜像，一次装完（同样 21 个包，10 秒）：

```bash
UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple \
  uv tool install --force "pkg[extra]"
```

只想改本机默认：`~/.config/uv/uv.toml` 写

```toml
[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true
```

其他可用：`https://mirrors.aliyun.com/pypi/simple`、`https://mirrors.ustc.edu.cn/pypi/simple`。

## 判别要点

- 不是依赖冲突（那样会 `Resolved` 阶段就报错），也不是编译慢（那样 `%CPU` 会很高）。
- `%CPU 0 + 长时间 ESTABLISHED` = 网络等数据。
- 先 `kill` 再换镜像；`--force` 会把半成品 venv 覆盖掉，不用手工清 `~/.local/share/uv/tools`。
- 镜像同步有延迟（本次 tuna 给的是 0.87.0，PyPI 已 0.88.0），功能差异不大时直接用镜像版即可。
