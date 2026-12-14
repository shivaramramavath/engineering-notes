# 08 — LangGraph Cheatsheets & Quick References

> Side-by-side Python (`langgraph 1.3.3`) and TypeScript (`@langchain/langgraph ^1.8.0`) quick-reference sheets covering core graph & functional APIs, streaming modes, `interrupt()` / `Command` replay semantics, and multi-agent pattern selection.

| Metadata | Value |
| :--- | :--- |
| **Module** | `08-cheatsheets/` |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-core/README.md`](../01-core/README.md) |
| **Python Baseline** | `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

---

## Module Index (`00`–`01`)

| # | Cheatsheet | Focus | Status |
| :---: | :--- | :--- | :--- |
| `00` | [LangGraph API Cheatsheet](./00-langgraph-api-cheatsheet.md) | Side-by-side Python & TS quick reference: `StateGraph`, `@entrypoint`/`@task`, `Command`, `Send`, `interrupt()`, checkpointers, `InMemoryStore`, `RetryPolicy`, `CachePolicy`, `defer=True` | Complete |
| `01` | [Streaming, Interrupts & Pattern Chooser](./01-streaming-interrupts-and-patterns.md) | Streaming modes (`values`, `updates`, `messages`, `custom`, `debug`), `interrupt`/`Command` replay rules table, and multi-agent pattern chooser | Complete |

---

## How to Use These Cheatsheets

1. Keep [`00-langgraph-api-cheatsheet.md`](./00-langgraph-api-cheatsheet.md) open when translating graph topologies or functional workflows between Python and TypeScript.
2. Keep [`01-streaming-interrupts-and-patterns.md`](./01-streaming-interrupts-and-patterns.md) open when wiring SSE/WebSocket streaming, human-in-the-loop `interrupt()` gates, or choosing between supervisor, swarm/handoff, router, and map-reduce topologies.

---

**Navigation:** [Prev: ../07-interview/README.md](../07-interview/README.md) | [Track Root](../README.md) | [Next: ../README.md](../README.md)
