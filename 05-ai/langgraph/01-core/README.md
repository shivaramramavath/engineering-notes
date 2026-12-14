# 01 — Core LangGraph (`StateGraph`, Reducers, Routing & Functional API)

> Master the foundational execution model of LangGraph in both Python and TypeScript: choosing between the Graph API and Functional API, designing typed state schemas, composing reducers, wiring Pregel supersteps, building bounded loops, and using `Command` / `Send` for dynamic routing and map-reduce fan-out.

| Metadata | Value |
| :--- | :--- |
| **Module** | `01-core/` |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md) |
| **Python Baseline** | `langgraph >= 1.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, Node 22 LTS, TS 5.x |

---

## Module Index (`00`–`10`)

| # | Topic | Focus | Status |
| :---: | :--- | :--- | :--- |
| `00` | [Graph API vs Functional API](./00-graph-api-vs-functional-api.md) | `StateGraph` vs `@entrypoint`/`@task` (`entrypoint`/`task` in TS) | Complete |
| `01` | [State Schemas](./01-state-schemas.md) | `TypedDict` / Pydantic `BaseModel` vs `Annotation.Root` / Zod; input/output/private schemas | Complete |
| `02` | [Reducers in Depth](./02-reducers-in-depth.md) | `operator.add`, `add_messages`, custom reducers; TS `reducer` & `messagesStateReducer` | Complete |
| `03` | [Nodes and Edges](./03-nodes-and-edges.md) | `START`, `END`, `add_node`, `add_edge`, Pregel superstep execution model | Complete |
| `04` | [Conditional Edges and Loops](./04-conditional-edges-and-loops.md) | `add_conditional_edges`, routing functions, bounded retry loops | Complete |
| `05` | [Command and Send](./05-command-and-send.md) | `Command(update=..., goto=...)` & `Send(node, payload)` dynamic map-reduce fan-out | Complete |
| `06` | Recursion Limits and Termination | `recursion_limit` / `recursionLimit`, `RemainingSteps`, graceful termination | Planned (Part 2) |
| `07` | Node Caching and Deferred Nodes | `CachePolicy`, `InMemoryCache`, Redis cache, `defer=True` fan-in nodes | Planned (Part 2) |
| `08` | Runtime Context and Config | `RunnableConfig`, `configurable`, runtime dependency injection | Planned (Part 2) |
| `09` | Functional API Deep Dive | `@entrypoint` / `@task` replay, determinism, and side-effect isolation | Planned (Part 2) |
| `10` | Serialization and Strict Msgpack | JSON/msgpack state rules & `LANGGRAPH_STRICT_MSGPACK=true` | Planned (Part 2) |

---

## Recommended Reading Order

1. Start with [`00-graph-api-vs-functional-api.md`](./00-graph-api-vs-functional-api.md) to pick the right programming model for your workflow.
2. Read [`01-state-schemas.md`](./01-state-schemas.md) and [`02-reducers-in-depth.md`](./02-reducers-in-depth.md) together—state shape and reducers govern how parallel nodes merge updates.
3. Follow [`03-nodes-and-edges.md`](./03-nodes-and-edges.md) -> [`04-conditional-edges-and-loops.md`](./04-conditional-edges-and-loops.md) -> [`05-command-and-send.md`](./05-command-and-send.md) to master static graphs, bounded cycles, and dynamic map-reduce.

---

**Navigation:** [Prev: Setup Module](../00-setup/README.md) | [Track Root](../README.md) | [Next: Graph API vs Functional API](./00-graph-api-vs-functional-api.md)
