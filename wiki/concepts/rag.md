---
title: 檢索增強生成 (Retrieval-Augmented Generation, RAG)
type: concept
tags: [retrieval, embedding, vector-search, grounding]
prerequisites: [embedding, context-window, token]
sources: [https://arxiv.org/abs/2005.11401, https://www.anthropic.com/news/contextual-retrieval, https://arxiv.org/abs/2307.03172]
updated: 2026-11-28
---

# 檢索增強生成 (RAG)

> 先備知識：[[embedding]]（把文字變成一串數字的向量表示）、[[context-window]]、[[token]]

## 一句話說明
RAG 是「先查資料、再回答」：收到問題時，先從外部知識庫檢索相關片段，貼進提示詞，再讓 LLM 根據這些片段生成答案。

## 為什麼需要它（它解決什麼問題）
- **知識會過期**：模型的知識停在訓練截止日，之後的新聞、文件、你公司的內部資料它都不知道。
- **[[hallucination]]**：沒有依據時模型會編造；給它原文並要求引用，可大幅降低。
- **塞不下**：把整個知識庫放進 [[context-window]] 既貴又慢，而且模型不一定能有效利用長上下文——「Lost in the Middle」研究（2023-07）發現，關鍵資訊位於輸入中段時模型表現明顯變差。
- **更新成本**：改資料比重新 [[fine-tuning]] 模型便宜得多，只要更新索引。

## 怎麼運作
類比：RAG 像是替模型接上一個「搜尋引擎＋唯讀資料庫」，而 prompt 是 SQL 查詢結果的展示區。

### 離線：建立索引
1. **切塊 (chunking)**：把文件切成幾百 token 的片段。切太大，檢索不準且浪費上下文；切太小，片段失去上下文。常見做法是依標題、段落切分，並讓相鄰片段有重疊。
2. **向量化**：用 embedding 模型把每塊轉成向量，語意相近的文字向量也相近。
3. **存入向量資料庫**：支援「找最近鄰」的索引（如 HNSW 之類的近似搜尋），像是 hash map 的語意版：不是用精確 key 查，而是用「意思相近」查。

### 線上：查詢
```
q_vec   = embed(question)
chunks  = vector_db.top_k(q_vec, k=20)     # 向量檢索
chunks  = rerank(question, chunks)[:5]      # 可選：重排序
answer  = llm(f"依下列資料回答，並附出處：\n{chunks}\n問題：{question}")
```

### 常見強化
- **混合檢索**：向量檢索擅長語意，但對精確字串（錯誤碼、函式名）不一定準；結合傳統關鍵字法 BM25 並用排名融合合併結果。
- **重排序 (rerank)**：先撈約 150 個候選，再用較精細的模型挑出前 20 或更少。
- **Contextual Retrieval**：Anthropic（2024-09-19）提出在每個 chunk 前加上由 LLM 產生的簡短上下文說明（例如它屬於哪家公司、哪一季的報告），再做向量化與 BM25。他們自報，漏掉相關片段的比例（前 20 筆內）從 5.7% 降到：單用 contextual embedding 3.7%、加 contextual BM25 2.9%、再加重排序 1.9%（廠商自報）。
- **讓模型自己決定何時檢索**：把檢索當成 [[tool-use]] 的一個工具，由 [[llm-agent]] 視需要多次查詢，稱為 agentic RAG。

## 優點與代價
優點：知識可即時更新；可附引用、便於稽核；可做權限控管（只檢索使用者有權看的文件）；通常比微調便宜。

代價：
- 品質取決於檢索——找錯片段，模型會「有根據地答錯」。
- 多了切塊、索引、重排序等工程與延遲成本。
- 跨多份文件的整體推理（如「整份報告的主題趨勢」）不擅長，因為只看得到被撈出的幾塊。
- 提示注入風險：被檢索的文件內容若含惡意指令，可能影響模型。
- 仍可能不忠實於提供的資料。

## 與相似方法的比較
| 方法 | 知識放哪裡 | 適合 | 缺點 |
|---|---|---|---|
| RAG | 外部索引，查詢時注入 | 大量、會變動的文件 | 依賴檢索品質 |
| 長上下文直接塞入 | [[context-window]] | 資料量小、一次性 | 貴、中段資訊易被忽略 |
| [[fine-tuning]] | 模型權重 | 風格、格式、領域行為 | 不易更新、不適合記事實 |
| [[agent-memory]] | agent 自己累積的記憶 | 跨對話保留使用者偏好與經驗 | 需要決定寫什麼、何時忘 |

**RAG vs [[agent-memory]]**：技術上都是「把外部儲存的內容撈回上下文」，差別在內容來源與寫入者。RAG 的知識庫通常由人預先準備、相對靜態（文件、手冊）；agent memory 是 agent 在執行任務中自己寫入、讀回、整理的狀態，需要處理更新、遺忘與矛盾。兩者可共用向量檢索，也可並存。

## 實例
- 2020-05：Lewis 等人（Facebook AI）提出 RAG，將預訓練的序列到序列模型搭配維基百科的稠密向量索引，在三個開放域問答任務創下當時最佳成績，並生成更具體、更符合事實的文字。這篇論文是「RAG」一詞的出處。
- 2023-07：Lost in the Middle 論文顯示長上下文的位置偏差，推動「少而精的檢索」而非全部塞入。
- 2024-09：Anthropic 的 Contextual Retrieval（數字見上，廠商自報）。
- 2026-11-06：Anthropic 的 agent memory 文章討論 agent 如何管理跨會話記憶，見 [[agent-memory]]。

## 相關頁面
- [[embedding]]、[[context-window]]、[[hallucination]]、[[agent-memory]]、[[tool-use]]、[[llm-agent]]、[[prompting]]、[[fine-tuning]]

## 來源
- https://arxiv.org/abs/2005.11401
- https://www.anthropic.com/news/contextual-retrieval
- https://arxiv.org/abs/2307.03172
