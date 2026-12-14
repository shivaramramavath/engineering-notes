# LangGraph Track Index (`INDEX.md`)

> Complete map of all modules (`00`–`08`), topic notes, and root guides in `05-ai/langgraph/`.

---

## Root Guides
- [`README.md`](./README.md) — Dual-language LangGraph v1.x track overview, verified baseline, MIT vs Elastic License 2.0 note, and cross-track links
- [`ROADMAP.md`](./ROADMAP.md) — Role-based learning paths with time estimates
- [`GLOSSARY.md`](./GLOSSARY.md) — A–Z LangGraph v1.x glossary (50+ terms)
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — Authoring conventions, dual-language parity, interrupt/idempotency rules, and scratch verification workflow

---

## `00-setup/` — Environment, Interfaces & Parity
- **Module Overview:** [`00-setup/README.md`](./00-setup/README.md)
- [`00-langgraph-ecosystem-and-when-to-use-it.md`](./00-setup/00-langgraph-ecosystem-and-when-to-use-it.md) — Where LangGraph fits vs plain SDKs, LCEL, and `create_agent`
- [`01-versions-and-migration-guide.md`](./00-setup/01-versions-and-migration-guide.md) — v1.x baseline and migrating away from deprecated `create_react_agent` / `createReactAgent`
- [`02-setup-python.md`](./00-setup/02-setup-python.md) — Shared Python `3.14` environment, `.env` (`MODEL_NAME`), and checkpointer packages
- [`03-setup-typescript.md`](./00-setup/03-setup-typescript.md) — Shared Node `24` / TypeScript setup and `vitest` harness
- [`04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md) — Swappable `Protocol`/`interface` boundaries & deterministic fake models
- [`05-dev-tooling-and-visualisation.md`](./00-setup/05-dev-tooling-and-visualisation.md) — Mermaid rendering, Studio, and graph inspection tools
- [`06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md) — Feature-by-feature Python vs TypeScript parity matrix

---

## `01-core/` — Graph Primitives, State & Control Flow
- **Module Overview:** [`01-core/README.md`](./01-core/README.md)
- [`00-graph-api-vs-functional-api.md`](./01-core/00-graph-api-vs-functional-api.md) — `StateGraph` vs `@entrypoint` / `@task`
- [`01-state-schemas.md`](./01-core/01-state-schemas.md) — `TypedDict` / Pydantic `BaseModel` vs `Annotation.Root` / Zod
- [`02-reducers-in-depth.md`](./01-core/02-reducers-in-depth.md) — `Annotated` reducers, `add_messages` / `messagesStateReducer`, custom reducers
- [`03-nodes-and-edges.md`](./01-core/03-nodes-and-edges.md) — `START`, `END`, `add_node`, `add_edge`, superstep execution
- [`04-conditional-edges-and-loops.md`](./01-core/04-conditional-edges-and-loops.md) — `add_conditional_edges`, path maps, bounded cycles
- [`05-command-and-send.md`](./01-core/05-command-and-send.md) — `Command(update=..., goto=...)` and `Send(node, payload)` dynamic fan-out
- [`06-recursion-limits-and-termination.md`](./01-core/06-recursion-limits-and-termination.md) — `recursion_limit` / `recursionLimit`, `RemainingSteps`, graceful termination
- [`07-node-retries-and-error-handling.md`](./01-core/07-node-retries-and-error-handling.md) — `RetryPolicy`, transient vs fatal errors, fallback edges
- [`08-caching-and-deferred-nodes.md`](./01-core/08-caching-and-deferred-nodes.md) — `CachePolicy`, `InMemoryCache`/Redis cache, `defer=True` fan-in nodes
- [`09-config-and-runtime-context.md`](./01-core/09-config-and-runtime-context.md) — `RunnableConfig`, `configurable`, `Runtime` context injection
- [`10-visualising-and-debugging-graphs.md`](./01-core/10-visualising-and-debugging-graphs.md) — `get_graph().draw_mermaid()`, `xray=True`, step-by-step state inspection

---

## `02-agents/` — Tool Loops, Streaming & Structured Output
- **Module Overview:** [`02-agents/README.md`](./02-agents/README.md)
- [`00-tool-node-and-the-tool-calling-loop.md`](./02-agents/00-tool-node-and-the-tool-calling-loop.md) — `ToolNode`, `tools_condition`, parallel tool calls
- [`01-prebuilt-vs-custom-agents.md`](./02-agents/01-prebuilt-vs-custom-agents.md) — `create_agent` / `createAgent` vs custom `StateGraph`
- [`02-streaming-modes.md`](./02-agents/02-streaming-modes.md) — `values`, `updates`, `messages`, `custom`, `debug`, and subgraph streaming
- [`03-structured-output-in-graphs.md`](./02-agents/03-structured-output-in-graphs.md) — Enforcing Pydantic v2 / Zod schemas inside agent nodes
- [`04-mcp-tools-in-graphs.md`](./02-agents/04-mcp-tools-in-graphs.md) — Connecting Model Context Protocol (MCP) tools to LangGraph nodes
- [`05-planning-and-reflection-loops.md`](./02-agents/05-planning-and-reflection-loops.md) — Plan-and-execute and self-reflection loops

---

