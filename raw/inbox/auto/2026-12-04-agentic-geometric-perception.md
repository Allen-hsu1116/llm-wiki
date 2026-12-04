---
url: https://arxiv.org/abs/2612.06322
source: Hugging Face Daily Papers
published: 2026-12-04
fetched: 2026-12-04
---

## 摘要
論文主張 3D 幾何感知（從影像／影片還原 3D 結構與運動）不該用固定推論流程，而應把推論當成「對每個樣本搜尋程式」：讓現成 coding agent（Codex、Claude Code 等）拿現有視覺模型當工具，針對單一輸入寫碼、交叉驗證、渲染檢查。12 項任務 13 個基準上，多數設定勝過最強既有方法。（讀 HTML 前 100K 字元）

## 詳細筆記
動機：feed-forward 網路一次前向、test-time optimization 最小化預設目標，在長尾輸入（視角重疊少的位姿、鏡頭急動的點追蹤）會失敗且不知道自己不可靠。
做法：每個樣本由 agent 取得影像／影片、自然語言任務描述與工具（VGGT-Ω、MoGe-3、CoTracker3、AllTracker、FoundationStereo 等），在共用的極簡 harness 中寫碼執行；無任務微調、無 few-shot、不接觸真值；每樣本一張 H100、限時 60–180 分鐘、獨立容器。
結果（16 個設定）：GPT-6 Astra 在 15 個勝過最強既有方法，Claude Opus 5.5 全部 16 個，Gemini 4 Argon 14 個，開放權重 Kimi K3.1 只有 5 個，顯示強烈依賴底層模型推理能力。相對旋轉誤差 11.99→7.78；內參召回 41.3%→68.3%；視覺里程計 ATE 22.8→13.5 cm；3D 點追蹤 26.4→36.0；無框 6D 位姿 34.4→70.8；立體 EPE 4.29→0.87、光流 EPE 12.77→2.21；metric depth 幾乎無增益（HAMMER 反而差 4%）。對照：每樣本「事後挑最佳既有方法」的 oracle 在 15 設定中有 12 個仍輸 agent；agent 寫的固定程式套到新輸入則 13/15 輸給逐樣本推論；不用任何學習型工具仍多勝；提高 reasoning effort 多數有益。
限制：中位每樣本 7–43 分鐘（feed-forward 只要幾秒）；結果依模型而異；驗證訊號不足時（單張深度尺度）會選到更差的輸出；大型基準只取固定種子子集；作者稱與快速 feed-forward 互補而非取代。

## 出現的術語
- Test-time optimization：推論時針對單一輸入再做最佳化
- Feed-forward：一次前向計算直接輸出
- Harness：包住模型的工具／迴圈框架

## 可能相關的 wiki 頁面
- [[llm-agent]]、[[agent-harness]]、[[reasoning-models]]、[[claude-models]]、[[gpt]]、[[gemini]]
