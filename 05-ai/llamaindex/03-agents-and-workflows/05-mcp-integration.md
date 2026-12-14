# Model Context Protocol (MCP) Integration (Dual-Language Framework Note)

> Connect LlamaIndex agents to external tools and managed LlamaCloud indexes via `llama-index-tools-mcp` (`BasicMCPClient`, `McpToolSpec`) in Python, and understand the TypeScript MCP client/adapter boundary and LlamaCloud MCP server.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/03-setup-python.md](../00-setup/03-setup-python.md), [00-setup/04-setup-typescript.md](../00-setup/04-setup-typescript.md), [00-setup/05-provider-interface-and-fake-llm-and-embedder.md](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`unverified (no external MCP server running)`) |
| **Python Baseline** | `llama-index-tools-mcp`, `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `@modelcontextprotocol/sdk` + `@llamaindex/core >= 0.6.22` (adapter pattern), Node 22+ / 24 LTS |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** The **Model Context Protocol (MCP)** standardizes how LLM applications discover and invoke external tools, resources, and prompts over `stdio` or Streamable HTTP / SSE transports. In LlamaIndex Python, `llama-index-tools-mcp` wraps an MCP server into standard `FunctionTool`s via `BasicMCPClient` and `McpToolSpec`.
- **LlamaCloud MCP Server:** LlamaCloud exposes a managed MCP server (`https://mcp.llamaindex.ai/mcp` for North America, `https://mcp.eu.llamaindex.ai/mcp` for Europe, authenticated via OAuth or `Authorization: Bearer $LLAMA_CLOUD_API_KEY`) plus an open-source reference server (`run-llama/llamacloud-mcp`), letting MCP clients (Claude Desktop, Cursor, or custom agents) query LlamaCloud RAG indexes and LlamaParse pipelines directly.
- **Setup Reference:** Provider interfaces, `MockLLM` / fake models, and `.env` (`MODEL_NAME`) live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Agent as FunctionAgent / Workflow
    participant Spec as McpToolSpec / MCP Adapter
    participant Client as BasicMCPClient (SSE / HTTP / stdio)
    participant Server as MCP Server (Local or LlamaCloud)
    Agent->>Spec: to_tool_list_async()
    Spec->>Client: list_tools()
    Client->>Server: JSON-RPC tools/list
    Server-->>Client: Tool schemas (JSON Schema)
    Client-->>Spec: MCP tool definitions
    Spec-->>Agent: List[FunctionTool]
    Agent->>Client: call_tool(name, args)
    Client->>Server: JSON-RPC tools/call
    Server-->>Agent: ToolResult
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-tools-mcp` (`pip install llama-index-tools-mcp`) and the shared LLM provider from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
import os
from llama_index.core.agent.workflow import FunctionAgent
from llama_index.core.settings import Settings
from llama_index.tools.mcp import BasicMCPClient, McpToolSpec


async def main() -> None:
    mcp_url = os.environ.get("MCP_SERVER_URL", "http://127.0.0.1:8000/sse")
    client = BasicMCPClient(mcp_url)

    # Convert remote MCP tools into native LlamaIndex FunctionTools
    tool_spec = McpToolSpec(
        client=client,
        allowed_tools=["search_docs", "parse_file"],  # least-privilege allowlist
        include_resources=False,
    )
    tools = await tool_spec.to_tool_list_async()

    agent = FunctionAgent(
        name="McpAgent",
        description="Agent backed by external MCP tools",
        llm=Settings.llm,  # configured via MODEL_NAME / 00-setup
        tools=tools,
    )
    response = await agent.run("Summarize the latest architecture doc.")
    print(response)


if __name__ == "__main__":
    asyncio.run(main())
```

**Observed Output (Python):**
```text
unverified (no external MCP server running)
```

---

## 4. TypeScript Implementation
> **Setup:** `LlamaIndexTS` (`llamaindex@0.12.x`) is archived upstream and does not ship an official `McpToolSpec` package. The recommended TypeScript pattern is a thin `McpToolAdapter` behind a clean `interface` (wrapping `@modelcontextprotocol/sdk` or calling a Python FastAPI MCP gateway).

```typescript
// Minimal interface-backed MCP tool adapter for TypeScript agents
export interface McpToolDefinition {
  name: string;
  description: string;
  inputSchema: Record<string, unknown>;
}

export interface McpClientPort {
  listTools(): Promise<McpToolDefinition[]>;
  callTool(name: string, args: Record<string, unknown>): Promise<unknown>;
}

export async function loadAllowlistedMcpTools(
  client: McpClientPort,
  allowedTools: ReadonlySet<string>
) {
  const defs = await client.listTools();
  return defs
    .filter((d) => allowedTools.has(d.name))
    .map((d) => ({
      metadata: {
        name: d.name,
        description: d.description,
        parameters: d.inputSchema,
      },
      call: (args: Record<string, unknown>) => client.callTool(d.name, args),
    }));
}
```

