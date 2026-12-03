---
title: cow-notes：支援雙擊智慧選取與跨裝置同步的側欄筆記
description: 介紹改自 Sakwa 的 Herdr 筆記側欄模組 cow-notes，包含 Tab/Space/Local/Global 四層筆記、雙擊智慧選取與一鍵送給 agent，以及純 QuickJS 驅動的四種跨裝置同步方式
tags:
  - Herdr
  - Papillon
  - cow-notes
  - QuickJS
  - Markdown
sidebar_position: 40
sidebar_label: 04 cow-notes
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-notes：支援雙擊智慧選取與跨裝置同步的側欄筆記

`cow-notes` 是改自開源模組 [Sakwa](https://github.com/rgonek/Sakwa) 的 Herdr 筆記側欄，專為「一邊寫筆記／整理 prompt、一邊直接送進終端機或 agent」的工作流而設計。所有編輯與同步邏輯皆直接運行於 Herdr 內建的 QuickJS 環境，不依賴外部 Node.js 程序。

![Cow Notes 右側欄：支援 Tab、Space、Local 與 Global 四層分頁](./assets/cow-notes-panel.png)

---

## 一、四層筆記範圍與 Sakwa 無痛匯入

| 範圍 | 用途說明 |
|---|---|
| **Tab** | 綁定目前分頁的暫存筆記，適合記錄單一任務的指令與檢查點 |
| **Space** | 綁定目前工作區（專案）的筆記，切換分頁仍保留 |
| **Local** | 此台電腦上所有工作區共用的本機筆記。若過去曾使用過 Sakwa，首次開啟會**自動一次性匯入**原有的 Global、Tab、Space 筆記與修訂歷史（原檔保留不動） |
| **Global** | 跨裝置共用的全域筆記，可透過 **Global → ⋯ → Global sync settings** 指定同步目的地 |

---

## 二、單一全文編輯器、雙擊智慧選取與直傳 Agent

`cow-notes` 採用單一原生全文編輯器搭配 Markdown 語法上色，輸入即自動存檔，並針對終端機使用者做了兩項極實用的增強：

1. **滑鼠雙擊智慧選取**：
   * 若游標位於 `'...'`、`"`...`"`、`` `...` `` 或中文引號（`「...」`、`『...』` 等）內，雙擊會**自動選取最內層引號內的完整文字**，避免被空白或符號截斷。
   * 在引號外雙擊時，會盡量擷取完整語意單位（如 URL、檔案路徑、CLI flag、連字號詞或完整中文子句），並自動排除外圍括號與句末標點。
2. **段落分隔與一鍵送出**：
   * 獨立一行的 `---` 可作為段落分隔線（圍欄程式碼區塊內的 `---` 會原樣保留）。
   * 點擊任意段落或框選文字後，右側會浮動出現兩個按鈕：
     * **上方按鈕**：複製該段落（或框選內容）到剪貼簿。
     * **下方按鈕**：直接將內容送給目前 Tab 最近聚焦且仍在線的 AI agent（並自動送出 Enter）；若無法唯一確認目標，會跳出選單供選擇。
   * 需要一次送出完整規格或 prompt 時，可點擊右上角 **⋯ → Send full note**。

---

## 三、無 Node.js 依賴的 Global 跨裝置同步

Global 同步預設關閉，啟用後完全由 Herdr 內建的 QuickJS 引擎透過系統原生工具執行，因此在沒有安裝 Node.js 的機器上也能正常同步：

| 同步方式 | 實作方式與各機設定 |
|---|---|
| **iCloud Drive** | macOS 啟用 iCloud Drive 後直接選取 |
| **OneDrive** | Windows 登入 OneDrive 後直接選取 |
| **Dropbox** | 選擇對應到同一份雲端目錄的本機 **Dropbox 資料夾**（適合 macOS + Windows 跨平台） |
| **GitHub Gist** | 需搭配 Git（Windows 使用 Git for Windows）。輸入具寫入權限且至少已有一個檔案的 Gist ID，並在啟動 Herdr 的環境設定 `COW_NOTES_GIST_TOKEN` |

### 同步細節與衝突保護

* 資料夾模式會在選定位置建立 `CowNotes/revisions/`，由雲端桌面用戶端負責搬運檔案；**只同步 Global 的修訂**，離線編輯仍會先安全儲存在本機。
* 透過本機指紋快取，後續掃描只會在檔案新增、異動或缺少指紋時才重新讀取內容，大幅減少 I/O；同一目的地若同時觸發掃描還會共用結果。
* 若兩台裝置離線各自編輯後才同步，**兩個版本的修訂都會保留**不會互相覆蓋。
* 受 Herdr 文字 API 限制，資料夾模式單一 JSON 修訂上限為 1 MiB（超過時保留原檔並跳出提示）。

---

## 四、版面設定

將 `cow-notes` 放入右側面板的 stack 內即可：

```json
{ "mod": "cow-notes", "props": { "role": "sidebar" } }
```

---

> 👉 **下一篇**：來看看同樣位於右側欄、整合了 Mermaid 算圖與編輯功能的檔案瀏覽器，請見 **[[05 cow-files：檔案樹、Markdown 編輯預覽與 Mermaid Lightbox]]**。
