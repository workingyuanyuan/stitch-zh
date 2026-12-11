---
title: CLI 指令參考
description: Stitch CLI（@google/stitch）的指令分成操作資源的動詞，以及畫布、擷取與設定指令。
appliesTo: Stitch CLI（@google/stitch 0.14.0，2026-12-11）
caveat: 0.14.0 起 canvas 預設開啟：新畫面改用 create project 加 create message 產生，generate screen --new-project 會被拒絕。
lastVerified: 2026-12-11
sources:
  - title: Stitch Docs：CLI Commands
    url: https://stitch.google.com/docs/cli/reference/commands/
  - title: Stitch Docs：Stitch CLI Quickstart
    url: https://stitch.google.com/docs/cli/overview/
  - title: "@google/stitch 0.14.0：README"
    url: https://unpkg.com/@google/stitch@0.14.0/README.md
  - title: "@google/stitch 0.14.0：CHANGELOG"
    url: https://unpkg.com/@google/stitch@0.14.0/CHANGELOG.md
  - title: "@google/stitch 0.14.0：stitch Skill 的 canvas-projects 參考"
    url: https://unpkg.com/@google/stitch@0.14.0/skills/design/stitch/references/canvas-projects.md
  - title: "@google/stitch 0.14.0：stitch Skill（SKILL.md）"
    url: https://unpkg.com/@google/stitch@0.14.0/skills/design/stitch/SKILL.md
---

## 指令總覽

Stitch 文件列出的動詞是 `find`、`get`、`create`、`edit`、`delete`、`generate`、`open`、`url`；0.14.0 另有操作 Canvas 專案的 `add`、`batch-get`、`batch-save`、`copy`、`remove`、`reply`、`resize`、`resolve`、`save`、`set`、`stop`。

「範圍」一欄的三種值：

| 範圍 | 意思 |
| --- | --- |
| `Default` | 不需要額外開啟 |
| `Canvas` | 屬於 `canvas` 功能。0.14.0 預設開啟，`stitch disable canvas` 會關閉 |
| `Workspace` | 要先在本機執行一次 `stitch enable loop` |

```shell
stitch enable loop
```

| 指令 | 類別 | 範圍 | 用途 |
| --- | --- | --- | --- |
| `stitch add` | 資源 | Canvas | 把節點放到畫布上 |
| `stitch batch-get` | 資源 | Canvas | 一次讀取 Canvas 專案的多個檔案 |
| `stitch batch-save` | 資源 | Canvas | 一次把多個檔案存進 Canvas 專案 |
| `stitch copy` | 資源 | Canvas | 複製 Canvas 專案，或複製專案裡的檔案 |
| `stitch create` | 資源 | Default | 建立資源 |
| `stitch delete` | 資源 | Default | 依 ID 刪除資源 |
| `stitch edit` | 資源 | Default | 修改資源可變更的欄位 |
| `stitch find` | 資源 | Default | 依條件列出資源 |
| `stitch generate` | 資源 | Default | 產生畫面（canvas 開啟時為舊版）、變化版本、insight 或 solution |
| `stitch get` | 資源 | Default | 依 ID 取得資源，或評估診斷狀態機 |
| `stitch remove` | 資源 | Canvas | 從畫布移除節點，不刪除它指向的檔案 |
| `stitch reply` | 資源 | Canvas | 回覆畫布上的留言串 |
| `stitch resize` | 資源 | Canvas | 調整畫布節點的大小 |
| `stitch resolve` | 資源 | Canvas | 把留言串標為已解決，或重新開啟 |
| `stitch save` | 資源 | Canvas | 在 Canvas 專案建立或更新一個檔案 |
| `stitch set` | 資源 | Canvas | 修改畫布節點的位置、標題等屬性 |
| `stitch stop` | 資源 | Canvas | 停止對話中正在執行的 Stitch agent 回合 |
| `stitch capture` | 動作與畫布 | Default | 把網頁擷取成可獨立開啟的 HTML |
| `stitch connect` | 動作與畫布 | Workspace | 以服務商的 OAuth 流程把工具接到 Workspace |
| `stitch open` | 動作與畫布 | Default | 在瀏覽器開啟專案、畫面或節點 |
| `stitch serve` | 動作與畫布 | Default | 啟動本機預覽伺服器 |
| `stitch upload` | 動作與畫布 | Default | 上傳檔案、程式碼封存或設計素材 |
| `stitch url` | 動作與畫布 | Default | 印出專案、畫面或節點的標準畫布網址 |
| `stitch config` | 驗證與設定 | Default | 讀寫 CLI 設定 |
| `stitch disable` | 驗證與設定 | Default | 關閉實驗性功能 |
| `stitch enable` | 驗證與設定 | Default | 開啟實驗性功能 |
| `stitch github` | 驗證與設定 | Workspace | 管理 GitHub 帳號連線與 GitHub App 安裝 |
| `stitch login` | 驗證與設定 | Default | 以 Google OAuth 登入，或儲存 API key |
| `stitch logout` | 驗證與設定 | Default | 登出並移除本機憑證 |
| `stitch privacy` | 驗證與設定 | Default | 查看與接受隱私權聲明及服務條款 |
| `stitch status` | 驗證與設定 | Default | 顯示驗證、畫布憑證與 GitHub 狀態，或評估引導流程 |
| `stitch agent-skills` | 進階 | Default | 安裝與更新本機的 Stitch agent Skill |
| `stitch api` | 進階 | Workspace | 直接呼叫 REST API 或查看 schema |
| `stitch mcp` | 進階 | Default | 管理與啟動 Stitch MCP 伺服器 |
| `stitch cache` | 其他 | Workspace | 查看與清理本機快取 |
| `stitch download` | 其他 | Default | 下載畫面的 HTML 與截圖 |
| `stitch feedback` | 其他 | Default | 送出產品意見回饋 |
| `stitch dismiss` | 其他 | Workspace | 把 insight 從推薦中隱藏（不在 Stitch 文件） |

## 安裝與執行檔

需要 Node.js 20 以上：

```shell
npm install -g @google/stitch
```

也可以不安裝，直接用 `npx @google/stitch` 執行。套件 0.14.0 會安裝兩個執行檔：`stitch`，以及 `stitch-mcp`（等同 `stitch mcp start`）。

## 全域旗標