## `03-persistence-and-memory/` — Checkpointers, HITL & Store
- **Module Overview:** [`03-persistence-and-memory/README.md`](./03-persistence-and-memory/README.md)
- [`00-checkpointers.md`](./03-persistence-and-memory/00-checkpointers.md) — `InMemorySaver`/`MemorySaver`, `SqliteSaver`, `PostgresSaver`, `RedisSaver`
- [`01-threads-and-multi-tenancy.md`](./03-persistence-and-memory/01-threads-and-multi-tenancy.md) — `thread_id`, `checkpoint_ns`, tenant isolation
- [`02-durable-execution-and-resuming.md`](./03-persistence-and-memory/02-durable-execution-and-resuming.md) — Superstep checkpoints, crash recovery, idempotent `@task` boundaries
- [`03-interrupts-and-resume-patterns.md`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md) — `interrupt()` & `Command(resume=...)` re-execution semantics
- [`04-approval-and-edit-workflows.md`](./03-persistence-and-memory/04-approval-and-edit-workflows.md) — Approve/reject/edit tool calls and state payloads
- [`05-long-term-memory-with-the-store.md`](./03-persistence-and-memory/05-long-term-memory-with-the-store.md) — Cross-thread `BaseStore` (`InMemoryStore`, `PostgresStore`), namespaces & semantic search
- [`06-summarising-and-trimming-state.md`](./03-persistence-and-memory/06-summarising-and-trimming-state.md) — `RemoveMessage`, message trimming, and rolling summarization nodes
- [`07-time-travel-and-forking.md`](./03-persistence-and-memory/07-time-travel-and-forking.md) — `get_state_history`, `update_state`, and replaying from past `checkpoint_id`s
- [`08-state-migrations.md`](./03-persistence-and-memory/08-state-migrations.md) — Evolving state schemas safely without breaking persisted checkpoints

---

## `04-patterns/` — Multi-Agent & Workflow Architectures
- **Module Overview:** [`04-patterns/README.md`](./04-patterns/README.md)
- [`00-subgraphs-and-state-mapping.md`](./04-patterns/00-subgraphs-and-state-mapping.md) — Shared vs private subgraph schemas and state transformation
- [`01-supervisor-multi-agent.md`](./04-patterns/01-supervisor-multi-agent.md) — Central supervisor routing to specialist worker nodes
- [`02-swarm-and-handoffs.md`](./04-patterns/02-swarm-and-handoffs.md) — Peer-to-peer agent handoffs via `Command(goto=..., graph=Command.PARENT)`
- [`03-hierarchical-teams.md`](./04-patterns/03-hierarchical-teams.md) — Nested supervisor teams using composed subgraphs
- [`04-agentic-rag.md`](./04-patterns/04-agentic-rag.md) — Grade-documents, query-rewrite, and fallback retrieval loops
- [`05-evaluator-optimizer.md`](./04-patterns/05-evaluator-optimizer.md) — Generator-critic loops with bounded quality thresholds
- [`06-map-reduce.md`](./04-patterns/06-map-reduce.md) — Dynamic fan-out with `Send` and reducer/deferred fan-in
- [`07-router-and-guardrail-nodes.md`](./04-patterns/07-router-and-guardrail-nodes.md) — Intent classification routers and pre/post-execution guardrails
- [`08-human-review-queues.md`](./04-patterns/08-human-review-queues.md) — Asynchronous HITL queues backed by checkpointers and external task queues
- [`09-long-running-background-agents.md`](./04-patterns/09-long-running-background-agents.md) — Decoupled background graph execution with status polling and webhooks

---

## `05-production/` — Testing, Security, Scaling & Deployment
- **Module Overview:** [`05-production/README.md`](./05-production/README.md)
- [`00-testing-graphs.md`](./05-production/00-testing-graphs.md) — Unit/integration testing with fake models and `InMemorySaver`
- [`01-evaluating-agent-trajectories.md`](./05-production/01-evaluating-agent-trajectories.md) — Trajectory assertions, node-order checks, and regression datasets
- [`02-observability-and-tracing.md`](./05-production/02-observability-and-tracing.md) — LangSmith tracing, OpenTelemetry spans, and `thread_id` correlation
- [`03-reliability.md`](./05-production/03-reliability.md) — Retries, circuit breakers, timeouts, and idempotent side effects
- [`04-security.md`](./05-production/04-security.md) — `LANGGRAPH_STRICT_MSGPACK=true`, PII redaction, tenant isolation, prompt-injection defense
- [`05-deployment-options.md`](./05-production/05-deployment-options.md) — MIT FastAPI/Express self-hosting vs Elastic License 2.0 LangGraph Platform
- [`06-scaling-and-concurrency.md`](./05-production/06-scaling-and-concurrency.md) — Connection pooling, per-thread locking, horizontal workers
- [`07-cost-control.md`](./05-production/07-cost-control.md) — Token budgets, model routing, `CachePolicy`, and `RemainingSteps` caps
- [`08-queue-based-execution-with-redis.md`](./05-production/08-queue-based-execution-with-redis.md) — Offloading long-running graphs to Redis-backed worker queues

---

## `06-recipes/` — End-to-End Recipes
- **Module Overview:** [`06-recipes/README.md`](./06-recipes/README.md) — Complete dual-language LangGraph v1.x reference implementations

---

## `07-interview/` — Interview Preparation
- **Module Overview:** [`07-interview/README.md`](./07-interview/README.md)
- [`00-langgraph-interview-bank.md`](./07-interview/00-langgraph-interview-bank.md) — Dual-language LangGraph v1.x interview questions & model answers

---

## `08-cheatsheets/` — Quick Reference
- **Module Overview:** [`08-cheatsheets/README.md`](./08-cheatsheets/README.md)
- [`00-langgraph-api-cheatsheet.md`](./08-cheatsheets/00-langgraph-api-cheatsheet.md) — `StateGraph`, Functional API, `Command`, `Send`, and checkpointer quick reference
- [`01-streaming-interrupts-and-patterns.md`](./08-cheatsheets/01-streaming-interrupts-and-patterns.md) — Streaming modes, `interrupt`/`resume`, and multi-agent pattern selection

---

**Navigation:** [Track README](./README.md) | [Roadmap](./ROADMAP.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
