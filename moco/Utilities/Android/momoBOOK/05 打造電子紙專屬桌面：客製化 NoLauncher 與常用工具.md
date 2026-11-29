---
title: 打造電子紙專屬桌面：客製化 NoLauncher 與常用工具
description: 基於開源 Saranomy/NoLauncher 客製純白高對比 3x4 電子紙方格桌面、設為預設 Home、安裝常用工具 App，以及完整原廠還原方案
tags:
  - Android
  - momoBOOK
  - E-Ink
  - NoLauncher
  - Jetpack-Compose
sidebar_position: 50
sidebar_label: 05 客製化電子紙桌面與常用工具
date_created: 2026-11-29T00:00:00.000Z
date_updated: 2026-11-29T10:02:00.000Z
---

# 打造電子紙專屬桌面：客製化 NoLauncher 與常用工具

momoBOOK 改成開放式之後，原本的書城首頁顯然不適合用來管理多個閱讀 App；而 GitHub 上極輕量的開源桌面 [Saranomy/NoLauncher](https://github.com/Saranomy/NoLauncher) 原版是黑底白字、條列式小圖示，而且長按直接跳出解除安裝畫面，在 7 吋電子紙螢幕上體驗並不理想。

本篇記錄如何基於 `NoLauncher` 原始碼改造出適合電子紙的大圖示方格桌面，並整理已預裝的基礎工具與原廠還原方法。

---

## 客製化 E-Ink 3×4 NoLauncher 設計重點

我們將 `Saranomy/NoLauncher` 複製至本機後，針對 Jetpack Compose UI、系統行為與資源佔用做了以下調整：

1. **純白高對比電子紙主題（`Theme.kt`）**：改為純白背景、淺灰卡片與白底深色狀態列，並將 `AndroidManifest.xml` 冷啟動主題設為亮色主題以減少閃爍。
2. **3 欄 × 4 列無動畫方格（`AppItem.kt`）**：關閉水波紋與自由滑動，搭配底部上下頁切換按鈕，避免 E-Ink 拖曳殘影。
3. **廣播接收器與生命週期修正（`NoLauncher.kt` / `AndroidManifest.xml`）**：移除 `AndroidManifest.xml` 重複的靜態 `<receiver>`，僅保留動態註冊直到 `onDestroy()` 才註銷，並補上 `PACKAGE_CHANGED` / `PACKAGE_REPLACED` 監聽，確保背景安裝、更新或 `pm enable/disable` 時桌面能即時單次重載。
4. **降低 IPC、E-Ink 刷新與圖示記憶體（`NoLauncher.kt`）**：
   - 以單次 `queryIntentActivities(ACTION_MAIN + CATEGORY_LAUNCHER)` 取代每次 `onResume()` 掃描全機套件並雙重呼叫 `getLaunchIntentForPackage()`；`onResume()` 若無增減直接跳過重建，且不再閃爍讀取圈圈（避免 E-Ink 多兩次局部刷新）。
   - 改用 `lifecycleScope` 與 `withContext(Dispatchers.IO)`，圖示依顯示大小（`54.dp`）直接繪製而非保留原圖大尺寸 `ARGB_8888` bitmap，並在主執行緒同步更新及清理已移除套件的快取。

> 💡 **個人化排版、字體設定與齒輪下拉選單**：針對字體預設調整、右上角齒輪下拉選單、系統控制中心限制說明與實機截圖，請獨立參閱 **[[06 個人自訂設計：E-Ink 桌面排版、齒輪下拉選單與系統整合]]**。

---

## 本機編譯與設為預設桌面

透過 Android SDK `build-tools;34.0.0`（`compileSdk 34` / `Java 17`）以 **Release（R8 混淆縮減 + 資源壓縮 + `profileinstaller`）** 編譯並預先進行 AOT 編譯：

```bash
# 安裝建置工具（若尚未安裝）
sdkmanager --sdk_root="$HOME/Library/Android/sdk" "build-tools;34.0.0"

# 編譯 Release 版並安裝（使用 debug key 簽章以利直接覆蓋升級）
cd launcher/NoLauncher
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk

# 強制以 speed 模式 AOT 編譯，減少常駐記憶體與提升冷啟動速度
adb shell "su -c 'cmd package compile -m speed -f com.saranomy.nolauncher'"

# 設為系統預設 Home（搭配 bootstrap.rc 清空 ro.launcher.* 屬性）
adb shell cmd package set-home-activity com.saranomy.nolauncher/.NoLauncher
```

- **效能與記憶體實測**：改成 Release 版（APK 由 Debug 版約 15.2 MB 縮減為 **925 KB**）並經 `speed` AOT 編譯與程式瘦身後，`NoLauncher` 常駐記憶體 PSS 由原本 Debug 版的 **64.8 MB（64,841 KB）降至 38.5 MB（38,530 KB）**（降幅約 **41%**，其中 Java Heap 11.3 MB → 2.7 MB、Code PSS 22.1 MB → 8.5 MB）。
- 實測按下 `KEYCODE_HOME` 已可直接從 Google Play 商店或其他應用程式切回 `NoLauncher` 首頁。

---

## 已安裝基礎工具與書城擴充建議

完成改機後，目前裝置上已預裝並驗證的基礎套件如下：

| 套件 | 版本 | 用途說明 |
|---|---|---|
| **NoLauncher (E-Ink 客製版)** | `2.0` | 3×4 純白電子紙方格桌面 |
| **Magisk** | `v31.1` | Root 權限管理與模組控制 |
| **質感檔案 (Material Files)** | `v1.7.5` | 管理本機書籍檔案、外部 APK 與 OTG／網芳存取 |
| **EinkBro** | `v16.7.1` (`arm64-v8a`) | 專為電子紙設計的開源瀏覽器（底層使用已升級的 Chromium 153 WebView） |
| **Google Play 商店 / GMS / GSF** | MindTheGapps 11.0 精簡版 | 登入 Google 帳號後即可直接下載書城與閱讀 App |

### 建議使用與整理方式
- **登入 Play 商店下載書城**：可直接安裝 **Kobo Books、博客來電子書、HyRead、Pubu** 等常用書城；若有本地看書或漫畫需求，亦可安裝 **KOReader** 或 **Mihon**。
- **整理主畫面**：在 `NoLauncher` 首頁**長按**圖示，將常用的書城「置頂到前排」，或將不想留在桌面的 App（如原廠「momoBOOK Reader」或臨時工具）選擇「從首頁隱藏」（系統設定、Magisk 與懸浮球預設已收進右上角齒輪選單）。

---

## 原廠映像檔備份與還原方式

所有改機前的原廠分割區備份皆完整保存於工作目錄 `backups/`（雙重 SHA-256 校驗無誤）：
- `backups/boot_b.img`（原廠 B 槽開機映像）
- `backups/boot_a.img`（原廠 A 槽開機映像）
- `backups/vbmeta_b.img`、`backups/vbmeta_a.img`、`backups/dtbo_b.img`、`backups/misc.img`

若未來需要**完全恢復原廠狀態**：
1. **僅關閉模組效果**：進入 Magisk App 移除或停用 `momobook_open` 模組，重開機即可恢復無 ZRAM／原廠 WebView／無 GApps。
2. **完全還原原廠 `boot_b`**：透過 USB 2.0 Hub 讓裝置進入 Maskrom，載入 RAM-only Loader 後將原廠 `boot_b.img` 寫回 `0x44000`：
   ```bash
   adb reboot loader
   rkdeveloptool rd 3
   rkdeveloptool db loader/rk356x_loader_unrestricted.bin
   rkdeveloptool wl 0x44000 backups/boot_b.img
   rkdeveloptool rd
   ```
3. 最後再從「設定」→「系統重置」即可回到出廠狀態。
