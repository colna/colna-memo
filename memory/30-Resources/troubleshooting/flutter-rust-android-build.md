---
title: Flutter + Rust Android 构建与真机联调（Ember）
date: 2026-11-30
tags: [troubleshooting, flutter, rust, android, gradle, aigc]
---

# Flutter + Rust Android 构建与真机联调

## 1. Gradle 下载 Maven 依赖卡住 / TLS 握手失败

**现象**：`flutter build apk` 在 `assembleDebug` 卡 20+ 分钟无输出；Gradle daemon 日志最后停在 `ExecuteBuild`；最终报：

```
Could not GET https://repo.maven.apache.org/... 
> Remote host terminated the handshake
```

**根因**：macOS 系统代理（`scutil --proxy`，127.0.0.1:7897）被 Java/Gradle 使用，Maven Central 的 TLS 握手被代理打断；curl 走系统 keychain 却正常。

**修法**：在 `android/settings.gradle.kts` 的 `pluginManagement.repositories` 和 `android/build.gradle.kts` 的 `allprojects.repositories` 前面加阿里云镜像：

```kotlin
maven { url = uri("https://maven.aliyun.com/repository/gradle-plugin") }
maven { url = uri("https://maven.aliyun.com/repository/google") }
maven { url = uri("https://maven.aliyun.com/repository/public") }
```

之后 150 秒出包（debug 150MB）。

## 2. Rust .so 打包与 16KB 页

```bash
export ANDROID_NDK_HOME=$HOME/Library/Android/sdk/ndk/28.2.13676358
export RUSTFLAGS="-C link-arg=-Wl,-z,max-page-size=16384"
cd core && cargo ndk -t arm64-v8a -o ../app/android/app/src/main/jniLibs build --release
```

`llvm-readelf -l libember_core.so | grep LOAD` 应看到 `0x4000` 对齐（Android 15/16 要求）。
APK 里检查：`unzip -l app-debug.apk | grep libember_core`。

## 3. 真机连本机 Agent 最快路径

```bash
adb reverse tcp:8080 tcp:8080
flutter build apk --debug --dart-define=AGENT_BASE_URL=http://127.0.0.1:8080
```

App 首次初始化时把该值写进 SQLite；之后可在「我的 → Agent 服务」改。
脱离 USB 时改成 Mac 局域网 IP（`ipconfig getifaddr en0`），并确认服务监听 0.0.0.0。

## 4. Flutter widget test 的划卡 overflow

默认测试视口 800×600 是横屏，卡片被压到 ~160×210，顶部 Row 会 overflow。测试里设手机尺寸：

```dart
tester.view.physicalSize = const Size(430, 932);
tester.view.devicePixelRatio = 1.0;
addTearDown(tester.view.reset);
```

## 5. 生图凭据

- AIGC Studio cookie 是 7 天 JWT；过期返回 `401 {"error":"未登录"}`，需重取 `aigc_session` 写入 `~/.aigc_studio_creds`。
- 旧 image2 网关（`api.muskapi.cc`）本地区域返回 `403 GROUP_NOT_ALLOWED`，不要反复重试。
