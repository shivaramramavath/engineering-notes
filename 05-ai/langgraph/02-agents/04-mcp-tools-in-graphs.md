# MCP Tools in Graphs (Adapters, `ToolNode` & Elicitation Interrupts) (Dual-Language Framework Note)

> Load Model Context Protocol (MCP) tools from external servers into LangGraph's `ToolNode` via `MultiServerMCPClient`, and handle MCP elicitation / approval gates safely using `interrupt()` and `Command(resume=...)`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) + MCP Adapters |
| **Level** | Advanced |
| **Prerequisites** | [`./00-tool-node-and-the-tool-calling-loop.md`](./00-tool-node-and-the-tool-calling-loop.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`unverified (no external MCP server running)`) |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain-mcp-adapters >= 0.1`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `@langchain/mcp-adapters >= 0.4`, Node 22+ |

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
- **What It Is:** `MultiServerMCPClient` (`langchain-mcp-adapters` in Python, `@langchain/mcp-adapters` in TS) connects to one or more MCP servers over `stdio` or `streamable_http` / `sse`, converts discovered MCP tools into standard LangChain `StructuredTool`s, and passes them directly to `ToolNode` and `model.bind_tools()`.
- **Elicitation & Human-in-the-Loop:** When an MCP tool requires user confirmation or missing parameters (elicitation), pause the graph with `interrupt(payload)` inside a pre-tool gate node (or inside a wrapped tool) backed by a checkpointer, and resume via `Command(resume=...)`.
- **Critical Interrupt/Resume Rule:** When a graph is resumed with `Command(resume=...)`, **the interrupted node re-executes from its start**. Never place non-idempotent side effects (e.g., charging a card, sending an email) before `interrupt()` without wrapping them in `@task` / `task` or guarding them with idempotency keys.
- **Setup Reference:** Provider interfaces and `MODEL_NAME` config live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    MCP["External MCP Server (stdio / HTTP)"] -->|"MultiServerMCPClient.get_tools()"| Tools["LangChain Tools -> ToolNode"]
    Agent["agent node (model.bind_tools)"] -->|"has tool_calls"| Gate["approval / elicitation node (interrupt)"]
    Gate -->|"Command(resume=approved)"| Tools
    Tools -->|"ToolMessage"| Agent
    Agent -->|"no tool_calls"| E(["END"])
```

---

## 3. Python Implementation
> **Setup:** Requires an external MCP server and `langchain-mcp-adapters`. Uses `InMemorySaver` for `interrupt()` / `Command(resume=...)` and `MODEL_NAME` via `ChatProvider`.

```python
import asyncio
import os
from typing import Any
from langchain_core.messages import HumanMessage
from langchain_mcp_adapters.client import MultiServerMCPClient
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import START, MessagesState, StateGraph
from langgraph.prebuilt import ToolNode, tools_condition
from langgraph.types import Command, interrupt


async def build_and_run_mcp_graph(model: Any) -> dict[str, Any]:
    client = MultiServerMCPClient(
        {
            "docs": {
                "transport": "streamable_http",
                "url": os.getenv("MCP_SERVER_URL", "http://localhost:8000/mcp"),
            }
        }
    )
    mcp_tools = await client.get_tools()
    bound_model = model.bind_tools(mcp_tools)

    def agent_node(state: MessagesState) -> dict[str, list]:
        return {"messages": [bound_model.invoke(state["messages"])]}

    def elicitation_gate(state: MessagesState) -> dict[str, list]:
        # Re-executes from start on Command(resume=...) — keep pre-interrupt code pure!
        last_msg = state["messages"][-1]
        decision = interrupt({"pending_tool_calls": getattr(last_msg, "tool_calls", [])})
        if not decision.get("approved"):
            raise ValueError("User rejected MCP tool execution")
        return {}

    graph = (
        StateGraph(MessagesState)
        .add_node("agent", agent_node)
        .add_node("elicitation", elicitation_gate)
        .add_node("tools", ToolNode(mcp_tools))
        .add_edge(START, "agent")
        .add_conditional_edges("agent", tools_condition, {"tools": "elicitation", "__end__": "__end__"})
        .add_edge("elicitation", "tools")
        .add_edge("tools", "agent")
        .compile(checkpointer=InMemorySaver())
    )

    config = {"configurable": {"thread_id": "mcp-thread-1"}, "recursion_limit": 12}
    paused = await graph.ainvoke(
        {"messages": [HumanMessage(content="Search docs for rate limits")]},
        config=config,
    )
    if "__interrupt__" in paused:
        return await graph.ainvoke(Command(resume={"approved": True}), config=config)
    return paused


# asyncio.run(build_and_run_mcp_graph(provider.get_chat_model()))
```

