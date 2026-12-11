---
title: Stitch Agent
description: Stitch Agent（Stitch Design Agent）是 Stitch 網頁版的設計 agent，邊做邊把畫面串流到畫布上。
appliesTo: Stitch 網頁版（2026-12-11）
caveat: 2026-12-11 的模式選單只有 Stitch Agent、Speed、Balanced 三個選項，和「設計模式」頁的四種模式不同。
lastVerified: 2026-12-11
sources:
  - title: Stitch 網頁版（2026-12-11 讀取）
    url: https://stitch.google.com/
  - title: Google Blog：We’re introducing new ways to design in real time with Stitch（2026-05-19）
    url: https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-updates/
  - title: "@google/stitch 0.14.0：stitch Skill（SKILL.md）"
    url: https://unpkg.com/@google/stitch@0.14.0/skills/design/stitch/SKILL.md
---

## 名稱與發表

Stitch Agent 在 2026-05-19 的 Google I/O 發表，同日開放全球使用者。2026-12-11 的介面上有兩個名稱：首頁的模式選單寫 `Stitch Agent` 並標示 `NEW`，專案裡的說明卡寫 `Stitch Design Agent`。在終端機裡，Stitch CLI 0.14.0 的 Canvas 專案用 `stitch create message` 把訊息交給 Stitch agent（[CLI 快速上手](/cli/overview/)）。

## 選擇 Stitch Agent

在 Stitch 首頁的提示詞框裡，點開模式按鈕（按鈕上顯示目前的模式）。2026-12-11 的選項：

| 選項 | 說明 |
| --- | --- |
| `Stitch Agent` | 對話式的設計 agent |
| `Speed` | Gemini 3.5 Flash-Lite，速度優先，品質仍不錯 |
| `Balanced` | Gemini 3.8 Flash，在速度與高品質之間取平衡 |

模型名稱會隨 Stitch 更新而換，以上是 2026-12-11 選單上的寫法。

## 輸入方式

| 方式 | 介面上的位置 |
| --- | --- |
| 文字提示詞 | 首頁的提示詞框，或專案左側 agent 面板底部的輸入框（`What would you like to change or create?`） |
| 語音 | 輸入框右下角的 `Start Live Mode (Preview)`，目前是預覽功能 |
| 既有的程式碼或設計檔 | 迴紋針按鈕 `Upload Files` |

## 在專案裡和 agent 一起做

Stitch Agent 不會等整份設計完成才顯示結果：它一邊產生，一邊把畫面串流到畫布上，你可以在設計完成前看著它工作，隨時改方向。

| 介面 | 用途 |
| --- | --- |
| 左側 `Stitch Agent panel` | 對話紀錄、目前進行中的步驟；工作中可以按停止鈕 `Cancel` 中斷 |
| `Collapse Stitch panel` | 收起 agent 面板，把空間留給畫布 |
| 畫布右側工具列 | `Select`、`Pan`、`Text`、`Comment`（快捷鍵 `C`） |
| 設計系統卡片 | 專案裡的設計系統放在畫布上，包含顏色、字體、間距、圓角、元件，以及可以複製的 `DESIGN.md` |

## 匯出

選取一個或多個畫面，再按專案右上角的匯出鈕。沒有選取時，面板只提示按 `Ctrl+A` 全選。2026-12-11 的 `Export` 面板有四種格式：

| 格式 | 結果 |
| --- | --- |
| `AI Studio`（`PREVIEW`） | 開啟 Google AI Studio，並在背景下載 HTML 與圖片；可選 `App type`（預設 `React`）並寫一段說明，按 `Build with AI Studio` 送出。送到 AI Studio 的內容改受 AI Studio 的服務條款規範 |
| `Figma` | 匯出到 Figma |
| `.zip` | 下載壓縮檔 |
| `Code to Clipboard` | 把程式碼複製到剪貼簿 |

2026-05-19 的發表文章另外提到兩個去處：把畫面匯出到 Google Antigravity 接上後端邏輯，以及用 Netlify 直接發布到網路。2026-12-11 的 `Export` 面板沒有這兩個選項。
