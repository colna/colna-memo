---
title: 安卓手机残留全局 http_proxy 导致「已连接但受限」
date: 2026-12-09
tags: troubleshooting, android, adb, proxy
---

# 安卓手机残留全局 http_proxy 导致「已连接但受限」

2026-12-09 复现（与 2026-10-27 同因）：Pixel 4（`98071FFAZ0027V` / flame）WiFi 图标带「!」，看起来连不上网。

## 症状与判别

- WiFi 已连、`ping 8.8.8.8` 0% 丢包、DNS 正常 → **链路本身没问题**。
- logcat `NetworkMonitor` 反复出现 `PROBE_HTTPS/HTTP ... Failed to connect to /127.0.0.1:8080` → `isPartialConnectivity`，系统把网络判为「受限」。

## 根因

真机代理链路（IG / WebView 自动化常用）留下的：

```
adb shell settings put global http_proxy 127.0.0.1:8080
adb reverse tcp:8080 tcp:8080
```

`adb reverse` 断开（拔线 / 重连 / 重启）后代理设置仍然留在 `settings` 里，指向本机一个没人监听的端口 → 所有走系统代理的流量失败。

## 排查

```bash
adb shell settings list global | grep -i proxy      # http_proxy=127.0.0.1:8080 即中招
adb shell nc 127.0.0.1 8080                        # Connection refused
adb reverse --list                                 # 空 = reverse 已断
```

## 修法

```bash
adb shell settings put global http_proxy :0
adb shell settings delete global global_http_proxy_host
adb shell settings delete global global_http_proxy_port
adb shell settings delete global global_http_proxy_exclusion_list
adb shell settings delete global global_proxy_pac_url
adb reverse --remove-all
```

再切换一次 WiFi（飞行模式开关更快）触发重校验：`PROBE_HTTP generate_204` 返回 204 → `VALIDATED`。

## 注意

- 国内 Google HTTPS 探测超时，修好后仍可能是 `PARTIAL_CONNECTIVITY`、图标仍带「!」，属预期，不代表断网。
- **用代理的脚本跑完要收尾清理**（`http_proxy :0` + `reverse --remove-all`），否则下次拔线就把手机变成「假断网」。
- 同类设置见 `instagram-device-script-test.md`（那里是设置代理的一侧）。
