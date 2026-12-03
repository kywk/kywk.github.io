---
title: Papillon Herdr Mods 總覽與 dotfiles 跨機同步機制
description: 介紹個人 Herdr App mods monorepo（papillon）的架構設計、7 個核心 mod 分工，以及如何透過 dotfiles 的 sync-herdr.sh 實現跨機部署、設定合併與上游追蹤
tags:
  - Herdr
  - Papillon
  - dotfiles
  - QuickJS
  - ADE
sidebar_position: 10
sidebar_label: 01 總覽與跨機同步機制
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# Papillon Herdr Mods 總覽與 dotfiles 跨機同步機制

在使用 [Herdr](https://herdr.dev) 作為日常的 Agentic Development Environment（ADE）時，原廠內建了基礎的 `tabs`、`spaces`、`pane`、`workspace-status`、`files` 等模組；但隨著多主機開發（本機 Mac + 多台遠端 Linux/Mac）、多 agent 並行工作與高頻率筆記需求增加，原廠元件逐漸出現幾個痛點：誤關分頁會直接殺掉背景執行中的程式、窗格標題欄佔用空間無法收合、缺乏跨裝置筆記、Markdown 沒有內建 Mermaid 圖表預覽，以及一般前景指令卡在 `Password:` 或 `[y/n]` 時沒有提醒。

為了解決這些問題，我建立了 **[papillon（蝴蝶犬）](https://github.com/kywk/papillon)** monorepo，專門開發、測試並追蹤這組個人 Herdr mods，再透過 **dotfiles（`~/.files`）** 的同步腳本統一發佈到每台開發機。

![Herdr kywk 版面實機總覽，整合了左側工作區樹、頂部分頁列、窗格標題欄、右側筆記面板與底部狀態列](./assets/herdr-kywk-overview.png)

---

## 一、雙 Repo 分工架構：Papillon 與 Dotfiles

這套系統刻意將「**模組開發與上游追蹤**」和「**跨機部署狀態**」拆成兩個 repo，避免 dotfiles 塞滿繁瑣的 upstream merge 歷史：

```mermaid
flowchart LR
    UP["外部上游<br/>Sakwa / herdr-t3-code / Herdr 原廠"] -->|intake.sh 3-way patch| PAP["papillon (monorepo)<br/>mods/* 原始碼、測試、UPSTREAM.md"]
    PAP -->|同步最新可用版本 + 記錄 commit pin| DOT["dotfiles (~/.files/herdr/)<br/>mods/*、mods.manifest.json、layouts/、keys/"]
    DOT -->|sync-herdr.sh apply| LIVE["本機 ~/.config/herdr-app/<br/>實際運行的 Herdr 環境"]
    LIVE -->|sync-herdr.sh capture| DOT
```

* **`papillon`（開發與歷史）**：每個 `mods/<name>/` 都是獨立、self-contained 的模組根目錄，包含 `main.js`、`mod.json`、單元測試（`check-*.cjs`）與圖示。若該 mod 是從外部 fork 而來，還會附上 `UPSTREAM.md` 記錄上游 repo、base commit 與分歧清單。
* **`dotfiles/herdr/`（部署真相）**：只保存「待部署的最新狀態」，不負責 merge 上游。各機只要同步 dotfiles 並執行 `bin/sync-herdr.sh apply`，就能建出完全一致的 Herdr 工作環境。
* **`herdr/mods/kywk/`（版面專用黏著層）**：`papillon` 的每個 mod 都維持通用性、可獨立給其他人安裝；只有專屬於個人 `kywk` 版面的零碎功能（例如右側面板切換按鈕 `Files / Changes / Notes` 與側欄頁尾 Settings），才留在 dotfiles 本身的 `kywk` mod 中。

---

## 二、Papillon Mods 全覽

目前 `papillon/mods/` 共收錄 7 個模組，涵蓋分頁保護、窗格介面、側欄生產力工具、狀態監聽與 AI 額度監控：

| 編號 | Mod 名稱 | 型態 | 核心功能 |
|---|---|---|---|
| 02 | **[[02 cow-smart-close：不誤殺背景工作的智慧分頁與工作區樹]]** | vendored | 分 Space 顯示分頁列、左側可展開工作區樹，關閉分頁前先檢查 shell 是否閒置，有程式執行中則自動收起保留 |
| 03 | **[[03 cow-pane-header：可切換固定與滑過顯示的窗格標題欄]]** | vendored | 在「固定顯示」與「滑鼠移入才浮現」之間切換窗格標題欄，並支援一鍵將 pane 拆成新分頁 |
| 04 | **[[04 cow-notes：支援雙擊智慧選取與跨裝置同步的側欄筆記]]** | vendored | Tab / Space / Local / Global 四層 Markdown 筆記、雙擊智慧選取段落傳送給 agent，支援 iCloud / Dropbox / OneDrive / Gist 同步 |
| 05 | **[[05 cow-files：檔案樹、Markdown 編輯預覽與 Mermaid Lightbox]]** | original | 依檔名自動配色圖示的檔案樹、Markdown 預覽/編輯切換、`Cmd/Ctrl+S` 存檔，以及整合 `pele` 的 Mermaid 即時算圖與可拖曳縮放 Lightbox |
| 06 | **[[06 cow-shell-watch：非 Agent 前景指令的 Needs you 與 Done 提醒]]** | original | 針對 `brew`、`sudo`、`ssh` 等一般前景指令，在背景視窗等候輸入（`needs`）或長時間執行完成（`done`）時發出音效、Toast 與狀態列提醒 |
| 07 | **[[07 cow-workspace-status：整合 Shell 監聽的增強版底部狀態列]]** | vendored | 取代原廠 `workspace-status`，提供 agent `needs you` 單筆直跳 / 多筆展開清單，並整合 `cow-shell-watch` 偵測 |
| 08 | **[[08 t3-limits：多家 AI 額度狀態列與 AI-Quota 面板]]** | vendored | 狀態列常駐顯示各家 AI 剩餘額度百分比，點擊開啟 AI-Quota 卡片面板，支援 Antigravity CLI、OpenCode Console 與多帳號排序 |

---

## 三、Dotfiles 同步腳本：`bin/sync-herdr.sh`

為了讓 Mac 與 Linux 開發機都能快速建置相同的 Herdr 環境，dotfiles 提供了 `bin/sync-herdr.sh` 來管理 `~/.files/herdr/` 與 `~/.config/herdr-app/` 之間的雙向同步。

### 3.1 同步範圍與連結策略

並非所有 `~/.config/herdr-app/` 底下的檔案都適合用 symlink 或進版控，腳本依檔案性質採用三種不同策略：

| Repo 路徑 | 發佈目標 (`~/.config/herdr-app/`) | 同步方式 | 說明 |
|---|---|---|---|
| `mods/*/` | `mods/*/` | **複製（`rsync`）** | Herdr 安全機制不允許讀取指向 home 以外或特定邊界的 symlink 圖檔，因此 mod 目錄採 `rsync` 複製，並排除 `node_modules/`、`*.error`、`jsconfig.json`、`*.d.ts` |
| `keys.macos.json` / `keys.linux.json` | `keys.json` | **Symlink** | 依 OS 自動二選一連結 |
| `layouts/*.json`、`themes/*.json`、`fonts/*` | 同名路徑 | **逐檔 Symlink** | 跳過原廠保留檔名（如 `main`、`terminals`、`win98`），避免與 Herdr 啟動覆寫衝突 |
| `settings.base.json` + `settings.local.json` | `settings.json` | **JSON 合併產出** | 下節詳述 |
| `mods.manifest.json` | — | **僅版控** | 記錄各 mod 型態（`pristine` / `patched` / `local`）與上游 commit pin |

> ⚠️ **原廠與機密狀態不進版控**：`view.json`、`window.json`、`shared.json`、`data/`、`layouts/.state/`、登入態（`~/.claude`、`~/.codex`、Keychain 與額度快取）永遠保留在各機本地。

### 3.2 `settings.json` 兩層合併設計

字體大小與視窗縮放（`zoom`）會隨每台電腦的外接螢幕或解析度而不同，因此 `settings.json` 不是直接 symlink，而是由腳本動態合併產出：

1. **`settings.base.json`**（進版控）：放置跨機共用的基礎設定。
2. **`settings.local.json`**（gitignored，各機手寫）：僅覆寫該機器專屬的鍵值，例如 `{"zoom": 1.1, "font_size": 10.0}`。
3. 執行 `apply` 時，腳本將兩份 JSON 合併後寫入 `~/.config/herdr-app/settings.json`（local 覆蓋 base）。若你在 Herdr UI 中微調了字體，只要看 `status` 印出的 `DIFF(gen)` 差異，手抄回 `settings.local.json` 或 `base` 即可。

### 3.3 五個核心子指令

```sh
# 1. 檢查每一對檔案的狀態（OK(link) / OK(copy) / OK(gen) / DIFF / MISSING）
bash ~/.files/bin/sync-herdr.sh status

# 2. 將 repo 內的設定、layout、keys 與 mods 發佈到本機（init.sh 會自動呼叫）
bash ~/.files/bin/sync-herdr.sh apply

# 3. 對 repo 內的每個個人 mod 執行 herdr-app check 驗證語法與 API 相容性
bash ~/.files/bin/sync-herdr.sh check

# 4. 收回本機修改過或新建立的個人 mods / layouts / themes 到 repo（會先跑 check）
bash ~/.files/bin/sync-herdr.sh capture [--commit MSG]

# 5. 比對 mods.manifest.json 的 pin 與遠端 papillon HEAD 是否有新版本（唯讀）
bash ~/.files/bin/sync-herdr.sh outdated
```

### 3.4 `mods.manifest.json` 的三種 Mod 型態

`sync-herdr.sh` 透過 `herdr/mods.manifest.json` 區分每個 mod 的來源與維護方式：

* **`pristine`**：上游可直接套用時，dotfiles 不存程式碼，只記 `upstream`、`path` 與 `pin`，`apply` 時直接按 pin 抓取。
* **`patched`**：需要隨個人流程調整或整合（例如 `cow-smart-close`、`cow-notes`、`t3-limits` 等），dotfiles 保留實際部署的程式碼副本，並記錄來自 `kywk/papillon` 的 commit `pin` 供 `outdated` 檢查。
* **`local`**：無上游、僅存在於 dotfiles 的本機專用模組（如 `kywk`）。

---

## 四、開發與品質驗證（Papillon）

在 `papillon` 開發任何 mod 的修改後，必須先通過 `scripts/check-all.sh` 才能同步到 dotfiles：

```sh
bash scripts/check-all.sh
```

腳本會依序對每個 `mods/<name>/` 執行兩道檢查，並在結束後自動清理 `herdr-app check` 產生的 `jsconfig.json` 與 `*.d.ts`：
1. 執行該 mod 內所有的單元測試腳本（`check-*.cjs`）。
2. 若本機有安裝 `herdr-app`，執行 `herdr-app check mods/<name>` 驗證 QuickJS bundle 與 Herdr API 型別。

---

> 👉 **下一篇**：從分頁與工作區保護開始，請見 **[[02 cow-smart-close：不誤殺背景工作的智慧分頁與工作區樹]]**。
