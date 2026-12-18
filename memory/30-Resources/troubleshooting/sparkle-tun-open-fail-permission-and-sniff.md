---
title: Sparkle 虚拟网卡 TUN 启动失败（setuid 权限重置 + 嗅探/目标覆盖关闭）
date: 2026-12-16
tags: troubleshooting, macos, sparkle, mihomo, tun, network
---

# Sparkle TUN 打不开

## 现象

- Sparkle 开关「虚拟网卡」后自动弹回关闭/报错。
- 日志 `~/Library/Application Support/sparkle/logs/YYYY-MM-DD.log`：
  `level=error msg="Start TUN listening error: configure tun interface: Connect: operation not permitted"`
- `ps` 看到 mihomo 以登录用户 `colna` 运行，API socket 是 `/tmp/sparkle-mihomo-api-noperm.sock`（非 root 降级 socket）。

## 根因 1：内核 setuid 权限丢失

macOS 上 Sparkle 不使用 root daemon 创建 TUN，而是依赖 `mihomo` 二进制的 setuid root：

- `/Applications/Sparkle.app/Contents/Resources/sidecar/mihomo`（以及 `mihomo-alpha`）应为 `root:admin` 且带 setuid：`-rwsr-sr-x`。
- App 更新/重装后权限会被重置成 `colna admin -rwxr-xr-x`，普通用户创建 utun 就会 `operation not permitted`。
- Sparkle 的判断依据是 `checkCorePermissionSync()` 检查 `ls -l` 权限串是否含 `s`；不含就用 `noperm` socket 并起 TUN 失败。

### 修法

用管理员权限恢复 setuid（等价于 Sparkle 设置页的「手动授予内核权限」）：

```bash
osascript -e 'do shell script "chown root:admin \"/Applications/Sparkle.app/Contents/Resources/sidecar/mihomo\" && chmod +sx \"/Applications/Sparkle.app/Contents/Resources/sidecar/mihomo\" && chown root:admin \"/Applications/Sparkle.app/Contents/Resources/sidecar/mihomo-alpha\" && chmod +sx \"/Applications/Sparkle.app/Contents/Resources/sidecar/mihomo-alpha\"" with administrator privileges'
```

随后重启 Sparkle 并重新打开 TUN（或改 `~/Library/Application Support/sparkle/mihomo.yaml` 的 `tun.enable: true` 后重启 App）。

## 根因 2：CorpLink DNS 污染 + sniff 配置关闭

修好权限后 TUN 能起，但 `curl --noproxy '*' https://www.google.com` 超时，日志虽然命中了 `DomainKeyword(google)`，但目标地址仍是污染 IP（如 `31.13.92.37`）。

- 本机 CorpLink 的 utun4 补充 DNS（`127.0.0.1`，order 101200）优先于 en0 的 DHCP DNS，系统解析被污染；TUN 收到的是普通用户直连的真实污染 IP。
- Sparkle 默认 `sniffer.enable: true`，但该机 `mihomo.yaml` 里是 `false`；并且 `override-destination` 默认 `false` 时，即使嗅探到 SNI，出站代理仍可能按污染 IP 建连（日志目标仍显示 IP）。

### 修法

`~/Library/Application Support/sparkle/mihomo.yaml`：

```yaml
sniffer:
  enable: true
  override-destination: true
  sniff:
    HTTP:
      ports: [80, 443]
      override-destination: true
```

重启 Sparkle。

## 验证

```bash
ps -axo pid,user,command | grep sidecar/mihomo          # 应为 root
stat -f '%Su %Sg %Sp %N' /Applications/Sparkle.app/Contents/Resources/sidecar/*
curl -s --unix-socket /tmp/sparkle-mihomo-api.sock http://localhost/configs | python3 -c 'import sys,json;d=json.load(sys.stdin);print(d["tun"])'
ifconfig utun5 | head -3                               # inet 198.18.0.1
curl -s --noproxy '*' -o /dev/null -w '%{http_code}\n' --max-time 10 https://www.google.com/generate_204
```

实测：google `204`、youtube `200`、baidu `200`；日志出现 `--> www.google.com:443 match DomainKeyword(google)`。

## 2026-12-17 补充：Clash Verge TUN 与飞连 CorpLink TUN 同时运行 → 「不连 VPN 用不了」

- 现象：电脑网络异常、Clash 服务连续 restart 11 次，日志刷 `TUN Error: Auto detect interface ... get empty name / failed`、`DIRECT ... interface not found`。
- 排查：`ifconfig utun*` / `route -n get default` / `scutil --dns` 发现两个隧道组件同时建 utun：Clash Verge（mihomo TUN，utun4 198.18.0.1/30）与飞连 CorpLink（系统扩展，utun4/5 全隧道）。Wi-Fi en0 正常，DNS 手动 114.114.114.114。
- 结论：两者 TUN 冲突或 Wi-Fi 瞬断导致 Clash TUN 起不来；断开飞连后路由恢复正常（国内站可访问，Google/ChatGPT 不通是因为 Clash 的 TUN/系统代理都关了，属预期）。飞连约 1.5 分钟后会自动重连。
- 长期注意：同一时刻只保留一个 TUN 型 VPN；要代理时检查 Clash Verge 的 TUN / 系统代理确实处于开启。
