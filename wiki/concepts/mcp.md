---
title: MCP（Model Context Protocol）
type: concept
tags: [mcp, protocol, tool-use, agent, anthropic]
prerequisites: [tool-use, llm-agent]
sources: [https://modelcontextprotocol.io/docs/getting-started/intro, https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture.md, https://www.anthropic.com/news/model-context-protocol, https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview]
updated: 2026-11-28
---

# MCP（Model Context Protocol）

> 先備知識：[[tool-use]]、[[llm-agent]]

## 一句話說明
MCP 是一個開放標準，規定 AI 應用如何用統一的方式連接外部資料來源、工具與工作流程；官方把它比喻成「AI 應用的 USB-C 接口」。

## 為什麼需要它（它解決什麼問題）
[[tool-use]] 讓模型能請求呼叫函式，但每家 API 的工具格式不同，每個 AI 應用要接每種服務（行事曆、資料庫、Figma…）都得寫專屬整合：M 個應用 × N 個服務 = M×N 份膠水程式。MCP 把它變成 M＋N：服務方寫一個 **MCP server**，所有支援 MCP 的應用都能用。類比：LSP（Language Server Protocol）讓每個編輯器不必為每個語言各寫一套支援。Anthropic 於 2024-11-25 開源 MCP，附規格、SDK、Claude Desktop 的本機 server 支援與一批現成 server；首批採用者含 Block、Apollo，Zed、Replit、Codeium、Sourcegraph 也在整合。

## 怎麼運作
### 三個角色
- **MCP host**：AI 應用本身（Claude Code、Claude Desktop、VS Code…），負責協調。
- **MCP client**：host 內的元件；host 為每個 server 建立一個 client，各自維持專屬連線。
- **MCP server**：提供「脈絡」（context）的程式，可在本機（以 stdio 啟動子行程）或遠端（HTTP）。

### 兩層
- **資料層**：以 JSON-RPC 2.0（一種以 JSON 傳遞請求／回應的遠端呼叫格式）定義訊息與語意。
- **傳輸層**：stdio（本機行程間的標準輸入輸出，無網路開銷）或 Streamable HTTP（HTTP POST，加上選用的 Server-Sent Events 串流；建議以 OAuth 取得授權）。

### server 能提供的三種 primitive
| primitive | 用途 | 例 |
|---|---|---|
| **Tools** | 模型可呼叫的可執行函式 | 查資料庫、檔案操作 |
| **Resources** | 提供脈絡的資料 | 檔案內容、資料表 schema |
| **Prompts** | 可重用的互動模板 | system prompt、few-shot 範例（見 [[prompting]]） |

client 用 `tools/list` 等 `*/list` 方法動態發現，再以 `tools/call` 執行。流程等同 [[tool-use]] 的迴圈，只是「工具清單與執行」被標準化並外包給 server：

```
tools = []
for c in mcp_clients: tools += c.list_tools()      # 啟動時彙整所有 server 的工具
msg = llm(messages, tools)
while msg.tool_calls:                               # 模型想呼叫工具
    for call in msg.tool_calls:
        result = client_for(call.name).call_tool(call.name, call.args)
        messages.append(tool_result(call.id, result))
    msg = llm(messages, tools)
```

client 側也可提供 **elicitation**：server 在執行中向使用者追問資訊或要求確認。

### 規格版本（2026-07-28 版）
官方文件現行規格版本為 `2026-07-28`，特點：協定改為**無狀態**——每個請求都帶協定版本與 client 能力，server 不依賴先前請求；`server/discover` 讓 client 查詢 server 支援的版本與能力；change 通知需以 `subscriptions/listen` 主動訂閱；另有 Tasks 等選用擴充（讓長時間請求回傳可輪詢的 handle）。該版把 roots、sampling（請 client 代為呼叫 LLM）與協定 logging 標為**棄用**。

## 優點與代價
- 優點：一次實作、處處可用；生態大（官方列出 Claude、ChatGPT、VS Code、Cursor 等支援）；工具清單可動態變化。
- 代價與風險：
  - 工具描述與結果都占用 [[context-window]]，連很多 server 時工具數量暴增（官方建議「漸進式工具發現」；Claude API 亦有 tool search 工具按需載入）。
  - 安全：第三方 server 回傳的內容可能含 [[prompt-injection]]；工具權限過大會造成破壞，需最小權限與人工確認。見 [[safety-evaluations]]。
  - MCP 只管「脈絡如何交換」，不規定應用如何使用 LLM。

## 與相似方法的比較
- **MCP vs function calling**：function calling 是單一模型 API 的「怎麼請求呼叫」；MCP 是跨應用的「工具從哪來、怎麼接」，最終仍會轉成模型的工具呼叫。Claude API 有 MCP connector，可從 Messages API 直接連遠端 MCP server。
- **MCP vs [[rag]]**：RAG 專注於檢索文件；MCP 的 resources／tools 可以實作檢索，但範圍更廣（含動作）。

## 實例
- 2024-11-25：Anthropic 開源 MCP（[[anthropic]]）。
- 2025-05：Claude 4 發布時，Anthropic API 加入 MCP connector（取自 Wikipedia 對 Anthropic 的敘述，未核對官方公告）。
- 2026：規格 `2026-07-28` 版採無狀態設計，並提供 MCP Apps（在 AI client 內執行的互動式應用）擴充。

## 相關頁面
[[tool-use]]、[[llm-agent]]、[[agent-memory]]、[[claude-models]]、[[anthropic]]、[[prompt-injection]]

## 來源
- https://modelcontextprotocol.io/docs/getting-started/intro
- https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture.md
- https://www.anthropic.com/news/model-context-protocol
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview
