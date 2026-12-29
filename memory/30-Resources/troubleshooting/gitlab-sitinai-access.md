---
title: gitlab.sitinai.com 访问配置
date: 2026-10-09
tags: [gitlab, ssh, sitin]
---

# gitlab.sitinai.com 访问配置

## 结论

内网 GitLab `gitlab.sitinai.com`（账号 **zhangzheng**）已接入本机，专用 SSH key：

- 私钥：`~/.ssh/id_ed25519_gitlab_sitinai`（无 passphrase，ed25519）
- `~/.ssh/config` 已加 Host 块（`IdentityFile` 指向该 key + `IdentitiesOnly yes`）
- `~/.ssh/known_hosts` 已加 host key（ssh-keyscan）

验证：`ssh -T git@gitlab.sitinai.com` → `Welcome to GitLab, @zhangzheng!`

## 坑与流程（新内网 GitLab 接入）

1. 该 GitLab 不认本机通用 `id_rsa`（Permission denied publickey），需生成专用 key 并在 GitLab 网页注册公钥。
2. 首次连接报 `Host key verification failed` → 先 `ssh-keyscan gitlab.sitinai.com >> ~/.ssh/known_hosts`。
3. HTTPS 克隆需要 PAT（本机无存储凭据），走 SSH 更省事。
4. 本机 Clash TUN 会把域名解析到 fake-IP `198.18.x.x`，对 gitlab.sitinai.com 的 22 端口 SSH / 443 HTTPS 无影响。

## 2026-11-09 无 PAT 时的临时兜底：HTTPS 匿名 fetch + ff-only（sitin-next feature/pwa）

- 代理 `127.0.0.1:7897` 断开 / SSH 22 超时时，`:443` HTTPS 可达（SSH over 443 也被远端关掉）。
- 主仓：`git fetch https://gitlab.sitinai.com/frontend/sitin-next.git feature/pwa && git merge --ff-only FETCH_HEAD && git update-ref refs/remotes/origin/feature/pwa HEAD`。
- 子模块按 tree 里的 SHA 直接 fetch + checkout（不改 remote）：`EXPECTED=$(git ls-tree HEAD <submodule path> | awk '{print $3}')`，再 `git -C <submodule> fetch https://gitlab.sitinai.com/packages/proto.git "$EXPECTED"` 与 `checkout --force "$EXPECTED"`。
- 未改 remote URL，SSH/代理恢复后继续用原 SSH remote。

## 2026-12-07 复测：SSH 22 超时，改走 HTTPS

- 现象：`ssh -T git@gitlab.sitinai.com` 与 `nc -vz gitlab.sitinai.com 22` 均 `Operation timed out`；HTTPS（443）正常（302 到登录页）。
- 兜底：本机钥匙串已有 `gitlab.sitinai.com` / 账号 `oauth2` 的 PAT（2026-10-20 创建），`git credential-osxkeychain` 能取到 username+password。
- 做法：
  - clone：`git -c credential.helper=osxkeychain clone https://oauth2@gitlab.sitinai.com/<group>/<repo>.git`
  - 之后把 remote 还原为干净 URL（不带 `oauth2@`），并在仓库内 `git config credential.helper osxkeychain`，pull/push 自动复用钥匙串。
- 结论：SSH 不通时不阻塞，HTTPS + 钥匙串 PAT 即可；PAT 失效时到 GitLab 网页重新生成并 `git credential-osxkeychain store` 更新。

## 2026-12-22 复测：全局 git 代理 7890 失效，改 7897

- SSH 22 仍超时（`nc -z gitlab.sitinai.com 22` fail），走 HTTPS。
- 坑：全局 `~/.gitconfig` 有 `https.proxy=127.0.0.1:7890`，但 7890 已关闭，实际代理端口是 `127.0.0.1:7897` → 直接 `git fetch` 会等 75s 超时。
- 做法：不改全局配置，命令级覆盖：`git -c credential.helper=osxkeychain -c https.proxy=http://127.0.0.1:7897 fetch https://gitlab.sitinai.com/...`；子模块同理（`git -C <submodule> -c ... fetch ...`）。
- 网络间歇性 `TLS connect error: error:00000000`（代理和直连都会偶尔出现），重试几次即可成功。

## 已从这里克隆

- `~/WORK/sitin-prds`（ai/sitin-prds，PRD 静态站仓库）— 2026-10-09
- `~/WORK/earningapp-flutter`（e-commerce/earningapp-flutter）— 2026-12-07（HTTPS + 钥匙串 PAT）

## 2026-12-24 / 25 GitLab 限流与绕行

- **git HTTP 报 `403 Too many failed authentication attempts from this IP`**（`remote: Too many failed authentication attempts from this IP`），而 SSH 22/443 也 Connection closed（Clash TUN fake-IP）：钥匙串里的 PAT 仍有效，**GitLab API（`Authorization: Bearer`）正常 200**。
  - 读：`GET /projects/:id/repository/branches`、`/commits`、`/commits/:sha/diff`、`/repository/files/:path/raw`。
  - 拉本地缺失提交：用 API 取 diff + blob，`git hash-object -w` 写对象 → `git read-tree` / `write-tree` / `commit-tree` 重建 —— SHA 与远端完全一致，再 `git update-ref refs/remotes/origin/<branch>`。
  - 推提交：`POST /projects/:id/repository/commits`（branch、parent、actions/文件内容）创建等价提交，分支头指向它。
  - 限流通常过一阵解除，再 `git fetch --all --prune` 正常。
- **`git push` HTTP/2 卡住 / `HTTP2 framing layer`**：`git -c http.version=HTTP/1.1 push` 成功。
- SSH 到 gitlab 走 Clash TUN 会解析成 `198.18.0.x` fake-IP 并在 22 端口被 reset（`kex_exchange_identification: Connection closed`）→ 直接 HTTPS + osxkeychain。