以下旗標可以加在任何 `stitch` 指令後面。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--access-token` | `string` | OAuth 2.0 存取權杖（環境變數 `STITCH_ACCESS_TOKEN`） |
| `--api-key` | `string` | 只在這次執行使用的 API key（環境變數 `STITCH_API_KEY`） |
| `--base-url` | `string` | API 基底網址（環境變數 `STITCH_BASE_URL`） |
| `--color` | `enum` | 何時輸出 ANSI 色碼：`auto`、`always`、`never`，預設 `auto` |
| `--debug` | `boolean` | 顯示除錯資訊，包含堆疊追蹤 |
| `--expand` | `boolean` | 詳細檢視時顯示完整內容（例如 context get、solutions get） |
| `--fields` | `string` | 以逗號分隔的欄位遮罩 |
| `--format`、`-f` | `enum` | 輸出格式：`table`、`markdown`、`json`、`ndjson`，預設自動判斷；README 0.14.0 寫在終端機中預設 `table` |
| `--json` | `boolean` | 輸出 JSON。0.14.0 的 `--help` 在資源動詞上寫作 `--json=<json>`：也可以傳入原始 JSON 內容，例如 `--json '{...}'` |
| `--no-cache` | `boolean` | 略過本機快取，全部從網路取得 |
| `--quiet`、`-q` | `boolean` | 隱藏非必要的輸出與橫幅 |
| `--schema` | `boolean` | 自我描述：寫入類指令顯示 schema，讀取類指令顯示欄位清單。0.14.0 資源動詞的 `--help` 寫作輸出 JSON Schema（Draft 2020-12）的資源目錄或內容 schema |
| `--trace` | `boolean` | 把原始 HTTP 追蹤與可重現的 cURL 指令輸出到 stderr |
| `--workspace`、`-w` | `string` | Workspace ID（用 `stitch find workspaces` 列出；環境變數 `STITCH_WORKSPACE`）。0.14.0 在 loop 關閉時，`--help` 只在 `serve`、`status`、`feedback` 列出它 |

`--dry-run` 在會修改資料的指令上驗證並預覽，不呼叫後端；README 0.14.0 把它列為全域旗標，0.14.0 的 `--help` 則列在各指令底下。

`--schema` 可以只看一種資源，例如：

```shell
stitch generate --schema
stitch generate screen --schema
```

## 環境變數

| 變數 | 用途 |
| --- | --- |
| `STITCH_API_KEY` | 用 API key 代替 OAuth 登入，等同 `--api-key` |
| `STITCH_ACCESS_TOKEN` | OAuth 2.0 存取權杖，等同 `--access-token` |
| `STITCH_PROJECT_ID` | 預設的 Stitch 專案 ID，等同 `--project` |
| `STITCH_WORKSPACE` | 預設的 Workspace ID，等同 `--workspace` |
| `STITCH_BASE_URL` | API 基底網址，等同 `--base-url` |
| `STITCH_CANVAS_URL` | 產生畫布連結時使用的 Stitch 網頁主機，預設 `https://stitch.google.com` |
| `STITCH_FORMAT` | 預設輸出格式，等同 `--format` |
| `STITCH_QUIET` | 隱藏非必要的輸出與橫幅，等同 `--quiet` |
| `STITCH_NO_CACHE` | 設為 `1` 關閉本機快取 |
| `STITCH_NO_BROWSER` | 永不開啟瀏覽器，改為印出網址 |
| `STITCH_YOLO` | 設為空字串時關閉 `canvas`，等同 `stitch disable canvas` |

畫布指令的憑證，三份來源寫法不同：

| 來源 | 寫法 |
| --- | --- |
| README 0.14.0 | 畫布指令（專案、畫面、設計系統）除了 OAuth 之外可能還需要 API key；以 `MISSING_CANVAS_CREDENTIALS` 失敗時，設定 `STITCH_API_KEY` |
| CHANGELOG 0.14.0 | `MISSING_CANVAS_CREDENTIALS` 的錯誤訊息改為建議 `stitch login`，並列 `STITCH_API_KEY` |
| Stitch 文件的 [CLI 快速入門](/cli/overview/) | 一次 `stitch login` 同時驗證 Canvas 專案、Stitch agent 對話與 Workspace 工作流程；無頭環境或 CI 改用 `STITCH_API_KEY`，或 `stitch config set apiKey <key> --global` |

```shell
export STITCH_API_KEY=your-api-key
```

## 結束碼

| 結束碼 | 意思 |
| --- | --- |
| `0` | 成功 |
| `1` | 執行失敗：網路、驗證或 API 錯誤 |
| `2` | 用法錯誤：未知的指令或旗標、缺少必要引數、值或 JSON 內容無效 |
| `124` | `stitch generate insights --watch` 逾時（見 `--timeout`） |

## 資源與動詞對照

資源指令的寫法是 `stitch <動詞> [resource] [id] [flags]`。✓ 表示該資源支援這個動詞。表中的資源名稱是單數；指令範例中也使用複數，例如 `stitch find projects`、`stitch generate variants`。

| 資源 | 範圍 | 說明 | create | delete | edit | find | generate | get | open / url |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `project` | Default | 放生成畫面的 Stitch 畫布；canvas 開啟時是 Canvas 專案 | ✓ | ✓ | ✓ | ✓ | | ✓ | ✓ |
| `screen` | Default | 畫布上的單一生成設計；canvas 開啟時為舊版資源 | ✓ | | ✓ | ✓ | ✓ | ✓ | ✓ |
| `design-system` | Default | 套用到生成畫面的共用視覺語言 | ✓ | | ✓ | ✓ | | ✓ | |
| `variant` | Default | 從既有畫面產生的設計變化版本 | | | | | ✓ | | |
| `status` | Default | Workspace 的 11 狀態引導與診斷狀態機 | | | | | | ✓ | |
| `workspace` | Workspace | 與 Stitch 配對的儲存庫，存放 loop、insight 與 context | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| `context` | Workspace | 附加到 Workspace 的外部資料，讓 Stitch 不只參考程式碼 | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| `file`（Workspace） | Workspace | 上傳到 Workspace 的單一檔案 | | ✓ | ✓ | ✓ | | ✓ | |
| `skill` | Workspace | 影響 Stitch agent 如何解讀 Workspace 的指示 | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| `loop` | Workspace | 常設指令：目標加上自主等級，Stitch 持續朝它工作 | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| `webhook` | Workspace | Workspace 事件發生時呼叫的 HTTP 回呼 | ✓ | ✓ | ✓ | ✓ | | ✓ | |
| `insight` | Workspace | Stitch 依 loop 分析程式碼時找到、對應到特定路由的改進機會 | | | | ✓ | ✓ | ✓ | |
| `solution` | Workspace | 回應某個 insight 的修改提案 | | | | ✓ | ✓ | ✓ | |
| `connection` | Workspace | 把 Workspace 接到外部工具（例如 Slack 或 MCP 伺服器）的整合 | ✓ | ✓ | | ✓ | | ✓ | |
| `organization` | Workspace | 組織設定與 GitHub App 安裝 | | | | ✓ | | ✓ | |

0.14.0 的 Canvas 資源（範圍 `Canvas`），以及各自支援的動詞：

| 資源 | 說明 | 動詞 |
| --- | --- | --- |
| `project` | Canvas 專案 | `find`、`get`、`create`、`edit`（改名）、`delete`、`copy`、`open`、`url` |
| `file` | Canvas 專案裡的檔案：HTML 畫面、`DESIGN.md`、素材 | `find`、`get`、`save`、`batch-get`、`batch-save`、`copy` |
| `node` | 放在畫布上、指向專案檔案或網址的項目 | `find`、`get`、`add`、`set`、`resize`、`remove`、`open`、`url` |
| `comment` | 錨定在節點或畫布座標上的留言串 | `find`、`get`、`create`、`reply`、`resolve` |
| `conversation` | Canvas 專案裡的 Stitch agent 對話 | `find`、`get`、`create`、`delete`、`stop` |
| `message` | 對話裡的訊息；建立一則就開始一輪 Stitch agent 回合 | `find`、`create` |

