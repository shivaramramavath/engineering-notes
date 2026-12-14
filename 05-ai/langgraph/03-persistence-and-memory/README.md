# 03 — Persistence, Durable Execution, Interrupts & Memory

> Master LangGraph's persistence layer in both Python and TypeScript: choosing and configuring checkpointers, isolating multi-tenant threads, achieving crash-safe durable execution with `@task` / `task`, pausing and resuming workflows with `interrupt()` + `Command(resume=...)`, and building human-in-the-loop approval/edit gates.

| Metadata | Value |
| :--- | :--- |
| **Module** | `03-persistence-and-memory/` |
| **Prerequisites** | [`../01-core/README.md`](../01-core/README.md) |
| **Python Baseline** | `langgraph >= 1.0`, `langgraph-checkpoint-sqlite >= 3.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `@langchain/langgraph-checkpoint-sqlite >= 1.0`, Node 22 LTS, TS 5.x |

---

## Module Index (`00`–`08`)

| # | Topic | Focus | Status |
| :---: | :--- | :--- | :--- |
| `00` | [Checkpointers](./00-checkpointers.md) | `InMemorySaver`/`MemorySaver`, `SqliteSaver`, `PostgresSaver`, `RedisSaver`, `LANGGRAPH_STRICT_MSGPACK=true` | Complete |
| `01` | [Threads and Multi-Tenancy](./01-threads-and-multi-tenancy.md) | `tenant:user:thread_id` isolation, `get_state` / `getState`, preventing cross-tenant leaks | Complete |
| `02` | [Durable Execution and Resuming](./02-durable-execution-and-resuming.md) | `@task` / `task` idempotency, superstep checkpointing, crash recovery with `None` / `null` resume | Complete |
| `03` | [Interrupts and Resume Patterns](./03-interrupts-and-resume-patterns.md) | `interrupt()` + `Command(resume=...)`, node re-execution from start, guarding side effects | Complete |
| `04` | [Approval and Edit Workflows](./04-approval-and-edit-workflows.md) | Approve / edit / reject tool-call arguments before execution using `interrupt` + `Command` | Complete |
| `05` | Long-Term Memory with the Store | `InMemoryStore`, `PostgresStore`, cross-thread namespaces, semantic search | Planned (Part 2) |
| `06` | Semantic and Episodic Memory | User profiles, extracted facts, and memory retrieval into system prompts | Planned (Part 2) |
| `07` | Time Travel, Forking, and State Replay | `get_state_history`, `update_state`, branching from historical checkpoints | Planned (Part 2) |
| `08` | Checkpointer Migrations and Pruning | Schema upgrades, checkpoint TTLs, and state payload size management | Planned (Part 2) |

---

## Recommended Reading Order

1. Start with [`00-checkpointers.md`](./00-checkpointers.md) to pick the right storage backend and enforce `LANGGRAPH_STRICT_MSGPACK=true`.
2. Read [`01-threads-and-multi-tenancy.md`](./01-threads-and-multi-tenancy.md) to structure `thread_id` keys safely across tenants and users.
3. Study [`02-durable-execution-and-resuming.md`](./02-durable-execution-and-resuming.md) and [`03-interrupts-and-resume-patterns.md`](./03-interrupts-and-resume-patterns.md) together—understanding superstep replay and node re-execution from start is essential before putting human-in-the-loop gates in production.
4. Finish Part 1 with [`04-approval-and-edit-workflows.md`](./04-approval-and-edit-workflows.md) to implement approve/edit/reject tool gates.

---

**Navigation:** [Prev: Core LangGraph](../01-core/README.md) | [Track Root](../README.md) | [Next: Checkpointers](./00-checkpointers.md)
