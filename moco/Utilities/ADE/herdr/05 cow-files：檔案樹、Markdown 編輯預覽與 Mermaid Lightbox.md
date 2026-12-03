---
title: cow-files：檔案樹、Markdown 編輯預覽與 Mermaid Lightbox
description: 介紹 papillon 原創的檔案瀏覽與編輯模組 cow-files，具備依副檔名配色的檔案樹、Git 狀態整合、Markdown 編輯預覽切換，以及整合 pele.js 的 Mermaid 圖表渲染與可拖曳縮放 Lightbox
tags:
  - Herdr
  - Papillon
  - cow-files
  - Markdown
  - Mermaid
sidebar_position: 50
sidebar_label: 05 cow-files
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-files：檔案樹、Markdown 編輯預覽與 Mermaid Lightbox

`cow-files` 是 `papillon` 中全新打造的檔案瀏覽與檢視模組，針對在 Herdr 側欄閱讀程式碼、技術文件與架構圖的需求做了大量強化，補足原廠檔案面板缺乏圖表渲染與快速編修的不足。

---

## 一、核心功能亮點

1. **高辨識度檔案樹與即時監聽**：
   * 依檔案類型與副檔名顯示專屬圖示與語意配色（例如目錄展開切換 `folder-open` / `folder`、`.ts`/`.js`/`.md`/`.json`/`.sh` 等），支援 `watchFolder` 自動追蹤目錄變動。
   * 內建效能保護上限（單一目錄最多掃描 `500` 項、總計 `5000` 項），避免誤開大型 `node_modules` 或 build 目錄導致介面卡頓。
2. **智慧 Git 狀態整合（動態退避輪詢）**：
   * 自動對目前工作目錄執行 `git status --porcelain=v1 -z`，在檔案樹標記異動狀態，且刻意加上 `--no-optional-locks -c core.fsmonitor=false` 避免干擾正在執行的 git 操作或背景 agent。
   * 內建動態退避機制：若該 repo 掃描耗時低於 500 ms 則保持即時；若大型 repo 掃描較久，會自動拉長冷卻間隔（最多 60 秒），且視窗處於非活躍狀態時暫停背景輪詢。
3. **語法高亮編輯器與 `Cmd/Ctrl+S` 存檔**：
   * 支援主流語言的語法高亮與行號顯示（`js`/`ts`/`jsx`/`tsx`/`yaml`/`toml`/`json`/`html`/`svelte`/`vue`/`markdown`/`bash` 等）。
   * 開啟檔案後可直接切換「檢視 / 編輯」，並支援直接使用 `Cmd+S`（macOS）或 `Ctrl+S`（Windows/Linux）快速存檔回本機或遠端主機。

---

## 二、Markdown 雙模切換與 `pele.js` Mermaid 算圖

閱讀技術文件或架構設計時，Markdown 檔案支援 **預覽（Preview）與原始碼編輯（Edit）一鍵切換**，並且特別整合了輕量純 JS 的 Mermaid 算圖引擎 **`pele.js`**：

1. **自動切分與主題適配（`mermaid.js`）**：
   * `splitMarkdownMermaid()` 會解析文件中的 ```` ```mermaid ```` 區塊，將一般 Markdown 段落與圖表拆開渲染。
   * `resolveCssVars()` 會自動將 SVG 內的 CSS 變數（`--pele-bg`、`--pele-fg`、`--pele-accent`、`--pele-series-1..8` 等）即時替換為目前 Herdr 主題色碼與字型，並將 inline `rx` 樣式提升為 SVG 屬性以相容 `resvg` 算圖，確保深色／淺色主題下圖表都清晰協調。
   * 算圖後的 SVG 會依「主題色鍵值 + 圖表內容雜湊」快取於 `data/cow-files/mermaid/<hash>.svg`，切換檔案時無須重複算圖。

2. **可拖曳、縮放的 Mermaid Lightbox（`role: "mermaid-lightbox"`）**：
   * 側欄寬度有限時，點擊預覽中的 Mermaid 圖表可透過 Herdr `openOverlay` 開啟全螢幕大圖 Lightbox。
   * 支援 **滑鼠左鍵拖曳平移（Pan）**、**滾輪平移**，以及 **`−` / `100%` / `+` 縮放控制（50% ～ 400%）**，方便檢視大型系統架構圖或循序圖的每個細節。

---

> 👉 **下一篇**：來看看如何讓一般 shell 指令也擁有類似 AI agent 的提醒機制，請見 **[[06 cow-shell-watch：非 Agent 前景指令的 Needs you 與 Done 提醒]]**。
