---
title: CLI 快速上手
description: Stitch CLI（@google/stitch）在終端機或 coding agent 裡操作 Stitch Canvas 專案。
appliesTo: Stitch CLI（@google/stitch 0.14.0，2026-12-11）
caveat: 0.14.0 起新專案預設是 Canvas 專案，畫面改用 stitch create message 請 Stitch agent 設計；stitch generate screen 只用在舊專案。
lastVerified: 2026-12-11
sources:
  - title: Stitch Docs：Stitch CLI Quickstart
    url: https://stitch.google.com/docs/cli/overview/
  - title: "@google/stitch 0.14.0：CHANGELOG"
    url: https://unpkg.com/@google/stitch@0.14.0/CHANGELOG.md
  - title: "@google/stitch 0.14.0：stitch Skill（SKILL.md）"
    url: https://unpkg.com/@google/stitch@0.14.0/skills/design/stitch/SKILL.md
---

## 兩種用法

Stitch CLI 可以直接在終端機下指令，也可以裝上 `/stitch` Skill，讓 coding agent 代你操作。兩種方式都能在幾分鐘內建立 Stitch Canvas 專案、請 Stitch agent 設計與修改畫面、同步檔案與 `DESIGN.md`，並在 Canvas 上留言討論。

| 用法 | 適合 | 起點 |
| --- | --- | --- |
| 終端機指令 | 想自己掌握每一步 | `stitch create project`、`stitch create message` |
| `/stitch` Skill | 使用 Claude Code、Codex、Gemini CLI、Cursor、OpenCode、Antigravity 等 coding agent | `stitch agent-skills add --user` |

## 安裝

需要 Node.js 20 以上。用 npm 全域安裝 `@google/stitch`，再確認版本：

```bash
npm install -g @google/stitch
stitch --version
```

不想安裝時，可以用 `npx @google/stitch@latest` 直接執行最新版。

## 登入

`stitch login` 會開啟瀏覽器，用 Google OAuth 登入。登入一次，以下都通用：Stitch Canvas 專案、和 Stitch agent 的對話（`stitch create message`）、coding agent 留言時的署名，以及 Workspace 工作流程。

```bash
stitch login
```

| 環境 | 驗證方式 |
| --- | --- |
| 有瀏覽器的電腦 | `stitch login` |
| 無圖形介面的環境、CI（檔案、節點與留言的工作） | 設定環境變數 `STITCH_API_KEY` |
| 無圖形介面的環境、CI（檔案、節點與留言的工作） | 把 API key 存進全域設定（指令如下） |

```bash
stitch config set apiKey "your_api_key_here" --global
```

隨時可以用 `stitch status` 查看登入與 Canvas 的狀態；`stitch status --json` 的 `experiments.canvas` 顯示 Canvas 專案是否開啟。

## 把 `/stitch` Skill 裝進 coding agent

安裝 CLI 內附的 `/stitch` Skill，coding agent 就知道怎麼透過 CLI 操作 Stitch Canvas：

```bash
stitch agent-skills add --user
```

| 寫法 | 安裝位置 |
| --- | --- |
| `--user` | `~/.agents/skills/stitch` |
| `--user --target claude` | Claude 用戶端的 Skill 資料夾 |
| `--user --target antigravity` | Antigravity 的 Skill 資料夾 |
| `--user --target all` | 以上全部 |
| `--dir <path>` | 自訂資料夾，給其他 agent 使用 |

裝好後在 agent 的對話框輸入 `/stitch`，可以建立 Canvas 專案、設計畫面、同步 [`DESIGN.md`](/cli/design-systems/)，或處理 Canvas 上的留言：

```text
/stitch Create a new Stitch project called "Night Market Map" and design a mobile screen that lists food stalls by row number, with a search bar at the top.
```

這段要求 agent 建立名為 Night Market Map 的專案，並設計一個依攤位排號列出小吃攤、上方有搜尋列的手機畫面。

## 在終端機設計第一個 Canvas 畫面

0.14.0 起，Canvas 專案預設開啟。先建立 Stitch Canvas 專案，再把它固定到目前的資料夾。固定後，之後的指令不必每次加 `--project`。

```bash
stitch create project --title "Night Market Map"
stitch config set project <project-id>
```

接著傳一則訊息給 Stitch agent，請它設計畫面；`--wait` 會等到這一輪結束，再印出 agent 的回覆與改動的畫面：

