---
title: 效能優化與開放生態：ZRAM、WebView 與精簡 GApps
description: 以單一無損 Magisk 模組 momobook_open 為 momoBOOK 開啟 1.5GB LZ4 ZRAM、升級系統 WebView 至 Chromium 153，並無損掛載精簡版 MindTheGapps（Play 商店）
tags:
  - Android
  - momoBOOK
  - Magisk
  - ZRAM
  - WebView
  - GApps
sidebar_position: 40
sidebar_label: 04 效能優化與開放生態（ZRAM/WebView/GApps）
date_created: 2026-11-29T00:00:00.000Z
date_updated: 2026-11-29T00:00:00.000Z
---

# 效能優化與開放生態：ZRAM、WebView 與精簡 GApps

解開安裝限制後，如果直接裝 Google Play 與大型書城 App（如 Kobo Books），momoBOOK 原廠遺留的兩個限制會馬上浮現：
1. **2 GB RAM 且沒有 Swap**：執行大型閱讀 App 很容易因記憶體吃緊被背景殺掉。
2. **Chromium 83 系統 WebView 過舊**：導致新版書城內嵌網頁排版白畫面。

本篇將這兩項優化連同精簡版 Google 服務，全部整合成一個位於 `/data/adb/modules/momobook_open/` 的**無損 Magisk 模組**，不改動原廠 `/system`、`/product` 或 `/system_ext`。

---

## 模組目錄結構總覽

先確認實機掛載結構：`/system/product -> /product`、`/system/system_ext -> /system_ext`，因此 Magisk 模組內的 `system/product/` 與 `system/system_ext/` 會自動對應到系統對應路徑。

```text
/data/adb/modules/momobook_open/
├── module.prop
├── system.prop
├── service.sh
└── system/
    ├── product/
    │   ├── app/webview/
    │   │   ├── .replace                  # 隱藏原廠舊版 v83 的 oat/ 目錄
    │   │   └── webview.apk               # Cromite Chromium 153.0.8010.37
    │   ├── etc/
    │   │   ├── permissions/privapp-permissions-google-p.xml
    │   │   └── sysconfig/
    │   │       ├── google.xml
    │   │       ├── google_build.xml
    │   │       └── google-hiddenapi-package-whitelist.xml
    │   └── priv-app/
    │       ├── Phonesky/Phonesky.apk     # Google Play 商店
    │       └── PrebuiltGmsCore/PrebuiltGmsCore.apk
    └── system_ext/
        ├── etc/permissions/privapp-permissions-google-se.xml
        └── priv-app/
            ├── GoogleFeedback/GoogleFeedback.apk
            └── GoogleServicesFramework/GoogleServicesFramework.apk
```

---

## 1. 開啟 1.5 GB LZ4 ZRAM

確認 `/sys/block/zram0/comp_algorithm` 顯示 `lzo [lz4]`，代表核心預設支援效能較佳的 `lz4`。在 `/data/adb/modules/momobook_open/service.sh` 設定開機掛載 **1.5 GiB（`1610612736` bytes）** ZRAM：

```sh
#!/system/bin/sh
(
  sleep 2
  if [ -e /sys/block/zram0/disksize ] && ! /system/bin/grep -q zram0 /proc/swaps; then
      /system/bin/swapoff /dev/block/zram0 2>/dev/null
      echo 1 > /sys/block/zram0/reset
      echo lz4 > /sys/block/zram0/comp_algorithm
      echo 1610612736 > /sys/block/zram0/disksize
      /system/bin/mkswap /dev/block/zram0
      /system/bin/swapon -p 32767 /dev/block/zram0
  fi
  /system/bin/cat /proc/swaps > /cache/momobook_zram.log 2>&1
) &
```

### 實測踩坑記錄
第一版 `service.sh` 曾寫成 `swapon /dev/block/zram0 -p 32767` 且未指定 `/system/bin/` 絕對路徑，在 `adb shell` 手動測試正常，開機時卻未生效（`Swap: 0`）。改為背景延遲執行、指定 `/system/bin/mkswap` 與 `/system/bin/swapon -p 32767 /dev/block/zram0`（選項放在裝置路徑之前，同時相容 BusyBox 與 Toybox）後，每次重開機皆穩定生效：

