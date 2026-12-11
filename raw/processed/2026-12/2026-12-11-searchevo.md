---
url: https://arxiv.org/abs/2612.15230
source: Hugging Face Daily Papers
published: 2026-12-09
fetched: 2026-12-11
---

## 摘要
SearchEvo 讓 LLM 優化器在凍結模型權重下，演化開放網路搜尋 agent 的 harness（提示、工具介面、context 管理、迴圈控制）。小模型加上演化後的 harness，在報告生成基準上超過搭配六種外部 harness 的 552B 大模型（作者自報）。

## 詳細筆記
- **動機**：先前研究顯示換檢索介面能讓 BrowseComp-Plus 準確率差 14 點以上，換 context 管理能讓 SWE-bench 平均通過率由 28% 到 49%。現有 Harness 遞迴自我改進（RSI）在有確定性驗證器的任務（程式、數學）有效，但在開放網路搜尋會失敗：驗證失敗（檢索靜默出錯時模型改用參數記憶、LLM 評審有雜訊）、歸因失敗（工具、抽取、壓縮、預算互相耦合）、編輯失敗（長而低訊號的軌跡）。
- **方法**：七層分解——不可被優化器編輯的評測層（Sandbox 隔離任務與封鎖外網、Gateway 代理搜尋抓取並防洩題與停用跨輪快取、Judge 固定版本評分）；可演化層由下而上：L4 檢索工具、L3 證據記憶、L2 迴圈控制、L1 研究規劃。演化迴圈 Diagnose–Edit–Run–Gate：Evolver 只用 25% practice 切分，75% 留作一次性盲測；每次只提一個候選修改並預先聲明預期改善的訊號；Gate 三態（接受／回退／因基礎設施故障作廢重跑）；結果記入帳本，L1／L3 連續被拒時升級為 L2 的可執行迴圈碼（如有界多輪驗證）。
- **實驗**：凍結骨幹 DeepSeek-V4.1-Flash（552B MoE）、Qwen3.8-27B、Qwen3.5-9B；基準 DRACO、ResearchRubrics（報告生成）、BrowseComp100、WideSearch；對手為 Codex、Claude Code、Pi 等六種開源 harness。
- **結果**：只在 DRACO practice 上演化，盲測 DRACO：DeepSeek 66.2→77.2、Qwen3.8-27B 61.1→72.7、Qwen3.5-9B 37.2→53.1；零樣本遷移到 ResearchRubrics 最高 +15.9 點。演化後 27B 超過 DeepSeek 原 harness 6.5（DRACO）與 8.5（ResearchRubrics）點。DeepSeek 版 BrowseComp100 92.0%、WideSearch 82.5%。效率：工具呼叫減 2.4–6.1 倍、重複 URL 抓取減 84–88%、WideSearch 成本降 57% 且 F1 +7.7。案例：9B 從 11 行種子出發，8 次修改中 4 次被接受（目標導向頁面抽取、逐字事實帳本、先草稿後驗證兩階段控制器）。
- **限制**：僅文字型開放網路搜尋；網路會變動、需週期性再演化；權重凍結，未結合 RL；主表只用單一 LLM 評審（DeepSeek），僅前沿比較用 Opus 5 重評；數字皆自報。作者並警告更強自主網路 agent 的流量與未授權蒐集風險，建議網域存取控制與限速。

## 出現的術語
- harness：包住模型的執行框架（提示、工具、context 管理、迴圈）。
- RSI（recursive self-improvement）：自我遞迴改進。
- practice／blind split：演化用資料與一次性盲測資料。

## 可能相關的 wiki 頁面
- [[agent-harness]]、[[llm-agent]]、[[llm-as-judge]]、[[benchmark]]、[[rag]]
