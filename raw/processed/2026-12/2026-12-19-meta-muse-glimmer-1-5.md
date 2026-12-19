---
url: https://dev.meta.ai/models/muse-glimmer
source: Hacker News（Meta）
published: 2026-12-18
fetched: 2026-12-19
---

## 摘要
Meta 發表 Muse Glimmer 1.5：30B 參數 dense 的多模態開放權重模型（Apache 2.0），主打可在本機 GPU／Mac 執行的 agent 與 coding。頁面未載明發布日期（以 HN 日期為準）與 context 長度。

## 詳細筆記
- **規格**：30B 參數、dense（每次推論啟用全部參數，非 MoE）；多模態，強調看螢幕、讀文件並用工具與應用程式操作。未揭露層數、注意力設計、context 長度、VRAM 需求。
- **重點能力**：可靠的工具呼叫、跨重啟的持久狀態、自我管理記憶（長時間 agent）；螢幕與文件理解；同尺寸下的 agentic／coding。
- **自報基準**（xhigh 設定，對比 Glimmer 1.0、Inkling 2 Mini、Qwen 3.8-27B、Qwen4-35B-A3B）：AA-Briefcase v1.1 Elo 1,547（次佳 1,485）；AutomationBench-AA 65.0（57.9）；DeepSWE v1.1 74.1（63.0）；OSWorld v2.1 32.1（Qwen 3.8-27B 22.4）；VideoMME v2 66.0（62.8）；HLE Diamond-AA 24.7（15.3）。ScreenSpot Pro 上 Inkling 2 Mini 較高（76.5／87.7 vs 72.6／83.9）。絕對值較弱者：Terminal-Bench 4.1-AA 34.9、FrontierCode-AA 2.0 26.2。
- **部署**：權重可下載；支援 vLLM（OpenAI 相容 API）、llama.cpp（CPU／混合／全 GPU）、ExecuTorch（手機與邊緣）；附量化、speculative decoding 與 chat template 指南。
- 限制：全為 Meta 自報、方法未詳述。

## 出現的術語
- dense model：每個 token 都用到全部參數，與 MoE 相對。
- ExecuTorch：Meta 在手機／邊緣裝置執行模型的框架。

## 可能相關的 wiki 頁面
- [[meta-muse]]、[[open-weights]]、[[mixture-of-experts]]、[[quantization]]、[[speculative-decoding]]、[[vllm]]、[[llama-cpp]]、[[qwen]]
