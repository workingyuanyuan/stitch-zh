---
title: Stitch Rapid
description: Stitch Rapid 是 Stitch 的實驗功能，幾秒內把一句描述變成可點擊的多畫面線框流程。
appliesTo: Stitch Rapid 實驗版（2026-12-11）
caveat: Rapid 的畫面不會保存：離開 Rapid 就不見了，要留下就先按 Send to Stitch 或下載。
lastVerified: 2026-12-11
sources:
  - title: Stitch Rapid（2026-12-11 讀取）
    url: https://stitch.google.com/rapid
  - title: Stitch 網頁版的 What's new（2026-12-11 讀取）
    url: https://stitch.google.com/
  - title: Google Blog：Gemini Decisions API（2026-11-11）
    url: https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/
---

## 概要

| 項目 | 內容 |
| --- | --- |
| 推出 | 2026-11-11，介面標示 `EXPERIMENT`（實驗功能） |
| 網址 | `https://stitch.google.com/rapid`，需要登入 Google 帳號；Stitch 首頁提示詞框下方也有 `Stitch Rapid` 卡片（`Try it`） |
| 產出 | 整個產品流程的線框畫面，可以直接點擊操作 |
| 修改 | 用點選或語音指出要改的地方，幾乎立即套用 |
| 背後的技術 | 產生線框畫面與套用修改都用 Gemini Decisions API |
| 下一步 | `Send to Stitch` 把畫面交給完整的 Stitch，由 [Stitch Agent](/learn/stitch-agent/) 做成高擬真設計 |

Rapid 的三個步驟寫在開始畫面上：`Describe` → `Point and edit` → `Send to Stitch`。

## 描述一個 App

在畫布上點一下，會跳出輸入框（`Wireframe prompt`），寫一句話描述 App、流程或單一畫面，按 Enter。輸入框下方有三個建議題目，`Shuffle suggestions` 可以換一組；麥克風按鈕 `Voice input` 改用說的。

```text
Bubble tea shop ordering app: menu, customize sweetness and ice, cart, pickup time
```

這句請 Rapid 做一個手搖飲店的點餐 App，內容包括菜單、甜度冰塊客製、購物車與取餐時間。2026-12-11 送出後不到 15 秒，畫布上出現六個畫面：`Menu`、`Pickup`、`Drink Details`、`Order`、`Payment`、`Favorites`，設計系統自動選了 `Zest`。

## 畫布操作

畫面底部的提示列寫著四種操作：

| 操作 | 作用 |
| --- | --- |
| 點一下（`Click`） | 叫出 AI 輸入框 |
| 點兩下（`Double click`） | 編輯點到的地方 |
| 拖曳（`Drag`） | 移動 |
| `Space` | 用語音下指令 |

## 工具列

| 按鈕 | 作用 |
| --- | --- |
| `Design system` | 選設計系統：`Auto`、`Wireframe`、`Breeze`、`Hearth`、`Slate`、`Zest`、`Onyx`、`Material Design 3`。產生畫面後，旁邊多一個選主色的按鈕 |
| `Color scheme` | 淺色與深色配色切換 |
| `More` | `Download`（`⇧D`）、`Copy as image`、`Download all`、`Start fresh`（`⇧R`）、`Delete screen`（`⌫`） |
| `Screens` / `Components` | 產生畫面後出現。`Components` 把畫面拆成元件分組檢視，例如 `Buttons`、`Inputs & Controls`、`Chips & Badges`、`Cards`、`List Rows`、`Headers & Navigation` |
| `Prototype` | 原型模式，像真的 App 一樣點過去；底部會顯示畫面之間有幾個連結 |
| `Show links` | 在畫布上顯示畫面之間的連結 |
| `Appearance`（右下角） | 外觀：`Light`、`System`、`Dark` |

左下角的 `Share feedback` 用來回報意見，右下角另有復原、重做與縮放比例。

## 交給 Stitch

按右上角的 `Send to Stitch`，先跳出確認：畫面會在 Stitch 畫布上產生成設計，而 Rapid 裡的這份工作離開實驗之後不會保存。按 `Confirm and send` 之後：

| 結果 | 內容 |
| --- | --- |
| 新專案 | Stitch 開啟一個新的專案，名稱依 App 內容自動命名 |
| agent 面板 | 第一則訊息附帶 `Built from Stitch Rapid (experiment)`，Stitch Agent 接著工作 |
| 設計系統 | Rapid 選的設計系統放上畫布，附顏色、字體、間距、圓角、元件與 `DESIGN.md` |
| 畫面 | Rapid 的每個畫面依原本的名稱與順序，逐一做成高擬真版本 |

不想交給 Stitch 時，用 `More` 裡的 `Download all` 把畫面下載下來。
