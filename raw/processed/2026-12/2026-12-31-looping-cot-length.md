---
url: https://arxiv.org/abs/2612.45939
source: Hugging Face Daily Papers（arXiv HTML 全文）
published: 2026-12-29
fetched: 2026-12-31
---

## 摘要
論文《Does Looping Really Reduce Chain-of-Thought Length in Reasoning LLMs?》檢驗 looped transformer（讓同一組層重複執行）所報告的「準確率更高、思維鏈更短」究竟來自「權重共享」本身，還是來自「每個 token 多算了幾輪」。在六個開放權重基底、相同長思維鏈 SFT 設定下，作者發現：當每 token 計算量嚴格相等時，不共享權重（untied）的版本在 7/7 配對中準確率都勝過共享版本。結論是權重共享本身除了省記憶體之外沒有額外好處，增益來自算力放大。

## 詳細筆記
背景：GLM-5.4 與 MiMo 等旗艦模型引入遞迴後，回報輸出縮短（GLM-5.4 在部分推理集約短 10–14%，MiMo 每回合少 11–36% token），社群因而認為「參數重用把推理內化到潛在空間，所以顯式 CoT 變短」。作者指出既有比較混雜了預訓練資料、基底能力、後訓練配方與每 token 計算量，無法判斷因果。

方法：所有變體都從同一個預訓練檢查點出發、用相同資料與超參數做長 CoT SFT。方法一：把預訓練好的 looped 模型「展開」成同深度但各層權重獨立的版本（Expanded），初始輸出完全相同。方法二：在標準非 looped 骨幹上比較 Vanilla、共享迴圈改裝（Shared-loop）與同深度的不共享成長版（Growth）。前者是近似等參數量比較，後者是嚴格等 FLOPs（等計算量）比較。共評估 16 個微調模型、六個推理基準的巨集平均。

結果：(1) 等計算量下，untied 在全部 7 組配對的準確率都高於 Shared，且整體回答更短。(2) Shared-loop 改裝仍優於單趟的 Vanilla，但原因是有效深度變 1.5–2 倍（新增參數 <0.5%），即算力放大。(3) 長度縮短的分解：「原本冗長又答錯、後來變短又答對」的翻轉佔總縮短量的 61.8%–91.9%；在兩者都答對且自然結束的軌跡上，另有 7.7%–19.0%（loop 改裝）或最高 21.1%（untied 成長）的次要縮短。

限制：只在長 CoT 的 SFT 後評估，未涵蓋 GRPO 這類結果獎勵強化學習；只做後訓練階段的解耦，沒有以相同 FLOPs 從頭預訓練；untied 版本需要更多參數記憶體。作者主張：looping 是「省記憶體的算力放大機制」，記憶體充足時直接加深（不共享）準確率更高。

## 出現的術語
- Looped Transformer：同一組層重複執行多次，用重複換深度。
- iso-FLOPs：兩個模型每 token 的計算量相同，用來公平比較。
- SFT：以示範資料做監督式微調。
- CoT（思維鏈）：模型先寫出推理步驟再答。

## 可能相關的 wiki 頁面
- [[looped-transformer]]、[[chain-of-thought]]、[[glm]]、[[fine-tuning]]
