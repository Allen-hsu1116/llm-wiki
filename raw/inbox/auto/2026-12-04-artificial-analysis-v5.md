---
url: https://latent.space/p/inside_artificial_analysis_v5_how_the_ai_leaderboard_got_rebuilt/
source: Latent Space
published: 2026-12-04
fetched: 2026-12-04
---

## 摘要
Latent Space 訪談 Artificial Analysis 共同創辦人，談 Intelligence Index v5 為了對抗「實驗室針對公開基準訓練」而重建：約 60% 權重來自私有測試集或隱藏答案的評測。（僅取得節目說明頁，無逐字稿與具體分數。）

## 詳細筆記
v5 分四大領域等權重：coding、science、knowledge work、general capability。約六成權重來自私有／隱藏答案評測，可公開範例但不公開實際計分題目，降低被針對性優化的空間。
AA-Briefcase：agent 要根據 data room 做出投資委員會簡報；一次執行約兩小時、數百步才產出可評分的簡報；比較時同時看輪數、context 重用、token 成本與輸出品質。成本觀點：token 單價低不代表 agent 整次執行便宜，輪數與 context 重用才是關鍵。比較兩個模型必須控制 harness。另討論何時增加 reasoning effort 有用、可跑程式的物理基準、不同場景所需速度（約 20／200／2,000 tok/s）、讓模型替真實機械手臂寫 Hello World 的示範。
獨立性：AA 把販售訓練資料與評測業務分開。使用者可在自己的工作負載上跑評測、建自訂 eval。節目後發布 Tokedex：開源 token router／gateway，以基準分數設品質下限，再路由到最便宜的合格模型。

## 出現的術語
- Benchmark contamination：測試題流入訓練資料或被針對優化
- Router：依需求把請求分派給不同模型的層

## 可能相關的 wiki 頁面
- [[benchmark]]、[[llm-agent]]、[[ergo]]、[[vllm-semantic-router]]