- canvas 開啟時，`project` 改用公開的 Stitch REST API（`/v1/projects*`），`create project` 建立的是 Canvas 專案，`edit project --title` 與 `copy project` 也可以使用。
- Canvas 的 `file` 和 Workspace 的 `file` 是不同資源：前者用 `stitch save file` 寫進 Canvas 專案，後者用 `stitch upload file` 上傳到 Workspace。0.14.0 沒有刪除 Canvas 檔案的指令。
- `stitch remove node` 不會刪除節點指向的檔案；錨定在該節點的留言串仍留在畫布上，只是少了 `anchorId`。
- 對話不能修改；訊息不能個別修改或刪除，只能刪除整個對話。
- `skill` 資源不同於 `stitch agent-skills`：後者是在本機寫入 `SKILL.md` 檔案。
- GitHub 不用 `connection` 連結，而是用 `stitch github install`（README 0.14.0 的寫法不同，見[差異表](#和已發布套件的差異)）。
- `priority`、`priorities` 是 loop 的舊名稱。0.13.0 改名後，舊的資源名稱與 `--priority` 旗標保留為隱藏別名。
- 不是每種資源都支援每個動詞；`stitch <動詞> --schema` 會列出支援的資源。
- `stitch download` 只支援 `screen`。

## 資源指令

### stitch create

建立一個資源。語法：`stitch create [resource] [flags]`。`comment` 與 `message` 的內文可以放在位置引數，也可以用 `--content`，兩者擇一。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--apply` | `boolean` | 把建立的設計系統自動套用到專案裡的畫面（僅 design-system） |
| `--at` | `string` | 畫布座標 `<X>,<Y>`；和 `--node` 一起用時，是相對於節點的位移（僅 comment） |
| `--content` | `string` | 留言或訊息的內文（僅 comment 與 message） |
| `--conversation` | `string` | 對話 ID（用 `stitch find conversations` 列出）。預設 `-`：沿用最近一個閒置的對話，沒有就新開一個（僅 message） |
| `--dry-run` | `boolean` | 驗證內容並預覽變更，不呼叫 API |
| `--node` | `string` | 留言串要錨定的畫布節點 ID（僅 comment） |
| `--project`、`-p` | `string` | Stitch 專案 ID（用 `stitch find projects` 列出；環境變數 `STITCH_PROJECT_ID`） |
| `--screen` | `string` | 要套用新設計系統的畫面 ID，多個以逗號分隔（僅 design-system） |
| `--title` | `string` | 對話標題（僅 conversation）；`stitch create project --title` 設定專案標題 |
| `--wait` | `boolean` | 等到 agent 回合結束，回傳回覆與變更過的畫面，最長 300 秒（僅 message） |
| `--wait-timeout` | `string` | 搭配 `--wait`，等這麼多秒後就不再等（1-300）；回合會繼續執行（僅 message） |

Workspace 資源另有以下旗標，要先執行 `stitch enable loop`：

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--autonomy-level` | `string` | 自主等級：`CREATE_SUGGESTIONS` 或 `CREATE_ASSETS`（僅 loop） |
| `--description` | `string` | loop 的說明，或 context 的內容（僅 loop 與 context） |
| `--interactive`、`-i` | `boolean` | 從推薦的起始範本中挑選（僅 loop） |
| `--name` | `string` | Workspace 名稱（僅 workspace；也接受 `--title`） |
| `--objective` | `string` | loop 的目標敘述（僅 loop） |
| `--provider` | `string` | 來自 `stitch find connections` 的服務商 ID，例如 `slack`、`linear`（僅 connection） |
| `--template`、`-t` | `string` | 用範本 ID、標題或從 1 起算的序號建立（僅 loop） |
| `--templates` | `boolean` | 只列出推薦的起始範本，不建立任何東西（僅 loop） |
| `--title` | `string` | context 標籤（僅 context） |

```shell
stitch create project --title "Night Market Guide"
stitch create message "Design a mobile map of a night market with stall pins and a vegetarian filter" --project <project-id> --wait
stitch create comment "Make the stall names larger" --project <project-id> --node <node-id> --at 12,24
stitch create conversation --project <project-id> --title "Stall map"
stitch create project --json '{"title":"Tea Shop Loyalty App"}'
stitch create workspace --name "Acme Web App"
stitch create loop --workspace <workspace-id> --template ui-prototyping
stitch create context --workspace <workspace-id> --title "Q3 Metrics" --description "Weekly active users grew 12% quarter over quarter."
stitch create connection --workspace <workspace-id> --provider slack
```

第二行的提示詞要求一張夜市的手機版地圖，標出攤位，並能篩選素食攤位；第三行的留言要求把攤位名稱放大。

`stitch create message` 會開始一輪 Stitch agent 回合。不加 `--wait` 時指令立刻返回，之後用 `stitch find messages --conversation <conversation-id>` 讀取回覆。`screen` 在 canvas 開啟時是舊版資源；Canvas 專案的畫面改用 `create project` 加 `create message` 產生。

要從 `DESIGN.md` 檔案建立設計系統，改用 `stitch upload design`。在 Canvas 專案裡，`DESIGN.md` 是一個專案檔案，可以用 `stitch save file DESIGN.md --file ./DESIGN.md` 同步。

### stitch delete

依 ID 刪除一個資源。語法：`stitch delete [resource] [id] [flags]`，ID 也可以用 `--id` 傳入。0.14.0 在 loop 關閉時可以刪除 `project` 與 `conversation`；刪除對話會一併刪除它所有的訊息。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--dry-run` | `boolean` | 驗證並預覽刪除，不呼叫 API |
| `--force` | `boolean` | 不確認，直接刪除 |
| `--id` | `string` | 要刪除的資源 ID |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--yes`、`-y` | `boolean` | 略過確認提示 |

```shell
stitch delete project <project-id> --force
stitch delete conversation <conversation-id> --project <project-id> --yes
stitch delete loop <loop-id> --workspace <workspace-id> --force
stitch delete context <context-id> --workspace <workspace-id> --force
```

不在互動式終端機裡執行時，沒加 `--yes`（或 `--force`）的 `stitch delete` 會失敗，所以在腳本與 CI 中要加上。

### stitch edit

修改資源中可變更的欄位；對畫面來說，是依提示詞重新生成（canvas 開啟時，`screen` 是舊版資源）。語法：`stitch edit [resource] [id] [flags]`，ID 也可以用可重複的 `--id <id>` 傳入。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--design-system` | `string` | 要套用到目標畫面的設計系統素材 ID |
| `--device` | `string` | 目標畫面的裝置類型：`DESKTOP` 或 `MOBILE` |
| `--dry-run` | `boolean` | 驗證內容並預覽變更，不呼叫 API |
| `--model` | `string` | 編輯畫面用的模型：`GEMINI_3_8_FLASH` 或 `GEMINI_3_5_FLASH_LITE` |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--prompt` | `string` | 描述畫面修改方向與風格的提示詞 |
| `--title` | `string` | 專案的新標題（僅 project） |

Workspace 資源另有以下旗標，要先執行 `stitch enable loop`：

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--add-repo` | `string` | 為 Workspace 加入儲存庫（網址、`owner/repo` 簡寫或 ID） |
| `--objective` | `string` | 新的目標。目標不能修改，所以這會用一個新 ID 的 loop 取代原本的 loop（僅 loop） |
| `--remove-repo` | `string` | 從 Workspace 移除儲存庫（網址、`owner/repo` 簡寫或 ID） |

`--json '{...}'` 傳入原始的 patch 內容；0.14.0 的 `--help` 與 README 都有這個寫法。

```shell
stitch edit project <project-id> --title "Night Market Guide v2"
stitch edit screen <screen-id> --project <project-id> --prompt "Shrink the header and keep the order button visible"
stitch edit screen <screen-id> --project <project-id> --design-system <design-system-id>
stitch edit workspace <workspace-id> --add-repo <owner>/<repo>
stitch edit loop <loop-id> --workspace <workspace-id> --json '{"description":"Focus on mobile schedule views"}'
```

第二行的提示詞要求縮小頁首，並讓點餐按鈕保持可見。

### stitch find

依條件列出資源。語法：`stitch find [resource] [flags]`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--conversation` | `string` | 要列出哪個對話的訊息（僅 message） |
| `--directory` | `string` | 只列出某個目錄前綴下的 Canvas 專案檔案，例如 `screens/home`（僅 file） |
| `--filter` | `string` | 篩選運算式；留言串用 `active`、`resolved` 或 `all` |
| `--full` | `boolean` | 回傳完整的訊息內容（agent 的思考與進度事件、產生的檔案），而不只是傳送者、類型與文字（僅 message） |
| `--include-comments` | `boolean` | 列出節點時，也列出承載留言串的節點（僅 node） |
| `--include-directories` | `boolean` | 列出 Canvas 專案檔案時包含目錄項目（僅 file） |
| `--limit` | `string` | 最多回傳幾筆 |
| `--node` | `string` | 只列出錨定在某個畫布節點的留言串（僅 comment） |
| `--page-size` | `string` | 每頁向 API 要求的筆數上限 |
| `--page-token` | `string` | 取下一頁結果用的權杖 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--source` | `string` | 只列出指向某個來源網址或路徑的節點（僅 node） |
| `--type` | `string` | 節點的來源類型：`screen`、`html`、`document`（別名 `markdown`）、`image`、`text`、`url`、`annotation`、`design_system`、`file`（僅 node） |

Workspace 資源另有以下旗標，要先執行 `stitch enable loop`：

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--insight` | `string` | 依 insight ID 篩選，多個以逗號分隔 |
| `--loop` | `string` | 依 loop ID 篩選，多個以逗號分隔 |

```shell
stitch find projects --limit 10
stitch find files --project <project-id> --directory screens
stitch find nodes --project <project-id> --type screen
stitch find comments --project <project-id> --filter all --node <node-id>
stitch find messages --project <project-id> --conversation <conversation-id> --full
stitch find screens --project <project-id>
stitch find loops --workspace <workspace-id>
stitch find insights --workspace <workspace-id> --loop <loop-id>
```

`stitch find files` 只回傳檔案的中繼資料，不含檔案內容；要讀內容用 `stitch get file` 或 `stitch batch-get file`。`stitch find comments` 每個留言串最多附上 5 則最近的回覆（`recentReplies`）。

### stitch generate

觸發生成：畫面（`screen`）、變化版本（`variants`）、insight（`insights`）或 solution（`solutions`）。語法：`stitch generate [resource] [flags]`。

0.14.0 在 canvas 開啟時，`screen` 資源標示為舊版；0.14.0 內附的 `/stitch` Skill 把 `generate screen`、`edit screen` 與 `generate variants` 都歸為舊做法，只用在 Canvas 之前建立的專案，或 canvas 關閉時。`stitch generate screen --new-project` 會回傳 `VALIDATION_ERROR`，不再建立新專案。要在舊版專案繼續產生畫面，有兩種做法：

| 做法 | 指令 |
| --- | --- |
| 指定既有的舊版專案 | `stitch generate screen --project <legacy-project-id> ...` |
| 關閉 canvas，恢復舊行為 | `stitch disable canvas` |

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--aspects` | `string` | 要變化的面向，以逗號分隔：`LAYOUT`、`COLOR_SCHEME`、`IMAGES`、`TEXT_FONT`、`TEXT_CONTENT` |
| `--count` | `string` | 變化版本的數量（1-5） |
| `--creative-range` | `string` | 變化版本離原畫面多遠：`REFINE`、`EXPLORE`、`REIMAGINE` |
| `--device`、`-d` | `string` | 目標畫面的裝置類型：`DESKTOP` 或 `MOBILE` |
| `--dry-run` | `boolean` | 驗證內容並預覽動作，不呼叫後端 |
| `--model` | `string` | 生成模型 ID：`GEMINI_3_8_FLASH` 或 `GEMINI_3_5_FLASH_LITE` |
| `--new-project` | `string` | 建立新的 Stitch 專案，可附標題；canvas 開啟時會被拒絕 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--prompt` | `string` | 描述畫面或變化版本設計方向與風格的提示詞 |
| `--screen` | `string` | 產生變化版本的來源畫面 ID |
| `--title` | `string` | 畫面標題，會寫進提示詞（Stitch 可能另取標題，此時會顯示警告）。搭配 `--new-project` 且沒有 `--project` 時，改為新專案的名稱 |

產生 insight 與 solution 的旗標，要先執行 `stitch enable loop`：

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--delay` | `boolean` | 延後執行 insight 生成 |
| `--insight` | `string` | 產生 solution 用的 insight ID，多個以逗號分隔 |
| `--interval` | `string` | 搭配 `--watch` 的輪詢間隔毫秒數（預設 2000，排隊中最長 60000） |
| `--loop` | `string` | 產生 insight 用的 loop ID，多個以逗號分隔 |
| `--notify` | `boolean` | 搭配 `--watch`，結束時送出桌面通知 |
| `--replace-existing` | `boolean` | 產生 solution 時取代既有未指派的 solution |
| `--timeout` | `string` | 搭配 `--watch`，放棄前等待的秒數（預設 3600） |
| `--watch` | `boolean` | 等到 insight 生成結束。結束碼：`0` 完成、`1` 失敗、`124` 逾時 |

```shell
stitch generate screen --project <legacy-project-id> --prompt "Bubble tea shop menu with a seasonal drinks carousel"
stitch generate variants --screen <screen-id> --project <legacy-project-id> --count 2 --creative-range EXPLORE --prompt "Try a night market neon palette"
stitch generate insights --workspace <workspace-id> --loop <loop-id> --watch
stitch generate solutions --insight <insight-id>
```

前兩行的提示詞分別要求：有季節飲品輪播的手搖飲菜單，以及改用夜市霓虹配色的變化版本。

關閉 canvas 之後，`--new-project` 才能建立新的舊版專案：

```shell
stitch disable canvas
stitch generate screen --new-project "Hiking Club" --prompt "Trail sign-up form with date and difficulty pickers" --device MOBILE
```

這個提示詞要求一份選日期與難度的登山社報名表單。

### stitch get

依 ID 取得一個資源，或以 `status` 評估診斷狀態機（要評估引導流程並取得目前步驟，改用 `stitch status --flow`）。語法：`stitch get [resource] [id] [flags]`。0.14.0 新增的 Canvas 資源中，`file`、`node`、`comment`、`conversation` 支援 `get`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--allow-missing` | `boolean` | 檔案路徑不存在時回傳 `{ missing: true }`，不當成失敗（僅 file） |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--out` | `string` | 把檔案的原始位元組寫到本機路徑（僅 file） |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--stdout` | `boolean` | 把檔案的原始位元組直接寫到 stdout，不包 JSON 或表格（僅 file） |

```shell
stitch get project <project-id>
stitch get file screens/menu.html --project <project-id> --out ./menu.html
stitch get node <node-id> --project <project-id>
stitch get conversation <conversation-id> --project <project-id>
stitch get screen <screen-id> --project <project-id>
stitch get loop <loop-id> --workspace <workspace-id>
```

## Canvas 指令

這些動詞是 0.14.0 新增的，範圍都是 `Canvas`，依資源排列：檔案（`save`、`batch-get`、`batch-save`、`copy`）、節點（`add`、`set`、`resize`、`remove`）、留言（`reply`、`resolve`）、對話（`stop`）。

### stitch save

在 Canvas 專案建立或覆寫一個檔案，資源只能是 `file`。語法：`stitch save [resource] [path] [flags]`，`path` 是專案內的相對路徑。`--content`、`--file`、`--stdin` 三者擇一。單次內嵌儲存的上限是每個檔案 10 MiB。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--content` | `string` | 要存入的 UTF-8 內容 |
| `--display-name` | `string` | 檔案的顯示名稱 |
| `--dry-run` | `boolean` | 驗證內容並預覽變更，不呼叫 API |
| `--etag` | `string` | 條件式寫入：預期的強 ETag，不符時不寫入。可以加引號，也可以不加 |
| `--file` | `string` | 從本機檔案讀取內容 |
| `--mime-type` | `string` | 指定 MIME 類型（省略時依副檔名判斷） |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--stdin` | `boolean` | 從標準輸入讀取原始位元組 |

```shell
stitch save file DESIGN.md --file ./DESIGN.md --project <project-id>
stitch save file screens/menu.html --file ./screens/menu.html --etag "<etag>" --project <project-id>
stitch save file notes/brief.md --content "# Tea shop menu brief" --project <project-id>
```

ETag 不符時，錯誤碼是 `ETAG_CONFLICT`：重新讀取檔案取得最新的 `etag`，合併後再存。

### stitch batch-get

一次讀取 Canvas 專案的多個檔案，資源只能是 `file`。語法：`stitch batch-get [resource] [paths...] [flags]`；路徑與 `--input` 擇一。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--allow-missing` | `boolean` | 某個路徑不存在時回傳 `{ missing: true }`，不當成失敗 |
| `--dry-run` | `boolean` | 預覽 batchGet 請求，不呼叫 API |
| `--input` | `string` | 列出檔案路徑的 JSON 或 NDJSON 清單檔，`-` 表示從 stdin 讀取 |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch batch-get file DESIGN.md screens/menu.html --allow-missing --project <project-id>
```

### stitch batch-save

一次把多個本機檔案存進 Canvas 專案，資源只能是 `file`。語法：`stitch batch-save [resource] [paths...] [flags]`；路徑與 `--input` 擇一。每批內嵌儲存的上限是 20 MiB。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--dry-run` | `boolean` | 驗證內容並預覽 batchSave 請求，不呼叫 API |
| `--input` | `string` | 列出要儲存檔案的 JSON 或 NDJSON 清單檔，`-` 表示從 stdin 讀取 |
| `--mime-type` | `string` | 指定 MIME 類型（省略時依副檔名判斷） |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch batch-save file DESIGN.md screens/menu.html --project <project-id>
```

### stitch copy

複製整個 Canvas 專案，或把專案裡的檔案複製到新路徑。語法：`stitch copy [resource] [id] [dest] [flags]`：`project` 時 `id` 是專案 ID；`file` 時 `id` 是來源檔案路徑，`dest` 是目的路徑。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--dest-project` | `string` | 目的 Canvas 專案 ID（預設為 `--project`） |
| `--dry-run` | `boolean` | 預覽請求，不複製任何東西 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--source-project` | `string` | 跨專案複製時的來源 Canvas 專案 ID（預設為 `--project`） |
| `--title` | `string` | 副本的確切標題；省略時由 Stitch 命名 |

```shell
stitch copy project <project-id> --title "Night Market Guide (draft)"
stitch copy file screens/menu.html screens/menu-v2.html --project <project-id>
```

### stitch add

把節點放到畫布上，資源只能是 `node`。語法：`stitch add [resource] [sourceUri] [flags]`，`sourceUri` 是專案內的檔案路徑或網址。節點只是框住檔案，不複製檔案。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--after` | `string` | 放在同一列、某個節點之後的節點 ID（與 `--at` 擇一） |
| `--at` | `string` | 明確的畫布座標 `<X>,<Y>`（與 `--after` 擇一） |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--dry-run` | `boolean` | 在伺服器端驗證（validateOnly），不寫入 |
| `--metadata` | `string` | 自訂節點中繼資料的 JSON 物件 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--size` | `string` | 裝置預設 `mobile`、`tablet`、`desktop`、`agnostic`，或像素 `寬x高`（畫面高度至少 884） |
| `--title` | `string` | 畫布框上顯示的標題 |
| `--type` | `string` | 來源類型：`screen`、`html`、`document`（別名 `markdown`）、`image`、`text`、`url`、`annotation`、`design_system`、`file` |

- `--type screen` 的高度至少 884 像素；`html` 等非畫面類型沒有下限。
- `--type document` 是一列一列排的 `.md` 卡片，可以用 `--after`；`--type text` 是浮動的 `.txt` 便條，一定要用 `--at`。

```shell
stitch add node screens/menu.html --type screen --size mobile --at 100,200 --project <project-id>
stitch add node screens/menu-v2.html --type screen --size mobile --after <node-id> --project <project-id>
```

### stitch set

修改畫布節點的屬性，資源只能是 `node`。語法：`stitch set [resource] [id] [flags]`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--at` | `string` | 新的畫布座標 `<X>,<Y>` |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--dry-run` | `boolean` | 在伺服器端驗證（validateOnly），不寫入 |
| `--etag` | `string` | 預期的節點 ETag，不符時回傳 HTTP 409 |
| `--metadata` | `string` | 自訂節點中繼資料的 JSON 物件 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--size` | `string` | 裝置預設或像素 `寬x高`（畫面高度至少 884） |
| `--title` | `string` | 節點的新標題 |
| `--type` | `string` | 來源類型（值同 `stitch add`） |

```shell
stitch set node <node-id> --title "Menu v2" --at 240,200 --project <project-id>
```

### stitch resize

調整畫布節點的大小，資源只能是 `node`。語法：`stitch resize [resource] [id] [flags]`。要推開右側重疊的節點時，用 `resize` 而不是 `set`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--dry-run` | `boolean` | 在伺服器端驗證（validateOnly），不寫入 |
| `--etag` | `string` | 預期的節點 ETag，不符時回傳 HTTP 409 |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--sibling-reflow` | `boolean` | 把右側重疊的同層節點往右推，保持間距 |
| `--size` | `string` | 裝置預設 `mobile`、`tablet`、`desktop`、`agnostic`，或像素 `寬x高`（畫面高度至少 884） |

```shell
stitch resize node <node-id> --size desktop --sibling-reflow --project <project-id>
```

### stitch remove

從畫布移除節點，資源只能是 `node`。檔案本身保留；錨定在節點上的留言串留在畫布上，少了 `anchorId`。語法：`stitch remove [resource] [id] [flags]`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--dry-run` | `boolean` | 在伺服器端驗證（validateOnly），不寫入 |
| `--etag` | `string` | 預期的節點 ETag，不符時回傳 HTTP 409 |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch remove node <node-id> --project <project-id>
```

### stitch reply

回覆既有的留言串，資源只能是 `comment`。語法：`stitch reply [resource] [threadId] [text] [flags]`；回覆內容放在位置引數或 `--content`，兩者擇一。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--content` | `string` | 回覆內容 |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch reply comment <thread-id> "Stall names are now 18px" --project <project-id>
```

### stitch resolve

把留言串標為已解決，或用 `--reopen` 重新開啟，資源只能是 `comment`。語法：`stitch resolve [resource] [threadId] [flags]`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--reopen` | `boolean` | 重新開啟已解決的留言串 |

```shell
stitch resolve comment <thread-id> --project <project-id>
stitch resolve comment <thread-id> --project <project-id> --reopen
```

### stitch stop

要求停止對話中正在執行的 Stitch agent 回合，資源只能是 `conversation`。語法：`stitch stop [resource] [conversationId] [flags]`。停止是非同步的：之後用 `stitch get conversation` 查看，直到 `state` 回到 `IDLE`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch stop conversation <conversation-id> --project <project-id>
```

## 動作與畫布指令

### stitch capture

把網頁擷取成畫布可用、可獨立開啟的 HTML，常用寫法是 `stitch capture <url|path> [-o file]`，或用 `--tab` 擷取開著的分頁。完整語法：`stitch capture [target] [flags]` 或 `stitch capture <subcommand> [flags]`。`target` 是要載入的網址或本機 HTML 檔案路徑；用 `--tab` 時省略。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--allow-redirect` | `boolean` | 頁面最後停在和要求不同的路由時，仍然儲存 |
| `--auth` | `string` | 登入狀態檔（Playwright storageState JSON） |
| `--origin` | `string` | 擷取檔案時，提供其根相對路徑素材的來源，例如 `http://localhost:3000` |
| `--output`、`-o` | `string` | HTML 存放位置（預設 `.stitch/captures/<route>.html`，例如 `/checkout` 存成 `.stitch/captures/checkout.html`；`-` 表示輸出到 stdout） |
| `--prepare` | `string` | 擷取前在頁面內執行的 JS 檔路徑（登入、準備資料）。用 `__stitchWaitFor("#selector")` 等待應用程式狀態 |
| `--settle-timeout` | `string` | 等待載入指示（骨架、`aria-busy`、轉圈）消失的最長毫秒數（預設 15000） |
| `--tab` | `string` | 不載入網址，直接擷取一個開著的 chrome-devtools 分頁（可附分頁 ID） |
| `--wait-for` | `string` | 擷取前等待出現的 CSS 選擇器 |
| `--wait-until` | `string` | 水合完成的判斷條件：`networkidle0`（預設）、`networkidle2`、`load`、`domcontentloaded` |

| 子指令 | 用途 |
| --- | --- |
| `capture browser` | （進階）在 Chrome 擷取網址，或用 `--tab` 擷取開著的分頁；等同 `stitch capture <url>` |
| `capture port` | （進階）透過 HTTP 取得伺服器端渲染的 HTML，不執行 JavaScript |
| `capture file` | （進階）把本機 HTML 檔或 stdin 變成可獨立開啟的檔案；等同 `stitch capture <path>` |
| `capture routes` | 列出在程式碼中找到的應用程式路由 |

```shell
stitch capture http://localhost:3000/library
stitch capture --tab --output .stitch/dashboard.html
stitch capture .stitch/page.html --origin http://localhost:3000
stitch capture http://localhost:3000/studio --auth .stitch/storage.json
stitch capture routes
```

### stitch connect（Workspace）

以服務商的 OAuth 流程，把工具或整合接到 Workspace。語法：`stitch connect [toolId] [flags]`。`toolId` 是工具或服務商 ID（例如 `github`、`slack`）；省略或加 `--list` 會列出可用選項。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--all` | `boolean` | 列出所有可用整合，不限熱門前 25 個 |
| `--connected` | `boolean` | 只顯示已連線的整合 |
| `--list`、`-l` | `boolean` | 列出可連線的工具與服務商 ID |
| `--no-browser` | `boolean` | 不自動開啟瀏覽器 |
| `--search`、`-s` | `string` | 依 ID、顯示名稱或說明篩選整合 |
| `--timeout` | `string` | 等待連線的秒數（預設 120） |

```shell
stitch connect --list
stitch connect slack --no-browser --timeout 180
```

### stitch open

在瀏覽器開啟專案、畫面或節點，資源只能是 `project`、`screen` 或 `node`（`node` 是 0.14.0 新增的）。語法：`stitch open [resource] [id] [flags]`。`id` 可以是專案、畫面或節點 ID、`projects/<p>/...` 形式的資源名稱，或畫布網址；省略時使用這個資料夾的專案或參考畫面。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--canvas` | `string` | 專案裡的畫布 ID（預設 `default`） |
| `--project`、`-p` | `string` | Stitch 專案 ID |
| `--url`、`-print` | `boolean` | 印出網址而不開啟（環境變數 `STITCH_NO_BROWSER`、`BROWSER`） |

```shell
stitch open project <project-id>
stitch open screen <screen-id> --project <project-id>
stitch open node <node-id> --project <project-id>
```

### stitch serve

為 Stitch 專案的畫面啟動本機預覽開發伺服器。語法：`stitch serve [flags]`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--dry-run` | `boolean` | 檢查伺服器設定，不佔住終端機 |
| `--port` | `string` | 監聽的本機連接埠（預設 3000） |
| `--project`、`-p` | `string` | 要預覽的 Stitch 專案 ID |
| `--workspace`、`-w` | `string` | 用來找出 Stitch 專案的 Workspace ID |

0.14.0 起，`stitch serve` 只接受本機迴路（loopback）的 `Host` 與 `Origin`，不再送出 `Access-Control-Allow-Origin: *`，並以 `frame-ancestors 'none'` 限制畫面 HTML 被嵌入。

### stitch upload

上傳檔案、程式碼封存或設計素材。語法：`stitch upload <subcommand> [flags]`。

| 子指令 | 範圍 | 用途 |
| --- | --- | --- |
| `upload code` | Workspace | 上傳程式碼封存（`.zip` 或資料夾） |
| `upload design` | Default | 把 `DESIGN.md` 檔案上傳到 Stitch 畫布專案 |
| `upload file` | Workspace | 上傳檔案到 Workspace（`.md` 與 `.txt` 會存成 context） |
| `upload screen` | Default | 把 HTML 或圖片檔上傳成畫布上的畫面 |

| 子指令 | 旗標 | 用途 |
| --- | --- | --- |
| `upload code` | `--name`、`-n` | 程式碼封存的顯示名稱 |
| `upload code` | `--description` | 程式碼的說明 |
| `upload code` | `--dry-run` | 預覽變更，不執行 |
| `upload design` | `--project`、`-p` | 目標畫布專案 ID（預設為 manifest 的專案 ID） |
| `upload design` | `--apply` | 把上傳的設計系統自動套用到專案裡的畫面 |
| `upload design` | `--screen` | 要套用設計系統的畫面 ID，多個以逗號分隔 |
| `upload design` | `--cwd` | 目標工作資料夾 |
| `upload design` | `--dry-run` | 驗證內容並預覽上傳，不呼叫 API |
| `upload file` | `--name`、`-n` | 檔案的顯示名稱 |
| `upload file` | `--description` | 檔案的說明 |
| `upload file` | `--mime-type`、`-m` | 檔案的 MIME 類型（省略時依副檔名判斷） |
| `upload file` | `--dry-run` | 預覽變更，不執行 |
| `upload screen` | `--project`、`-p` | 目標畫布專案 ID（預設為已連結的專案） |
| `upload screen` | `--title` | 畫面標題（預設為檔名） |
| `upload screen` | `--route` | 把這個畫面記錄為 manifest 中該路由的參考畫面 |
| `upload screen` | `--cwd` | 目標工作資料夾 |
| `upload screen` | `--dry-run` | 驗證上傳，不呼叫 Stitch |

```shell
stitch upload design DESIGN.md --project <project-id> --apply
stitch upload screen .stitch/checkout.html --route /checkout --title Checkout
stitch upload file ./docs/architecture.pdf --name "Architecture Doc"
stitch upload code .
```

### stitch url

印出專案、畫面或節點的標準畫布網址；需要連結時用它，不要自己猜網址。語法：`stitch url [resource] [id] [flags]`，`resource` 與 `id` 的寫法和 `stitch open` 相同。唯一的指令旗標是 `--project`（`-p`）。

```shell
stitch url project <project-id>
stitch url screen <screen-id> --project <project-id>
stitch url node <node-id> --project <project-id>
```

## 驗證與設定指令

### stitch config

讀寫 CLI 設定。語法：`stitch config <subcommand> [flags]`。

| 子指令 | 用途 |
| --- | --- |
| `config list` | 顯示依完整優先順序解析後的設定（`--global` 只看全域設定） |
| `config get` | 依鍵取得單一設定值 |
| `config set` | 設定一個值（寫入 `.stitch.json`；`--global` 寫入 `~/.stitch.json`） |
| `config unset` | 移除一個設定鍵（`--global` 從 `~/.stitch.json` 移除） |

`.stitch.json` 放每個儲存庫自己的預設值，例如專案與 Workspace：

```shell
stitch config set project 1234567890
stitch config get project
stitch config list
stitch config unset project
stitch config set workspace <workspace-id>
```

`config list` 顯示的值從旗標、環境變數與設定檔解析而來。

### stitch enable 與 stitch disable

在全域開啟或關閉實驗性功能。語法：`stitch enable [feature] [flags]`、`stitch disable [feature] [flags]`，兩者都有 `--dry-run`（預覽變更，不執行）。0.14.0 有兩個功能：

| 功能 | 0.14.0 預設 | 開啟後可用 |
| --- | --- | --- |
| `canvas` | 開啟 | Canvas 專案：建立、改名、複製專案；儲存、批次讀寫、複製專案檔案；放置、調整、移除畫布節點；建立、回覆、解決留言串；建立、刪除、停止 Stitch agent 對話並傳送訊息 |
| `loop` | 關閉 | `api`、`connect`、`github` 等 Workspace 指令，以及 workspace、loop、insight 等資源 |

```shell
stitch disable canvas
stitch enable canvas
stitch enable loop
stitch disable loop
```

- `canvas` 的狀態在 `stitch status --json` 的 `experiments.canvas`。把環境變數 `STITCH_YOLO` 設為空字串也會關閉 `canvas`。
- 在 canvas 關閉時，用 `--project` 執行 `file` 指令，CLI 會提示 `stitch enable canvas`。
- Loop 的指令、API、資源與旗標可能在版本之間改變，不一定會升主版本號。0.13.0 起，伺服器回報已通過 Loop 候補名單時，CLI 會在 `~/.stitch.json` 自動設定一次 `yolo.loop: true`。

### stitch github（Workspace）

管理 GitHub 帳號連線、OAuth 授權與 GitHub App 的組織安裝。語法：`stitch github <subcommand> [flags]`。

| 子指令 | 用途 |
| --- | --- |
| `github login` | 在瀏覽器開啟 OAuth 授權頁登入 GitHub。別名 `github auth`；加 `--reauth` 強制重新驗證 |
| `github install` | 設定 GitHub App 的組織安裝與儲存庫存取權限。別名 `github configure` |
| `github status` | 查看 GitHub 整合狀態、已連結的組織與可存取的儲存庫 |
| `github repos` | 列出 Stitch GitHub App 能存取、可附加到 Workspace 的儲存庫 |

### stitch login 與 stitch logout

`stitch login` 以 Google OAuth 2.0 PKCE 驗證，或儲存一組永久 API key。權杖存在本機並自動更新。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--api-key` | `string` | 把 API key 永久存進全域設定 |
| `--port` | `string` | 本機回呼連接埠（預設 8085） |

`stitch logout` 登出，並移除本機的 OAuth 憑證與已儲存的 API key。

### stitch privacy

管理與查看 Stitch 隱私權聲明及服務條款的確認狀態。語法：`stitch privacy <subcommand> [flags]`。

| 子指令 | 用途 |
| --- | --- |
| `privacy status` | 查看伺服器上的隱私權聲明確認狀態 |
| `privacy accept` | 在網頁開啟服務條款並等待接受 |
| `privacy show` | 顯示隱私權聲明與服務條款網頁的網址（`--open` 直接在瀏覽器開啟） |

### stitch status

顯示驗證、畫布憑證與 GitHub 狀態，或用 `--flow` 評估引導流程。語法：`stitch status [flowArg] [flags]`。0.14.0 在 loop 關閉時，`--help` 的 `flowArg` 只列 `design`；Stitch 文件另列 `loop`。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--base-url` | `string` | Stitch API 基底網址，或環境關鍵字 `prod`、`staging`、`autopush` |
| `--cwd` | `string` | 評估流程時使用的工作資料夾 |
| `--flow` | `string` | 評估引導流程並回傳目前步驟（`design`） |
| `--token` | `boolean` | 印出有效的 OAuth bearer 存取權杖（過期時自動更新） |
| `--workspace`、`-w` | `string` | 評估流程時使用的 Workspace ID |

使用 Canvas 專案前，先確認 `stitch status --json` 的 `authenticated` 與 `canvas.present` 都是 `true`，不是的話執行 `stitch login`。同一份輸出的 `experiments.canvas` 顯示 `canvas` 功能是否開啟。

## 進階指令

### stitch agent-skills

安裝與更新本機的 Stitch agent Skill。Workspace 裡的 Skill 要用 `stitch find skills` 查看。語法：`stitch agent-skills <subcommand> [flags]`。

| 子指令 | 用途 |
| --- | --- |
| `agent-skills add` | 依目前模式安裝 Stitch agent Skill |
| `agent-skills list` | 顯示目前模式與 Stitch Skill 的安裝位置 |
| `agent-skills update` | 讓已安裝的 Skill 跟上目前模式與 CLI 版本 |

| 子指令 | 旗標 | 用途 |
| --- | --- | --- |
| `add` | `--project`、`-p` | 安裝到這個專案的 `.agents/skills`（預設） |
| `add` | `--user`、`-u` | 安裝到 `~/.agents/skills`，所有專案共用（別名 `--global`、`-g`） |
| `add` | `--dir` | 專案內（加 `-u` 時為家目錄內）的 Skill 資料夾 |
| `add`、`list`、`update` | `--target` | 目標用戶端：`claude`、`antigravity` 或 `all` |
| `add` | `--overwrite` | 取代不是由 CLI 安裝的既有 stitch 資料夾（原檔會備份） |
| `update` | `--overwrite` | 取代在本機修改過的 Skill 檔案（會保留備份） |
| `add`、`update` | `--dry-run` | 預覽變更，不執行 |

### stitch api（Workspace）

直接對 Stitch 端點呼叫 REST API，或查看 OpenAPI／Discovery schema。語法：`stitch api [path] [flags]`。`path` 是端點路徑或 Discovery 方法 ID，例如 `/v2alpha/workspaces` 或 `workspaces.list`；可用的路徑是 [REST API 的端點](/cli/reference/rest-api/)。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--dryRun` | `boolean` | 驗證內容並預覽請求，不呼叫 API |
| `--filter` | `string` | 依關鍵字或條件篩選項目 |
| `--force` | `boolean` | 不確認，直接執行 |
| `--method`、`-X` | `string` | HTTP 方法：`GET`、`POST`、`PATCH`、`PUT`、`DELETE`（預設 `GET`） |
| `--yes`、`-y` | `boolean` | 略過確認提示 |

注意這個指令的預覽旗標是 `--dryRun`；其他有預覽旗標的指令用的是 `--dry-run`。

0.14.0 的 `--help` 與 README 都用 `loops` 路徑，例如：

```shell
stitch api workspaces
stitch api workspaces/<id>/loops --schema
```

README 0.14.0 列出的 `stitch api` 旗標和 Stitch 文件不同（[差異表](#和已發布套件的差異)）。

### stitch mcp

管理與啟動 CLI 內建的 Stitch MCP 伺服器。語法：`stitch mcp <subcommand> [flags]`。這個伺服器有自己的 [7 個工具](/cli/reference/mcp-tools/)。

| 子指令 | 用途 |
| --- | --- |
| `mcp start` | 透過 stdio 啟動 Stitch MCP 伺服器。別名 `mcp run` |
| `mcp install` | 在 AI 編輯器中註冊 Stitch MCP 伺服器 |

| 子指令 | 旗標 | 用途 |
| --- | --- | --- |
| `install` | `--target` | 目標用戶端：`antigravity`、`claude`、`cursor`、`vscode` 或 `all`（預設 `all`） |
| `install` | `--dry-run` | 預覽變更，不執行 |

## 其他指令

### stitch cache（Workspace）

查看與清理本機快取（insight、solution 與其他唯讀資源）。語法：`stitch cache <subcommand> [flags]`。

| 子指令 | 用途 |
| --- | --- |
| `cache stats` | 顯示快取內容：項目數、大小、資源類型，以及中斷寫入留下的檔案 |
| `cache prune` | 移除中斷寫入留下的檔案；加 `--max-bytes` 時也淘汰最久未用的項目 |

兩個子指令都涵蓋所有 Workspace 的快取，除非加上 `--workspace`。

### stitch download

下載畫面的 HTML 與截圖。語法：`stitch download [resource] [id] [flags]`，`resource` 只能是 `screen`，`id` 是畫面 ID 或資源名稱。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--format`、`-f` | `enum` | 檔案或輸出格式：`html`、`png`、`jpg`、`jpeg`、`image`、`json`、`table`、`markdown`、`ndjson` |
| `--html` | `boolean` | 下載畫面的 HTML |
| `--image`、`-screenshot` | `boolean` | 下載畫面的截圖（PNG 或 JPEG） |
| `--output`、`-o`、`-out`、`-out-dir` | `string` | 輸出檔案或資料夾路徑（省略時把原始位元組寫到 stdout） |
| `--project`、`-p` | `string` | Stitch 專案 ID |

```shell
stitch download screen <screen-id> --project <project-id>
stitch download screen <screen-id> --project <project-id> --format png
stitch download screen <screen-id> --project <project-id> --html --image --output ./screens
```

### stitch feedback

送出產品意見回饋，或建立 Listnr 工單。語法：`stitch feedback [message] [flags]`；開頭多打的 `submit` 會被忽略。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--bucket` | `string` | 回饋送往的 Listnr bucket（預設 `stitch-cli-feedback`） |
| `--description` | `string` | 回饋內容 |
| `--dry-run` | `boolean` | 預覽回饋內容，不送出 |
| `--product-data`、`-data` | `string` | 選填的產品中繼資料，JSON 或 `key=value,key2=val2` |
| `--screenshot` | `string` | 要附上的截圖檔路徑 |
| `--sentiment` | `string` | 評價：`positive`、`negative` 或 `unspecified` |

```shell
stitch feedback "Loving the CLI"
stitch feedback --description "Loving the CLI tool" --sentiment positive
```

### stitch dismiss（Workspace，見於 README 與 `--help`）

`stitch dismiss insights <id>` 把 insight 從推薦中隱藏，資源可寫成 `insights` 或 `insight`。0.14.0 在 loop 關閉時回傳 `UNKNOWN_COMMAND`，並提示先執行 `stitch enable loop`；loop 開啟後，頂層的 `stitch --help` 仍不列出這個指令。

| 旗標 | 型別 | 用途 |
| --- | --- | --- |
| `--concurrency` | `string` | 同時送出的隱藏請求上限（預設 `5`） |
| `--dry-run` | `boolean` | 驗證並預覽，不呼叫後端 |
| `--workspace`、`-w` | `string` | Workspace ID |

```shell
stitch dismiss insights <insight-id> --workspace <workspace-id>
```

## 和已發布套件的差異

`@google/stitch` 0.14.0 於 2026-12-08 發布，是 2026-12-11 時 npm 的 `latest` 版本。0.14.0 的 README 和 0.13.0 的完全相同，沒有寫到 Canvas 指令；Canvas 指令見於 CHANGELOG 與 `--help`。

| 項目 | Stitch 文件 | 0.14.0 套件 |
| --- | --- | --- |
| `canvas` 預設 | 指令頁沒有提到 `canvas`；CLI 快速入門寫 0.14.0 起預設開啟 | 預設開啟，`experiments.canvas`（CHANGELOG、`--help`） |
| 資源動詞 | 指令頁列 `find`、`get`、`create`、`edit`、`delete`、`generate`、`open`、`url` | `--help` 另有 `add`、`batch-get`、`batch-save`、`copy`、`remove`、`reply`、`resize`、`resolve`、`save`、`set`、`stop` |
| Canvas 資源 | 指令頁沒有列出；CLI 快速入門列 `file`、`node`、`comment`、`conversation` 與 `message` | 同快速入門（CHANGELOG、`--help`） |
| `file` | 指令頁只有上傳到 Workspace 的檔案 | canvas 開啟、loop 關閉時，`find`、`get` 等動詞的 `file` 是 Canvas 專案的檔案（`--help`） |
| `generate screen` | 指令頁沒有標示舊版，`--new-project` 建立新專案 | canvas 開啟時為舊版；`--new-project` 回傳 `VALIDATION_ERROR`（CHANGELOG、`--help`） |
| `edit project`、`copy project` | 指令頁的 `edit` 不支援 `project`，沒有 `copy` | canvas 開啟時都可用，`edit project --title` 改名（`--help`） |
| `open`、`url` 的資源 | `project`、`screen` | 另有 `node`；`open` 另有 `--canvas`（`--help`） |
| `enable`、`disable` 的功能 | 只有 `loop` | `loop` 與 `canvas`（`--help`） |
| `status` 的流程 | `design`、`loop` | loop 關閉時只列 `design`；另有 `--workspace`、可接環境關鍵字的 `--base-url`（`--help`） |
| `login` 旗標 | 只有 `--port` | 另有 `--api-key`，永久儲存 API key（`--help`） |
| `serve` 旗標 | 沒有 `--workspace` | 有 `--workspace`、`-w`（`--help`） |
| `feedback` 旗標 | 沒有 `--bucket` | 有 `--bucket`（`--help`） |
| `--workspace` | 全域旗標 | loop 關閉時只在 `serve`、`status`、`feedback` 出現（`--help`） |
| 執行檔 | 只寫 `stitch` | `stitch` 與 `stitch-mcp`（等同 `stitch mcp start`）（README、CHANGELOG） |
| `stitch dismiss insights` | 沒有列出 | 有，要先開啟 loop；旗標 `--concurrency`（預設 `5`）、`--dry-run`（README、loop 開啟時的 `--help`） |
| `priority`、`priorities`、`--priority` | 指令頁沒有列出 | loop 的舊名稱，保留為隱藏別名（README、CHANGELOG） |
| `--json` | `boolean`，輸出 JSON；範例卻傳入 JSON 內容 | 輸出 JSON，也接受原始 JSON 輸入（README 寫作 `--json [payload]`，`--help` 寫作 `--json=<json>`） |
| `--format` 預設 | 自動判斷 | README：在終端機中為 `table`；`--help`：自動判斷 |
| `--schema` | 寫入類顯示 schema，讀取類顯示欄位清單 | README 與資源動詞的 `--help`：印出 JSON Schema（Draft 2020-12） |
| `--dry-run` | 各指令自己的旗標；`stitch api` 用 `--dryRun` | README 列為全域旗標；`--help` 列在各指令底下，`stitch api` 用 `--dryRun` |
| `stitch github` 子指令 | `login`（別名 `auth`）、`install`（別名 `configure`）、`status`、`repos` | README：`login`、`configure`、`repos`、`status`；`--help`：同 Stitch 文件 |
| GitHub 與 `connection` | GitHub 用 `stitch github install` 連結 | README：`connection` 的例子包含 GitHub 與 Slack |
| `stitch api` 旗標 | `--dryRun`、`--filter`、`--force`、`--method`／`-X`、`--yes`／`-y` | README：`-X, --method`、`--json`、`--schema`、`-y, --yes`；`--help`：同 Stitch 文件，另列 `--json` |
| `stitch api` 範例路徑 | REST 端點清單用 `goals` | README 與 `--help`：`workspaces/<id>/loops` |
| 環境變數 | 另有 `STITCH_CANVAS_URL`、`STITCH_FORMAT`、`STITCH_QUIET`、`STITCH_NO_CACHE` | README 沒有列出這四個；CHANGELOG 另有 `STITCH_YOLO` |
| 畫布指令的憑證 | 一次 `stitch login` 同時驗證 Canvas 專案與 Workspace 工作流程 | README：可能除了 OAuth 還需要 API key（`MISSING_CANVAS_CREDENTIALS`）；CHANGELOG：錯誤訊息改為建議 `stitch login` |
| Loop 的穩定性 | `enable` 開啟的是實驗性功能 | README：Loop 預設關閉，指令、API、資源與旗標可能在版本間改變 |
| 函式庫 | 沒有列出 | README：匯出 `@google/stitch/ingest` 的 `defineIngest` |

## 完整欄位

加上全域旗標 `--schema` 可以在本機自我描述：寫入類指令顯示 schema，讀取類指令顯示欄位清單，例如 `stitch create --schema`。各指令的原文說明見 Stitch 文件的 [CLI Commands](https://stitch.google.com/docs/cli/reference/commands/)。
