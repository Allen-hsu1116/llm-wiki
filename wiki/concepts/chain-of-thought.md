---
title: 思維鏈（Chain of Thought）
type: concept
tags: [prompting, reasoning, cot]
prerequisites: [prompting, token]
sources: [https://arxiv.org/abs/2201.11903]
updated: 2026-11-28
---

# 思維鏈（Chain of Thought, CoT）

> 先備知識：[[prompting]]、[[token]]

## 一句話說明
讓模型在給出最終答案前，先把中間推理步驟寫出來；寫出越多步驟，複雜題目通常越容易答對。

## 為什麼需要它（它解決什麼問題）
模型每次只預測下一個 [[token]]，若要它「直接吐出」多步驟數學題的答案，等於要求在一個 token 內心算完。把步驟寫出來，等於讓它把中間結果存進輸出（也就是存進之後可被 [[attention]] 讀取的 context），每一步都簡單得多。類比：不能用草稿紙的心算 vs. 能列算式的筆算。

## 怎麼運作
- **few-shot CoT**：在提示中放幾個「問題→推理步驟→答案」的範例（Wei 等，arXiv:2201.11903：用 8 個範例提示一個 540B 參數的模型，在數學應用題基準 GSM8K 達到當時最佳，超過經微調並搭配驗證器的 GPT-3）。
- **zero-shot CoT**：只加一句「請一步一步想」。（此做法不在本輪核對的論文摘要內，屬一般所知。）
- **訓練出來的 CoT**：現代 [[reasoning-models]] 不再靠提示，而是用 [[reinforcement-learning]]（如 [[rlvr]]）訓練模型產生很長的內部推理。
論文指出這種能力在「夠大的模型」上才會出現。

## 優點與代價
- 優點：不改權重就能提升算術、常識、符號推理表現；推理過程可讀、可除錯。
- 代價：輸出更長、成本與延遲增加；寫出來的推理不一定忠實反映模型真正的計算（可能事後合理化）；步驟錯一個，結論跟著錯。

## 與相似方法的比較
- vs 一般 [[prompting]]：多了「展示推理」這個步驟。
- vs [[reasoning-models]]：後者把這個行為內建並以 RL 強化；CoT 是其前身。
- vs [[tool-use]]：CoT 靠模型自己算；工具則把算術交給程式。

## 實例
- 2022-01：Wei 等發表思維鏈提示（arXiv:2201.11903）。
- 2026-11：OpenAI 為保護推理軌跡而設計防禦，因為推理內容對 [[distillation]] 很有價值，見 [[adversarial-distillation]]。

## 相關頁面
[[prompting]]、[[reasoning-models]]、[[reinforcement-learning]]、[[rlvr]]、[[hallucination]]

## 來源
- https://arxiv.org/abs/2201.11903