**Observed Output (TypeScript):**
```text
unverified (no external MCP server running)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Official Package** | `llama-index-tools-mcp` (`BasicMCPClient`, `McpToolSpec`) | No native `LlamaIndexTS` `McpToolSpec` | Use `@modelcontextprotocol/sdk` behind `McpClientPort` or delegate to Python FastAPI. |
| **Workflow-as-Server** | `workflow_as_mcp` helper in `llama-index-tools-mcp` | Manual `@modelcontextprotocol/sdk` server | Python can expose a `Workflow` as an MCP server directly. |
| **LlamaCloud MCP** | Connects via Bearer token (`LLAMA_CLOUD_API_KEY`) | Same HTTP/Bearer endpoint (`mcp.llamaindex.ai/mcp`) | Region must match account (`mcp.llamaindex.ai` vs `mcp.eu.llamaindex.ai`). |
| **Feature Parity** | Full (`McpToolSpec`, `allowed_tools`, `include_resources`) | Partial (custom adapter required) | Keep tool invocation behind an interface so transport can swap cleanly. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap MCP discovery/invocation behind a `Protocol` (Python) or `interface McpClientPort` (TypeScript) so unit tests can inject an in-memory fake MCP client without spawning subprocesses or HTTP servers.
- **Caching Tool Discovery & Read-Only Results:** Cache `tools/list` schemas in Redis (e.g., 5–15 min TTL) so every agent request doesn't re-handshake the MCP server. For idempotent read-only MCP tools (e.g., `search_docs`), cache normalized `(tool_name, args_hash) -> result` in Redis with a short TTL.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Exposing all MCP server tools blindly | Both | Prompt bloat, accidental destructive tool calls | Always pass `allowed_tools=[...]` (Python) or filter via an allowlist (TS). |
| Wrong LlamaCloud regional endpoint | Both | `401` error from MCP server | Match `cloud.llamaindex.ai` -> `mcp.llamaindex.ai/mcp` and `cloud.eu.llamaindex.ai` -> `mcp.eu.llamaindex.ai/mcp`. |
| Calling `to_tool_list()` synchronously inside `asyncio` | Python | `RuntimeError: asyncio.run() cannot be called from a running event loop` | Always `await mcp_tool_spec.to_tool_list_async()` inside async workflows/servers. |
| No timeouts on remote MCP calls | Both | Agent hangs indefinitely if external MCP server stalls | Enforce per-call HTTP/SSE timeouts and circuit breakers (Note 07). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Multiple agents or IDE hosts (Claude Desktop, Cursor, internal agents) need to share the same external toolset or LlamaCloud RAG indexes without rewriting integrations per framework.
- **Avoid / Simplify When:** You only have 1–2 local Python/TS functions used by a single service—plain `FunctionTool`s have zero network/JSON-RPC overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What problem does <code>McpToolSpec</code> solve in LlamaIndex?</summary>

- **Concise Answer:** It discovers tools and resources from any MCP-compliant server via `BasicMCPClient` and converts their JSON Schemas into native LlamaIndex `FunctionTool` objects that `FunctionAgent` can call.
- **Go Deeper:** It also supports `allowed_tools` filtering and `global_partial_params` so you can bind tenant IDs or auth context server-side instead of letting the LLM supply them.
- **Common Trap:** Letting the LLM pass sensitive parameters like `user_id` or `api_key` in tool arguments instead of injecting them via partial params.
</details>

<details>
<summary>2. [Intermediate] How do you connect an agent to LlamaCloud's managed MCP server safely?</summary>

- **Concise Answer:** Point your MCP HTTP client to the region-matched endpoint (`https://mcp.llamaindex.ai/mcp` or `https://mcp.eu.llamaindex.ai/mcp`), authenticate with OAuth (interactive) or `Authorization: Bearer $LLAMA_CLOUD_API_KEY` (headless), and restrict exposed tools to an explicit allowlist.
- **Go Deeper:** For multi-tenant apps, proxy MCP calls through your backend so raw `LLAMA_CLOUD_API_KEY` credentials never reach the browser.
- **Common Trap:** Using the US endpoint for an EU LlamaCloud account, which returns `401`.
</details>

<details>
<summary>3. [Advanced] How should you handle MCP integration in a TypeScript-first stack given <code>LlamaIndexTS</code> is archived?</summary>

- **Concise Answer:** Use `@modelcontextprotocol/sdk` directly behind a `McpClientPort` interface for simple tool calls, or run `llama-index-tools-mcp` in a Python FastAPI microservice behind your Next.js/Node edge when you also need `FunctionAgent` / `AgentWorkflow`.
- **Go Deeper:** Caching `tools/list` in Redis and validating tool arguments with Zod before calling `callTool()` prevents malformed LLM payloads from hitting external MCP servers.
- **Common Trap:** Coupling your business logic directly to `llamaindex@0.12.x` internals instead of an interface boundary.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LlamaCloud / LlamaParse Docs](https://docs.cloud.llamaindex.ai/)
- [Model Context Protocol Specification](https://modelcontextprotocol.io/)

---

**Navigation:** [Prev: Human-in-the-Loop Workflows](./04-human-in-the-loop-workflows.md) | [Module Index](./README.md) | [Next: Agent Memory & State](./06-agent-memory-and-state.md)
