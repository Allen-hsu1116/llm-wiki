---
title: 縮放定律 (Scaling Laws)
type: concept
tags: [training, theory, compute]
prerequisites: [pretraining, parameters, token]
sources: [https://arxiv.org/abs/2001.08361, https://arxiv.org/abs/2203.15556]
updated: 2026-11-28
---

# 縮放定律 (Scaling Laws)

> 先備知識：[[pretraining]]、[[parameters]]、[[token]]

## 一句話說明
縮放定律是經驗發現：語言模型的預測誤差（loss）會隨模型參數量、訓練資料量、運算量的增加，沿著可預測的冪律曲線下降，讓人能在花大錢訓練前先預估結果並決定怎麼分配預算。

## 為什麼需要它（它解決什麼問題）
一次[[pretraining]]可能花數千萬美元。要把有限算力花在「更大的模型」還是「更多的資料」？靠直覺很危險。縮放定律提供類似效能預測模型的東西：先用小實驗擬合曲線，再外推到大規模，類似用小規模 load test 預測生產環境的容量。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
**Kaplan 等（OpenAI，2020-01）**：在 Transformer 語言模型上發現，loss 與參數量 N、資料量 D、算力 C 各自呈冪律（log-log 圖上近似直線），趨勢橫跨七個數量級；架構細節（深寬比等）影響小。他們的結論偏向：算力增加時應優先把模型做大，資料增量相對較少即可。

**Chinchilla（DeepMind，Hoffmann 等，2022-03）**：訓練了 400 多個模型（7,000 萬到 160 億以上參數，5 億到 5,000 億 token）重新估計，結論是模型大小與訓練 token 應等比例擴大：模型大小每加倍，資料也該加倍。以此預測，同樣的算力下，70B 參數的 Chinchilla 搭配 4 倍於 Gopher（280B）的資料，表現勝過 Gopher、GPT-3 等更大模型。常被引用的經驗法則是約每個參數配 20 個 token（為論文結果的後續通俗總結，非摘要原句）。

```
# 粗略估算（常見近似）
C ≈ 6 * N * D        # 訓練 FLOPs ≈ 6 × 參數量 × token 數
# Chinchilla 最優：D ≈ 20 * N
```

**超越 Chinchilla 最優**：Chinchilla 最優只考慮「訓練成本」。但模型一旦上線，推論成本（見 [[inference]]）才是長期大頭。所以實務上常刻意把小模型訓練得遠超 20 tokens/參數，使小模型更強更便宜。LLaMA（2023-02）的 65B 模型用了約 1.4 兆 token，7B 版本也用了約 1 兆 token，遠高於 Chinchilla 配比。

> 已對照 LLaMA 論文 Table 2：6.7B 與 13.0B 訓練 1.0T token，32.5B 與 65.2B 訓練 1.4T token；整個資料集約 1.4T token。

## 優點與代價
- 優點：能預測、規劃算力預算；解釋為何「變大」會持續有效；催生資料優先的訓練思路。
- 代價與限制：冪律是對 loss 的描述，不保證特定能力何時出現（某些能力看似突然「湧現」，見 [[llm-capability-inflection-points]]）；高品質網路文字有限，資料可能成為瓶頸；擬合範圍外的外推有風險；Kaplan 與 Chinchilla 結論不同，顯示結果對實驗設定敏感；不涵蓋後訓練與推理時算力（如[[reasoning-models]]在回答時多想一會兒）。

## 與相似方法的比較
| | Kaplan 2020 | Chinchilla 2022 |
|---|---|---|
| 結論 | 算力優先投入模型大小 | 模型與資料等比例成長 |
| 影響 | GPT-3（175B，約 3,000 億 token）等大而訓練不足的模型 | 後續模型大幅增加訓練 token |

另一個方向是 [[mixture-of-experts]]：總參數大但每次只啟用一部分，使「參數量」與「每 token 成本」脫鉤。

## 實例
- 2020-05 GPT-3：175B 參數、約 3,000 億 token，符合當時偏大模型的思路。
- 2022-03 Chinchilla 重新定義訓練配比。arXiv 2203.15556。
- 2023-02 LLaMA：為推論效率「過度訓練」小模型。arXiv 2302.13971。
- 2026-11 [[transformers-library]] 紀錄的 Lara Mini（7.2B 總參數、0.6B 啟用）說明現今「總參數」與「啟用參數」已被分開衡量（來自 wiki 既有筆記）。

- 2026-12 Anthropic 公開 pretraining loss 曲線並指出：Sonnet 3.5/3.6/3.7 的 loss 幾乎相同，能力指數（AECI）卻 130→133→140，顯示後訓練 RL 的收益不在 loss 曲線上，單用 loss 或 FLOPs（2026 年多數 Claude 模型 <1e26）衡量能力會失真（自報；見 [[anthropic]]）。

## 相關頁面
[[pretraining]]、[[parameters]]、[[token]]、[[mixture-of-experts]]、[[inference]]、[[reasoning-models]]、[[benchmark]]、[[llm-capability-inflection-points]]

## 來源
- https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
- https://arxiv.org/abs/2001.08361 （Scaling Laws for Neural Language Models）
- https://arxiv.org/abs/2203.15556 （Training Compute-Optimal Large Language Models）
- https://arxiv.org/abs/2302.13971 （LLaMA）
