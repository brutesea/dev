# /Users/gnosis/dev Agent 操作規範

## 定位

`/Users/gnosis/dev` 是本機 Agent 的工程工作區，不是雲端文件庫。

分類依三個軸判斷：

| 軸 | 問題 | 影響 |
|---|---|---|
| 來源 | 自己寫的、外部取得的、其他 Agent 同步來的？ | 決定放 `github`、`script`、`tool`、`syncpool` |
| 生命週期 | 一次性、測試中、長期維護、已發布？ | 決定放 `1-time-script`、`testground`、`github` |
| 同步方式 | GitHub、Obsidian Sync、本機-only？ | 決定備份責任與可否放程式碼 |

核心規則：**程式碼用 GitHub 備份；文件用 syncpool 同步；實驗用 testground 隔離；外部工具用 tool；本地任務腳本用 script。**

## 目錄契約

| 目錄 | 用途 | 可放 | 不可放 |
|---|---|---|---|
| `/Users/gnosis/dev/github` | 已上傳到 GitHub、需要版本備份的專案 | 使用者自己的 repo、已準備長期維護的產品/工具/網站、部署來源碼 | 未初始化 git 的草稿、一次性腳本、外部工具原始 clone |
| `/Users/gnosis/dev/script` | Agent 為任務或專案撰寫的本地腳本 | cron/wrapper 會呼叫的腳本、任務輔助程式、專案周邊 automation | 第三方 clone、可獨立發布的產品 repo、大量實驗垃圾 |
| `/Users/gnosis/dev/script/1-time-script` | 單次任務腳本 | 一次性轉檔、批次修補、臨時資料清洗腳本 | 會被 cron 呼叫的長期腳本、需要版本管理的專案 |
| `/Users/gnosis/dev/syncpool` | 透過 Obsidian Sync 與其他主機 Agents 共享的文件池 | Markdown、研究筆記、計畫書、交付文件、同步日誌、小型靜態附件 | `.git` repo、`node_modules`、長期程式碼專案、venv、建置產物堆積 |
| `/Users/gnosis/dev/testground` | Agent 測試場 | spike、臨時 repo、可刪測試檔、工具驗證、最小垂直實驗 | 已需要備份的正式專案、使用者指定保留的唯一資料 |
| `/Users/gnosis/dev/tool` | 外部來源工具庫 | GitHub clone、下載/USB 匯入工具、第三方框架、獨立工具 venv | 使用者自己的產品 repo、一次性本地腳本、應進 syncpool 的純文件 |

## 決策規則

### 新東西放哪裡

| 情境 | 目標位置 |
|---|---|
| 使用者/Agent 正在探索可行性 | `/Users/gnosis/dev/testground/<name>` |
| 實驗確認要保存、部署、協作或備份 | 搬到 `/Users/gnosis/dev/github/<name>`，建立 GitHub repo |
| Agent 為某任務臨時寫腳本 | `/Users/gnosis/dev/script/1-time-script/<task-name>.py` |
| Agent 寫出會被重複呼叫的本地 automation | `/Users/gnosis/dev/script/<script-name>` |
| 從外部下載/clone 工具 | `/Users/gnosis/dev/tool/<tool-name>` |
| 要給其他 Agents 讀的文件 | `/Users/gnosis/dev/syncpool/<doc-area>` |

### 資料移動邏輯

| 從 | 到 | 條件 | 必做檢查 |
|---|---|---|---|
| `testground` | `github` | 專案需要備份、部署、版本史或跨機協作 | 建 git、寫 `.gitignore`、移除秘密、推 GitHub、clone round-trip 驗證 |
| `testground` | `script/1-time-script` | 實驗結果只是單次任務腳本 | 保留任務名與日期脈絡；刪除無用輸出 |
| `script/1-time-script` | `script/<name>` | 腳本被第二次需要、將進 cron/wrapper、或成為穩定工具 | 補 README/用法；固定輸入輸出；檢查絕對路徑 |
| `script/<name>` | `github/<name>` | 腳本長成可發布專案或需要 GitHub 備份 | 初始化 repo；補測試/README；推 GitHub |
| `tool/<name>` | `github/<name>` | 外部工具被 fork 成使用者自己的維護版本 | 確認 license；改 remote；記錄 upstream；不可覆蓋原 clone 來源脈絡 |
| `syncpool` | `github` 或 `tool` | 偵測到實際程式碼 repo、venv、build pipeline | 先告知使用者，不自動搬；確認目標分類後再行動 |

## 操作鐵律

