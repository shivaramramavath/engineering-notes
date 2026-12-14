# 07-recipes: End-to-End Production Recipes (`00`–`06`)

> **Scope:** Dual-language (**Python & TypeScript**) production recipes wiring together LangChain v1.x primitives: swappable `ChatProvider` / `EmbeddingProvider` boundaries, `create_agent` / `createAgent`, composable middleware, LangGraph checkpointers & `Command(resume=...)`, `RunnableLambda.batch()`, streaming, and MCP adapters.
> **Prerequisites:** [`../03-agents-and-tools/README.md`](../03-agents-and-tools/README.md) (plus shared setup & fake models in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

---

## Module Index (`00`–`06`)

| # | Recipe | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-document-qa-with-citations.md`](./00-document-qa-with-citations.md) | Grounded retrieval Q&A returning typed `doc_id` + `snippet` citations | Complete |
| 01 | [`01-sql-analytics-agent.md`](./01-sql-analytics-agent.md) | Read-only SQL analytics agent (`SELECT`-only, table allowlist, row bounds) | Complete |
| 02 | [`02-support-ticket-triage.md`](./02-support-ticket-triage.md) | Ticket triage with `HumanInTheLoopMiddleware` refund approval & `Command(resume=...)` | Complete |
| 03 | [`03-research-assistant.md`](./03-research-assistant.md) | Bounded multi-step research agent (`ModelCallLimitMiddleware` & `ToolCallLimitMiddleware`) | Complete |
| 04 | [`04-structured-extraction-pipeline.md`](./04-structured-extraction-pipeline.md) | Concurrent `.batch()` extraction with Pydantic v2 / Zod schema validation | Complete |
| 05 | [`05-streaming-chat-api.md`](./05-streaming-chat-api.md) | Token-streaming chat endpoint (`stream_mode="messages"`) with `thread_id` persistence | Complete |
| 06 | [`06-mcp-tool-client.md`](./06-mcp-tool-client.md) | Multi-server MCP client (`{server}_{tool}` prefixing & elicitation interrupts) | Draft (unverified: no external MCP server running) |

---

## Learning Outcomes
After completing this module, you will be able to:
1. Compose retrieval, structured outputs, and citation verification behind swappable `ChatProvider` and `EmbeddingProvider` interfaces.
2. Ship tool-calling agents (`create_agent` / `createAgent`) with deterministic safety guardrails (SQL allowlists, HITL approvals, and call-limit middleware).
3. Run high-throughput batch extraction pipelines and token-streaming conversational APIs with thread-scoped LangGraph memory.
4. Integrate external MCP tool servers cleanly while handling tool-name collisions and mid-execution elicitation interrupts.

---

**Navigation:** [Prev Module: 03-agents-and-tools](../03-agents-and-tools/README.md) | [LangChain Track](../README.md) | [Start: 00 Document Q&A with Citations](./00-document-qa-with-citations.md)
