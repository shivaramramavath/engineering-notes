# 04 — Agentic & Multi-Agent Patterns (`04-patterns/`)

> Architect production multi-agent systems and self-correcting workflows in both Python and TypeScript: subgraphs with shared or isolated state, `Command`-based supervisor routing, peer-to-peer swarm handoffs, hierarchical team graphs, agentic RAG with bounded retries, and advanced workflow topologies.

| Metadata | Value |
| :--- | :--- |
| **Module** | `04-patterns/` |
| **Prerequisites** | [`../01-core/README.md`](../01-core/README.md) |
| **Python Baseline** | `langgraph >= 1.3.3`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, Node 22 LTS, TS 5.x |

---

## Module Index (`00`–`09`)

| # | Topic | Focus | Status |
| :---: | :--- | :--- | :---: |
| `00` | [Subgraphs & State Mapping](./00-subgraphs-and-state-mapping.md) | Shared state schema vs private subgraph schema with wrapper nodes | Complete |
| `01` | [Supervisor Multi-Agent](./01-supervisor-multi-agent.md) | `Command(goto=..., update=...)` supervisor routing + `recursion_limit` | Complete |
| `02` | [Swarm & Handoffs](./02-swarm-and-handoffs.md) | Peer-to-peer handoff tools returning `Command(goto=...)` + `active_agent` | Complete |
| `03` | [Hierarchical Teams](./03-hierarchical-teams.md) | Top-level supervisor coordinating nested team subgraphs | Complete |
| `04` | [Agentic RAG](./04-agentic-rag.md) | Retrieve -> grade relevance -> rewrite query / generate -> verify groundedness | Complete |
| `05` | Evaluator-Optimizer (`05-evaluator-optimizer.md`) | Generator-critic loop with structured feedback and bounded iterations | Planned (Part 2) |
| `06` | Parallelization & Map-Reduce | `Send` fan-out, fan-in aggregation, and `defer=True` synchronization | Planned (Part 2) |
| `07` | Orchestrator-Worker | Dynamic task decomposition and worker synthesis | Planned (Part 2) |
| `08` | Plan-and-Execute | Upfront planner, step executor, and adaptive replanning | Planned (Part 2) |
| `09` | Production Multi-Agent Hardening | Checkpointer namespaces, `LANGGRAPH_STRICT_MSGPACK=true`, observability | Planned (Part 2) |

---

## Recommended Reading Order

1. Start with [`00-subgraphs-and-state-mapping.md`](./00-subgraphs-and-state-mapping.md) to understand how LangGraph composes graphs and isolates private team state.
2. Compare [`01-supervisor-multi-agent.md`](./01-supervisor-multi-agent.md) (centralized routing) with [`02-swarm-and-handoffs.md`](./02-swarm-and-handoffs.md) (decentralized peer-to-peer handoffs).
3. Combine subgraphs and supervisors in [`03-hierarchical-teams.md`](./03-hierarchical-teams.md), then apply bounded self-correction loops in [`04-agentic-rag.md`](./04-agentic-rag.md).

---

**Navigation:** [Prev: Core Module](../01-core/README.md) | [Track Root](../README.md) | [Next: Subgraphs & State Mapping](./00-subgraphs-and-state-mapping.md)
