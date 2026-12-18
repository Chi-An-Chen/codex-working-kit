# 安裝、合併設定與還原

[回到首頁](../README.md) · [工作方式與實例](workflow.md)

先選定要使用的 Codex 環境。以下用 `CODEX_HOME` 指 Codex 的設定目錄，未設定這個環境變數時預設為家目錄下的 `.codex`。不同環境分別操作。只安裝 Skill 可直接做第一節。

## 從本機安裝 Skill

將 [clarify-ambiguous-requirements](../skills/clarify-ambiguous-requirements) 整個資料夾複製到 `CODEX_HOME` 的 `skills` 目錄中，保留資料夾名稱。最後一層應是 `skills/clarify-ambiguous-requirements/SKILL.md`。有同名資料夾時先比對內容，避免蓋掉自訂版本。

在 macOS 或 Linux，從下載或解壓後的專案根目錄執行下列指令。若同名目錄已存在，第二個 `mkdir` 會停止這次複製。

```bash
name=clarify-ambiguous-requirements
dest="${CODEX_HOME:-$HOME/.codex}/skills"
test -f "skills/$name/SKILL.md" &&
  mkdir -p "$dest" &&
  mkdir "$dest/$name" &&
  cp "skills/$name/SKILL.md" "$dest/$name/"
```

另開對話，在 Codex CLI 輸入 `/skills` 檢查清單，或在提示中指定 `$clarify-ambiguous-requirements`。若未出現，重啟用戶端並確認安裝目錄。只想檢查理解是否正確時，在請求中加上「先不要實作」。

## 套用工作原則

要讓所有專案使用 [AGENTS.md](../AGENTS.md)，把它放到 `CODEX_HOME`。只想在一個專案使用時，放在該專案根目錄。已有指引時先備份，再合併需要的段落。請保留團隊的開發規範、建置命令和驗收條件。

檔案中的 Ponytail 指引只在你明確要求使用該外掛時才適用。這套設定和 Skill 都不需要安裝 Ponytail。

當同一層有非空的 `AGENTS.override.md`，Codex 會優先讀取它。若結果不符合預期，另開對話並檢查專案子目錄是否也有指引。詳見 [Codex 指引載入順序](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

## 合併模型偏好

[config.toml](../config.toml) 是可選的共用片段。以下是我採用的值，模型與可用選項依帳號、版本和環境而異。只想改推理強度時，只需合併前兩個推理欄位。

| 設定 | 值 | 用途 |
| --- | --- | --- |
| `model_reasoning_effort` | `medium` | 日常推理 |
| `plan_mode_reasoning_effort` | `max` | Plan Mode 推理 |
| `model` | `gpt-6.3-astra` | 預設模型，可保留你能使用的模型 |
| `model_context_window` | `500000` | 上下文視窗，換模型時先確認支援範圍 |
| `web_search` | `live` | 查對時效性資料 |
| `model_verbosity`、`personality` | `medium`、`pragmatic` | 回答詳略與風格 |
| `service_tier`、`model_reasoning_summary` | `default`、`auto` | 服務層級與推理摘要 |
| `features.memories` | `true` | 記憶功能開關，可依資料政策保留原值 |

1. 先備份現有的 `config.toml`。若是符號連結，先確認它指向的檔案。
2. 同名鍵直接改值。新增頂層鍵要放在第一個 `[表格]` 標頭前。若已有 `[features]`，在原區塊更新 `memories`，避免重複宣告。
3. 保留原有的沙箱、專案信任、MCP、外掛與通知設定。別把完整的本機設定提交到版本庫。

如果想讓 Codex 協助比對，開啟下載的專案後可貼上這一段。

```text
請先唯讀比對這個專案的 AGENTS.md、config.toml 與我目前的 Codex 全域設定。
只列出工作原則的差異，以及範例中同名偏好的變更。標出不相容的選項。
不要顯示其他本機設定、憑證或私人路徑。先給我合併建議，不要寫入。
```

## 驗證與還原

在支援下列命令的 Codex CLI 中，從專案外的目錄檢查啟動設定。此例使用 macOS 或 Linux shell。

```bash
codex app-server --strict-config --print-startup-config >/dev/null
```

結束碼為 0 代表啟動設定通過檢查。另開對話確認實際的模型和推理強度，並用[範例](workflow.md)檢查使用效果。遇到不支援的欄位，先查[設定參考](https://learn.chatgpt.com/docs/config-file/config-reference)，再決定是否保留。

要復原時，還原變更前備份，或只撤回這次新增的鍵與段落。要停用此 Skill，將其資料夾移出 `skills` 目錄後重啟 Codex。若採用其他安裝位置，也請檢查是否存在同名副本。詳見 [Codex Skills 說明](https://learn.chatgpt.com/docs/build-skills)。
