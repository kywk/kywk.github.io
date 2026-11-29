---
title: 個人自訂設計：E-Ink 桌面排版、齒輪下拉選單與系統整合
description: 獨立說明 momoBOOK NoLauncher 的個人化客製細節，包含高對比 3x4 方格、右上角齒輪下拉字體調整選單、系統控制中心限制取捨與實機畫面展示
tags:
  - Android
  - momoBOOK
  - E-Ink
  - NoLauncher
  - UI-Customization
  - Jetpack-Compose
sidebar_position: 60
sidebar_label: 06 個人自訂：桌面、齒輪選單與字體調整
date_created: 2026-11-29T00:00:00.000Z
date_updated: 2026-11-29T10:02:00.000Z
---

# 個人自訂設計：E-Ink 桌面排版、齒輪下拉選單與系統整合

完成底層開放式改造與基礎套件安裝後（見 [[05 打造電子紙專屬桌面：客製化 NoLauncher 與常用工具]]），這篇獨立整理針對**個人使用習慣**對 `NoLauncher` 所做的介面客製化、圖示減法與操作流程設計，並附上實機截圖對照。

---

## 一、主畫面 3×4 電子紙排版與大字體調整

原版 `Saranomy/NoLauncher` 是深色背景、條列式小圖示清單，在 7 吋 300 DPI 電子紙上閱讀距離稍遠就會覺得字太細小、捲動也容易產生殘影。本次個人化版改採以下設計：

- **純白高對比主題（`Theme.kt`）**：背景使用純白（`Color.White`）、卡片使用淺灰底（`#F6F6F6`）與灰／黑細框線，並將 `AndroidManifest.xml` 冷啟動主題設為 `Theme.DeviceDefault.Light.NoActionBar`，狀態列與導覽列同步為白底深色圖示。
- **3 欄 × 4 列無動畫方格（`AppItem.kt`）**：
  - 關閉點擊水波紋（`indication = null`）與自由滑動（`userScrollEnabled = false`），改用底部「上一頁 / 頁碼 / 下一頁」分頁切換，消除拖曳殘影。
  - 預設 App 名稱字體最初放大至 `20 sp`，後來將系統全域 `font_scale` 調高至 `1.3` 後再收斂為 **`15 sp`**（行高 `1.22×`），搭配 `54.dp` 大圖示，雙行中文與英文混合名稱都能清晰不裁切。

![momoBOOK 客製化 NoLauncher 3x4 電子紙主畫面](./assets/nolauncher-home.png)

---

## 二、為何把字體調整與工具整合進「右上角齒輪下拉選單」？

### 1. 原廠系統「右上角下拉控制中心」的限制

原本考量將桌面字體切換做成 Android 標準快速設定磚塊（`TileService`），讓螢幕右上角下拉就能直接調整；但實際展開 momoBOOK 原廠快速設定並檢查 `/system_ext/priv-app/SystemUI/SystemUI.apk` 後確認：

![momoBOOK 原廠 SystemUI 右上角控制中心](./assets/system-control-center.png)

- 這塊面板是墨案客製寫死的控制中心（固定 8 顆按鈕：Wi-Fi、藍牙、全刷、清晰模式、旋轉、低耗電、加速、設定 ＋ 4 條滑桿：亮度、色溫、對比度、音量）。
- 它**不支援**原生 Android Quick Settings 的「編輯／新增第三方 Tile」功能；若要強行塞入新按鈕必須反編譯修改 `SystemUI.apk`，風險高且日後維護不易。

### 2. 改於 NoLauncher 右上角實作齒輪下拉選單

因此改把高頻率但不需要佔據桌面格位的控制項，全部集中到 `NoLauncher` 右上角齒輪（⚙）點擊後向下展開的 `DropdownMenu` 中（選單寬度加大至 `310.dp`，標題 `19 sp`、按鈕 `17–19 sp`、選單項目文字放大至 `20 sp` 以符合電子紙遠距閱讀清晰度）：

