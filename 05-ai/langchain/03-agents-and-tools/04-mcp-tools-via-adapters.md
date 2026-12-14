# MCP Tools via Adapters (`{server}_{tool}` Prefix & Elicitation Interrupts) (Dual-Language Framework Note)

> Connecting Model Context Protocol (MCP) servers to LangChain agents via `langchain-mcp-adapters` (Python v0.3.x+) and `@langchain/mcp-adapters` (TypeScript v2.x), covering `{server}_{tool}` namespacing and elicitation-to-interrupt mapping.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain + `langchain-mcp-adapters` / `@langchain/mcp-adapters` |
| **Level** | Intermediate |
| **Prerequisites** | [01-agents-with-the-current-constructor.md](./01-agents-with-the-current-constructor.md), [03-human-in-the-loop-basics.md](./03-human-in-the-loop-basics.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Draft (unverified: no external MCP server running in local scratch) |
| **Python Baseline** | `langchain-mcp-adapters >= 0.3.0` (`langchain[mcp]`), Python `3.12+` |
| **TypeScript Baseline** | `@langchain/mcp-adapters >= 2.0.1`, `@langchain/core ^1.2.6`, `@langchain/langgraph ^1.4.13`, Node `22+` |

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
- **What It Is:** MCP (Model Context Protocol) standardizes how external tool servers (GitHub, Postgres, filesystem, internal services) expose tools, prompts, and resources over `stdio` or Streamable HTTP. `langchain-mcp-adapters` (Python) and `@langchain/mcp-adapters` (TypeScript) convert MCP tools into standard LangChain tools consumable by `create_agent` / `createAgent`.
- **Why It Exists:** Instead of writing custom tool wrappers for every SaaS API, teams run MCP servers and connect them through `MultiServerMCPClient`.
- **Key v2 / v0.3+ Semantics:**
  - **`{server}_{tool}` Prefix:** When multiple MCP servers expose colliding tool names (e.g., `search` on both `docs` and `github`), prefixing namespaces them as `docs_search` and `github_search` (enabled by default in `@langchain/mcp-adapters` v2.x; configurable via `tool_name_prefix=True` in Python).
  - **Elicitation Interrupts:** When an MCP server requests mid-execution user input (MCP elicitation), the adapter surfaces it as a LangGraph interrupt (`__interrupt__`) so the agent pauses and resumes via `Command(resume=...)` with a checkpointer.
- **Setup Reference:** Shared `ChatProvider` and `MODEL_NAME` config live in [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Agent as create_agent / createAgent
    participant Adapter as MultiServerMCPClient
    participant MCP as External MCP Server (stdio / HTTP)

    Agent->>Adapter: get_tools() / getTools()
    Adapter->>MCP: list_tools()
    MCP-->>Adapter: Tool schemas
    Adapter-->>Agent: Namespaced tools ({server}_{tool})
    Agent->>Adapter: Call "github_search"
    Adapter->>MCP: call_tool("search", args)
    alt MCP Elicitation requested
        MCP-->>Adapter: elicit(schema)
        Adapter-->>Agent: LangGraph __interrupt__
        Note over Agent: Resume with Command(resume=...)
    end
    MCP-->>Adapter: Tool result
    Adapter-->>Agent: ToolMessage
```

---

## 3. Python Implementation
> **Setup:** Uses `MODEL_NAME` provider from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) with `langchain-mcp-adapters` (`v0.3.x+`).

```python
import os
from langchain.agents import create_agent
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.checkpoint.memory import InMemorySaver


async def run_mcp_agent(question: str) -> str:
    client = MultiServerMCPClient(
        {
            "math": {
                "transport": "stdio",
                "command": "python",
                "args": ["-m", "my_mcp_math_server"],
            },
            "docs": {
                "transport": "http",
                "url": os.environ["DOCS_MCP_URL"],
            },
        },
        tool_name_prefix=True,  # exposes tools as math_add, docs_search, etc.
    )
    tools = await client.get_tools()
    agent = create_agent(
        model=os.environ["MODEL_NAME"],
        tools=tools,
        checkpointer=InMemorySaver(),  # required if MCP server triggers elicitation interrupts
    )
    res = await agent.ainvoke(
        {"messages": [{"role": "user", "content": question}]},
        config={"configurable": {"thread_id": "mcp-1"}},
    )
    return str(res["messages"][-1].content)
```

**Observed Output (Python):**
```text
unverified (no external MCP server running)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `MODEL_NAME` provider from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md) with `@langchain/mcp-adapters` v2.x (`2.0.1+`).

```typescript
import { createAgent } from "langchain";
import { MultiServerMCPClient } from "@langchain/mcp-adapters";
import { MemorySaver } from "@langchain/langgraph";

export async function runMcpAgent(question: string) {
  const client = new MultiServerMCPClient({
    math: {
      transport: "stdio",
      command: "node",
      args: ["./dist/math-mcp-server.js"],
    },
    docs: {
      transport: "http",
      url: process.env.DOCS_MCP_URL!,
    },
  });

  // v2.x prefixes tools as {server}_{tool} by default (e.g., math_add, docs_search)
  const tools = await client.getTools();
  const agent = createAgent({
    model: process.env.MODEL_NAME!,
    tools,
    checkpointer: new MemorySaver(), // supports MCP elicitation -> LangGraph interrupt
  });

  try {
    const res = await agent.invoke(
      { messages: [{ role: "user", content: question }] },
      { configurable: { thread_id: "ts-mcp-1" } }
    );
    return res.messages[res.messages.length - 1]?.content;
  } finally {
    await client.close();
  }
}
```

**Observed Output (TypeScript):**
```text
unverified (no external MCP server running)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`langchain-mcp-adapters` v0.3.x+) | TypeScript (`@langchain/mcp-adapters` v2.x) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Default Tool Prefix** | `tool_name_prefix=True` opt-in (`{server}_{tool}`) | `{server}_{tool}` enabled by default in v2.x | Prevents tool-name collisions across multiple MCP servers |
| **Transport Config** | `"stdio"` / `"http"` (Streamable HTTP) | `"stdio"` / `"http"` (MCP TS SDK 2) | Legacy SSE transport is superseded by Streamable HTTP |
| **Elicitation Handling** | Callback / LangGraph interrupt integration | Native LangGraph `__interrupt__` mapping | Requires a LangGraph checkpointer + `thread_id` to resume |
| **Cleanup** | Async context / client session management | `await client.close()` | Always close stdio subprocesses in `finally` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `MultiServerMCPClient.get_tools()` / `getTools()` behind a `ToolRegistry` interface (`Protocol` in Python, `interface` in TS) so offline unit tests can return local `@tool` / `tool()` stubs without spawning MCP subprocesses.
- **Caching & Queues:** Cache MCP tool discovery metadata (`list_tools`) in Redis with a short TTL if startup latency is high; offload long-running MCP side effects to background queues where supported.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Tool name collisions across servers | Python | Second server's `search` overwrites first | Set `tool_name_prefix=True` in `MultiServerMCPClient` |
| Leaking `stdio` child processes | Both | Orphaned node/python MCP processes on error | Always `await client.close()` in `try/finally` |
| Missing checkpointer with elicitation | Both | Agent crashes when MCP server requests user input | Attach `InMemorySaver` / `MemorySaver` (or Postgres) + `thread_id` |
| Connecting untrusted third-party MCP servers | Both | Prompt injection via tool descriptions or exfiltration | Pin server versions, allowlist tools, and gate mutating tools with HITL |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Multiple agents or clients share standardized external integrations (repos, ticketing, databases) exposed as MCP servers.
- **Avoid / Simplify When:** You only need 1–2 internal functions in the same codebase—plain `@tool` / `tool()` functions have zero IPC/subprocess overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does @langchain/mcp-adapters v2.x prefix tool names with {server}_{tool} by default?</summary>

- **Concise Answer:** When connecting multiple MCP servers to one agent, different servers often expose generic names like `search` or `query`; `{server}_{tool}` prevents silent overwrites and clarifies provenance for the LLM.
- **Go Deeper:** In Python `langchain-mcp-adapters`, enable `tool_name_prefix=True` on `MultiServerMCPClient` for the same behavior.
- **Common Trap:** Hard-coding unprefixed tool names in `HumanInTheLoopMiddleware(interrupt_on=...)` when prefixing is active.
</details>

<details>
<summary>2. [Intermediate] How do MCP elicitation requests integrate with LangGraph agents?</summary>

- **Concise Answer:** When an MCP server requests additional user input mid-tool-call (elicitation), the adapter maps it to a LangGraph interrupt (`__interrupt__`), pausing the graph until resumed with `Command(resume=...)`.
- **Go Deeper:** This reuses the exact same checkpointer + `thread_id` mechanism as `HumanInTheLoopMiddleware`.
- **Common Trap:** Running an elicitation-capable MCP server without a LangGraph checkpointer configured on `create_agent` / `createAgent`.
</details>

<details>
<summary>3. [Advanced] How do you test an MCP-backed agent offline in CI without running external MCP servers?</summary>

- **Concise Answer:** Abstract tool loading behind a `ToolProvider` interface: production injects `MultiServerMCPClient.get_tools()`, while CI injects local fake `@tool` / `tool()` definitions with matching `{server}_{tool}` names and schemas alongside `FakeToolChatModel` / `FakeToolCallingModel`.
- **Go Deeper:** For integration tests, spawn a minimal local `stdio` MCP test server in a fixture and assert `client.close()` cleans up the process.
- **Common Trap:** Calling live external HTTP MCP endpoints in unit tests, causing flaky CI builds.
</details>

---

## 10. Further Reading
- [@langchain/mcp-adapters on npm](https://www.npmjs.com/package/@langchain/mcp-adapters)
- [LangChain Python Docs](https://python.langchain.com/docs/introduction/)
- [LangChain JS/TS Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 03 Human-in-the-Loop Basics](./03-human-in-the-loop-basics.md) | [Module Index](./README.md) | [Next: 05 SQL & API Tools](./05-sql-and-api-tools.md)