```bash
stitch create message \
  "Design a desktop food stall directory for a Taipei night market on a deep navy background (#1B2340) with lantern-orange accents, showing stall cards with photos, row numbers, and opening hours" \
  --wait
```

這則訊息要一個台北夜市的桌機版攤位目錄：深藏青底色配燈籠橘強調色，卡片上有照片、攤位排號與營業時間。

| `stitch create message` 的選項 | 用途 |
| --- | --- |
| `--wait` | 等到 agent 這一輪結束（最多 300 秒），回傳回覆與改動的畫面 |
| `--wait-timeout <秒數>` | 搭配 `--wait`，最多等幾秒（1 到 300）；停止等待後，這一輪仍會繼續執行 |
| `--conversation <id>` | 指定對話；預設 `-`，沿用最近一個閒置的對話，沒有就開新的 |

完成後，在終端機查看產生的節點與檔案，或在瀏覽器開啟 Canvas 上的專案：

```bash
stitch find nodes
stitch find files
stitch open project
```

## Canvas 專案的四種資源

| 資源 | 指令 | 用途 |
| --- | --- | --- |
| 檔案 `file` | `find`、`get`、`save`、`batch-get`、`batch-save`、`copy` | 讀寫 HTML 畫面、`DESIGN.md` 與素材；用 `--etag` 避免覆蓋別人剛存的版本 |
| 節點 `node` | `find`、`get`、`add`、`set`、`remove`、`resize`、`url`、`open` | 把檔案放到 2D 的 Canvas 上並排列 |
| 留言 `comment` | `find`、`get`、`create`、`reply`、`resolve` | 讀取與回覆釘在 Canvas 上的留言串 |
| 對話 `conversation`、訊息 `message` | `conversation`：`find`、`get`、`create`、`delete`、`stop`；`message`：`find`、`create` | 傳提示詞給 Stitch agent，讀取它的回覆 |

用 `stitch login` 登入的 coding agent 留言時，署名會自動寫成 `Agent on behalf of <User>`。

## 舊的畫面專案

開啟 Canvas 時，`stitch generate screen`、`stitch edit screen` 與 `stitch generate variants` 是舊做法，只用在 Canvas 之前建立的畫面專案：

| 情況 | 做法 |
| --- | --- |
| 在既有的舊專案產生畫面 | `stitch generate screen --project <legacy-project-id>` |
| 想讓新專案也回到舊做法 | `stitch disable canvas` |
| 開啟 Canvas 時執行 `stitch generate screen --new-project` | 回傳 `VALIDATION_ERROR`，不會建立專案 |

## 其他 CLI 工作

| 想做的事 | 做法 |
| --- | --- |
| 產生畫面、試變化版本、一次改一處 | [產生與修改畫面](/cli/screens-and-variants/) |
| 上傳自己的圖、在第一個提示詞明確設定構圖、在 `localhost` 加上互動 | [和 coding agent 反覆修改](/cli/agent-bridge/) |
| 用 `/stitch` 或 `stitch save file DESIGN.md --file ./DESIGN.md` 讓 `DESIGN.md` 和 Canvas 專案保持同步 | [同步設計系統](/cli/design-systems/) |
| 擷取本機開發伺服器上的頁面，上傳到 Stitch Canvas | [擷取執行中的 App](/cli/capture-and-upload/) |
| 拿執行中的 App 和 `DESIGN.md` 比對 | [審查 App 介面](/cli/design-review/) |

## 用在既有的儲存庫

要讓 Stitch 分析整個程式碼庫、找出路由，並依產品目標提出 UI 原型，先在這台電腦上啟用一次 Workspace 功能：

```bash
stitch enable loop
```

| 主題 | 內容 |
| --- | --- |
| [連接儲存庫](/cli/workspaces-and-projects/) | 把程式碼庫配對到 Stitch Workspace，並連結 Canvas 專案 |
| [Loop 與背景資料](/cli/priorities-and-context/) | 設定長期的 UI 原型目標，附上產品規格 |
| [從程式碼庫產生原型](/cli/codebase-prototyping/) | 把程式碼庫的 UX insight 與解決方案規格變成 Stitch Canvas 畫面 |
| [CLI 指令參考](/cli/reference/commands/) | 所有指令、子指令與旗標 |
