---
title: "阿里云轻量部署 onia（swas-open + Docker + Caddy）"
date: 2026-11-16
tags: aliyun, lightweight, swas-open, docker, caddy, onia, deploy
---

# 阿里云轻量部署 onia（swas-open + Docker + Caddy）

**场景**：阿里云轻量应用服务器（Debian 12，2C2G，40G ESSD，海外机房），不用 SSH 也能初始化；后续用 Docker Compose 跑 PostgreSQL + Rust 服务 + Caddy。

## 关键命令

### 1. 云助手执行命令（无需 SSH）

```bash
aliyun --profile <p> swas-open RunCommand \
  --RegionId ap-southeast-3 \
  --InstanceId d55838ebced4405fab1c8185fe4d1e0d \
  --Name bootstrap --Type RunShellScript --Timeout 900 \
  --CommandContent "$(cat bootstrap.sh)"

aliyun --profile <p> swas-open DescribeInvocationResult \
  --RegionId ap-southeast-3 \
  --InstanceId d55838ebced4405fab1c8185fe4d1e0d \
  --InvokeId <id>
```

输出字段 `Output` 是 base64，需要解码。

### 2. 本地交叉编译（Apple Silicon → linux/amd64）

- 构建镜像用 `rust:1.85-bookworm`，运行层 `debian:12-slim`（glibc 对齐）。
- 构建上下文排除 `target/`、`node_modules/`、`.git/`、`.env`、Flutter/前端目录，否则会大到不可用。
- `docker buildx build --platform linux/amd64 --pull=false -t onia-server:latest --load .`
- Docker Hub 元数据偶发 `EOF`：先 `docker pull --platform linux/amd64 <image>`，再构建时加 `--pull=false`。

### 3. 上传

```bash
docker save onia-server:latest | gzip -1 | ssh root@IP 'gunzip | docker load'
rsync -az --delete -e "ssh -i ~/.ssh/key" apps/admin/dist/ root@IP:/opt/onia/admin/
```

### 4. Compose 要点

- PG named volume + `pg_isready` healthcheck，server `depends_on: condition: service_healthy`。
- server `ulimits.nofile: 65535`。
- Caddy `:80` 先反代 `/v1/*`、`/health`，其余 `try_files {path} /index.html` 给 Umi SPA。
- 日志 `json-file` 限 10m × 3，40G 盘必做。
- `.env` 在服务器生成、`chmod 600`，不要进 git。

## 坑

- **workbench CLI 只支持 ECS**（`list ecs`，`exec --instance-id i-xxx`），轻量实例 ID 是 32 位 hex，用不了。轻量用 `aliyun swas-open ...`。
- **域名 NXDOMAIN ≠ NS 没配**：先问注册局。`dig @a0.asia.afilias-nst.info <domain> NS` 返回 NXDOMAIN 表示域名没注册成功；只有 NOERROR 但无 NS 才轮到改 NS。
- 2C2G 不要在服务器上 `cargo build`（慢 + 易 OOM）；本地 buildx 交叉编译 3 分钟内完成。
- Caddy WebSocket 无需额外配置，`reverse_proxy` 自动升级；可用 `curl -H 'Upgrade: websocket' ...` 看是否返回 101。

## SSH 间歇性 KEX 超时时的部署

2026-11-18 遇到：TCP 22 可连，但 SSH KEX 阶段频繁超时（约一半概率），短命令多试几次能过，大文件管道不可靠。

- 传镜像：先 `docker save | gzip -1 > /tmp/img.tar.gz`，用 macOS 自带 rsync 2.6.9 的 `rsync -az --partial --append --timeout=60 -e "ssh ..."` 循环重试；2.6.9 **不支持** `--append-verify`。
- 远端操作走 `aliyun --profile onia swas-open RunCommand`（不受 SSH 影响）：校验 sha256、`docker load`、改 `.env`、`docker compose up -d --force-recreate`；结果用 `DescribeInvocationResult` 取 base64 `Output` 解码。
- 确认镜像含新代码：`docker cp <容器>:/usr/local/bin/onia-server` 出来 `strings | grep` 新路由/配置字符串。

## 验证

```bash
curl -s http://IP/health                 # ok
curl -s -o /dev/null -w '%{http_code}' http://IP/
# WS 升级：返回 101 Switching Protocols
```

## 2026-12-09 从本机构建镜像时踩的坑（Vela 迁移）

1. **Docker Hub 拉不动，报 `dial tcp 162.125.1.8:443: i/o timeout`**：`162.125.1.8` 是 Dropbox 的地址，说明 DNS 被劫持到了黑 IP，不是 registry 真的慢。解决：换镜像源 `docker.m.daocloud.io/library/<image>`（本机、服务器都可用），拉完 `docker tag` 回原名。
2. **构建容器内 `cargo` 下载 crate 超时**（宿主换镜像源对 buildkit 容器无效，`--network host` 也没用）。解决：在 Dockerfile 里写 cargo 源替换到 `sparse+https://rsproxy.cn/index/`（实测 0.29s 响应），比 vendor 省事；`cargo vendor --offline` 会因为 index 缺 `js-sys` 之类失败。
3. **`rust:1.85-bookworm` 编译失败：`uuid@1.29.3 requires rustc 1.89.0`**。不想拉 1.5GB 的新 rust 镜像时，`cargo update -p uuid --precise 1.11.1` 即可（vela 只用 `Uuid::new_v4`，API 兼容）。
4. **`docker save` 传镜像前必须确认架构**：Mac 上直接 `docker pull redis:7-alpine` 拿到的是 arm64，传到 x86 服务器后容器报 `exec format error`。要先 `docker pull --platform linux/amd64`，或者在服务器上用镜像源重新拉。
5. **aichat-hindsight 官方 Dockerfile 构建不了**：它从 GitHub 下 async-profiler 与 OTel agent。轻量部署写精简版即可（`vela/deploy/aliyun/Dockerfile.aichat`，只 `FROM temurin:21-jre` + jar），本机没装的工具链也不用装。

6. **最终方案**：不降 `uuid`，直接用 `docker.m.daocloud.io/library/rust:1.94-bookworm`（2.73GB，需重试拉取，`short read: unexpected EOF` 很常见，循环 pull 3 次即可）。`debian:12-slim` 运行时镜像只 36.9MB。

## SSH 22 被中间设备阻断 → 加开 2222

2026-12-09 切流当天出现：`TCP 22 握手成功`，但 SSH 客户端在 KEX banner 前被 RST，`sshd` 侧日志是 `banner exchange: ... invalid format`（大量扫描器流量）。服务器本身正常（`ss` 显示 sshd 监听、`systemctl is-active ssh` = active）。

- **不要改 `MaxStartups`**：`MaxStartups 100:200:300` 在新版 OpenSSH 里直接 `Invalid MaxStartups spec`，sshd 起不来（会连带 22 端口全断，只能靠云助手救回）。
- 有效做法：`/etc/ssh/sshd_config.d/99-ops.conf` 写 `Port 22` + `Port 2222`，云防火墙放行 2222，然后 `sshd -t && systemctl restart ssh`。2222 端口不受该中间设备策略影响，可稳定 SSH/rsync。
- 全部 SSH 都不可用时，用 `aliyun swas-open RunCommand`（参数是 `--CommandContent`，没有 `--Command.1`；`RegionId` 必须是 `ap-southeast-3`，否则 `NotFoundInstance`），再用 `DescribeInvocationResult` 解 base64 取输出。
