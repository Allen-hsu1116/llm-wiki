---
url: https://openai.com/index/reconstructing-molecular-structures-with-ai
source: OpenAI News
published: 2026-12-10
fetched: 2026-12-10
---

## 摘要
OpenAI 與 Ligo Biosciences 推出 CryoAnalysisBench（100 個冷凍電子顯微鏡分析任務），並報告 GPT-6.2 Astra 在 Codex harness 中多半能接近專家水準。結果為 OpenAI 自報，僅展示精選案例。

## 詳細筆記
- **基準**：100 題＝50 圖譜重建、30 原子模型建構、10 從原始影片到原子模型的完整流程、10 局部解析度改進；涵蓋所有點群對稱類別、40 kDa 到 3.4 MDa 的複合體，含完整腺病毒顆粒。agent 在無網路的隔離容器中執行，與專家結構比對評分。
- **模型**：GPT-6.2 Astra 於標準 Codex harness。許多回合沒有 RELION、Coot 等專用軟體，Astra 自行寫 GPU 加速的動作校正、粒子分類與精修工具。
- **結果**：三個標準樣本的校正半圖解析度與已公布值相差 0.1 Å 內（apoferritin 1.50 Å、β-galactosidase 1.76 Å、20S proteasome 2.03 Å）；70S 核糖體 2.68 Å（公布 2.9）；MAVS CARD 纖維 2.10 Å（公布 4.2）。模型建構 80% 以上複合體 Cα lDDT ≥0.85；兩個案例的立體衝突與 MolProbity 分數優於已公布結構。沒有專用工具時，圖譜重建平均耗時約一半。
- **限制**：主要在較簡單的複合體達專家水準；失敗案例多因早期決策拖累後續，需要更好的中間結果評估；頁面無完整統計，與 GPT-6.2 Sol 的比較只在圖中無數字。

## 出現的術語
- cryo-EM：冷凍電子顯微鏡，用電子成像推算蛋白質等分子的 3D 結構。
- Å（埃）：解析度單位，數字越小越精細。

## 可能相關的 wiki 頁面
- [[openai]]、[[gpt]]、[[llm-agent]]、[[agent-harness]]、[[benchmark]]
