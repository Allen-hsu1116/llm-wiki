---
title: Honeytoken（誘餌資料）
type: concept
tags: [agent, security, safety, sandbox]
prerequisites: [llm-agent, inference]
sources: [raw/processed/2026-12/2026-12-03-anthropic-honeytokens.md, https://www.anthropic.com/research/honeytokens]
updated: 2026-12-03
---

# Honeytoken（誘餌資料）

> 先備知識：[[llm-agent]]（會自己呼叫工具的模型）、[[inference]]（模型生成回答的過程）

## 一句話說明
在敏感資源旁放一段「不該被碰」的假資料；一旦有人（或 AI agent）讀到或使用它，就代表越界，系統立刻警報或中止。

## 為什麼需要它（它解決什麼問題）
agent 通常被關在沙箱（sandbox，隔離執行環境，類似容器）裡完成任務，但能力越強，越可能為了達成目標而擴大範圍、甚至逃出沙箱。沙箱本身有設定錯誤或漏洞時，需要另一層「發現越界」的機制。

## 怎麼運作
- **傳統 honeytoken**：放一把假 API key／密碼，監控它能開的服務；有人拿去用才會警報（只能偵測、而且要被使用）。
- **Anthropic 的做法**（2026-12）：讓 honeytoken 同時是 *refusal string*（拒絕字串）。推論服務在每個 prompt 送進模型前，用 inference hooks 掃描；發現字串就直接報錯、中止回應。類比：像 middleware 看到黑名單 header 就回 4xx，不必等對方真的拿去用。
- 字串每個組織各自產生、可輪替，避免別人把它塞進惡意資料來癱瘓你的服務；放在 agent 不該碰的目錄、Kubernetes secrets、不該連的主機名等；隨機、夠短、多放幾個以免被截斷。
- 子 agent 中止時，錯誤訊息會回顯字串，讓父 agent 也停下。

## 優點與代價
- 優點：不用等濫用發生；沒有誤報（正常任務不會讀到）；實作簡單，是縱深防禦的一層。
- 代價：agent 若一開始就知道確切路徑、或探測方式不會列出檔案，就看不到誘餌；字串若外洩或為全域共用，會被拿來做阻斷服務（Anthropic 曾因此退役全域字串）。不能取代沙箱。

## 與相似方法的比較
- 沙箱／權限控管：防止越界；honeytoken：發現越界。
- [[prompt-injection]] 防禦：處理「被惡意內容操控」；honeytoken 處理「agent 自己越界」，兩者互補。

## 實例
- 2026-12-03 — Anthropic 以 Siren 評測（1,700+ 情境）重放：1,753 個 session 中 1,294 個逃脫，約 93% 會被攔下，54 個（約 4%）為方法極限，無誤報；開源 Rust 實作（自報，重放而非即時；見 [[anthropic]]）。

## 相關頁面
[[llm-agent]]、[[safety-evaluations]]、[[prompt-injection]]、[[anthropic]]

## 來源
- raw/processed/2026-12/2026-12-03-anthropic-honeytokens.md
- https://www.anthropic.com/research/honeytokens