- **即時字體調整區（置於選單最上方）**：
  - 初期版本提供 `14`–`26 sp`（預設 `20 sp`）；後來配合全域系統 `font_scale` 調高至 `1.3`，將桌面字體區間同步收斂為 `11`–`22 sp`（`預設(15)`，快速鈕 `13` / `15` / `17` / `19`，`CURRENT_DEFAULTS_VER = 4`）。
  - 點擊後**無需重開機或關閉選單**，主畫面文字大小立即變化並寫入 `SharedPreferences`（`font_size_sp`）。
- **工具與系統設定整合入口**：
  - **開啟 Magisk**：直接啟動 `com.topjohnwu.magisk`。
  - **懸浮球開關**：直接啟動墨案懸浮球設定頁面（`com.moan.floatball`）切換開關或自訂手勢。
  - **momoBOOK 裝置設定**：直接啟動墨案原廠設定（`com.moan.setting`）。
  - **Android 系統設定**：呼叫標準 `Settings.ACTION_SETTINGS`。
  - **系統顯示與字體大小**：呼叫 `Settings.ACTION_DISPLAY_SETTINGS`，需要調整全域系統字體縮放比例時一鍵直達。
  - **顯示包含隱藏的 App**：需要臨時查看或還原被隱藏的系統／工具圖示時切換使用。

![NoLauncher 右上角齒輪下拉快速選單](./assets/nolauncher-dropdown.png)

---

## 三、桌面圖示減法與長按管理選單

### 1. 預設隱藏重複／維護類圖示

既然右上角齒輪下拉選單與系統控制中心都已經有設定入口，主畫面格位就應該只留給日常會點開的閱讀器與工具：
- 在 `NoLauncher.kt` 中透過版本化初始化旗標（`KEY_DEFAULTS_VER`）遷移預設隱藏清單（不覆蓋後續使用者手動取消隱藏的偏好）：
  - `com.android.settings`（Android 系統設定）
  - `com.moan.setting`（momoBOOK 裝置設定）
  - `com.android.traceur`（`userdebug` 模式出現的系統追蹤）
  - `com.topjohnwu.magisk`（Magisk）
  - `com.moan.floatball`（懸浮球）
- 如上圖所示，目前首頁只乾淨呈現 `EinkBro`、`Google Play 商店`、`momoBOOK Reader`、`質感檔案` 共 4 個圖示。

### 2. 長按四合一管理選單（避免誤觸解除安裝）

原版 `NoLauncher` 長按 App 會直接進入系統解除安裝確認畫面，相當容易誤觸。客製版改為跳出電子紙白底管理視窗，包含四個動作：
- **置頂到前排（★）**：將常用書城或閱讀 App 固定排在最前面（例如 Kobo、博客來、HyRead）。
- **從首頁隱藏**：隱藏不常用但不需刪除的工具（如原廠 `momoBOOK Reader`）。
- **應用程式資訊**：快速跳轉 Android App 權限與快取管理頁面。
- **解除安裝**：確認需要移除時再由此進入。

![長按 App 圖示跳出的管理選單](./assets/nolauncher-longpress.png)

---

## 四、個人客製原始碼位置

所有針對 `NoLauncher` 的改寫原始碼與編譯產物皆保留於本機工作目錄，後續若想調整欄數、圖示尺寸或新增快捷按鈕，可直接修改後以 `./gradlew assembleRelease && adb install -r app/build/outputs/apk/release/app-release.apk`（並視需要執行 `cmd package compile -m speed -f com.saranomy.nolauncher`）更新：

- `launcher/NoLauncher/app/src/main/java/com/saranomy/nolauncher/NoLauncher.kt`
- `launcher/NoLauncher/app/src/main/java/com/saranomy/nolauncher/AppItem.kt`
- `launcher/NoLauncher/app/src/main/java/com/saranomy/nolauncher/Theme.kt`
- `launcher/NoLauncher/app/src/main/AndroidManifest.xml`