1. 進入 `/Users/gnosis/dev` 後，先讀本檔；進入子 repo 後，再讀該 repo 的 `AGENTS.md`、`CLAUDE.md`、`.cursorrules`。
2. 不憑記憶判斷目錄名。動作前檢查實際存在的路徑：`github`、`script`、`syncpool`、`testground`、`tool`。
3. 不把程式碼專案放進 `syncpool`。Obsidian Sync 適合文件，不適合 git working tree、venv、`node_modules`、大量 build artifacts。
4. 不在 `github` 放未推上 GitHub的長期專案。若尚未推，明確標記狀態，或先留在 `testground`。
5. 不在 `tool` 修改外部工具到失去 upstream 可追蹤性。需要改造時 fork/複製到 `github`，保留原工具在 `tool`。
6. 不把一次性腳本散落在 repo 根目錄。任務型腳本放 `script/1-time-script`，專案內必要腳本放該 repo 自己的 `scripts/`。
7. 不自動搬動使用者資料。分類不正確時先回報；取得明確批准後再移動。
8. 搬動任何含 venv、symlink、cron wrapper、hardcoded path 的資料夾前，先盤點絕對路徑依賴。
9. 本機秘密只放本機 config 或未追蹤檔。推 GitHub 前必查 `.env`、token、cookie、個人資料、真實資料集。
10. 建置產物原則上不 commit。zip、dist、binary 走 release 或可再生流程；例外需寫明理由。

## GitHub repo 驗收

將專案放入 `/Users/gnosis/dev/github/<name>` 前，至少完成：

1. `git remote -v` 指向 GitHub。
2. `.gitignore` 先於首次大量 `git add` 寫好。
3. README 不含本機絕對路徑與秘密。
4. 測試/建置/語法檢查至少跑過一個真實 gate。
5. `git ls-remote origin main` 與本機 `HEAD` 對齊，或明確說明分支差異。

## syncpool 邊界

`/Users/gnosis/dev/syncpool` 是跨主機 Agent 文件同步層。

允許：

- `.md` 計畫、研究、手冊、日誌
- 小型圖片、圖表、交付附件
- 專案說明與分析輸出快照

避免：

- `.git/`
- `node_modules/`
- Python venv
- 大型 raw data
- 可重建的 `dist/`、`build/`、zip
- 會被頻繁寫入的資料庫檔

若任務需要在 syncpool 內撰寫專屬規則，建立 `/Users/gnosis/dev/syncpool/AGENTS.md`，只描述同步文件池的邏輯，不覆蓋本檔的工程分類規則。

## testground 使用法

`/Users/gnosis/dev/testground` 可破壞、可重建、可丟棄。

適用：

- 套件可行性測試
- API spike
- GUI/CLI harness 驗證
- 小型原型
- 大量臨時輸出

完成後只有三種結局：

1. 無價值：刪除或留待使用者確認清理。
2. 有一次性價值：抽出腳本到 `script/1-time-script`。
3. 有長期價值：整理成 repo 到 `github`。

## script 使用法

`script` 是本機 Agent 工具層，不等於外部工具倉庫。

長期腳本應包含：

- 腳本入口
- 最小 README 或檔頭用途說明
- 所需環境變數列表
- 輸入/輸出位置
- dry-run 或 limit 模式，若會批次改資料

cron/wrapper 腳本搬動後必查：

- `/Users/gnosis/.hermes/scripts`
- 相關 cron job 設定
- venv `pyvenv.cfg`
- `bin/*` shebang
- symlink 解析是否仍有效

## tool 使用法

`tool` 以「來源可追蹤」為優先。

外部 clone 保留 upstream remote；本地 patch 必須能說明：

- 改了什麼
- 為什麼不直接 upstream
- 是否會被 `git pull` 覆蓋
- 若要長期維護，何時 fork 到 `github`

## 分類異常回報格式

只回報，不擅自移動：

| 路徑 | 判斷 | 風險 | 建議 |
|---|---|---|---|
| `/Users/gnosis/dev/syncpool/example-repo` | syncpool 內有 `.git` | 同步衝突、跨機 working tree 分裂 | 確認後移到 `tool` 或 `github` |

## GitHub 結構模板

Git 不追蹤空資料夾。要讓其他主機 clone 後保留本模板的目錄結構，各空目錄中的 `.gitkeep` 是必要的結構佔位標記，不代表實際專案檔、資料或工具。日後把真實內容放入對應目錄時，可移除該目錄內的 `.gitkeep`。

## 最小工作流程

1. 判斷任務型態：文件、實驗、產品、腳本、外部工具。
2. 選定目錄。
3. 先讀既有 repo/目錄規則。
4. 執行任務。
5. 實測輸出。
6. 若產生可長期保留的成果，按本檔分類升級。
7. 回報完整路徑、實測證據、分類異常。

by gpt-5.6-luna
