# Module 03: Agents & Workflows (`03-agents-and-workflows/`)

> Build tool-calling agents and event-driven multi-step AI workflows—from `FunctionTool` and `QueryEngineTool` to typed `Workflow` graphs, `AgentWorkflow` multi-agent handoffs, human-in-the-loop pauses, state persistence, streaming observability, and MCP integrations—in Python (`llama-index-core` + `llama-index-workflows`) and TypeScript (`llamaindex` + `@llamaindex/workflow`).

## Prerequisites

Before starting this module, complete:
- [`../00-setup/README.md`](../00-setup/README.md) (Python & TypeScript environment setup, `Settings`, and shared offline `MockLLM` / `FakeLLM` & fake embeddings)
- [`../01-core/README.md`](../01-core/README.md) (Documents, nodes, indexes, and query engines)

---

## Notes Index (`00`–`07`)

| # | Note | Core Abstractions | TS Parity |
| :--- | :--- | :--- | :--- |
| `00` | [Tools & Function Tools](./00-tools-and-function-tools.md) | `FunctionTool`, `fn_schema` (Pydantic), `tool()` + `zod`, `return_direct` | Full (`llamaindex` `tool()` + `zod`) |
| `01` | [Query Engine Tools](./01-query-engine-tools.md) | `QueryEngineTool`, `ToolMetadata`, agentic RAG tool wrapping | Full (`QueryEngineTool` in `llamaindex`) |
| `02` | [Workflows: Events & Steps](./02-workflows-events-and-steps.md) | `Workflow`, `@step`, `Event`, `StartEvent`, `StopEvent`, `Context`, `createWorkflow`, `workflowEvent` | High (`@llamaindex/workflow` functional API) |
| `03` | [Agent Workflows & Multi-Agent Handoff](./03-agent-workflows-and-multi-agent-handoff.md) | `AgentWorkflow`, `FunctionAgent`, `can_handoff_to`, workflow handoff adapter | Partial (archived upstream; workflow-based TS handoff adapter + FastAPI edge pattern) |
| `04` | [Human-in-the-Loop Workflows](./04-human-in-the-loop-workflows.md) | `InputRequiredEvent`, `HumanResponseEvent`, pause/resume | Partial |
| `05` | [MCP Integration](./05-mcp-integration.md) | `MCPToolSpec`, external tool servers, TS adapter | Partial |
| `06` | [Agent Memory & State](./06-agent-memory-and-state.md) | `ChatMemoryBuffer`, `Context.store`, Redis persistence | Partial |
| `07` | [Error Handling & Retries](./07-error-handling-and-retries.md) | `RetryPolicy`, timeouts, `early_stopping_method`, fallbacks | Partial |

---

## Learning Path

```mermaid
flowchart LR
    P["01-core (Indexes & Query Engines)"] --> N0["00: Function Tools"]
    N0 --> N1["01: QueryEngineTool"]
    N1 --> N2["02: Workflows (Events & Steps)"]
    N2 --> N3["03: AgentWorkflow & Handoffs"]
    N3 --> N4["04: Human-in-the-Loop"]
    N4 --> N5["05: MCP Integration"]
    N5 --> N6["06: Agent Memory & State"]
    N6 --> N7["07: Error Handling & Retries"]
```

---

**Navigation:** [Prev: RAG Module](../02-rag/README.md) | [LlamaIndex Track](../README.md) | [Next: 00 - Tools & Function Tools](./00-tools-and-function-tools.md)
