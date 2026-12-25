---
url: https://arxiv.org/abs/2612.32186
source: Hugging Face Daily Papers
published: 2026-12-18
fetched: 2026-12-25
---

## 摘要
論文 ReSink 指出：混合架構 LLM（線性遞迴層＋softmax attention 層）在丟棄舊的 KV cache、卻保留遞迴狀態時，會陷入重複迴圈與輸出格式崩壞，原因是「attention sink」（注意力集中在第一個 token 的現象）無法在新片段的起點重新形成。ReSink 是不用重新訓練的修補規則，只在片段起點處理邊界 token。

## 詳細筆記
問題：混合模型（約 3 層遞迴配 1 層 attention，遞迴層如 Mamba-2、Gated DeltaNet、Kimi Delta Attention）的遞迴狀態大小固定，但 attention 層的 KV cache 隨上下文成長、佔大部分記憶體，所以服務系統會驅逐或視窗化舊 KV、同時保留遞迴狀態。論文發現這種「拆開」會讓生成壞掉；純 attention 模型在同樣驅逐下卻穩定。

診斷（18 個混合 checkpoint、9 個模型家族）：(1) 從零狀態開始時，第一個 token 不論內容都映射到近乎相同的表示，形成共用的 sink key 與非零 sink value；(2) 跨驅逐接縫帶著卷積緩衝（Channel A）或遞迴矩陣（Channel B），邊界 token 就像內部 token，sink 消失，兩個通道必須同時清除；(3) 純 Transformer 常用的「零值虛擬 sink」在混合模型上失效，因為缺少下游遞迴層依賴的非零邊界偏置。

方法：邊界 token 處 (a) 卷積緩衝補零；(b) 以零遞迴狀態計算該 token 的線性讀出，後續 token 仍用真實前綴狀態；(c) 有保留 KV 時，邊界 token 的 attention 僅限自身。作者證明邊界隱藏狀態與冷啟動一致，實作融合進單一 kernel，額外延遲低於 0.7%。

數字（論文自報）：LongBench QA 零 KV 設定，Qwen3.8-27B 的 F1 由 3.13 升至 18.43；PG-19 串流困惑度到 1M token 為 11.40（4K 為 11.24），vanilla 18.66；512K／1M 的重複迴圈率 vanilla 約 80%、ReSink 0%；24 輪對話迴圈率 50%→0%；Video-MME 33.78%→52.59%（Full-KV 為 62.45%）；1M 時儲存快取小 911 倍、喚醒快 965 倍。

限制：最大收益在零 KV 情境，保留較多 KV 時優勢縮小；理論為近似；部分評測用小子集、以 4-gram 啟發式偵測迴圈；僅讀到全文前 100K 字元，部分模型名稱需對照實際釋出的 checkpoint。

## 出現的術語
- attention sink：注意力過度集中在序列最前面的 token
- KV eviction：丟棄部分 KV cache 以限制記憶體
- 混合模型：交錯使用線性遞迴層與全注意力層
- 重複迴圈率：生成內容退化為重複的比例

## 可能相關的 wiki 頁面
- [[linear-attention]]、[[kv-cache]]、[[attention]]、[[qwen]]
