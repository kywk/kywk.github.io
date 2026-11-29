---
title: 植入 Magisk v31.1 與解開系統封鎖
description: 在無法安裝 Magisk App 的封閉系統上，透過官方 boot_patch.sh 修補 boot_b.img、使用 overlay.d/bootstrap.rc 破除 userdebug 與 su 授權的雞生蛋問題，並修復 Magisk 環境不完整錯誤
tags:
  - Android
  - momoBOOK
  - Magisk
  - Root
  - resetprop
sidebar_position: 30
sidebar_label: 03 植入 Magisk 與解開系統封鎖
date_created: 2026-11-29T00:00:00.000Z
date_updated: 2026-11-29T00:00:00.000Z
---

# 植入 Magisk v31.1 與解開系統封鎖

拿到原廠 `boot_b.img` 後，遇到的下一個問題是「雞生蛋」：
- 要安裝 Magisk App 與其他 APK，必須把 `ro.build.type` 改成 `userdebug`。
- 要改 `ro.build.type`，需要 Root／Magisk；但就算 `magiskd` 跑起來，在沒有 Magisk App 授權以前，`/debug_ramdisk/su` 會對 `adb shell`（UID 2000）回傳 `Permission denied`。

本篇說明如何利用官方 **Magisk v31.1** 的腳本直接在實機修補 `boot_b.img`，並透過 Magisk `overlay.d` 一次解開所有限制。

---

## 第一階段：在實機執行官方 `boot_patch.sh`

從 [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk/releases) 下載官方 `Magisk-v31.1.apk`，解壓取出 `assets/` 與 `lib/arm64-v8a/` 內的原生二進位檔（去掉 `lib` 前綴與 `.so` 後綴），推到 momoBOOK 的 `/data/local/tmp/magisk_patch/`：

| 來源檔案（APK 內） | 目標檔名 | 說明 |
|---|---|---|
| `assets/boot_patch.sh` | `boot_patch.sh` | 官方開機映像修補腳本 |
| `assets/util_functions.sh` | `util_functions.sh` | 共用函式庫 |
| `lib/arm64-v8a/libmagiskboot.so` | `magiskboot` | `arm64` Boot Image 解包／重打包工具 |
| `lib/arm64-v8a/libmagiskinit.so` | `magiskinit` | 取代 `/init` 的 Magisk 引導程式 |
| `lib/arm64-v8a/libmagisk.so` | `magisk` | Magisk 主程式與 `resetprop` |
| `lib/arm64-v8a/libinit-ld.so` | `init-ld` | `LD_PRELOAD` 注入庫 |
| `lib/arm64-v8a/libbusybox.so` | `busybox` | 修補過程所需 BusyBox |

先在裝置端確認環境參數：
- `ro.crypto.state` 為 `unsupported` ➔ `KEEPFORCEENCRYPT=false`
- `/` 掛載於 `/dev/block/dm-5`（SAR）➔ `KEEPVERITY=true`
- `./magisk --preinit-device` 回傳 `cache` ➔ `PREINITDEVICE=cache`

接著直接在裝置端執行官方修補：

```sh
cd /data/local/tmp/magisk_patch
BOOTMODE=true KEEPVERITY=true KEEPFORCEENCRYPT=false PATCHVBMETAFLAG=true \
  sh ./boot_patch.sh ./boot_b.img
```

`magiskboot` 會保留原始 Kernel（`30,998,536` bytes）、Rockchip `second`（`12,946,432` bytes）與 `dtb`（`114,067` bytes），僅在 `ramdisk.cpio` 植入 Magisk 並自動重新計算 Header v2 SHA-1 校驗值（`e473a8e7510ed59c3df45afd952bdc65e4421faf`）。

---

## 第二階段：透過 `overlay.d/bootstrap.rc` 打破雞生蛋

第一次刷入純淨修補版 `boot_b.img` 開機後，確認 `magiskd`（`31.1:MAGISK:R`）已成功常駐於 Root，但正如預期，此時 `adb install` 仍被擋、`/debug_ramdisk/su` 對 UID 2000 回傳 `Permission denied`。

解法是在 `ramdisk.cpio` 的 `overlay.d/` 內注入一段最小化 `bootstrap.rc`（Magisk 的 `magiskinit` 會在開機早期自動將 `overlay.d/*.rc` 合併進 `init.rc`）：

