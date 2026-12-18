# Codex Working Kit

我用 Codex 寫程式、排查問題，也用它規劃研究。這裡分享我的日常設定，以及我怎麼讓 Codex 在動手前分清楚「我想改善的結果」和「我猜可能有效的做法」。

例如，我說「搜尋太慢了，幫我加快取」，接著又補了一句「其實是打字很快時，舊結果會蓋掉新結果」。這時我希望 Codex 先查請求回傳的順序。即使快取讓每個請求都更快，畫面仍可能顯示錯的內容。

## 挑一部分開始

| 想調整的行為 | 使用的檔案 | 我的做法 |
| --- | --- | --- |
| 平常如何做決定、驗證和回報 | [AGENTS.md](AGENTS.md) | 可逆的決定直接做，關鍵取捨才提問。研究結論要有相稱的證據。 |
| 一般任務與規劃的推理強度 | [config.toml](config.toml) | GPT-6.3 Astra 日常用 `medium`，Plan Mode 用 `max`。 |
| 如何處理口述、自我更正與矛盾需求 | [clarify-ambiguous-requirements](skills/clarify-ambiguous-requirements/SKILL.md) | 有多種解讀且會改變結果時，先找證據，再問仍無法判斷的問題。 |

三者可以分開使用。只想試 Skill 的話，保留你原來的模型和全域指引即可。

## 先試一次需求釐清

在有 Skill Installer 的 Codex 對話中貼上這一行即可安裝。

```text
$skill-installer 請安裝 https://github.com/Chi-An-Chen/codex-working-kit/tree/main/skills/clarify-ambiguous-requirements
```

已下載 ZIP 或 clone 專案的讀者也可以[從本機安裝](docs/setup.md#從本機安裝-skill)。安裝後另開對話，試著提出兩個可能衝突的要求。

```text
$clarify-ambiguous-requirements
搜尋每筆都要顯示，但畫面只能保留最後一次查詢。請幫我釐清驗收條件，先不要改程式。
```

一個有用的追問是「先送出 A、再送出 B，若 B 先回來，A 晚到時還能改變畫面嗎？」這個答案會直接影響程式和測試。日常使用可省略 Skill 名稱，讓 Codex 自行判斷是否載入。

## 接著讀

- [安裝、合併設定與還原](docs/setup.md) 說明檔案放哪裡、哪些偏好可保留，以及如何驗證。
- [工作方式與實例](docs/workflow.md) 用除錯、研究和小修改說明何時需要釐清、何時直接做。

這份設定只列出共用偏好。帳號、憑證、專案權限和工具連線由各自的環境管理。
