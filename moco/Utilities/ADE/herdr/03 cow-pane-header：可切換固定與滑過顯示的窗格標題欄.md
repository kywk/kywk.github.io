---
title: cow-pane-header：可切換固定與滑過顯示的窗格標題欄
description: 介紹從 cow-smart-close 拆出的獨立模組 cow-pane-header，支援「固定顯示」與「滑過才顯示」雙模式切換、一鍵拆出 pane 至新分頁與快捷鍵控制
tags:
  - Herdr
  - Papillon
  - cow-pane-header
  - Layout
  - ADE
sidebar_position: 30
sidebar_label: 03 cow-pane-header
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# cow-pane-header：可切換固定與滑過顯示的窗格標題欄

`cow-pane-header` 最初是 `cow-smart-close` 的一部分，後來為了職責分離而獨立拆出，衍生自 Herdr App 內建的 `pane` 模組。它解決了小螢幕筆電上窗格標題欄長期佔用垂直空間、但完全隱藏又不易查看目前目錄與分割窗格的兩難。

![頂部工具列圖釘按鈕與窗格標題欄控制項](./assets/cow-smart-close-tabs-and-header.png)

---

## 一、主要功能

1. **雙模式切換（Pin / Collapse）**：
   * **固定顯示（Pinned）**：所有窗格的標題欄持續顯示，方便隨時確認每個 pane 的 shell、工作目錄與標題。
   * **滑過顯示（Collapsed / Hover）**：平時隱藏標題欄以釋放終端機垂直空間，只有當滑鼠指標移入該 pane 時才浮現。
2. **完整操作按鈕 + 拆出新分頁**：
   * 保留原廠的向右分割（Split Right）、向下分割（Split Down）、放大（Zoom）與關閉（Close）。
   * 新增窗格標題欄右側的**圖釘切換鈕**。
   * 當同一個分頁內有 **2 個以上的 pane** 時，自動顯示「**Move pane to new tab**」按鈕，可一鍵將目前窗格獨立拆成新分頁。
3. **跨機不打架的狀態儲存**：切換後的顯示偏好由 Herdr 保存在各機本地的 `layouts/.state/<layout>.json` 中，不會修改受版控的 `layout.json`。

---

## 二、版面實作原理：雙 Block Stack 切換

因為 Herdr 是依據版面節點（block）的 `reveal` 屬性決定標題欄何時顯示，無法在單一 block 動態改寫 `reveal`，因此採用「**Stack 容器包兩份對稱 block**」的設計：一份設為 `reveal: "always"`，另一份設為 `reveal: "hover"`，再由 `cow-pane-header` 切換 stack 的 `active` 子節點。

```json
{
  "id": "main-stack",
  "type": "stack",
  "active": "main",
  "children": [
    {
      "id": "main",
      "type": "block",
      "content": {
        "tab": "active",
        "pane": {
          "header": {
            "content": { "mod": "cow-pane-header" },
            "reveal": "always",
            "height": 30,
            "position": "top"
          }
        }
      }
    },
    {
      "id": "main-hover",
      "type": "block",
      "content": {
        "tab": "active",
        "pane": {
          "header": {
            "content": { "mod": "cow-pane-header" },
            "reveal": "hover",
            "height": 30,
            "position": "top"
          }
        }
      }
    }
  ]
}
```

同時在頂部工具列放置切換與命令監聽用的 `toggle` block：

```json
{ "mod": "cow-pane-header", "props": { "role": "toggle" } }
```

> 💡 若版面中的節點名稱不同，可透過 `props` 傳入自訂的 `stack`、`always` 與 `hover` ID（預設分別為 `main-stack`、`main`、`main-hover`）。

---

## 三、快捷鍵與命令面板

`cow-pane-header` 註冊了命令 **`cow-pane-header.toggle`**（命令面板顯示為「Toggle pane header」），前提是版面中必須有 `role: "toggle"` 的 block 負責接聽此命令。搭配 `keys.json` 綁定（例如 `⌘⇧H`），即可在純鍵盤操作下瞬間切換窗格標題欄的顯示模式。

---

## 四、驗證與測試

```sh
node mods/cow-pane-header/check-cow-pane-header.cjs
herdr-app check mods/cow-pane-header
```

---

> 👉 **下一篇**：看看右側欄如何用筆記與 AI agent 無縫協作，請見 **[[04 cow-notes：支援雙擊智慧選取與跨裝置同步的側欄筆記]]**。
