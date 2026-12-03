---
title: cow-smart-close：不誤殺背景工作的智慧分頁與工作區樹
description: 介紹 Herdr App 智慧分頁列與左側工作區樹模組 cow-smart-close，透過 shell 提示字元整合判斷終端機是否閒置，避免誤關正在執行中的程式或 AI agent
tags:
  - Herdr
  - Papillon
  - cow-smart-close
  - Terminal
  - ADE
sidebar_position: 20
sidebar_label: 02 cow-smart-close
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-smart-close：不誤殺背景工作的智慧分頁與工作區樹

`cow-smart-close` 衍生自 Herdr App 內建的 `tabs` 與 `spaces` 模組，核心設計原則只有一句話：**關閉分頁永遠不應該意外殺掉正在執行的工作**。

它同時負責版面上的兩個區域：
1. **頂部分頁列（預設 role）**：只顯示目前所在 Space 尚未收起的分頁，支援滾輪切換、拖曳排序、`+` 新增分頁（緊接在分頁右側），以及 Windows/Linux 視窗控制按鈕。
2. **左側工作區樹（`role: "spaces"`）**：以樹狀結構顯示各台主機與 Space，點 Space 名稱切換工作區，點箭頭可展開/收合該 Space 的所有分頁（包含已收起的分頁），並顯示程式圖示與標題。

![頂部分頁列與窗格標題欄實機畫面](./assets/cow-smart-close-tabs-and-header.png)

![左側工作區樹展開各主機與 Space 的分頁清單](./assets/cow-smart-close-spaces.png)

---

## 一、核心機制：依終端機狀態決定「關閉」或「收起」

兩個介面共用同一套即時狀態檢查邏輯。除了在每次重繪或輪詢時讀取 pane 快照外，**在點擊關閉按鈕的當下會再次重新查詢該分頁**，確保兩次重繪之間才剛啟動的程序也能受到保護：

| 操作位置 | 所有 pane 皆為閒置 shell | 有 agent、前景程式、背景工作，或無法確認狀態 |
|---|---|---|
| **頂部分頁的 `×`** | 直接關閉分頁及其終端機 | **收起分頁**（從頂部分頁列隱藏，背景工作與終端機繼續執行） |
| **左側欄的垃圾桶** | 直接關閉分頁及其終端機 | 先跳出確認對話框，確認後才結束所有終端機並關閉 |

若要重新接回被收起的分頁，只要在左側工作區樹展開該 Space，點擊該分頁即可重新顯示並聚焦。此外，當操作對象是該 Space 的**最後一個分頁**時，由於 Herdr 會連帶關閉整個 Space，系統一律會先彈出確認提示。

---

## 二、Shell 提示字元整合（`herdr-prompt.sh`）

為了精確判斷終端機是否處於「閒置 shell」狀態（而非執行中或停在子程序），需要在執行 Space 的主機（本機或遠端 SSH 主機）的互動式 `zsh` 或 `Bash 4.4+` 啟動檔中載入 `herdr-prompt.sh`：

```sh
source /path/to/cow-smart-close/herdr-prompt.sh
```

* **隱私設計**：腳本只在每次回到提示字元時寫入「程序啟動時間戳記」，**絕不記錄指令內容**。
* **安全降級**：未載入整合腳本的舊 shell、遠端未更新的主機，或無法查詢程序狀態的終端機，都會一律視為「未知狀態」，點擊 `×` 時只會收起而不會強制關閉。

---

## 三、版面設定與側欄自適應

在 `layout.json` 中分別引入兩個 block：

```json
// 頂部分頁列（例如 42px 高的橫列）
{ "mod": "cow-smart-close" }

// 左側工作區樹
{ "mod": "cow-smart-close", "props": { "role": "spaces" } }
```

若版面中左側欄的節點 ID 不是預設的 `sidebar`，可透過 `props` 傳入 `"sidebar": "<node id>"`，讓模組在側欄被拖窄時能自動切換為精簡的窄軌（narrow rail）模式。

---

## 四、驗證與測試

```sh
node mods/cow-smart-close/check-cow-smart-close.cjs
node mods/cow-smart-close/check-cow-smart-close-render.cjs
herdr-app check mods/cow-smart-close
```

---

> 👉 **下一篇**：了解如何收合與固定窗格標題欄，請見 **[[03 cow-pane-header：可切換固定與滑過顯示的窗格標題欄]]**。
