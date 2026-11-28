---
title: LLM-as-a-Judge（以模型評分模型）
type: concept
tags: [evaluation, monitoring, llm-as-judge, eval]
prerequisites: [prompting, benchmark]
sources: [https://hamel.dev/blog/posts/evals/, https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents, https://langfuse.com/docs/evaluation/overview, https://arxiv.org/abs/2306.05685]
updated: 2026-11-29
---

# LLM-as-a-Judge（以模型評分模型）

> 先備知識：[[prompting]]、[[benchmark]]

## 一句話說明
用另一個 LLM（「評審模型」）依照評分標準替你的 AI 系統輸出打分數。它是自動化評估**開放式輸出**最常用的方法。

## 為什麼需要它（它解決什麼問題）
傳統測試靠 `assert output == expected`。但 LLM 的回答每次都可能不同，而且「正確答案」有很多種寫法：「台北是首都」和「首都是台北」都對，字串比對卻會判錯。另一方面，請人逐筆檢查又太慢、太貴。

LLM-as-judge 介於兩者之間：比字串比對有彈性，又比人工便宜、可以大量執行。

## 怎麼運作
```python
judge_prompt = """
你是客服品質評審。依以下標準判斷回答是否合格：
1. 是否正確回答使用者問題
2. 是否引用了政策文件中的內容，而非編造
3. 語氣是否專業
若資訊不足以判斷，回答 UNKNOWN。
只回答 PASS、FAIL 或 UNKNOWN。

[使用者問題] {question}
[系統回答] {answer}
[政策文件] {context}
"""
verdict = call_llm(judge_model, judge_prompt)   # → "PASS" / "FAIL" / "UNKNOWN"
```

常見形式（Anthropic 整理）：
- **rubric 評分**：依標準打分或判斷合格與否。
- **自然語言斷言**：例如「回答有沒有提到退款期限？」
- **兩兩比較 (pairwise)**：同一題給 A、B 兩版回答，問哪個比較好。適合比較兩個 prompt 或兩個模型。
- **參考答案比對**：有標準答案時，判斷語意是否一致。
- **多評審共識**：多個評審投票。

### 讓評審可信的做法
- **先跟人對齊（校準）**：先由人標註一批資料，再算評審和人的一致程度。類別不平衡時不要只看整體一致率，要分開看精確率 (precision) 和召回率 (recall)（Hamel Husain）。
- **偏好二元判斷**：「好／不好」比 1–10 分穩定，也比較容易跟人對齊（Hamel Husain）。
- **給「UNKNOWN」選項**：減少評審在資訊不足時亂判（Anthropic）。
- **每個面向一個評審**：正確性、語氣、安全性分開評，比一個評審同時看所有面向準（Anthropic）。
- **用你負擔得起的最強模型當評審**，並替評審本身建一套小型 eval。

### 已知偏差
MT-Bench 論文（Zheng et al., 2023）指出評審模型有幾種系統性偏差：
- **位置偏差**：兩兩比較時偏好放在前面（或後面）的答案。對策是交換順序各評一次。
- **冗長偏差**：偏好比較長的回答。
- **自我偏好**：偏好自己或同家族模型寫的回答。

## 優點與代價
- **優點**：有彈性、能處理語意和細微差別、可以大量自動執行，也能套用在線上流量上。
- **代價**：評審本身也是非確定性的，同一筆重評可能得到不同結果；比程式檢查貴；必須持續和人工標註對照校準。

## 與相似方法的比較
| 方法 | 適用 | 成本 | 可靠度 |
|---|---|---|---|
| 程式檢查（JSON 格式、regex、工具呼叫是否正確） | 有明確規則的部分 | 極低 | 高，但遇到合法的不同寫法容易誤判 |
| **LLM-as-judge** | 開放式品質 | 中 | 中，需要校準 |
| [[decision-model]] 當評審 | 是非題或分類型的評估 | 低 | 有機率值，但看不到理由 |
| 人工審查 | 黃金標準、用來校準評審 | 高 | 最高 |

實務上會**三種並用**：程式檢查擋明顯錯誤，LLM-as-judge 做大量評估，人工審查抽樣並校準評審。

## 實例
- Langfuse 等平台支援對線上 trace 自動執行 LLM-as-judge，並提供評審和人工標註的一致度比對工具。
- [[vllm-semantic-router]] 的 d3-ultra 模型卡列出 safeagents-judge-bench 的結果，代表決策模型也被拿來評估 agent 是否安全（數據來源未註明）。

## 相關頁面
[[llm-monitoring]]、[[benchmark]]、[[safety-evaluations]]、[[decision-model]]、[[hallucination]]

## 來源
- https://hamel.dev/blog/posts/evals/
- https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- https://langfuse.com/docs/evaluation/overview
- https://arxiv.org/abs/2306.05685（Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena）
