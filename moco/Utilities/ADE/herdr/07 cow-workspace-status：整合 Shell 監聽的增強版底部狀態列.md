---
title: cow-workspace-status：整合 Shell 監聽的增強版底部狀態列
description: 介紹取代 Herdr 原廠 workspace-status 的增強版底部狀態列 cow-workspace-status，結合 Agent needs you 快速跳轉與 cow-shell-watch 非 Agent 前景指令監聽
tags:
  - Herdr
  - Papillon
  - cow-workspace-status
  - StatusBar
  - ADE
sidebar_position: 70
sidebar_label: 07 cow-workspace-status
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-workspace-status：整合 Shell 監聽的增強版底部狀態列

`cow-workspace-status` 衍生自 Herdr App 原廠內建的 `workspace-status`，並直接整合了 [[06 cow-shell-watch：非 Agent 前景指令的 Needs you 與 Done 提醒|cow-shell-watch]] 的偵測引擎，成為一個統一管理「目前工作區資訊 + Agent 待處理 + 一般 Shell 提醒」的底部狀態列。

![底部狀態列實機畫面：左側顯示目前主機、Git 分支與 Agent 數量，右側顯示紅色 1 needs you 跳轉膠囊](./assets/cow-status-bar.png)

---

## 一、核心增強功能

### 1. Agent `needs you` 快速跳轉（單筆直跳 / 多筆清單）
原廠狀態列僅單純顯示數量或基本操作，在多 Space、多主機同時執行 5～10 個 agent 時，往往還要切回左側欄尋找是哪個 agent 卡在授權確認。`cow-workspace-status` 改為依數量智慧切換行為：
* **僅 1 個 agent 處於 `blocked`**：點擊狀態列的 `· 1 needs you`，直接呼叫 `pane.focus` **瞬間切換到該終端機**（即使該終端機位於其他 Space 或遠端主機）。
* **2 個以上處於 `blocked`**：點擊後展開列表 Popover，列出所有等待中的 agent 與所屬位置，點選任一項目即可跳轉。

### 2. 整合 Shell Watch（非 Agent 前景指令提醒）
直接沿用 `detector.js` 在 QuickJS 內監聽未聚焦或背景視窗的一般前景指令：
* **互動提問偵測（`needs you`）**：例如 `brew`、`sudo`、`ssh` 卡在 `[y/n]`、`Password:` 等提示超過約 2 秒時，發出 `blocked` 音效與 Toast。
* **長時間執行完成（`done`）**：執行滿 5 秒以上的非互動指令完成並回到提示字元時，發出 `done` 音效與 Toast。
* **智慧點擊行為**：狀態列僅有 1 筆 `needs you` 且無 `done` 時點擊直接跳轉；其餘情況點擊展開清單 Popover，可分別跳轉、切換靜音或清除已完成項目。

---

## 二、效能保護設計

為了避免持續輪詢 terminal 輸出造成 CPU 或遠端 SSH（`hc read`）負擔，模組採用兩層過濾：
1. **優先讀取記憶體內 `panes()` 快照**：閒置中的 shell、已經由 Herdr 原生追蹤的 agent，以及全螢幕 TUI（`nvim`、`less`、`htop`、`tmux` 等）都會直接跳過，**完全不觸發 `hc read`**。
2. 只有偵測到「未聚焦且正在執行非 TUI 前景指令」的 pane，才會以小並發輪詢可視畫面內容。

---

## 三、本機測試與驗證

```sh
node --test mods/cow-workspace-status/check-shell-watch.cjs
herdr-app check mods/cow-workspace-status
```

---

> 👉 **下一篇**：了解狀態列最右側的 AI 額度監控模組，請見 **[[08 t3-limits：多家 AI 額度狀態列與 AI-Quota 面板]]**。
