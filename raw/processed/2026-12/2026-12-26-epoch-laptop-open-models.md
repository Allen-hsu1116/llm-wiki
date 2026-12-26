---
url: https://epoch.ai/data-insights/laptop-open-models-eci-gap
source: Hacker News（Epoch AI）
published: 2026-12-22
fetched: 2026-12-26
---

## 摘要
Epoch AI 以自家 Epoch Capabilities Index（ECI）估算：參數少於 40B、可在筆電執行的最佳開放權重模型，平均比前沿模型晚約 11.2 個月達到同等能力。一般能力落後約一年，但離線事實記憶（SimpleQA Verified）落後約 28 個月。

## 詳細筆記
- 自 2024-01 起，<40B 開放模型紀錄從 116.1（phi-3-small，2024-04）升到 156.3（Meta Muse Glimmer 1.5，2026-12-18）；前沿紀錄 177.4（GPT-Ada，2026-12-21）。
- 前沿趨勢每年約 +17.2 ECI，小型開放模型約 +13.5，所以落後時間從 6.3 個月擴大到 16.2 個月；若趨勢延續，筆電級開放模型約 2027 年中（5–11 月）追上 Claude Fable 5（163.6）。
- 分項差異大：agentic coding 與 STEM 推理（Terminal-Bench 4.1、FrontierCode 2.0、CritPt v2）只落後約 5–7 個月；SimpleQA Verified 落後約 28 個月。29 個開放模型中，log 參數量解釋約 73% 的 SimpleQA 變異，發布日期幾乎不解釋——事實記憶主要取決於模型大小。
- 硬體實測：48GB MacBook Pro（M5 Pro）跑約一小時 coding agent 任務，Muse Glimmer 1.5、Inkling 2 Mini、Qwen4 35B-A3B 都支援 ≥256K context 並在一小時內完成；生成速度 38.3／71.9／157.4 tokens/s。
- 量化影響：Gemma 4 31B 全精度 145.9 vs 4-bit QAT 145.4；Muse Glimmer 1.5 INT4 154.7 vs 156.3，差距在誤差內（僅三組比較）。
- 作者歸因進展來源：multi-token prediction、卸載 n-gram 查表、稀疏／線性注意力、層迴圈、MoE。
- 限制：只含可下載的開放模型；部分基準的前沿分數缺漏，落後為下界；硬體測試只有單一任務；外推假設硬體等級不變。

## 出現的術語
- ECI：Epoch 把多個基準合成的單一能力指數
- QAT：量化感知訓練，訓練時就考慮低位元
- GGUF：llama.cpp 使用的量化模型檔格式

## 可能相關的 wiki 頁面
- [[open-weights]]、[[quantization]]、[[benchmark]]、[[meta-muse]]、[[qwen]]、[[mixture-of-experts]]、[[looped-transformer]]、[[linear-attention]]
