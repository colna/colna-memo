---
title: Flutter iOS 构建卡在 SPM 解析（firebase-ios-sdk / dl.google.com 拉不动）
date: 2026-12-15
tags: troubleshooting, flutter, ios, spm, xcode, firebase, proxy
---

# Flutter iOS 构建卡在 SPM 解析

2026-12-15 EBoost 接入 FCM 后 `flutter build ios --simulator --debug` 卡在 SPM 解析：
Xcode 直接 `git clone https://github.com/firebase/firebase-ios-sdk` 超时；
git 全局 `https.proxy=127.0.0.1:7890` 未开，Clash 实际端口 7897 也慢；
`dl.google.com` 二进制包走系统代理只有 ~19KB/s → request timed out。

## 绕过一：本地 file:// mirror 替掉 GitHub clone

1. 用 `gh-proxy.com` 把 17 个依赖（firebase-ios-sdk 13.3.0、promises、GoogleAppMeasurement、
   GoogleDataTransport、nanopb、abseil、grpc binary、leveldb、ocmock、GCDWebServer、
   AppAuth / GTMAppAuth / GoogleSignIn / GoogleUtilities / gtm-session-fetcher / interop / app-check、
   google-ads-on-device-conversion 3.8.0）clone 到 `~/.cache/<proj>/spm-mirrors/`。
2. 写 `~/Library/org.swift.swiftpm/configuration/mirrors.json`：每个 `https://github.com/...` 映射到 `file:///...`
   （追加到现有条目，别覆盖掉已有 mirror）。

## 绕过二：预下载 dl.google.com 二进制 zip

```bash
curl --noproxy '*' -L -o ~/Library/Caches/org.swift.swiftpm/artifacts/<key> <url>   # 直连 ~4MB/s
```

- 9 个 zip（含 grpc.zip 143MB）；**缓存 key = URL 非字母数字字符替换成 `_`**，放
  `~/Library/Caches/org.swift.swiftpm/artifacts/`。
- 之后 `flutter build ios --simulator --debug` 正常（46.6s）。

## 复现前先查

- 本机 Clash 端口是 7897（配置 mixed-port），不是 git config 里写的 7890 → `curl -x http://127.0.0.1:7897` 测一下再改 proxy。
- `xcodebuild -resolvePackageDependencies` 可单独触发解析、看卡在哪个仓库。

## 2026-12-24 更新：磁盘清理后 mirrors.json 变「坏配置」

- 12-24 清理磁盘时删除了 `~/.cache/earning-boost/spm-mirrors/`，但 `~/.swiftpm/configuration/mirrors.json` 仍把 firebase 等依赖映射到该目录 → `flutter build ios` / `xcodebuild` 解析 SPM 失败。
- 临时绕过：构建前把 `~/.swiftpm/configuration/mirrors.json` 移走（改走 GitHub 拉取，需网络可用），构建后原样放回。
- 如果长期保留本地 mirror，路径必须存在；删除缓存前先检查这个文件。
- **EarningAPP 本地 flutter 版本**：PATH 上的 flutter 3.47.9 与项目不兼容（缺 `ScrollCacheExtent` 编译错 / `xml 7.2.0` 需要 Dart 3.14）→ 一律用 `/Users/colna/development/earningapp-tools/flutter-3.50.2/bin/flutter`（`FLUTTER_BIN=... ./scripts/build.sh ...`）。
