---
title: cow-shell-watch：非 Agent 前景指令的 Needs you 與 Done 提醒
description: 介紹原創模組 cow-shell-watch，如何以無外部依賴的 QuickJS 引擎監聽非 agent 前景 shell 指令，在卡住等候輸入或長時間執行結束時發出音效、Toast 與狀態列提醒
tags:
  - Herdr
  - Papillon
  - cow-shell-watch
  - QuickJS
  - Terminal
sidebar_position: 60
sidebar_label: 06 cow-shell-watch
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-shell-watch：非 Agent 前景指令的 Needs you 與 Done 提醒

Herdr 本身會對 AI agent 終端機提供 `needs you`（等待批准或回覆）與完成通知，但日常在終端機跑 `brew install`、`sudo`、`ssh`、編譯或部署腳本時，只要切去別的分頁或視窗，就常常忘記它正在卡在 `Password:` 或已經跑完。

`cow-shell-watch` 就是為了補足這塊缺口而設計的：**為一般前景 shell 指令提供與 agent 同等級的 `Needs you` 與 `Done` 提醒**，且完全使用 Herdr App 內建的 QuickJS 執行期（無任何外部 JS 依賴）。

---

## 一、兩大核心提醒機制

### 1. Needs you（等候使用者輸入）
* **觸發條件**：非 agent、非全螢幕 TUI（例如排除 `nvim`、`less`、`htop`、`tmux`）的前景指令，在**未聚焦的 pane 或背景視窗**執行超過約 **2.5 秒**後，若可視畫面停留在常見互動提問模式超過 **2 秒**即觸發：
  * `[y/n]` / `(y/N)` 等確認提示
  * `Password:` / `passphrase`
  * `Press RETURN/ENTER...`
  * `Are you sure you want to continue connecting...?` 等 SSH / CLI 提問
* **提醒方式**：播放 `blocked` 音效、彈出可點擊直接跳轉該終端機的 Toast，並在狀態列顯示 `N needs you`。

### 2. Done（背景長時間執行完成）
* **觸發條件**：執行滿 **5 秒以上**的非互動指令，在未聚焦或背景視窗下執行完畢並回到 shell 提示字元時觸發（短於 5 秒的日常快速指令不會吵人）。
* **提醒方式**：播放 `done` 音效、發出 Toast，並在狀態列顯示 `N done`。

---

## 二、狀態列互動與自動清除

* **零空間浪費**：沒有任何提醒時，狀態列元件寬度佔用 `0 px`，完全不佔版面。
* **自動清除**：只要將焦點切回該終端機 pane，對應的 `needs you` / `done` 提醒會自動清除。
* **狀態列膠囊操作**：出現提醒時，點擊狀態列膠囊可展開清單查看每個 pane 的狀態、點擊跳轉、切換靜音或一鍵清除 `done` 項目。

---

## 三、與 `cow-workspace-status` 的整合作法

`cow-shell-watch` 最初作為獨立模組開發，後來其核心偵測邏輯（`detector.js`）也已經直接整合進 **[[07 cow-workspace-status：整合 Shell 監聽的增強版底部狀態列]]**。

* 如果你的版面使用原廠 `workspace-status`，可以獨立掛上 `cow-shell-watch` 獲得前景指令提醒。
* 如果使用 `kywk` 版面或已採用 `cow-workspace-status`，則不需要重複掛載 `cow-shell-watch`，直接由單一狀態列統一呈現 Agent 與 Shell 的待處理項目。

---

> 👉 **下一篇**：看看整合後的增強版底部狀態列，請見 **[[07 cow-workspace-status：整合 Shell 監聽的增強版底部狀態列]]**。
