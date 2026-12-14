# 05 — Production Engineering, Testing, Observability & Security

> Take LangGraph applications to production in both Python and TypeScript: unit-testing nodes and checkpointed graphs, evaluating agent trajectories, wiring `stream_mode="debug"` and correlation IDs, enforcing idempotent `@task` / `task` retries with dead-letter queues, and locking down tool allowlists, secrets, and `LANGGRAPH_STRICT_MSGPACK=true`.

| Metadata | Value |
| :--- | :--- |
| **Module** | `05-production/` |
| **Prerequisites** | [`../03-persistence-and-memory/README.md`](../03-persistence-and-memory/README.md) |
| **Python Baseline** | `langgraph >= 1.0`, `pytest >= 8.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `vitest >= 3.0`, Node 22 LTS, TS 5.x |

---

## Module Index (`00`–`08`)

| # | Topic | Focus | Status |
| :---: | :--- | :--- | :--- |
| `00` | [Testing Graphs](./00-testing-graphs.md) | Unit-testing nodes, `pytest`/`vitest` trajectory & checkpoint tests with `InMemorySaver`/`MemorySaver` | Complete |
| `01` | [Evaluating Agent Trajectories](./01-evaluating-agent-trajectories.md) | Node-visit sequence assertions, tool-call match, final-state invariants | Complete |
| `02` | [Observability and Tracing](./02-observability-and-tracing.md) | `stream_mode="debug"`, structured callbacks, LangSmith & OpenTelemetry correlation IDs | Complete |
| `03` | [Reliability](./03-reliability.md) | Idempotent `@task`/`task`, `RetryPolicy`, `asyncio.wait_for`/`AbortSignal.timeout`, dead-letter queues | Complete |
| `04` | [Security](./04-security.md) | Tool allowlists, indirect prompt injection defense, no secrets in state, `LANGGRAPH_STRICT_MSGPACK=true` | Complete |
| `05` | Deployment Options | FastAPI/Express + Postgres, LangGraph Agent Server, containerization | Complete (Part 2) |
| `06` | Scaling, Concurrency, and Queueing | Worker pools, Redis-backed queues, backpressure, DB connection pooling | Complete (Part 2) |
| `07` | Cost, Latency, and Token Budgets | Response caching, model routing, `recursion_limit`/`recursionLimit`, streaming UX | Complete (Part 2) |
| `08` | Production Readiness & Runbooks | Health checks, checkpoint pruning, rollback, and incident playbooks | Complete (Part 2) |

---

## Recommended Reading Order

1. Start with [`00-testing-graphs.md`](./00-testing-graphs.md) and [`01-evaluating-agent-trajectories.md`](./01-evaluating-agent-trajectories.md) to build fast, deterministic offline test suites using `FakeListChatModel` and `InMemorySaver` / `MemorySaver`.
2. Add [`02-observability-and-tracing.md`](./02-observability-and-tracing.md) to inspect superstep checkpoints (`stream_mode="debug"`) and propagate `correlation_id` / `traceparent` across distributed services.
3. Harden execution with [`03-reliability.md`](./03-reliability.md) so transient failures retry safely without duplicating side effects and unrecoverable jobs land in a dead-letter queue.
4. Lock down the graph with [`04-security.md`](./04-security.md) before exposing any endpoint to untrusted user or retrieved inputs.

---

**Navigation:** [Prev: Multi-Agent & Functional](../04-multi-agent-and-functional/README.md) | [Track Root](../README.md) | [Next: Testing Graphs](./00-testing-graphs.md)