```rc
on post-fs-data
    exec u:r:magisk:s0 0 0 -- /debug_ramdisk/magisk resetprop ro.build.type userdebug
    exec u:r:magisk:s0 0 0 -- /debug_ramdisk/magisk resetprop ro.launcher.package.name ""
    exec u:r:magisk:s0 0 0 -- /debug_ramdisk/magisk resetprop ro.launcher.class.name ""

on property:sys.boot_completed=1
    exec u:r:magisk:s0 0 0 -- /debug_ramdisk/magisk --sqlite "REPLACE INTO policies (uid,policy,until,logging,notification) VALUES (2000,2,0,1,0);"
```

這四行設計背後的時序考量：
1. **`on post-fs-data` 早於 `on zygote-start`**：確保 `ro.build.type=userdebug` 與清空 `ro.launcher.*` 在 Zygote／`system_server` 啟動之前生效，讓 `MoanFunApi.buildUserVersion()` 固定回傳 `false`。
2. **`on property:sys.boot_completed=1`**：確保 `/data/adb/magisk.db` 與 `/system/lib64/libsqlite.so` 都已就緒後，再透過 `magisk --sqlite` 將 `adb shell`（`uid=2000`）設為允許 Root（`policy=2`）。

使用 `magiskboot` 將 `bootstrap.rc` 打進映像檔：

```sh
cd /data/local/tmp/magisk_patch
./magiskboot unpack ./new-boot.img
./magiskboot cpio ramdisk.cpio "add 0644 overlay.d/bootstrap.rc bootstrap.rc"
./magiskboot repack ./new-boot.img ./boot_b_step2.img
```

---

## 寫入 `boot_b` 並雙重驗證

拉回 `boot_b_step2.img` 至電腦（SHA-256：`b8bd09068220ebe0815f8ca3b821b2469c5d5e15baa59a3510b508b3e7cbc49d`），進入 Maskrom 載入無限制 Loader 後寫入 `0x44000`，並立刻回讀整顆 96 MiB 核對 SHA-256：

```bash
rkdeveloptool wl 0x44000 magisk/boot_b_step2.img
rkdeveloptool rl 0x44000 196608 /tmp/rktest/verify_boot_b_step2.img
shasum -a 256 /tmp/rktest/verify_boot_b_step2.img
# 確認與 magisk/boot_b_step2.img 完全一致後才重開機
rkdeveloptool rd
```

重開機進系統後驗證結果：

```text
getprop ro.build.type            -> userdebug
getprop ro.launcher.package.name -> (empty)
/debug_ramdisk/su -c id          -> uid=0(root) gid=0(root) groups=0(root) context=u:r:magisk:s0
adb install Magisk-v31.1.apk     -> Success
```

---

## 排錯記錄：`Magisk environment incomplete, abort`

在開始掛載模組後，曾發現模組目錄與 `service.sh` 沒有在開機時執行。查看 `logcat` 後發現關鍵錯誤：

```text
I : * Initializing Magisk environment
E : * Magisk environment incomplete, abort
```

原因是我們是透過 `magiskboot` 離線修補映像檔，尚未從 Magisk App 觸發「修復執行環境」，導致 `/data/adb/magisk/` 目錄仍是空的。對照 `assets/app_functions.sh` 的 `env_check()` 函式後，從 APK 補齊完整環境檔並修正擁有者與 SELinux 標籤：

```sh
mkdir -p /data/adb/magisk
for f in busybox magiskboot magiskinit magiskpolicy magisk init-ld \
         util_functions.sh boot_patch.sh addon.d.sh module_installer.sh uninstaller.sh; do
    cp -f /data/local/tmp/magisk_patch/$f /data/adb/magisk/$f
done
chown -R 0:0 /data/adb/magisk
chmod -R 755 /data/adb/magisk
chcon -R u:object_r:system_file:s0 /data/adb/magisk
```

補齊後重開機，Magisk 隨即正常載入 `system.prop`、`service.sh` 與系統無損掛載模組。

> 👉 **下一步**：完成 Root 與模組環境後，接著進行 ZRAM、WebView 與 Google 服務配置：請見 **[[04 效能優化與開放生態：ZRAM、WebView 與精簡 GApps]]**。
