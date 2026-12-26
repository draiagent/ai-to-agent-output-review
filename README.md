# AI 成品先檢查

AI 做完的報告、圖卡或影片，先獨立檢查。有問題就退回修正，複驗通過後再由人核准。

<p align="center">
  <img src="assets/independent-review-agent.png" alt="獨立驗收 Agent 任務圖卡" width="49%">
  <img src="assets/no-skipping-steps.png" alt="扮黑臉 Skill 技能圖卡" width="49%">
</p>

## 怎麼用

1. 準備待查成品版本、必做步驟、驗收標準和同版本的證據。
2. 依 [Agent 任務規格](agent/AGENT.md) 收件及派審，在獨立對話提供 [扮黑臉 Skill](skills/no-skipping-steps/SKILL.md) 與交接資料。
3. 依逐項報告安排修正、補件或送人工核准，並保留結果。

這是文件型 Agent 工作流程，可用兩個對話手動走一遍。從[週報示範](examples/weekly-report.md)開始。v0.2 起依變更與風險決定驗收深度，見[驗收也要算成本](docs/review-economics.md)。[社群文章〈AI 說「做完了」，你怎麼知道它沒漏做？〉](docs/blog.md)說明如何將同一套驗收流程用於週報、圖卡與影片。

## VAE 系列專案

| Repository | 核心定位 | 解決問題 |
|---|---|---|
| [ai-to-agent-vae](https://github.com/draiagent/ai-to-agent-vae) | VAE 核心方法論 | 如何設計 Agent 工程？ |
| [ai-to-agent-vae-framework](https://github.com/draiagent/ai-to-agent-vae-framework) | VAE 通用工程框架 | 如何建立完整工程架構？ |
| [ai-to-agent-vae-hybrid](https://github.com/draiagent/ai-to-agent-vae-hybrid) | VAE 混合式協作工程 | 如何實現雲地互補與資源配置？ |
| [ai-to-agent-osd](https://github.com/draiagent/ai-to-agent-osd) | 多 Agent 協作決策模型 | 如何選擇協作模式？ |
| [ai-to-agent-re-agent](https://github.com/draiagent/ai-to-agent-re-agent) | 工作流程拆解與重組 | 如何優化現有工作流程？ |
| [ai-to-agent-output-review](https://github.com/draiagent/ai-to-agent-output-review) | 獨立驗收與品質管理 | 如何確保交付成果符合需求？ |
| [ai-to-agent-vae-playbook](https://github.com/draiagent/ai-to-agent-vae-playbook) | VAE 專案啟動手冊 | 如何啟動專案，並把經驗留給下次？ |

## 發布資訊

- 版本 v0.2.0，2026-12-26。
- [版本紀錄](CHANGELOG.md)、[貢獻指南](CONTRIBUTING.md)、[發布說明](docs/release-v0.2.0.md)及[授權](LICENSE)（保留所有權利）。
- AI Coach 益力康陳董 x CGM Coach 血糖教練 | 2026 AI to Agent
