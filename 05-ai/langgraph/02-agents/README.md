# 02 — Agents, Tool Loops, Streaming & Structured Output

> Build production agentic workflows in LangGraph (Python and TypeScript): wiring `ToolNode` and `tools_condition`, choosing between `create_agent` / `createAgent` and custom `StateGraph`, streaming all five modes, enforcing Pydantic/Zod structured output with bounded retries, integrating MCP tools with elicitation interrupts, and building plan-and-reflect loops.

| Metadata | Value |
| :--- | :--- |
| **Module** | `02-agents/` |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-core/README.md`](../01-core/README.md) |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `@langchain/core >= 1.5.4`, Node 22 LTS |

---

## Module Index (`00`–`05`)

| # | Topic | Focus | Status |
| :---: | :--- | :--- | :--- |
| `00` | [ToolNode & the Tool-Calling Loop](./00-tool-node-and-the-tool-calling-loop.md) | `ToolNode`, `tools_condition` / `toolsCondition`, `AIMessage.tool_calls` -> `ToolMessage` | Complete (verified) |
| `01` | [Prebuilt vs Custom Agents](./01-prebuilt-vs-custom-agents.md) | `langchain.agents.create_agent` / `createAgent` vs custom `StateGraph` (`create_react_agent` deprecated) | Complete (custom verified) |
| `02` | [Streaming Modes](./02-streaming-modes.md) | `values`, `updates`, `messages`, `custom`, `debug` & multi-mode streaming | Complete (verified) |
| `03` | [Structured Output in Graphs](./03-structured-output-in-graphs.md) | Pydantic v2 / Zod validation node with bounded retry loop | Complete (verified) |
| `04` | [MCP Tools in Graphs](./04-mcp-tools-in-graphs.md) | Loading MCP tools via adapters into `ToolNode` + `interrupt()` elicitation | Complete (live MCP unverified) |
| `05` | [Planning & Reflection Loops](./05-planning-and-reflection-loops.md) | Plan-and-execute + self-critique bounded revision loop | Complete (verified) |

---

## Recommended Reading Order

1. Start with [`00-tool-node-and-the-tool-calling-loop.md`](./00-tool-node-and-the-tool-calling-loop.md) to understand the core ReAct-style message cycle inside `StateGraph`.
2. Read [`01-prebuilt-vs-custom-agents.md`](./01-prebuilt-vs-custom-agents.md) before starting a new agent so you choose the right abstraction (`create_agent` / `createAgent` vs custom `StateGraph`).
3. Layer on [`02-streaming-modes.md`](./02-streaming-modes.md) and [`03-structured-output-in-graphs.md`](./03-structured-output-in-graphs.md) for production UX and schema guarantees.
4. Finish with [`04-mcp-tools-in-graphs.md`](./04-mcp-tools-in-graphs.md) and [`05-planning-and-reflection-loops.md`](./05-planning-and-reflection-loops.md) for external tool ecosystems and multi-step reasoning loops.

---

**Navigation:** [Prev: Core Module](../01-core/README.md) | [Track Root](../README.md) | [Next: ToolNode & Tool-Calling Loop](./00-tool-node-and-the-tool-calling-loop.md)
