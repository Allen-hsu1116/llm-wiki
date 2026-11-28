---
title: GenAI 應用的監控與評估（輸出不固定時怎麼監控）
type: topic
tags: [monitoring, observability, evaluation, production, llmops]
prerequisites: [inference, llm-agent, benchmark]
sources: [https://arxiv.org/abs/2604.26152, https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents, https://hamel.dev/blog/posts/evals/, https://langfuse.com/docs/evaluation/overview, https://github.com/open-telemetry/semantic-conventions-genai]
updated: 2026-11-29
---

# GenAI 應用的監控與評估

## 概觀
傳統軟體的監控建立在**確定性**上：同樣輸入產生同樣輸出，所以可以寫 `assert`，也可以看錯誤率和延遲。GenAI 應用打破了這個前提：
- **同一個輸入每次輸出都可能不同**。一個測試這次通過，下次可能失敗。
- **「錯」不會丟 exception**。模型可能回傳格式完美、語氣流暢、內容卻完全錯誤的答案（見 [[hallucination]]）。這時 HTTP 200、延遲正常，傳統儀表板一片綠燈。
- **正確答案不只一種**，沒辦法用字串比對判斷對錯。

一篇 2026 年的綜述（arXiv:2604.26152）的結論是：延遲、錯誤率、CPU 這些傳統指標「必要但不足」。

核心觀念的轉變是：**不再問「這次對不對」，改問「多常對」**。監控從斷言變成統計。

## 主要內容

### 1. 要監控哪些層
| 層 | 看什麼 | 例 |
|---|---|---|
| **基礎設施** | GPU、推論引擎、延遲、吞吐 | 首個 token 延遲 (TTFT)、每秒輸出 token 數、[[kv-cache]] 被擠出導致的延遲飆升 |
| **成本與用量** | token 數、每個任務的成本、呼叫次數 | 每次對話用了多少 [[token]]、agent 跑了幾輪 |
| **Trace（執行軌跡）** | 一次請求從頭到尾的每一步 | 每次 LLM 呼叫、[[tool-use]] 的工具與參數、[[rag]] 檢索到哪些文件 |
| **輸出品質** | 回答是否正確、有用、符合格式 | 程式檢查、[[llm-as-judge]]、人工抽樣 |
| **信心與校準** | 模型有多確定 | [[decision-model]] 回傳的機率；低信心的請求轉人工 |
| **行為與安全** | 推理過程與動作序列是否異常 | 監控 [[chain-of-thought]]、[[prompt-injection]] 偵測、agent 動作執行前先檢查 |
| **使用者回饋** | 按讚、按爛、回報問題 | 回饋量少、偏向嚴重問題，但是真實訊號 |

前述綜述把監控分成五層：模型內部、信心與校準、行為、維運、基礎設施。它的主要發現是**每層各自成熟，但層與層之間沒有串起來**。作者稱之為「整合缺口」：例如品質下降時，很難自動對應到是哪一層出了問題。

### 2. Trace 是一切的基礎
**trace** 是一次請求的完整事件紀錄，可以想成分散式系統的 distributed tracing，每次 LLM 呼叫、工具呼叫都是其中一個 span。沒有 trace 就沒辦法評估，也沒辦法除錯。因為輸出非確定性，**光看 log 重現不了問題**，必須保存完整的輸入、輸出和中間步驟。

**OpenTelemetry GenAI semantic conventions** 正在把這些欄位標準化，涵蓋 GenAI client、[[mcp]] 與 OpenAI 等 provider 的 span、metric 和 event（屬性命名空間為 `gen_ai.*`、`mcp.*`），讓不同工具的 trace 可以互通。

> ⚠️ 待確認：OTel GenAI 規範目前的穩定度等級與具體屬性名稱，尚未對照 GitHub repo 的 registry。

### 3. 評估方法：三層並用
1. **程式檢查**（便宜、快、每次改程式都跑）：輸出是不是合法 JSON、有沒有洩漏 UUID 或個資（regex）、該呼叫的工具有沒有被呼叫、參數對不對。缺點是遇到合法但寫法不同的輸出會誤判。
2. **模型評分**：[[llm-as-judge]] 依 rubric 打分、兩兩比較、比對參考答案；也可以用 [[decision-model]] 做是非題或分類型的判斷，比較便宜，還附機率。
3. **人工審查**：專家標註、抽樣檢查。這是黃金標準，也用來校準模型評審。

Hamel Husain 建議的節奏是：程式檢查**每次改程式碼**都跑；模型評分和人工審查**定期**跑；A/B 測試只在**重大變更**時做。他也強調「永遠不要停止看資料」，要持續讀真實的 trace。

### 4. 用統計處理非確定性
- **一題跑多次**：Anthropic 的用語是一個 task（測試題）跑多個 trial（嘗試），看成功率，不看單次結果。
- **pass@k 與 pass^k**：
  - pass@k：k 次裡**至少一次**成功的機率，k 越大越高。適合「成功一次就夠」的情境，例如程式生成後再跑測試挑一個。
  - pass^k：k 次**全部**成功的機率，k 越大越低。適合要求穩定的情境，例如面對客戶的 agent。
  - 例：單次成功率 75%，跑 3 次全部成功的機率是 0.75³ ≈ 42%。單次看起來不錯的系統，連續可靠度其實不高。
- **樣本量**：從真實失敗案例中挑 20–50 題就是不錯的起點。差異大時，小樣本就看得出來；要偵測細微差異，才需要更大、更難的題組。
- **每個 trial 從乾淨狀態開始**，避免共用狀態造成連鎖失敗，被誤判成模型的問題。

### 5. 離線評估與線上評估
| | 離線 (offline) | 線上 (online) |
|---|---|---|
| 時機 | 上線前、CI 中、換模型時 | 上線後持續執行 |
| 資料 | 固定的測試集（golden dataset） | 抽樣真實流量 |
| 目的 | 確認改動沒有讓表現退步 | 發現真實世界的新失敗、偵測漂移 |
| 例 | 在 PR 裡跑 eval，分數低於門檻就擋下 merge | 每週抽樣 trace，用 LLM-as-judge 打分並看趨勢 |

兩者形成迴圈：**線上發現的失敗案例 → 加進離線測試集 → 防止同樣的問題再發生**。
- **能力評估**：一開始通過率低，是要努力攀爬的目標。
- **回歸評估**：應該接近 100%，用來防止退步。

能力評估的通過率爬到接近滿分後，就可以「畢業」，移到回歸評估持續跑。

### 6. 漂移 (drift)
上線後，使用者問的內容會改變，模型供應商也可能更新模型，原本的表現因此慢慢走樣。做法：
- 持續追蹤線上評分的**趨勢**，而非單點數值。
- 定期更新測試集，避免測試集本身過時。
- 2026 年的綜述指出，目前門檻多為手動設定、評估定期才跑，自適應監控仍是未解問題。

> ⚠️ 待補來源：常見的實務還有對輸入做 embedding（見 [[embedding]]）後觀察分布偏移，或把請求分群看新主題，但本頁目前的來源沒有涵蓋。

## 比較表：常見工具
| 工具 | 類型 | 重點 |
|---|---|---|
| OpenTelemetry GenAI | 開放標準 | trace 欄位標準化，與廠商無關 |
| Langfuse | 開源、可自架 | tracing、線上與離線評估、資料集、LLM-as-judge、CI gating（GitHub Action） |
| Arize Phoenix／AX | 開源／SaaS | tracing 與評估 |
| LangSmith | SaaS | tracing、評估、資料集 |
| Braintrust | SaaS | 離線評估與線上觀測，附 autoevals 評分函式庫 |

以上只列來源中提到的工具，不代表推薦或完整清單。

## 目前的爭議或未解問題
- **評審也會出錯**：[[llm-as-judge]] 本身是非確定性的，也有偏差，所以必須持續用人工標註校準。
- **層間整合**：品質、行為、基礎設施的訊號還沒辦法自動關聯起來。
- **成本取捨**：每筆都評分太貴，抽樣比例怎麼設、該把評估預算花在哪裡，都還沒有定論。
- **決策模型的角色**：[[decision-model]] 讓「每筆都打分」變便宜，但它本身也需要評估，而且看不到理由。

## 相關頁面
[[llm-as-judge]]、[[decision-model]]、[[benchmark]]、[[safety-evaluations]]、[[llm-agent]]、[[hallucination]]、[[prompt-injection]]、[[inference]]

## 來源
- https://arxiv.org/abs/2604.26152（AI Observability for LLM Systems，2026-04 單一作者綜述）
- https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents（2026-01-09）
- https://hamel.dev/blog/posts/evals/（Your AI Product Needs Evals，2024-03-29）
- https://langfuse.com/docs/evaluation/overview
- https://github.com/open-telemetry/semantic-conventions-genai
