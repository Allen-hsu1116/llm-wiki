---
url: https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads
source: Nathan Lambert (Interconnects)
published: 2026-12-15
fetched: 2026-12-15
---

## 摘要
Nathan Lambert 指出 Hugging Face 下載數長期被當成開放模型採用度指標，但近幾個月因工具改版而失真：下載數成長放緩主要是計數方式改變，實際使用仍在快速成長，本機格式（GGUF 等）尤其大增。（付費文，僅讀公開前段。）

## 詳細筆記
過去 Transformers 或 vLLM 每次 `from_pretrained` 載入都算一次下載。新的 `resolve_revision` 旗標會先檢查本機快取，命中快取就不再計數。作者說先前很大一部分下載量來自自動化 CI/CD，因此量測值明顯下降。改動時間：vLLM 於 8 月 10 日、Transformers 於 9 月 30 日、Diffusers v0.41.0 預設啟用；其他函式庫尚未跟進，因許多專案鎖版本，完整擴散可能要 6–12 個月。Hugging Face 對重度使用者限流是較小的因素。

影響：作者追蹤的約 1,900 個「核心」全精度模型自 7 月起下載量明顯下滑，熱門模型曲線有可見轉折，每期約降 40–50%；兩個熱門擴散模型在 Diffusers 改版後也出現同樣型態。

本機模型（GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4）在 2026 年前占比微不足道，今年加速成長，作者預期 12 月創紀錄。結論：開放模型整體使用仍快速成長，下載放緩是一次性的量測調整，而非衰退；作者計畫更新追蹤工具（如 Relative Adoption Metric）。後半段付費牆後未讀。

## 出現的術語
- GGUF／AWQ／GPTQ：量化後模型的檔案或方法（見 quantization）。
- CI/CD：自動建置與測試流程，常重複下載模型。

## 可能相關的 wiki 頁面
- [[open-weights]]、[[quantization]]、[[transformers-library]]、[[vllm]]
