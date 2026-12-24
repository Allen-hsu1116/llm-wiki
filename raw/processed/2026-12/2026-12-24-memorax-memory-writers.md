---
url: https://arxiv.org/abs/2612.37536
source: Hugging Face Daily Papers
published: 2026-12-22
fetched: 2026-12-24
---

## 摘要
〈Learning What to Remember〉主張長期記憶系統中的「記憶寫入器」應該訓練專用小模型，而不是用提示詞操控通用 LLM。作者以 Qwen3.5-9B 微調出 MemoraX W1，可在品質與記憶體長度間取捨。（僅讀摘要頁，HTML 全文未取得。）

## 詳細筆記
- 問題：agent 的長期記憶需要一個元件把過往互動萃取成可日後檢索的記憶。通用 LLM 靠提示詞很難同時兼顧完整性、結構一致性與成本：寫太多拖高下游 token 用量，寫太少則漏掉日後需要的事實。
- 方法：MemoraX W1 是由 Qwen3.5-9B 微調的記憶寫入模型，採統一的五欄位記憶格式（可追溯），搭配內容驅動、多路徑的資料管線產生監督資料，另釋出評測框架與私有基準 MemoraX-MemBench。
- 訓練：先 SFT，再兩階段 RL（強化學習），兩階段共用「下游回答品質 − 輸出長度懲罰」的獎勵，只是權重不同：第一階段重品質得 Quality Writer，第二階段重長度控制得 Efficient Writer。
- 數字：在三個內部監控集上，Efficient Writer 的序列化記憶 token 比 Quality Writer 少 52.1%，代價是離線 QA 平均降 3.13 分。固定回答模型與評審後，在 MemoraX-MemBench 與 8 個公開基準上最高分都由使用其中一種寫入器的記憶系統取得（摘要未列細節）。
- 另有離線實驗把兩種模式合成單一模型（方向性偏好最佳化＋雙教師蒸餾），以 system prompt 切換品質／效率。
- 限制：主要基準與監控集為私有、效率只相對單一基準、評估依賴固定回答模型與評審，結果不一定可遷移。

## 出現的術語
- SFT：用範例監督微調
- RL：以獎勵訊號訓練
- 蒸餾：讓一個模型學另一個的行為

## 可能相關的 wiki 頁面
- [[agent-memory]]、[[reinforcement-learning]]、[[distillation]]、[[fine-tuning]]
