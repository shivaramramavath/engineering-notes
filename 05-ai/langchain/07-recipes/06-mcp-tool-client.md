# Multi-Server MCP Tool Client (Production Pattern Recipe)

> Connect `create_agent` / `createAgent` to multiple external Model Context Protocol (MCP) servers using `MultiServerMCPClient`, `{server}_{tool}` namespacing, and LangGraph elicitation interrupts.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Advanced |
| **Prerequisites** | [`../03-agents-and-tools/04-mcp-tools-via-adapters.md`](../03-agents-and-tools/04-mcp-tools-via-adapters.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Draft (unverified: no external MCP server running) |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** An engineering assistant needs tools from two separate MCP servers (`docs` and `github`), both of which expose a `search` tool, and must pause cleanly if an MCP server triggers an elicitation request for extra user input.
- **Success Criteria:**
  - Tools are namespaced as `{server}_{tool}` (`docs_search`, `github_search`) to eliminate name collisions.
  - Elicitation requests from MCP servers surface as LangGraph `__interrupt__` events and resume via `Command(resume=...)`.

---

## 2. Architecture Diagram

```mermaid
sequenceDiagram
    participant Agent as create_agent / createAgent
    participant Client as MultiServerMCPClient
    participant Docs as MCP: docs (HTTP)
    participant GH as MCP: github (stdio)

    Agent->>Client: get_tools() / getTools()
    Client->>Docs: list_tools() -> search
    Client->>GH: list_tools() -> search
    Client-->>Agent: [docs_search, github_search]
    Agent->>Client: Call docs_search(query)
    alt Elicitation requested
        Docs-->>Client: elicit(schema)
        Client-->>Agent: LangGraph __interrupt__
        Note over Agent: Resume with Command(resume=...)
    end
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (`ChatProvider`).
- **Interfaces:** `MultiServerMCPClient` (`langchain-mcp-adapters` v0.3.x+ in Python; `@langchain/mcp-adapters` v2.x in TypeScript), `InMemorySaver` / `MemorySaver`, `Command(resume=...)`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`langchain-mcp-adapters`)

```python
from langchain.agents import create_agent
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.messages import HumanMessage
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.checkpoint.memory import InMemorySaver


async def run_mcp_agent(model: BaseChatModel, prompt: str) -> str:
    client = MultiServerMCPClient(
        {
            "docs": {"transport": "streamable_http", "url": "http://localhost:8001/mcp"},
            "github": {"transport": "stdio", "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"]},
        },
        tool_name_prefix=True,
    )
    tools = await client.get_tools()  # exposes docs_search, github_search
    agent = create_agent(model=model, tools=tools, checkpointer=InMemorySaver())
    out = await agent.ainvoke(
        {"messages": [HumanMessage(content=prompt)]},
        config={"configurable": {"thread_id": "mcp-session-1"}},
    )
    return str(out["messages"][-1].content)
```

### Step 2: TypeScript Implementation (`@langchain/mcp-adapters` v2.x)

```typescript
import { MultiServerMCPClient } from "@langchain/mcp-adapters";
import { createAgent } from "langchain";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { HumanMessage } from "@langchain/core/messages";
import { MemorySaver } from "@langchain/langgraph";

export async function runMcpAgent(model: BaseChatModel, prompt: string) {
  const client = new MultiServerMCPClient({
    mcpServers: {
      docs: { transport: "http", url: "http://localhost:8001/mcp" },
      github: { transport: "stdio", command: "npx", args: ["-y", "@modelcontextprotocol/server-github"] },
    },
  });
  const tools = await client.getTools(); // v2.x defaults to {server}_{tool} prefixing
  const agent = createAgent({ model, tools, checkpointer: new MemorySaver() });
  const out = await agent.invoke(
    { messages: [new HumanMessage(prompt)] },
    { configurable: { thread_id: "mcp-session-1" } }
  );
  await client.close();
  return out.messages.at(-1)?.content;
}
```

---

## 5. Verification & Expected Output

```text
unverified (no external MCP server running)
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Tool name collision across MCP servers** | One server silently overwrites another's tool | Enable `tool_name_prefix=True` (Py) / default `{server}_{tool}` prefixing (TS v2.x) |
| **MCP server process hangs or leaks (`stdio`)** | Orphaned child processes | Always call `await client.close()` in a `finally` block |
| **Elicitation without checkpointer** | Cannot pause/resume mid-tool | Attach a LangGraph checkpointer (`InMemorySaver` / Postgres) and `thread_id` |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache `client.get_tools()` / `getTools()` metadata per server version in memory/Redis rather than re-handshaking on every HTTP request.
- **Queues:** Route long-running MCP tool executions (repo indexing, large exports) to a Redis-backed worker queue.

---

## 8. Related Recipes & Further Reading
- [MCP Adapters (JS)](https://www.npmjs.com/package/@langchain/mcp-adapters)
- [LangChain Docs](https://docs.langchain.com/)
- Prev: [05-streaming-chat-api.md](./05-streaming-chat-api.md)

---

**Navigation:** [Prev: Streaming Chat API](./05-streaming-chat-api.md) | [Module Index](./README.md) | [Next: Interview Prep](../08-interview/README.md)
