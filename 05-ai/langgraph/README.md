# LangGraph (`langgraph/`)

> **Scope:** Dual-language (**Python & TypeScript**) stateful agent orchestration with LangGraph: shared setup written once, state schemas & reducers, nodes/edges/conditional routing, persistence/checkpointing, human-in-the-loop interrupts, streaming, subgraphs, and multi-agent architectures (`_templates/framework-note-template.md`).
> **Status:** Not started

---

## Contents (Planned)

| # | Module / Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | `00-setup/` | Shared Python & TypeScript graph setup, fake/mock models, state & checkpointer interfaces | Not started |
| 01 | `01-graph-fundamentals/` | State schemas, reducers, nodes, edges, conditional routing, cycles | Not started |
| 02 | `02-persistence-and-hitl/` | Checkpointers, `thread_id`, time-travel replay, `interrupt` & human-in-the-loop | Not started |
| 03 | `03-multi-agent-and-production/` | Subgraphs, supervisor/handoff patterns, streaming modes, Redis-backed queues & durability | Not started |

---

## Prerequisites
- [`langchain/`](../langchain/README.md) (core runnables, structured output, and tool calling)

## Learning Outcomes
After completing this track, you will be able to:
1. Model cyclic, stateful agent workflows with explicit typed state and reducers in Python and TypeScript.
2. Implement durable execution, `thread_id` persistence, and human-in-the-loop approval gates.
3. Architect maintainable multi-agent systems with bounded loops and clear failure/fallback paths.

---

**Navigation:** [Prev Track: LangChain](../langchain/README.md) | [05-ai Index](../INDEX.md) | [Next Track: LlamaIndex](../llamaindex/README.md)
