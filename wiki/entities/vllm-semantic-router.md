---
title: vLLM Semantic Router（含 Decision 3.0／d3-ultra）
type: entity
tags: [routing, decision-model, vllm, open-source, multimodal, amd]
prerequisites: [decision-model, inference]
sources: [https://vllm-sr.ai/docs/overview/semantic-router-overview, https://vllm-sr.ai/docs/model-runtime/supported-models/decision-3/overview/, https://vllm-sr.ai/docs/model-runtime/supported-models/decision-3/d3-ultra, https://huggingface.co/vllm-sr/d3-ultra, https://github.com/vllm-project/semantic-router]
watch: https://pypi.org/pypi/vllm-sr/json
version: v0.5.0
updated: 2026-12-02
---

# vLLM Semantic Router（含 Decision 3.0／d3-ultra）

## 是什麼
vLLM Semantic Router 是 [[vllm]] 生態下的開源專案（GitHub：vllm-project/semantic-router），定位是放在 **agent 框架與模型之間的「智慧路由層」**。每一次模型呼叫進來時，它依照你設定的策略，決定要交給哪個模型，或協調多個模型一起處理，再把請求轉給選定的後端。可以想成 **API gateway 加上一個會看內容的路由器**：一般 gateway 看 URL path 分流，它則看「這個請求在問什麼」來分流。它相容 OpenAI Chat Completions／Responses、Anthropic Messages 等常見 API 格式。

要「看內容做決定」，它需要回答很多自己的問題：這是程式題還是閒聊？需要推理模型嗎？內容安全嗎？專案為此訓練了自己的 [[decision-model]] 系列 **Decision 3.0（d3）**。

## 核心特色

### Decision 3.0 家族
零樣本（zero-shot，不用為新問題另外訓練）回答 choice、noul（yes/no）、score 三類問題，可讀文字、圖片、影片。

| 型號 | 參數量 | 裝置記憶體 |
|---|---|---|
| d3-edge | 0.595B | 4 GiB |
| d3-lite | 0.853B | 4 GiB |
| d3-nano | 2.21B | 8 GiB |
| d3-mini | 4.54B | 16 GiB |
| d3-flash | 8.39B | 32 GiB |
| d3 | 26.1B | 72 GiB |
| d3-turbo | 26.1B | 72 GiB（另支援 box、track） |
| **d3-ultra** | 26.1B | 72 GiB（旗艦） |

另有 FP8、AWQ、GPTQ、NVFP4 等 [[quantization]] 版本。

### d3-ultra 規格
- **參數**：26.09B，含 0.46B 的視覺編碼器。底座為 Qwen3.5。媒體多稱「27B」。
- **上下文**：每個問題最多 131,072 token（[[context-window]]）；超過會回傳 `max_length_exceeded` 錯誤，不會自動截斷。
- **問題類型**：choice、noul、score，以及 box（在圖片或影片片段中框出物體）、track（整段影片追蹤）。
- **一次讀完、全部回答**：文字請求會把問題清單放在 state 前面一起讀，所以每題都知道其他題問了什麼。每個答案都附機率，不生成文字。
- **速度**（團隊自測，一張 AMD Instinct MI325X）：對一張照片問 1 題約 304 ms，問 255 題約 2.16 秒（每多一題約 7.3 ms）。
- **授權**：Apache-2.0（[[open-weights]]）。另有免費的託管 API。
- **硬體**：在 AMD Instinct MI300X／MI325X 上驗證。官方文件說 NVIDIA GPU 也能跑，但沒有記錄參考結果。

### 呼叫範例（概念）
```python
model = AutoModel.from_pretrained("vllm-sr/d3-ultra", trust_remote_code=True)
model.system_one(
    state="<使用者請求或 JSON>",
    questions={
        "domain": {"type": "choice", "instructions": "這是哪一類請求？",
                   "criteria": {"code": "寫程式", "math": "數學", "chat": "閒聊"}},
        "unsafe": {"type": "noul", "instructions": "是否要求危險操作？"},
    },
    images=[...],
)
```
box 問題回傳 `{"box": {"top", "bottom", "left", "right"}, "confidence"}`，座標是圖片寬高的比例。

## 時間軸
- 2026-12-02 — Semantic Router 軟體 **v0.5.0**：內建 virtual models 與 Recipe YAML（catalog snapshot v0.5，可由 Dashboard 指派）；為 LLM 標籤分類器加入 JSON schema 強制；LoRA adapter 經所選 base model 路由；vLLM 提供的 context 小於 model card 時發出警告；新增升級風險分類器的離線訓練骨架、Router Memory 分頁；修正 Envoy 緩衝與 Anthropic 相容回應等問題。
- 2026-10-26 — **d3-ultra 發布**，為 Decision 3.0 旗艦。團隊自報在自家 SR-Text 測試（六項平均，已扣除亂猜分數）得 87.2，GLiDE V1.2 為 85.1、d3 為 81.4、[[jev]] 1.14 為 73.1。SR-Box 10 個領域 58.2%，略低於 d3-turbo 的 60.0%，但在圖表類領先。vLLM 官方帳號稱它在 Jev Decision Index 文字榜排名 230 個中第 2。
- 2026-09-27 — Semantic Router 軟體 v0.4.0 發布（GitHub release；`watch:`／`version:` 追蹤的是軟體版本，模型發布另見 Hugging Face）。
- 2026-06-05 — Semantic Router 軟體 v0.3.0。
- 2026 — Decision 3.0 家族（d3-edge 到 d3-turbo）陸續發布。

> ⚠️ 待確認：所有評測數字都是團隊自報，測試集未公開。Jev Decision Index 似為社群在 Hugging Face 上維護的排行榜（multimodalart/jev-decision-index），定義與方法尚未查證。參數量各來源說法不一（26B／26.09B／27B）。box 與 track 在模型卡列為 d3-ultra 的決策類型，官方文件則說「只在 System One API 提供，路由規則不使用」。

## 相關頁面
- [[decision-model]]、[[jev]]
- [[vllm]]、[[inference]]、[[quantization]]
- [[llm-agent]]（路由與動作判斷）、[[llm-monitoring]]

## 來源
- https://vllm-sr.ai/docs/overview/semantic-router-overview
- https://vllm-sr.ai/docs/model-runtime/supported-models/decision-3/overview/
- https://vllm-sr.ai/docs/model-runtime/supported-models/decision-3/d3-ultra
- https://huggingface.co/vllm-sr/d3-ultra
- https://github.com/vllm-project/semantic-router
- https://x.com/vllm_project/status/2114920881525051889（排名說法，僅見搜尋摘要）
