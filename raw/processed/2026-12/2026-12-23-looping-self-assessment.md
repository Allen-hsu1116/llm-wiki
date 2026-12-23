---
url: https://arxiv.org/abs/2612.36998
source: Hugging Face Daily Papers
published: 2026-12-22
fetched: 2026-12-23
---

## 摘要
論文問：不增加輸出 token 的額外計算（looped 模型的遞迴深度），能否改善模型對自己答案的信心校準？結論是：能，且比拉高顯式推理強度更划算。（讀 arXiv HTML 全文。）

## 詳細筆記
- 模型：VarLoop，Inkling 2 Mini 的研究變體（26.4B 總參數／3.4B 活躍），可調遞迴深度 L=1,2,3,5 與推理強度 low/high/xhigh（共 12 組）。對照：Qwen3.6-35B-A3B、GPT-OSS-20B/120B。
- 評測：SimpleQA Verified、Natural Questions、HotpotQA、HLE 知識子集、GPQA Diamond、HLE 推理子集；指標含準確率、平均信心、ECE（校準誤差）、AUROC。
- 發現一：過度自信普遍存在，每個基準、每個設定信心都高於準確率；作答後信心平均再升 4.4 點而準確率幾乎不變。
- 發現二：深度 L=1→5 使六項基準準確率皆升；GPQA 準確率 58.6→75.3，信心僅升 1.1，ECE 22.0→7.5；錯誤答案的信心下降 3.3–6.4 點。
- 發現三：提高顯式推理強度往往讓對錯答案的信心一起上升，ECE 改善有限，且推理變長、猶豫詞增加。
- 發現四：成本效益——低強度下 1→2 個 loop 以 +8.6% 成本降低 6.3 點 ECE；5 loops（約 2.0×）平均 ECE 22.3，優於 1 loop 高強度（約 2.3×）的 30.3。
- 限制：核心只基於單一研究模型；成本是粗略代理；AUROC 結果不一致；以 LLM 評審批改。

## 出現的術語
- ECE：預期校準誤差，信心與實際正確率的落差。
- AUROC：信心能否區分對錯的指標。

## 可能相關的 wiki 頁面
- [[looped-transformer]]、[[reasoning-models]]、[[hallucination]]、[[benchmark]]
