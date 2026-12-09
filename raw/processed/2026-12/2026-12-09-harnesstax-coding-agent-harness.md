---
url: https://arxiv.org/abs/2612.05657
source: HF Daily Papers（arXiv 全文 HTML；僅讀前 10 萬字元）
published: 2026-12
fetched: 2026-12-09
---

## 摘要
HarnessTax 固定模型、只換 harness（Claude Code、Codex CLI、極簡的 Pi），在 8 個模型與 4 個基準共約 7,092 次主要 run 上比較。發現同一模型下 harness 對成功率影響很小，但對成本可差數倍（中位數 1.33×、最高 5.1×）。

## 詳細筆記
**問題**：coding agent = 模型 + harness（組請求、執行工具、管 context、設限制的軟體層）。雖然 Claude Code／Codex／Cursor 被廣泛使用，卻缺乏證據顯示 harness 各部分對成本與成功率的貢獻。

**方法**：比較 Claude Code、Codex CLI、開源 Pi（僅 read/write/edit/bash 四個工具），Cursor CLI 只測子集；8 個模型（Claude Fable 5、Opus 5.5、Opus 4.8、Sonnet 4.6、Haiku 4.5、GPT-5.6 Sol／Luna、開放權重 Kimi K3）。以任務配對、精確 sign-flip 檢定（5%，Holm 校正）；只有在資料排除了 >10% 的差距時才稱成功率「相近」，此時「harness tax」＝兩者每 run 平均成本比。並把每次呼叫成本拆成前綴（system prompt、工具定義、任務）與累積 context，另做單一元件的受控實驗。基準：SWE-bench Lite、Terminal-Bench 2.0（短任務）、Terminal-Bench 4.0、TB-Science 0.1（長任務，中位約 2 小時）。共釋出 11,887 次 run。

**數字**：36 組成功率相近的比較，中位 harness tax 1.33×、最高 5.1×；TB4 用 Fable 5 時 Claude Code 成本為 Pi 的 2.1×，但成功率無顯著差距無顯著成功率差；固定模型換 harness 成功率標準差 1.8 點、換模型則 15.9 點；成本差 1.5× vs 3.0×；Codex 開 subagent 成本在 TB2 高 3.0×、TB-Science 高 14.2×（max effort）卻無顯著成功增益；Claude Code 壓縮門檻降到 64.8K token 使成功率降 13–24%；工具輸出上限 2,000 token 讓成本降 14–26% 且成功率無顯著變化。

**發現**：成本差異在 72 組中 51 組顯著，成功率僅 2 組；Pi 在每個基準都位於成本-成功率 Pareto 前緣；模型在非原廠 harness 常也有競爭力且更便宜；短任務成本主因是前綴（含從未呼叫的工具定義），長任務主因是累積 context（每次工具輸出會在後續每次呼叫重複計費）；成功率差異多來自系統級細節（Pi 缺圖片縮放、bash 無預設逾時；Codex 對被拒請求重試；Claude Code subagent 去抓基準資料）。

**限制**：基準公開、可能已被訓練汙染；未測使用者體驗、安全與真實 session；只測三個通用 harness；未偵測到差異不等於相同（小基準僅約一半機率偵測到真實 10% 差距）。

**主張**：模型決定能解什麼問題，harness 決定成本（可差數倍）；只報成功率的評測會漏掉成本；額外複雜度很少提升成功率。

## 出現的術語
- harness：包住模型、負責執行工具與管理 context 的程式層。
- subagent：主 agent 派出的子 agent，各自有獨立 context。
- compaction：把舊對話壓成摘要。
- Pareto 前緣：沒有其他選項能同時更便宜又更準的集合。
- prompt caching：重用已處理過的前綴，降低重複計費。

## 可能相關的 wiki 頁面
- [[agent-harness]]、[[llm-agent]]、[[claude-models]]、[[kimi]]、[[benchmark]]、[[kv-cache]]