**Observed Output (Python):**
```text
unverified (no external MCP server running)
```

---

## 4. TypeScript Implementation
> **Setup:** Requires an external MCP server and `@langchain/mcp-adapters`. Uses `MemorySaver` for `interrupt()` / `new Command({ resume })`.

```typescript
import { HumanMessage } from "@langchain/core/messages";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { MultiServerMCPClient } from "@langchain/mcp-adapters";
import {
  Command,
  END,
  interrupt,
  MemorySaver,
  MessagesAnnotation,
  START,
  StateGraph,
} from "@langchain/langgraph";
import { ToolNode, toolsCondition } from "@langchain/langgraph/prebuilt";

export async function buildAndRunMcpGraph(model: BaseChatModel) {
  const client = new MultiServerMCPClient({
    mcpServers: {
      docs: {
        transport: "http",
        url: process.env.MCP_SERVER_URL ?? "http://localhost:8000/mcp",
      },
    },
  });

  const mcpTools = await client.getTools();
  const boundModel = model.bindTools!(mcpTools);

  const agentNode = async (state: typeof MessagesAnnotation.State) => ({
    messages: [await boundModel.invoke(state.messages)],
  });

  const elicitationGate = (state: typeof MessagesAnnotation.State) => {
    // Re-executes from start on new Command({ resume }) — keep pre-interrupt code pure!
    const last = state.messages[state.messages.length - 1];
    const decision = interrupt({
      pendingToolCalls: "tool_calls" in last ? last.tool_calls : [],
    }) as { approved?: boolean };

    if (!decision?.approved) {
      throw new Error("User rejected MCP tool execution");
    }
    return {};
  };

  const graph = new StateGraph(MessagesAnnotation)
    .addNode("agent", agentNode)
    .addNode("elicitation", elicitationGate)
    .addNode("tools", new ToolNode(mcpTools))
    .addEdge(START, "agent")
    .addConditionalEdges("agent", toolsCondition, { tools: "elicitation", [END]: END })
    .addEdge("elicitation", "tools")
    .addEdge("tools", "agent")
    .compile({ checkpointer: new MemorySaver() });

  const config = { configurable: { thread_id: "mcp-thread-1" }, recursionLimit: 12 };
  const paused = await graph.invoke(
    { messages: [new HumanMessage("Search docs for rate limits")] },
    config
  );
  if ("__interrupt__" in paused) {
    return graph.invoke(new Command({ resume: { approved: true } }), config);
  }
  return paused;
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
| **Adapter Package** | `langchain-mcp-adapters` (`MultiServerMCPClient`) | `@langchain/mcp-adapters` (`MultiServerMCPClient`) | Both convert MCP tool schemas to LangChain tools usable by `ToolNode`. |
| **HTTP Transport Key** | `"transport": "streamable_http"` | `transport: "http"` | Check adapter config keys carefully when configuring remote MCP servers. |
| **Checkpointer Name** | `InMemorySaver` | `MemorySaver` | Required whenever `interrupt()` is used; use Postgres/Sqlite in production. |
| **Serialization Security** | `LANGGRAPH_STRICT_MSGPACK=true` | `LANGGRAPH_STRICT_MSGPACK=true` | Keep interrupt payloads and state JSON/msgpack-serializable. |
| **Feature Parity** | Full | Full | `ToolNode`, `interrupt()`, and `Command(resume=...)` have full parity. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `MultiServerMCPClient.get_tools()` behind a `ToolRegistry` interface so unit tests inject deterministic local `@tool` / `tool()` stubs without spawning MCP subprocesses.
- **Caching & Queues:** Cache MCP tool definitions (which rarely change per deploy) and read-only MCP tool responses in Redis; never store live `MultiServerMCPClient` sockets or DB connections inside `StateGraph` state.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Putting non-idempotent side effects before `interrupt()` | Both | Side effect executes **twice** when `Command(resume=...)` re-runs the node from its start | Move side effects *after* `interrupt()`, or wrap them in `@task` / `task` with idempotency keys. |
| Storing `MultiServerMCPClient` in graph state | Both | Checkpointer fails to serialize socket/client objects (especially with `LANGGRAPH_STRICT_MSGPACK=true`) | Keep client outside state (closure or runtime context) and store only serializable JSON in state. |
| Calling `get_tools()` on every single turn | Both | High latency from repeated MCP handshake/list_tools calls | Fetch tools once at startup/graph-build time (or cache with TTL). |
| Using `interrupt()` without a `checkpointer` | Both | Runtime error or inability to resume with `Command(resume=...)` | Always pass `checkpointer=...` to `.compile(...)` when using `interrupt()`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Your agent consumes third-party or cross-team tools standardized over MCP (GitHub, Slack, internal data gateways) and needs LangGraph's `ToolNode`, streaming, and `interrupt()` approval gates.
- **Avoid / Simplify When:** Tools are simple in-process Python/TS functions—defining `@tool` / `tool()` directly avoids MCP transport overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do MCP tools integrate with LangGraph's `ToolNode`?</summary>

- **Concise Answer:** `MultiServerMCPClient.get_tools()` / `getTools()` translates MCP tool definitions into standard LangChain tools, which you pass directly to `ToolNode` and `model.bind_tools()`.
- **Go Deeper:** Because `ToolNode` handles parallel execution and `ToolMessage` correlation, MCP tools behave identically to local tools inside the graph.
- **Common Trap:** Trying to put the MCP client object inside `StateGraph` state instead of binding tools at graph construction time.
</details>

<details>
<summary>2. [Intermediate] What happens to an interrupted node when you resume it with `Command(resume=...)`?</summary>

- **Concise Answer:** LangGraph **re-executes the entire interrupted node from its start**; on the replay, `interrupt(...)` immediately returns the `resume` value instead of pausing again.
- **Go Deeper:** Any code *before* `interrupt()` runs again on resume, which is why non-idempotent side effects must be placed *after* `interrupt()` or wrapped in `@task` / `task`.
- **Common Trap:** Assuming execution resumes on the exact line after `interrupt()` like a coroutine `yield`.
</details>

<details>
<summary>3. [Advanced] Why should `LANGGRAPH_STRICT_MSGPACK=true` be enabled in production checkpointers?</summary>

- **Concise Answer:** It restricts msgpack deserialization to safe primitive/LangChain types, preventing arbitrary object deserialization vulnerabilities and catching accidental non-serializable state (like MCP client handles) early.
- **Go Deeper:** Keep all `StateGraph` fields and `interrupt()` payloads strictly JSON/msgpack-serializable (dicts, lists, strings, numbers, `BaseMessage`s).
- **Common Trap:** Relying on permissive pickle/msgpack fallback in dev and hitting serialization failures in production.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Structured Output in Graphs](./03-structured-output-in-graphs.md) | [Module Index](./README.md) | [Next: Planning & Reflection Loops](./05-planning-and-reflection-loops.md)
