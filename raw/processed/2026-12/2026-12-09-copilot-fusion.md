---
url: https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
source: Hacker News（GitHub Blog）
published: 2026-12-07
fetched: 2026-12-09
---

## 摘要
GitHub Copilot Fusion 是正式發布的多模型 coding agent（前身為研究預覽 Project HydraFusion）：每一回合動態決定用哪些模型、怎麼合作、各用多少推理強度。GitHub 自報 Max 檔在 Artificial Analysis Coding Agent Index 與 Terminal-Bench 4.1 排名第一，成本約為 Claude Code＋Opus 5.5 的三分之一。

## 詳細筆記
**想法**：一個長任務可能有數百次模型呼叫，多數是例行工作。Fusion 只把昂貴能力用在決定成敗的呼叫。使用者選 Standard／High／Max 三檔，各檔是「成本權重＋允許的計畫集合」（Max 允許 150+ 種計畫）。

**怎麼運作**：每回合選一個「計畫」＝工作流程模式＋各角色的模型與推理強度。三種模式：Single（一個模型做完，多數回合如此）；Cascade（便宜模型先做，唯讀 judge 打 1–5 分，≥3 接受，否則交給更強模型修）；Critique（一個模型起草、最多三個不同模型家族的 critic 審查、原模型修訂）。以回合需求評分後查決策表選計畫。

**快取問題**：中途換模型會讓新模型以全價重讀整段歷史（快取讀取約為新讀取價的十分之一），早期遙測顯示角色切換使 cache 命中大降。因此維持一個「root」模型擁有對話，judge／critic 只提供回饋，預設不換 root，只有任務真的改變才換；線上實驗使 root 切換從 52% 回合降到 37%。重新比對近期使用者訊息使使用者流失降 10.5%，成本 +7%。

**基準（自報，截至 12-04）**：Artificial Analysis Coding Agent Index v2.1：Fusion Max 60 分、17 個 agent 第一，每任務 $4.13；Claude Code＋Opus 5.5(max) 58 分、$12.61，Fusion 便宜約 67%、token 約一半（7.7M vs 15.9M）、時間少於一半（30 vs 66 分）。Terminal-Bench 4.1：71.2%，領先 Claude Code（Opus 5.5 或 Fable 5.2 max）5.4 點，評測總成本 $2.0k vs $4.7k／$16.5k。cache 命中率 95%。

**成本與限制**：按各模型標準價計費；至 2026-12-31 付費方案模型費 7 折。AA 成本用 API 牌價。多輪對話任務沒有任何工作流勝過最佳單一模型；學習式路由器在離線很強但線上表現較差；結果集中在終端機類任務。

## 出現的術語
- 路由（routing）：依任務挑選要用哪個模型。
- judge／critic：用另一個模型評分或審查輸出（見 llm-as-judge）。
- prompt caching：重用已處理過的前綴以降價。
- Terminal-Bench：評測 agent 在終端機完成任務的基準。

## 可能相關的 wiki 頁面
- [[github-copilot]]、[[agent-harness]]、[[llm-as-judge]]、[[llm-agent]]、[[claude-models]]、[[benchmark]]