```text
		total        used        free      shared     buffers
Mem:             1900        1479         421           6           3
Swap:            1535           0        1535
```

---

## 2. 系統 WebView 升級至 Chromium 153

### 相容性檢查
先拉出 `/system/framework/framework-res.apk` 檢查其中的 `res/xml/config_webview_packages.xml`，確認其內容僅指定 `packageName = com.android.webview` 與 `availableByDefault`，**沒有設定簽章雜湊白名單**，因此可直接由 Magisk 替換為其他開源簽章的 WebView。

### 選用 Cromite `SystemWebView`
考量舊版 LineageOS GitHub 倉庫分支僅停在 Chromium 100，本次改採積極維護的開源專案 [uazo/cromite](https://github.com/uazo/cromite/releases) 最新發佈的 `arm64_SystemWebView.apk`：
- **套件名稱**：`com.android.webview`
- **版本**：`153.0.8010.37`（`versionCode=801003701`）
- **支援架構與 API**：`sdkVersion=29`（相容 Android 11 API 30），同時內含 `arm64-v8a` 與 `armeabi-v7a` 的 `libwebviewchromium.so`（皆為 `Stored` 0% 壓縮格式，可直接從 APK mmap 執行）。

> 💡 **`.replace` 的重要性**：原廠 `/product/app/webview/oat/` 底下存有 v83 編譯的 `.odex`/`.vdex` 快取。務必在模組的 `system/product/app/webview/` 目錄內放入一個空的 `.replace` 檔案，讓 Magisk 完整遮蔽原廠目錄，避免舊版 oat 快取干擾新版 WebView。

重開機後執行 `dumpsys webviewupdate` 確認切換成功：

```text
Current WebView Update Service state
  Current WebView package (name, version): (com.android.webview, 153.0.8010.37)
  Number of relros started: 2
  Number of relros finished: 2
  Preferred WebView package (name, version): (com.android.webview, 153.0.8010.37)
```

---

## 3. 掛載精簡版 MindTheGapps（Google Play 商店）

完整的 [MindTheGapps-11.0.0-arm64](https://github.com/MindTheGapps/11.0.0-arm64/releases) 壓縮包達 185 MB（解壓約 355 MB），內含語音助理（Velvet 164 MB）、SetupWizard、Android Auto、TalkBack 等對 2 GB RAM 電子紙閱讀器而言過度肥大的套件。

我們只從 `MindTheGapps-11.0.0-arm64-20230922_081122.zip` 抽出 **9 個核心檔案（合計約 120 MB）** 併入模組：
- `system/product/priv-app/Phonesky/Phonesky.apk`（Google Play 商店）
- `system/product/priv-app/PrebuiltGmsCore/PrebuiltGmsCore.apk`（Google Play 服務）
- `system/system_ext/priv-app/GoogleServicesFramework/GoogleServicesFramework.apk`（GSF）
- `system/system_ext/priv-app/GoogleFeedback/GoogleFeedback.apk`
- `system/product/etc/permissions/privapp-permissions-google-p.xml`
- `system/system_ext/etc/permissions/privapp-permissions-google-se.xml`
- `system/product/etc/sysconfig/google.xml`、`google_build.xml`、`google-hiddenapi-package-whitelist.xml`

---

## 權限與 SELinux 標籤收尾

模組內容檔案推齊後，務必統一設定權限與 SELinux 標籤，否則 `PackageManager` 或 `WebViewUpdateService` 可能因 `shell_data_file` 標籤而無法讀取：

```sh
MOD=/data/adb/modules/momobook_open
chown -R 0:0 "$MOD"
find "$MOD" -type d -exec chmod 755 {} +
find "$MOD" -type f -exec chmod 644 {} +
chmod 755 "$MOD/service.sh"
chcon -R u:object_r:system_file:s0 "$MOD"
```

重開機後執行 `pm list packages | grep -E 'vending|gms|gsf'` 確認三項 Google 核心服務全數註冊成功，且執行 `am start -n com.android.vending/.AssetBrowserActivity` 可順利開啟 Play 商店頁面。

> 👉 **下一步**：最後來打造適合 7 吋電子紙閱讀器的主畫面，請見 **[[05 打造電子紙專屬桌面：客製化 NoLauncher 與常用工具]]**。
