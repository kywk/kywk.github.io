---
title: t3-limits：多家 AI 額度狀態列與 AI-Quota 面板
description: 介紹深度客製自 herdr-t3-code 的 AI 額度監控模組 t3-limits，包含剩餘百分比語義、Antigravity agy CLI 與 OpenCode Console fallback 支援、Always fit 狀態列與可縮放 AI-Quota 面板
tags:
  - Herdr
  - Papillon
  - t3-limits
  - AI-Quota
  - Antigravity
  - OpenCode
sidebar_position: 80
sidebar_label: 08 t3-limits
date_created: 2026-12-03T22:15:00.000Z
date_updated: 2026-12-03T22:15:00.000Z
---

# t3-limits：多家 AI 額度狀態列與 AI-Quota 面板

`t3-limits` Fork 自 [dogebonker/herdr-t3-code](https://github.com/dogebonker/herdr-t3-code)（base commit `3708c5f`），是一個在 Herdr 狀態列與面板顯示多家 AI 服務剩餘額度的模組。在 `papillon` 中對它進行了大幅度的在地重構（採用 `policy=readers` 上游策略，只透過 `scripts/intake.sh` 收取上游各家 API reader/parser 修正，UI 與認證整合完全由本地主導）。

![底部狀態列右側的 t3-limits 常駐顯示各家 AI 剩餘百分比](./assets/t3-limits-status.png)

---

## 一、UI 設計與版面整合亮點

### 1. 雙放置模式（Status Bar / Sidebar）與 Owner 單一讀取機制
* 在 `kywk` 版面中，同時預留了底部 `status-row` 與左側欄頂端 `limits-sidebar` 兩個掛載點，由 `shared limits.placement` 二選一。切換時會先顯示目標端再隱藏另一端，避免重複佔用畫面。
* **Owner 單一讀取**：只有目前啟用形態的那份元件會實際發起網路查詢並將結果寫入 `shared limits.snapshot`；另一份只負責渲染快取，不重複打 API。當側欄無資料時會直接 resize 成 `0px`。
* **Always fit 狀態列**：在底部狀態列採用「各家圖示 + 剩餘 %」精簡排版（無進度條、無 reset 文字），並透過 `props: { bar: "limits" }` 量測 `limits-bar` 實際內容寬度後自動呼叫 `layout.resize` 貼合寬度，永遠保持開啟不留多餘空白。

### 2. 剩餘語義與 AI-Quota 合一面板
* **統一「剩餘語義」**：所有的數字、進度條與顏色閾值一律採用「**剩餘百分比（100 − 已用）**」，一眼就能判斷還剩多少額度。
* **可拖曳縮放卡片面板**：點擊狀態列即可開啟 AI-Quota 風格的合一面板，每家供應商一張子卡（包含圓環圖、方案徽章、refills 時間與逐個時間窗明細），標題列提供手動重讀與設定按鈕。卡片左緣與上緣支援拖曳縮放（`240–520 × 200–700`），且拖曳期間每 50 ms 取樣游標，尺寸改變才重繪以維持流暢度。
* **自帶高質感 SVG 與漸層繪製**：
  * 上游原本引用的 `icons/*.svg` 相對路徑無法解析導致圖示破圖；本地改採 Simple Icons（CC0）與手繪品牌圖示（OpenAI / Anthropic / Gemini / Cursor / Grok / OpenCode），路徑統一改為 `mods/t3-limits/…` 並走主題 tint 着色。
  * 進度條使用 `window.paint_path` 搭配 `Background.linear_gradient` 繪製 90° 漸層，並將 Codex 主色調整為 `#4cc38a`，避免深色主題下進度條與軌道糊在一起。

---

## 二、認證與供應商深度擴充（相對上游的分歧）

除了上游原有的讀取器外，`papillon` 針對日常使用的 CLI 與服務補充了兩大關鍵整合：

### 1. Antigravity（`agy` CLI）多重憑證與自動刷新
* 上游原本只讀取 `~/.gemini/antigravity-acp/acp_token.json`。
* 本地擴充支援讀取 macOS **Keychain**（`gemini` / `antigravity`、`go-keyring-base64` 格式）以及 `~/.gemini/antigravity-cli/antigravity-oauth-token` 的 access token。
* 當遇到 `401` 或 token 過期時，會自動執行一次 `agy models` 讓 CLI 完成刷新後再重讀；**refresh token 永遠不離開原存放處**，確保安全性。

### 2. OpenCode Console Fallback（本地原創擴充）
* 當 OpenCode Go key 缺失或全數回傳 `401/403` 時，自動改讀 `opencode.db` 中 `integration_id='opencode'` 的 `oauth device` 憑證（嚴格驗證 `server=https://opencode.ai/console` 且帶有 `orgID`）。
* Token 過期時會向 `{server}/auth/device/token` 進行 refresh，再查詢 `{server}/api/go/status`，將 `meters.fiveHour` / `week` / `month` 的 micro-cents 換算為剩餘百分比。若回傳 `401/403/404` 或 `access null` 則視為無訂閱，靜默隱藏而不報錯。

### 3. 方案徽章（Plan Badge）
僅在 API 實際回傳方案欄位時顯示徽章（Claude `subscription_type`、Codex `planType`、Grok `subscriptionTier`、Cursor `GetPlanInfo`）；Antigravity 與 OpenCode 端點未提供方案欄位時則保持簡潔不顯示。

---

## 三、測試與上游管理

`t3-limits` 包含完整的單元測試（涵蓋 Antigravity CLI 四個情境與 OpenCode Console 三個情境）：

```sh
node mods/t3-limits/check-limits.cjs
herdr-app check mods/t3-limits
```

若日後需要收取 `herdr-t3-code` 上游的 reader 修復，可透過 `papillon` 根目錄的 `scripts/intake.sh` 執行路徑重寫與 3-way patch 檢查，並只合入符合 `policy=readers` 的變更。

---

> 👉 **回到系列總覽**：[[01 Papillon Herdr Mods 總覽與 dotfiles 跨機同步機制]]
