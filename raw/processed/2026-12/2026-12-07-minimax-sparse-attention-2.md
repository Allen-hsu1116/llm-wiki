---
url: https://arxiv.org/abs/2612.07395
source: Hugging Face Daily Papers
published: 2026-12-03
fetched: 2026-12-07
---

## 摘要
MiniMax 發表 Sparse Attention 2（MSA2），是 MiniMax-M4（2.74T MoE）所有 attention 層採用的稀疏注意力。核心主張：只減少理論運算量不保證變快，必須把演算法、GPU kernel 與訓練系統一起設計。報告 KV cache 相對 M3 縮小 4 倍，FP8 解碼的 sparse attention 吞吐最高 8 倍。（僅讀到全文前 100K 字元，未讀結論與限制章節。）

## 詳細筆記
長上下文 agent（讀整個 repo、瀏覽網頁）使 attention 成為訓練與服務的主要成本。稀疏注意力讓每個 query 只看被挑選的少數 token。作者指出，現代 GPU 的實際效率取決於矩陣單元的運算強度、做指數運算的特殊函數單元（SFU）吞吐，以及運算／通訊／記憶體搬運的協調，所以單純降 FLOPs 不一定變快。

MSA2 沿用 v1 的雙分支設計並重做兩個分支。主分支是共享 KV 的 MQA：128 個 query head、僅 1 個 KV head，每個 token 只存一個 256 維向量同時當 key 與 value；以 16 token 為一個 block，每個 query 選 128 個 block（2,048 token 預算）。head 維度加到 256 才足以讓共享向量同時承擔兩種角色（128 維時 loss 有持續差距，256 時消失）。value 使用「無 rotary」的 192 維，避開 RoPE 在 BF16／FP8 低精度下的捨入問題。

索引分支（indexer）有 16 個 index query head 與 1 個共享 index key head，以 block 內跨 head、跨 token 的最大 raw logit 當分數，避免指數運算，只需矩陣乘與 max 歸約；以 KL 蒸餾損失對齊主分支的 attention 分佈，跨 head 共用 normalizer。Softmax Pool 每 4 個 index key 合成 1 個，索引 cache 與打分成本降 4 倍。

「Indexer lookahead」：第 n 層的 indexer 讀第 n−2 層的 hidden state，使索引打分與 KV block 載入離開關鍵路徑，讓完整 KV cache 可卸載到主機記憶體。訓練中途切換到 lookahead，LM loss 平均只升約 0.002、無尖峰；RULER-128K 多 key 檢索在 17.5K 迭代達 99.8%。但 training-free 的 lookahead 會讓 RULER-32K 多 key 準確率由 81.8% 掉到約 70%，需要重新訓練。直接重用前層的 block 選擇則使檢索崩到近 0。

系統面：自寫 sparse attention、Top-k、sparse KL loss 的 kernel；context-parallel 訓練系統 MagiSparse 平衡 causal 工作量並重疊 KV 通訊。關鍵數字：每 token 每層 KV cache 比 MiniMax-M3 少 4 倍；相對 MSA v1，BF16 前向 3.98×、BF16 反向 1.54×、FP8 prefill 4.48×、FP8 decode 8.00×；512K token 訓練批次的每層 KV 通訊降 68.7%，剩餘跨節點流量再降 77.2%。評測含 MMLU、BBH、GSM8K、BigCodeBench、RULER、AgentCompany、SWE-bench Verified。限制：多數消融用小模型，推到前沿規模主要靠 M4 部署佐證；缺少跨 head 正則時 normalizer 在大規模訓練中漂移、檢索崩潰；lookahead 使約 13% block 選擇改變（排名最低的選中位置近 40%）；head 維度超過 256 會超出晶片內記憶體。所有數字為作者自報。

## 出現的術語
- MQA：多個 query head 共用一組 key/value 的 attention，省 KV cache
- Top-k：挑分數最高的 k 個
- RoPE：旋轉位置編碼，把位置資訊混入 query/key
- SFU：GPU 上算指數等特殊函數的單元，比矩陣單元慢
- Context parallelism：把一條長序列切到多張 GPU
- RULER：長上下文檢索與理解的基準

## 可能相關的 wiki 頁面
- [[minimax]]、[[kv-cache]]、[[attention]]、[[mixture-of-experts]]、[[linear-attention]]
