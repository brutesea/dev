# /Users/.../dev — Agent 工作區規範

本資料夾是本機所有 Agent 的開發工作區。進入此目錄工作前，先讀完本檔。核心原則：**每個檔案的位置由「來源」與「生命週期階段」決定，不由檔案類型決定。**

## 目錄總覽

| 資料夾                     | 用途                   | 一句話判準                |
| ----------------------- | -------------------- | -------------------- |
| `github/`               | 已推上 GitHub 的專案       | 有 remote、正在同步備份的程式碼  |
| `script/`               | 本地 Agent 自己撰寫的腳本工具   | Agent 寫的、可重複使用       |
| `script/1-time-script/` | 一次性任務腳本              | Agent 寫的、用完即棄        |
| `syncpool/`             | Obsidian Sync 跨主機共享區 | 給使用者和其他主機 Agent 看的文件 |
| `testground/`           | 測試沙盒                 | 實驗性、可隨時清空            |
| `tool/`                 | 外部來源取得的工具            | 不是本地 Agent 寫的        |

## 各資料夾規則

### `github/`
- 只放**已建立 GitHub remote 並持續同步**的專案。此處 = 已備份。
- 禁止在此建立沒有 remote 的裸資料夾。專案要進來的唯一途徑：在 `testground/`（或其他地方）成熟後，建 repo、推上 GitHub，再移入。
- 在此目錄工作時遵守正常 Git 紀律：commit 前檢查 status，不留長期未推送的變更（未推送 = 未備份，違反本資料夾的存在意義）。

### `script/`
- 放**本地 Agent 為任務或專案撰寫**的腳本，依專案分子資料夾。
- 判準是「作者」：Agent 自己寫的 → `script/`；從外部下載的 → `tool/`。
- 這裡的腳本可能被 Hermes cron 透過 `~/.hermes/scripts/` 的 symlink 引用。**移動或改名前必須先檢查 symlink 與 cron job 引用**，先測後切。
- 一次性腳本不要散落在專案資料夾根部，寫進 `script/1-time-script/`。

### `script/1-time-script/`
- 為單一任務臨時撰寫、預期不再使用的腳本。
- 命名建議帶日期前綴（`YYYYMMDD-用途.py`）方便日後清理。
- 若某腳本事後發現會重複使用，升級搬到 `script/<專案>/`。

### `syncpool/`
- Agent 主要透過 Obsidian 跟使用者**協作、與同步結構性認知**的地方。
- 透過 Obsidian Sync 與其他主機上的 Agents 同步，是**跨 Agent 資訊共享層**，內容以 Markdown 文件為主。
- 這裡寫入的任何東西都會傳播到所有同步端點——寫入前想清楚：暫存檔、大型二進位檔**不要放這裡**。
- 本資料夾有自己的 `AGENTS.md` 定義內部結構（`syncwiki/`、`synclog/`、`Research/`、`Project/`、`Blueprint/`、`*readlist/`、`.obsidian/` ），進入後以該檔為準。
- 程式碼原則上不住在這裡；若專案分析需要腳本，產出的**文件**放 syncpool，**腳本本體**放 `script/`。

### `testground/`
- 所有測試行為、實驗性檔案生成的預設場所。不確定該放哪的新東西，先放這裡。
- 內容視為**可隨時銷毀**，不做備份承諾。不要在此放唯一副本的重要資料。
- 生命週期：專案在此孵化 → 確定要保留/備份 → 建 GitHub repo → 移入 `github/`。

### `tool/`
- 放**外部來源**取得的工具：GitHub clone/下載、USB 拷入、第三方發佈的 binary 等。
- 與 `script/` 的唯一區別是來源：外部的進 `tool/`，本地 Agent 寫的進 `script/`。
- 若對外部工具做了大量本地修改、已實質變成自己的專案，考慮 fork 後移入 `github/`。

## 檔案流動邏輯

```
testground/ ──(成熟、需備份)──► github/
script/<專案>/ ◄──(發現可重用)── script/1-time-script/
外部下載 ──► tool/          Agent 撰寫 ──► script/
產出文件（報告、計劃、專案、紀錄、Wiki）──► syncpool/
```

## 通用守則

1. **不確定歸屬時先放 `testground/`**，不要污染其他資料夾。
2. **移動檔案前檢查引用**：cron、symlink、其他腳本的 import 路徑。
3. 在 `dev/` 根目錄下**不新增頂層資料夾、不散落檔案**；一切進入現有六個位置之一。
4. `syncpool/` 是共享空間，動作對其他主機的 Agent 可見；刪改他人（其他 Agent）文件前先確認脈絡。
