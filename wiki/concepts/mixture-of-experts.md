---
title: 混合專家模型 (Mixture of Experts, MoE)
type: concept
tags: [architecture, moe, efficiency]
prerequisites: [transformer, parameters, inference]
sources: [raw/processed/2026-12/2026-12-31-raschka-state-of-llms-2026.md, raw/processed/2026-12/2026-12-23-nested-moe.md, https://arxiv.org/abs/1701.06538, https://arxiv.org/abs/2101.03961, https://arxiv.org/abs/2401.04088, https://huggingface.co/blog/moe, https://arxiv.org/abs/2412.19437]
updated: 2027-01-01
---

# 混合專家模型 (Mixture of Experts, MoE)

> 先備知識：[[transformer]]、[[parameters]]、[[inference]]

## 一句話說明
MoE 把 [[transformer]] 裡一個大的前饋層換成「很多個小專家 + 一個路由器」，每個 [[token]] 只送去其中少數幾個專家，所以模型很大、但每次只用其中一小部分來算。

## 為什麼需要它（它解決什麼問題）
[[scaling-laws]] 告訴我們：[[parameters]] 越多，模型通常越強。但「稠密（dense）模型」每處理一個 token 就要動用全部參數，運算成本與參數量成正比。MoE 想打破這個綁定：**容量（能記住多少）靠總參數，成本（每 token 算多少）靠啟用參數**。

程式類比：像大型服務的 API gateway 加上一堆微服務。請求（token）進來後，gateway 只轉給最相關的 2 個服務處理，而不是廣播給全部服務。

## 怎麼運作
標準 Transformer 每層有 [[attention]] 與一個前饋網路（FFN，可想成一個大的非線性函式）。在 MoE 層：

1. 把 FFN 複製成 E 個「專家」（每個都是獨立的小 FFN，例如 E=8、64、256）。
2. **Router（路由器 / gating network）**：一個很小的線性層，替每個 token 對每個專家打分數。
3. 取分數最高的 **top-k** 個專家（Mixtral 為 k=2）。
4. 這 k 個專家各自計算，輸出依路由分數加權相加。

```
scores = softmax(router(x))            # 長度 E
top = top_k(scores, k=2)
y = sum(scores[i] * expert[i](x) for i in top)
```

注意：「專家」不是按主題分工（不是「數學專家」「法文專家」那種直觀分類），而是訓練中自然分化出來的、較偏語法或 token 類型的子網路。路由是**每個 token、每一層**各自決定的。

### 總參數 vs 啟用參數
- **Total parameters**：全部專家加起來的量，決定要存多少（記憶體）。
- **Active parameters**：處理單一 token 實際用到的量，決定每 token 的運算量與速度。

例：Mixtral 8x7B 有 8 個專家、每層選 2 個，總參數約 46.7B，但每 token 只用約 12.9B（Mistral 論文）。DeepSeek-V3 總參數 671B、每 token 啟用約 37B（技術報告）。

### 訓練上的難題
- **負載平衡**：若路由器偏愛少數專家，其他專家學不到東西、也造成部分 GPU 過載，所以通常加入輔助損失（auxiliary loss）或其他機制鼓勵均勻分配。
- **訓練不穩定**：Switch Transformer（2021）以 top-1 路由簡化並提升穩定性。
- **通訊**：專家分散在不同 GPU，token 要跨卡傳送（all-to-all），是工程重點。

## 優點與代價
- 優點：同樣的運算預算下，模型容量更大、品質通常更好；或同樣品質下推論更快。
- 代價：
  - **記憶體仍要裝下全部專家**：46.7B 模型要載入 46.7B 的權重，即使每次只用 12.9B。小硬體不友善，常需搭配 [[quantization]]。
  - batch 中不同 token 用到不同專家，使 [[inference]] 的批次效率與實作較複雜。
  - 微調較麻煩、較易過擬合。
  - 比較模型時要看「總 / 啟用」兩個數字，不能只看總參數。

## 與相似方法的比較
- **Dense 模型**：每 token 用全部參數，簡單、好部署、記憶體需求與運算同步。
- [[distillation]]：把大模型知識壓進小模型；MoE 則是保留大容量但稀疏使用。
- [[quantization]]：減少每個參數的位元數；與 MoE 正交，常一起用。
- [[looped-transformer]]：另一條路，反覆重用同一組參數增加運算深度，而非增加參數。

## 實例
- 2026-12-31 — River-1-Base：2.66T 總參數、52.8B 啟用、1,536 路由專家選 16 個（稀疏比約 50×），自報以約 $750 萬訓練 → [[river]]
- 2026-12-31 — Raschka 統計 2026 年 110 個架構條目中 82 個（74.5%）為 MoE，上下半年占比幾乎不變；變化在 Latent MoE（專家運算前先把輸入向量降維，如 Nemotron 3 Super 4096→1024，專家間傳輸量減為四分之一）占 15.9%，他預期會增加（個人預測）。
- 2026-12-22 — Nested-MoE 論文：事後把一個 MoE 切成可依記憶體預算保留前 b 個專家的巢狀家族；半容量保留教師 93.0–98.4% 分數，Qwen3.5-35B-A3B 權重記憶體 65.4→35.4 GiB（自報，作者自訂評測）。解決「專家雖稀疏啟用卻必須全放記憶體」的問題。
- 2026-12-17 — Mistral 5：Nano（約 95B 總參數、7B 啟用，單張 Hopper GPU 可跑）與 Flash（約 422B 總參數、24B 啟用）兩個開放權重 MoE 預覽版（自報；見 [[mistral]]）。
- 2026-12-14 — DeepSeek-V4.1-Flash-1214（MIT）：參數量據報約 550B 的 MoE；以平行工具呼叫縮短 agent 任務耗時，自報 Terminal-Bench 4.1 61.1，科學／數學仍落後封閉模型（[[deepseek]]）。
- 2026-12-03 — MiniMax-M4：2.74T 總參數、66B active、1M context 的原生多模態 MoE，宣稱權重即將開放（見 [[minimax]]；自報）。
- 2026-12-01 — Amazon Ergo：1.1T 總參數、55B active、1M context 的開放權重 MoE（[[ergo]]）。
- 2017-01：Shazeer 等提出稀疏門控 MoE 層（Sparsely-Gated MoE），在 LSTM 上達到 137B 參數規模（論文）。
- 2021-01：Switch Transformer 把 MoE 擴展到兆級參數。
- 2023-12 / 2024-01：Mistral 發布 Mixtral 8x7B（Apache 2.0，8 專家 top-2，總 46.7B / 啟用 12.9B），論文 2024-01。
- 2024-12：DeepSeek-V3，671B 總 / 37B 啟用的開放權重 MoE（見 [[open-weights]]）。
- 2026-11-21：transformers v5.24.0 新增 Lara Mini（7.2B 總參數 / 0.6B 啟用，非商用授權）與 SarvamMoE（105B 總 / 30B 啟用）架構（見 [[transformers-library]]；來自 release notes，總/啟用數字為廠商自報）。其中 Lara Mini 啟用比例僅約 8%，顯示「小模型 MoE」也能做到很低的每 token 成本。

## 相關頁面
[[transformer]]、[[parameters]]、[[scaling-laws]]、[[inference]]、[[quantization]]、[[open-weights]]、[[transformers-library]]、[[looped-transformer]]

## 來源
- https://arxiv.org/abs/1701.06538
- https://arxiv.org/abs/2101.03961
- https://arxiv.org/abs/2401.04088
- https://huggingface.co/blog/moe
- https://arxiv.org/abs/2412.19437
- raw/processed/2026-11/2026-11-28-transformers-v5-24-0.md
