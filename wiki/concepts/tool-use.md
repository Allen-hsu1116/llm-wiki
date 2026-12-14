---
title: 工具使用 (Tool Use / Function Calling)
type: concept
tags: [tool-use, function-calling, mcp, api]
prerequisites: [prompting, token]
sources: [https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview, https://developers.openai.com/api/docs/guides/function-calling, https://modelcontextprotocol.io/docs/getting-started/intro, https://arxiv.org/abs/2302.04761, https://arxiv.org/abs/2210.03629, https://www.anthropic.com/news/model-context-protocol, https://openai.com/index/new-tools-for-building-agents/]
updated: 2026-12-14
---

# 工具使用 (Tool Use / Function Calling)

> 先備知識：[[prompting]]、[[token]]

## 一句話說明
工具使用讓 LLM 不只輸出文字，還能「請求呼叫」外部函式（搜尋、計算、查資料庫、執行程式、操作電腦），由你的程式真正執行後把結果回給模型。

## 為什麼需要它（它解決什麼問題）
LLM 本身有明顯弱點：算術容易錯、不知道最新資訊、無法存取你的系統、也不能真的做任何事。把這些交給確定性的程式處理，模型只負責「決定要呼叫什麼」，既準確又能與真實世界互動，也能減少 [[hallucination]]。這是 [[llm-agent]] 的基礎能力。

## 怎麼運作
關鍵觀念：**模型不會自己執行函式**。它只輸出一段結構化文字，表示「我想呼叫 `get_weather(city="Taipei")`」，真正執行的是你的程式。類比：模型像是只能寫出 RPC 請求的客戶端，你的程式才是伺服器端。

1. **宣告工具**：用 JSON Schema 描述每個工具的名稱、用途說明與參數，連同訊息一起送給 API。說明寫得越清楚，模型越會選對。
2. **模型決策**：模型回應中若需要工具，會產出工具呼叫（名稱＋JSON 參數），否則直接回答。這是靠訓練讓模型學會輸出這種格式，而不是只靠提示。
3. **應用程式執行**：你的程式解析呼叫、驗證參數、執行函式。
4. **回傳結果**：把結果以「工具結果」訊息附回對話，再呼叫模型一次，由它整合成最終答案，或繼續呼叫下一個工具。

官方文件對照（已核對）：
- **Anthropic**：工具以 `input_schema`（JSON Schema）定義；模型回應 `stop_reason: "tool_use"` 並帶 `tool_use` 區塊，你的程式執行後以 `tool_result` 區塊送回。工具依「在哪執行」分為 **client tools**（你的應用執行，含自訂工具與 `bash`、`text_editor` 等 Anthropic 定義 schema 的工具）與 **server tools**（Anthropic 基礎設施執行，如 `web_search`、`code_execution`）。`strict: true` 可確保呼叫一定符合 schema；`tool_choice` 可強制使用工具。
- **OpenAI**：流程為「送出可用工具 → 收到工具呼叫 → 執行函式 → 以 `function_call_output`（引用 `call_id`）送回 → 取得最終回應或更多呼叫」；函式工具有 `type`、`name`、`description`、`parameters`（JSON Schema）、`strict`。strict 模式要求每個物件設 `additionalProperties: false` 且所有屬性列入 `required`（可選欄位用 `null` 型別表達），官方建議一律開啟。
- 兩家流程本質相同，差別在欄位名稱。

```
tools = [{"name": "get_weather",
          "description": "查詢城市天氣",
          "parameters": {"city": "string"}}]
msg = llm(messages, tools)
while msg.tool_calls:
    for c in msg.tool_calls:
        messages.append(tool_result(c.id, REGISTRY[c.name](**c.args)))
    msg = llm(messages, tools)
print(msg.text)
```

這個迴圈就是 [[llm-agent]] 的雛形。

### 歷史與相關研究
- **Toolformer**（Meta，2023-02-09）：讓模型以自我監督方式學會呼叫計算機、搜尋、翻譯、日曆等 API，每個 API 只需少量示範，零樣本表現明顯提升且不損害語言能力。
- **ReAct**（2022-10）：以提示讓模型交錯「推理」與「行動」（如查 Wikipedia）。

### MCP（Model Context Protocol）簡述
（完整說明見 [[mcp]]。）Anthropic 於 2024-11-25 宣布的開放標準。以前每個 AI 應用要連每種資料來源都得寫專屬整合；MCP 定義一個共通協定：資料或功能的提供者實作 **MCP server**，AI 應用作為 **MCP client** 連接。類比是 USB 或 LSP（語言伺服器協定）：寫一次，所有支援的客戶端都能用。

### Responses API
OpenAI 於 2025-03-11 推出 Responses API，結合 Chat Completions 的簡潔與 Assistants API 的工具能力，一次呼叫可處理多個工具與多輪；內建 web search、file search（對文件集合做檢索，見 [[rag]]）、computer use（把模型產生的滑鼠鍵盤動作轉成指令，當時為研究預覽）。OpenAI 說 Chat Completions 仍會支援，但建議新整合使用 Responses API。

## 優點與代價
優點：準確（交給確定性程式）、可取得即時資訊、可行動、可組合。

代價與風險：
- 模型可能選錯工具、給錯參數、或在不需要時亂呼叫；需驗證輸入。
- 工具描述與結果都占用 [[context-window]]；工具太多會讓選擇變困難。
- **安全**：提示注入——工具回傳的網頁或文件內容可能夾帶惡意指令；權限過大會造成破壞，需要沙盒、最小權限與人工確認。見 [[safety-evaluations]]。
- 多一輪往返，增加延遲與成本。

## 與相似方法的比較
- **Function calling vs 結構化輸出**：後者只要求回答符合某個 JSON 格式，不涉及執行；前者是請求外部動作。
- **Function calling vs MCP**：前者是單一 API 的呼叫機制；MCP 是跨應用共用工具來源的協定，最後仍轉換成模型的工具呼叫。
- **Tool use vs [[rag]]**：RAG 可視為一種專門用於檢索的工具。

## 實例
- 2026-12-14 — DeepSeek-V4.1-Flash-1214 以 parallel tool calling（一回合同時發多個互不相依的呼叫）減少 round trip，自報在耗時—分數曲線上前移（[[deepseek]]）。
- 2023-02：Toolformer。
- 2024-11-25：MCP 發布。
- 2025-03-11：OpenAI Responses API 與內建工具。
- 2026-11-09：Claude Fable 5.2 自報 OSWorld 2.1 89.3%，該 [[benchmark]] 測的是操作電腦（廠商自報），見 [[claude-models]]。

## 相關頁面
- [[mcp]]、[[prompt-injection]]、[[llm-agent]]、[[prompting]]、[[rag]]、[[agent-memory]]、[[hallucination]]、[[reasoning-models]]、[[safety-evaluations]]

## 來源
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
- https://developers.openai.com/api/docs/guides/function-calling
- https://modelcontextprotocol.io/docs/getting-started/intro
- https://arxiv.org/abs/2302.04761
- https://arxiv.org/abs/2210.03629
- https://www.anthropic.com/news/model-context-protocol
- https://openai.com/index/new-tools-for-building-agents/
