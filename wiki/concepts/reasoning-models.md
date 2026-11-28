---
title: 推理模型 (Reasoning Models)
type: concept
tags: [reasoning, test-time-compute, reinforcement-learning, chain-of-thought]
prerequisites: [reinforcement-learning, token, prompting, inference]
sources: [https://openai.com/index/learning-to-reason-with-llms/, https://arxiv.org/abs/2501.12948, https://arxiv.org/abs/2408.03314, https://arxiv.org/abs/2201.11903]
updated: 2026-11-28
---

# 推理模型 (Reasoning Models)

> 先備知識：[[reinforcement-learning]]、[[token]]、[[prompting]]（特別是 chain-of-thought）、[[inference]]

## 一句話說明
推理模型是被訓練成「先產生一長串內部思考、再給最終答案」的 LLM，讓它能把更多運算花在困難問題上。

## 為什麼需要它（它解決什麼問題）
傳統 LLM 每個 [[token]] 只做固定量的運算，面對多步驟數學、程式、規劃時容易直接給出錯誤答案。Chain-of-thought 提示（2022-01）顯示，讓模型寫出中間步驟能提高準確率，但那依賴人類在提示裡示範。推理模型則把這個能力直接訓練進模型，並用能自動驗證的任務（數學答案、程式測試）當獎勵訊號來強化。

## 怎麼運作
### 1. 長推理軌跡 (long reasoning trace)
模型在回答前先寫下很長的「草稿」：拆解問題、嘗試方法、檢查、發現錯誤後回頭修正，最後才輸出答案。OpenAI 說明 o1 會學習辨識並修正錯誤、把難步驟拆成簡單步驟、當方法行不通時換一條路。類比：不是直接 `return guess()`，而是先跑一個會 backtrack 的搜尋，再回傳結果。

### 2. 用強化學習訓練
用 [[reinforcement-learning]]：讓模型對題目多次嘗試，答案正確（可程式驗證）就獎勵產生它的整條推理軌跡。DeepSeek-R1（2025-01-22 論文，後刊於 Nature）主張，推理能力可以只靠純強化學習激發，不需要人工標註的推理過程，並觀察到自我反思、自我驗證等行為自然出現。

### 3. Test-time compute（測試時運算）
所謂 test-time compute，是在 [[inference]]（使用模型時）投入更多運算，而不是只靠更大的模型。方法包括：產生更長的思考、對同一題取樣多次再投票、用評分模型挑最佳答案。OpenAI 在 o1 發表時（2024-09-12）公布 2024 年 AIME 數學競賽（15 題）的數字（OpenAI 自報）：GPT-4o 約 12%；o1 單次取樣約 74%；64 次共識約 83%；用評分函數重排 1,000 個樣本約 93%。同時，他們指出效能隨訓練時與測試時運算增加而提升，這是除了 [[scaling-laws]]（預訓練規模）之外的第二條擴展軸。

Snell 等人（2024-08）的研究指出，最有效的 test-time 策略取決於題目難度，依難度自適應配置運算，比 best-of-N 基線效率高 4 倍以上；在特定條件下，小模型加上 test-time compute 可勝過大 14 倍的模型。

```
def answer(q, budget):
    thoughts = llm.generate(q, max_think_tokens=budget)   # 長推理軌跡（常不完整顯示）
    return extract_final(thoughts)
# budget 越大 → 通常越準，但越慢越貴
```

## 優點與代價
優點：在數學、程式、科學等可驗證的任務上有大幅進步；可用「思考預算」調整品質與成本；也有助於 [[llm-agent]] 的規劃與除錯。

代價：
- 延遲與成本：思考 token 也要計費，簡單問題用推理模型是浪費。
- 「過度思考」：簡單題也想很久。
- 推理軌跡不一定忠實反映模型真正的決策過程。
- 對沒有明確驗證訊號的任務（寫作、開放式判斷），強化學習的獎勵較難定義。
- 仍會 [[hallucination]]。
- 評測時需標明思考預算與是否用工具，否則 [[benchmark]] 分數難以比較。

## 與相似方法的比較
- **Chain-of-thought 提示 vs 推理模型**：前者靠提示誘導，品質不穩；後者經強化學習訓練，思考更長、更會自我修正。
- **擴大模型 vs 擴大 test-time compute**：前者在 [[pretraining]] 一次付出；後者按使用量付費。
- **推理模型 vs [[looped-transformer]]**：前者把「多想」表現在輸出的 token 上；後者是在模型內部重複同一層計算來加深思考，思考不一定寫成文字。
- **與 [[distillation]]**：可用強者的推理軌跡訓練小模型，DeepSeek-R1 論文也提供蒸餾出的小模型。

## 與受保護推理軌跡、對抗式蒸餾的關係
由於長推理軌跡含有大量「怎麼想」的訊號，是很有價值的訓練資料。OpenAI 在 2026-11-20 關於 [[adversarial-distillation]] 的說明中指出，其內部資安研究裡，用完整推理軌跡訓練的學生模型在監督式微調後勝過只用摘要者；強化學習後在最大推理預算下仍領先，低預算下摘要訓練者較佳。因此廠商常只提供推理摘要而非完整軌跡，並防範有人大量收集輸出來訓練競品（包含可能連帶繞過安全防護）。這些數據與指稱為 OpenAI 單方說法。

> ⚠️ 待確認：OpenAI 的對抗式蒸餾數據與對特定公司的指稱未見第三方驗證（來自 wiki 內部筆記）。

## 實例
- 2022-01：Chain-of-thought 提示論文。
- 2024-09-12：OpenAI o1，以強化學習訓練長推理，AIME 2024 數字見上（自報）。
- 2024-08：Snell 等人 test-time compute 擴展研究。
- 2025-01-22：DeepSeek-R1 論文，純強化學習激發推理。
- 2026-11-09：Claude Fable 5.2 自報 HLE（含工具）74.2%（廠商自報），見 [[claude-models]]；GPT-6 系列見 [[gpt]]。

## 相關頁面
- [[chain-of-thought]]、[[rlvr]]
- [[decision-model]]（相對的「System One」：不推理、直接給機率）
- [[prompting]]、[[reinforcement-learning]]、[[inference]]、[[scaling-laws]]、[[distillation]]、[[adversarial-distillation]]、[[looped-transformer]]、[[llm-agent]]、[[benchmark]]、[[hallucination]]、[[claude-models]]、[[gpt]]

## 來源
- https://openai.com/index/learning-to-reason-with-llms/
- https://arxiv.org/abs/2501.12948
- https://arxiv.org/abs/2408.03314
- https://arxiv.org/abs/2201.11903
- wiki/concepts/adversarial-distillation.md（內部整理）
