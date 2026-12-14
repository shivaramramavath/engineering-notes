# 03-agents-and-tools: Agents, Tools, Middleware & MCP (`00`–`08`)

> **Scope:** Dual-language (**Python & TypeScript**) agent engineering in LangChain v1.x: typed tool schemas (`@tool` / `tool()`, Pydantic v2 / Zod, `ToolRuntime`), the current `create_agent` / `createAgent` constructor, composable middleware & guardrails, human-in-the-loop approvals, MCP tool adapters, SQL/API tools, structured agent outputs, multi-agent handoffs, and loop/error bounds.
> **Prerequisites:** [`../01-core/README.md`](../01-core/README.md) (messages, swappable providers, `.bind_tools()` / `.bindTools()`, and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

---

## Module Index (`00`–`08`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-tool-design-and-schemas.md`](./00-tool-design-and-schemas.md) | `@tool` / `tool()`, Pydantic v2 / Zod schemas, `ToolRuntime`, descriptions | Complete |
| 01 | [`01-agents-with-the-current-constructor.md`](./01-agents-with-the-current-constructor.md) | `create_agent` / `createAgent` (replacing deprecated `AgentExecutor` / `initialize_agent`) | Complete |
| 02 | [`02-middleware-and-guardrails.md`](./02-middleware-and-guardrails.md) | `AgentMiddleware` / `createMiddleware`, `SummarizationMiddleware`, `PIIMiddleware` / `piiRedactionMiddleware`, `ToolErrorMiddleware` | Complete |
| 03 | [`03-human-in-the-loop-basics.md`](./03-human-in-the-loop-basics.md) | `HumanInTheLoopMiddleware` / `humanInTheLoopMiddleware`, `InMemorySaver` / `MemorySaver`, `Command(resume=...)` | Complete |
| 04 | [`04-mcp-tools-via-adapters.md`](./04-mcp-tools-via-adapters.md) | `langchain-mcp-adapters` v0.3.x+ & `@langchain/mcp-adapters` v2.x `{server}_{tool}` prefix & elicitation interrupts | Complete |
| 05 | [`05-sql-and-api-tools.md`](./05-sql-and-api-tools.md) | Read-only SQL toolkits, REST/OpenAPI tool wrappers, input allowlists | Complete |
| 06 | [`06-safe-code-execution.md`](./06-safe-code-execution.md) | Sandboxed code execution (container/microVM/WASM), timeouts, egress isolation | Complete |
| 07 | `07-multi-agent-handoffs-and-subagents.md` | Tool-as-subagent pattern, supervisor routing, LangGraph composition | Planned |
| 08 | `08-loop-limits-and-agent-errors.md` | `ModelCallLimitMiddleware`, `ToolCallLimitMiddleware`, `recursion_limit`, `ToolRetryMiddleware` | Planned |

---

## Learning Outcomes
After completing Part 1 (`00`–`04`), you will be able to:
1. Author deterministic, schema-validated tools using `@tool` / `tool()` with Pydantic v2, Zod, and injected `ToolRuntime` context.
2. Build and test tool-calling agents offline using `create_agent` (Python) and `createAgent` (TypeScript) without legacy `AgentExecutor`.
3. Enforce PII redaction, context summarization, and safe tool error fallbacks via `AgentMiddleware` / `createMiddleware`.
4. Pause and resume sensitive tool executions with `HumanInTheLoopMiddleware` / `humanInTheLoopMiddleware`, LangGraph checkpointers, and `Command(resume=...)`.
5. Connect external Model Context Protocol (MCP) servers cleanly via `langchain-mcp-adapters` and `@langchain/mcp-adapters` with `{server}_{tool}` namespacing and elicitation interrupts.

---

**Navigation:** [Prev Module: 01-core](../01-core/README.md) | [LangChain Track](../README.md) | [Start: 00 Tool Design & Schemas](./00-tool-design-and-schemas.md)
