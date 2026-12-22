---
title: 小米 MIUI/HyperOS adb install 被拒（INSTALL_FAILED_USER_RESTRICTED）+ Shizuku adb 启动
date: 2026-12-16
tags: troubleshooting, android, adb, miui, shizuku, xiaomi
---

# 小米 adb install 被拒 + Shizuku adb 启动

2026-12-16 在 Xiaomi 14 Ultra（`6bdc90d6` / `24031PN0DC` / `aurora`）装 NRFR Pro / Shizuku 时实测。

## 1. `adb install` 报 `INSTALL_FAILED_USER_RESTRICTED: Install canceled by user`

- USB 调试、USB 安装、USB 调试（安全设置）都开了也没用。
- 原因：MIUI 会弹 `AdbInstallActivity`「USB安装提示 → 正在通过USB安装此应用，是否继续？」**5 秒倒计时，不点自动拒绝**。
- 修法：后台跑 `adb install`，约 1.5s 后点「继续安装」：

```bash
adb -s <serial> install app.apk &
sleep 1.5 && adb -s <serial> shell input tap 415 2906     # 该机型按钮坐标
wait
```

- 装包前确认：`adb devices` 为空时先看 USB 配置是否只有充电；手机上开发者选项打开 USB 调试后才识别。

## 2. Shizuku 13.x 用 adb 启动

新版不再用 `/sdcard/Android/data/.../start.sh`；应用内「查看指令」给出的是直接执行 APK 的 native lib：

```bash
adb shell /data/app/~~<hash>==/moe.shizuku.privileged.api-<hash>==/lib/arm64/libshizuku.so
```

- 启动后 `shizuku_server` 进程出现，Shizuku 主页显示「正在运行 · 版本 13.x，adb」。
- **adb 启动的 Shizuku 重启手机后失效**，需重新 adb 启动或改用「无线调试启动」。
- 授权其他 App（如 NRFR Pro）：打开 App 点「立即授权」，日志见 `Shizuku 授权结果: 已同意`。

## 3. NRFR PRO 伪装/还原与 Shizuku 被卸载后的恢复（2026-12-18）

- **还原伪装**：NRFR PRO 点「还原」→ 日志 `NRFR PRO 还原成功 (4/4 层, iso=cn, ...)`，回读 SIM 1 = CN / China Unicom / 46001。SIM 2 是真实美国 T-Mobile（310240），不受影响。
- **Shizuku 被卸载后**（`pm list packages` 无 `moe.shizuku.privileged.api`，NRFR 显示「未检测到 Shizuku / Root 权限」）：
  1. `adb install` 本地 `shizuku.apk`（如 `/tmp/nrfr/shizuku.apk`，13.5）。
  2. `adb shell /data/app/~~<hash>==/moe.shizuku.privileged.api-<hash>==/lib/arm64/libshizuku.so` 启 server。
  3. 回 NRFR 点「启动服务」完成授权，界面恢复「Shizuku 提权通道正常」。
  4. 点「立即应用掩埋」→ 日志 `NRFR PRO 执行成功 (4/4 层, ..., score=5/6)`。
- 脚本/后续操作别擅自重装；先 `adb shell pm list packages | grep shizuku` 确认状态。

## 4. 掩埋美国 SIM（2026-12-19）

- 手机重启后 Shizuku 常掉：`adb install` 重装 `/tmp/nrfr/shizuku.apk`（首次 `AdbInstallActivity` 弹窗可能被取消，重试并点「继续安装」），再 `libshizuku.so` 启 server。
- NRFR PRO v2.5.1：启动时若有 v3.0.0（SIM Air）更新提示，跳过即可；目标从 Japan 改为 **美国 US / T-Mobile / 310260** → 「立即应用掩埋」→ 日志 `NRFR PRO 执行成功 (4/4 层, ..., score=5/6)`。
- 回读：`us / T-Mobile / 310260`。
- 手机横屏时按钮坐标会变，临时锁竖屏操作完再恢复自动旋转。

## 5. 还原时确认弹窗（2026-12-20）

- 点底部「还原」后可能弹 `还原 SIM 1 原始配置？` 二次确认框，需再点「确认还原」（竖屏 1440×3200 下 bounds `[721,1743][1273,1918]`，tap ≈ `997 1830`），否则不会执行。
- 成功日志：`NRFR PRO 还原成功 (4/4 层, iso=cn, 1070ms)`；`getprop gsm.sim.operator.*` 回读 `cn / 中国联通 / 46001`。

## 6. SIM Air v3.0.0（新版 NRFR Pro，包名不同）2026-12-21/22

- 来源 GitHub `ken-0819/SIM-Air` releases v3.0.0 → APK 489786 字节；`com.simair.app` v3.0.0 (37)、minSdk 26；**包名/签名不同，与旧版 `com.github.nrfr.pro` 并存、不迁移配置**。
- 安装同样遇 `INSTALL_FAILED_USER_RESTRICTED`（后台 `adb install -r` 后约 3s 点 MIUI「继续安装」；期间 adb 掉线可 `adb kill-server/start-server` 恢复）。
- 新包需重新授权 Shizuku（打开 SIM Air → 立即授权 → 始终允许）；启动后过更新日志「开始使用」。
- 掩埋美国：目标 US / T-Mobile / 310260 → 底部「立即应用掩埋」→ 日志 `掩埋成功: US · T-Mobile (310260) 完成 4/4 层 · SIM 隐蔽度 5/6`；`getprop` 回读 `us / T-Mobile / 310260`。弹窗「网络显示名未能更改：仍显示 中国联通」属基带广播，预期；点「我知道了」。
- 临时锁竖屏 `settings put system accelerometer_rotation 0` 后记得恢复 `1`。
