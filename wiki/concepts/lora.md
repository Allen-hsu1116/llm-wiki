---
title: 低秩適配 (LoRA)
type: concept
tags: [training, peft, efficiency]
prerequisites: [fine-tuning, parameters]
sources: [https://arxiv.org/abs/2106.09685, https://arxiv.org/abs/2305.14314, https://huggingface.co/docs/peft/index]
updated: 2026-11-30
---

# 低秩適配 (LoRA)

> 先備知識：[[fine-tuning]]、[[parameters]]

## 一句話說明
LoRA（Low-Rank Adaptation）凍結原模型權重，只訓練一對很小的矩陣來表達「權重該改多少」，把微調需要訓練的參數降到原本的萬分之一量級，是最主流的 PEFT（參數高效微調）方法。

## 為什麼需要它（它解決什麼問題）
全量[[fine-tuning]]要為每個任務複製並更新整份模型。以 1,750 億參數的 GPT-3 為例，每個任務都存一份就是數百 GB，且訓練記憶體極大。LoRA 論文（2021-06）報告：相較全量微調，可訓練參數少約 10,000 倍、GPU 記憶體需求約少 3 倍，品質持平。

## 怎麼運作（可用程式類比；必要時附簡單虛擬碼或圖示說明）
模型中的大型權重矩陣 W（d×d）原本直接被改成 W + ΔW。LoRA 假設 ΔW 其實「資訊量很低」，可拆成兩個細長矩陣相乘：ΔW = B·A，其中 A 是 r×d、B 是 d×r，r（秩，rank）通常只有 4–64。只訓練 A、B；W 不動。

類比：W 是一份不可改的上游 library，LoRA 是你的 patch 檔，只記錄差異；patch 很小，可以隨時掛上或拆下。

```
# 前向計算
y = x @ W + (alpha / r) * (x @ A) @ B   # W 凍結；A、B 可訓練
# 部署時可合併：W' = W + (alpha/r) * A @ B   # 推論零額外延遲
```

通常套用在 [[attention]] 層的投影矩陣（也可加到前饋層）。B 初始化為 0，所以訓練開始時模型行為與原模型完全一致。

**QLoRA**（2023-05）：先把基礎模型[[quantization]]（量化，用更少位元存數字）到 4-bit 再套 LoRA，論文展示能在單張 48GB GPU 上微調 65B 模型。

## 優點與代價
- 優點：省記憶體與儲存（adapter 常只有數 MB 到數百 MB）；一個基礎模型可熱插拔多個 adapter，服務多租戶（推論引擎如 [[vllm]] 支援同時載入多個 LoRA）；可合併回權重，無推論開銷。
- 代價：表達力受秩限制，要大幅灌入新知識或學習全新能力時可能不如全量微調；超參數（r、alpha、套用哪些層）需調；基礎模型要先能取得權重（見 [[open-weights]]）。

## 與相似方法的比較
- 全量微調：效果上限較高但成本高。
- Prompt/Prefix tuning（只訓練附加的向量）：更省但在許多任務表現較弱。
- Adapter（在層間插入小模組）：類似但會增加推論延遲，LoRA 可合併而沒有。

## 實例
- 2021-06 原始論文：以 GPT-3 175B 驗證。arXiv 2106.09685。
- 2023-05 QLoRA 論文：單卡微調 65B。arXiv 2305.14314。
- 2026-11-30 — 「weights as code」預印本比較：連續 10,000 次事實編輯，外掛編輯層回憶 99.9%，而 fine-tuning／LoRA 最多 36.3% 且 perplexity 飆破 1,000（作者自報，見 [[pretraining]]）。
- Hugging Face PEFT 函式庫把 LoRA 等方法做成標準工具，與 [[transformers-library]] 整合。

## 相關頁面
[[fine-tuning]]、[[parameters]]、[[quantization]]、[[open-weights]]、[[vllm]]、[[transformers-library]]、[[llama-cpp]]、[[distillation]]

## 來源
- https://arxiv.org/abs/2106.09685 （LoRA）
- https://arxiv.org/abs/2305.14314 （QLoRA）
- https://huggingface.co/docs/peft/index （PEFT 文件）
- https://weights-as-code.pages.dev/
