---
url: https://arxiv.org/abs/2612.02442
source: Hugging Face Daily Papers（140 upvotes）
published: 2026-12-01
fetched: 2026-12-02
---

## 摘要
Microsoft Research Asia 等人的論文《Freehand: The Bitter Lesson Comes to Agent Harnesses》主張：對前沿模型而言，harness（包住模型的執行迴圈）事先替模型做的決定反而成為籠子。Freehand 只給模型一個 shell、可自行編輯的記憶檔與一個用量儀表，其餘由模型決定。

## 詳細筆記
- 論點：主流 harness（Codex、Claude Code、Gemini CLI、Pi）預先決定三件事——策略（prompt 規定做法）、執行（固定工具集與逾時）、記憶（達門檻自動 compaction 壓縮）。這些預設對弱模型是拐杖，對強模型是限制（Bitter Lesson：內建人類知識終被通用方法超越）。
- 設計：(1) 單一 bash 介面，模型自訂每個指令逾時，可等長計算而非輪詢；例：30 秒固定逾時使一次 Terminal-Bench 任務變成 334 次輪詢，成本超過十倍。(2) 記憶即檔案：對話歷史以供應商原生訊息格式存成可編輯檔，模型用 shell 修剪、濃縮、存檔，甚至插入截圖給自己看。(3) 儀表：每回合回報 context 大小、token、成本、時間，只報告不指揮。系統提示僅約 200 字，描述執行環境、不規定流程。
- 結果：五個領域、三個前沿模型家族共 11 種設定，全部勝過各家第一方 harness，平均高 5.1 分、成本低 49%；同機重跑時其他 harness 慢 17–62%。也勝過 OpenCode、Pi、DeepSeek Harness 與僅有 bash 但仍固定流程的 mini-swe-agent。較弱模型上則第一方 harness 反勝。消融顯示準確率提升來自移除預設流程與工具，成本節省來自自管記憶。
- 限制：結論限於前沿模型；為作者自報；程式碼在 microsoft/FreeHand。

## 出現的術語
- harness：包住模型的 agent 迴圈（送 context、執行動作、回傳觀察）。
- compaction：context 將滿時壓縮舊歷史。

## 可能相關的 wiki 頁面
- [[agent-harness]]、[[llm-agent]]、[[agent-memory]]、[[context-window]]
