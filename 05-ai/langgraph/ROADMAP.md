# LangGraph Learning Roadmap (`ROADMAP.md`)

> Role-based learning paths through `05-ai/langgraph/` with realistic time estimates. Every path starts from the shared `00-setup/` foundation so you never repeat boilerplate.

---

## Path Overview

| Role Path | Target Audience | Estimated Time | Primary Focus |
| :--- | :--- | :---: | :--- |
| **1. Graph Foundations** | Python or TypeScript engineers new to stateful agent graphs | **10–14 hours** | `00-setup`, `01-core`, `02-agents` |
| **2. Stateful & HITL Engineer** | Engineers building durable, resumable workflows with human approvals | **12–16 hours** | `00-setup`, `01-core/05`, `03-persistence-and-memory`, `05-production/00–04` |
| **3. Multi-Agent Architect** | Senior engineers designing supervisor, swarm, RAG, and production systems | **16–20 hours** | `00-setup` → `04-patterns` + `05-production` + `06-recipes` |
| **4. Interview Prep** | Candidates preparing for AI/Agentic Systems interviews | **6–8 hours** | `00-setup/06`, `01-core/00–06`, `03-persistence-and-memory/00–04`, `04-patterns`, `07-interview`, `08-cheatsheets` |

---

## Path 1: Graph Foundations (10–14 hours)

1. **Stage 1 — Shared Setup & Interfaces (1.5 hours):**
   - [`00-setup/00-langgraph-ecosystem-and-when-to-use-it.md`](./00-setup/00-langgraph-ecosystem-and-when-to-use-it.md)
   - [`00-setup/02-setup-python.md`](./00-setup/02-setup-python.md) or [`00-setup/03-setup-typescript.md`](./00-setup/03-setup-typescript.md)
   - [`00-setup/04-provider-interface-and-fake-model.md`](./00-setup/04-provider-interface-and-fake-model.md)
   - [`00-setup/06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md)
2. **Stage 2 — Core Graph Primitives (5–7 hours):**
   - [`01-core/00-graph-api-vs-functional-api.md`](./01-core/00-graph-api-vs-functional-api.md)
   - [`01-core/01-state-schemas.md`](./01-core/01-state-schemas.md) & [`01-core/02-reducers-in-depth.md`](./01-core/02-reducers-in-depth.md)
   - [`01-core/03-nodes-and-edges.md`](./01-core/03-nodes-and-edges.md) & [`01-core/04-conditional-edges-and-loops.md`](./01-core/04-conditional-edges-and-loops.md)
   - [`01-core/05-command-and-send.md`](./01-core/05-command-and-send.md) & [`01-core/06-recursion-limits-and-termination.md`](./01-core/06-recursion-limits-and-termination.md)
3. **Stage 3 — Tool Loops & Streaming (3.5–5.5 hours):**
   - [`02-agents/00-tool-node-and-the-tool-calling-loop.md`](./02-agents/00-tool-node-and-the-tool-calling-loop.md)
   - [`02-agents/01-prebuilt-vs-custom-agents.md`](./02-agents/01-prebuilt-vs-custom-agents.md)
   - [`02-agents/02-streaming-modes.md`](./02-agents/02-streaming-modes.md) & [`02-agents/03-structured-output-in-graphs.md`](./02-agents/03-structured-output-in-graphs.md)

---

## Path 2: Stateful & HITL Engineer (12–16 hours)

1. **Stage 1 — Control Flow & Caching Foundations (2.5 hours):**
   - [`01-core/05-command-and-send.md`](./01-core/05-command-and-send.md)
   - [`01-core/07-node-retries-and-error-handling.md`](./01-core/07-node-retries-and-error-handling.md)
   - [`01-core/08-caching-and-deferred-nodes.md`](./01-core/08-caching-and-deferred-nodes.md)
2. **Stage 2 — Checkpointers, Interrupts & Memory (6–8 hours):**
   - [`03-persistence-and-memory/00-checkpointers.md`](./03-persistence-and-memory/00-checkpointers.md) & [`03-persistence-and-memory/01-threads-and-multi-tenancy.md`](./03-persistence-and-memory/01-threads-and-multi-tenancy.md)
   - [`03-persistence-and-memory/02-durable-execution-and-resuming.md`](./03-persistence-and-memory/02-durable-execution-and-resuming.md)
   - [`03-persistence-and-memory/03-interrupts-and-resume-patterns.md`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md) & [`03-persistence-and-memory/04-approval-and-edit-workflows.md`](./03-persistence-and-memory/04-approval-and-edit-workflows.md)
   - [`03-persistence-and-memory/05-long-term-memory-with-the-store.md`](./03-persistence-and-memory/05-long-term-memory-with-the-store.md)
   - [`03-persistence-and-memory/07-time-travel-and-forking.md`](./03-persistence-and-memory/07-time-travel-and-forking.md) & [`03-persistence-and-memory/08-state-migrations.md`](./03-persistence-and-memory/08-state-migrations.md)
3. **Stage 3 — Testing & Hardening (3.5–5.5 hours):**
   - [`05-production/00-testing-graphs.md`](./05-production/00-testing-graphs.md)
   - [`05-production/03-reliability.md`](./05-production/03-reliability.md) & [`05-production/04-security.md`](./05-production/04-security.md)

---

## Path 3: Multi-Agent Architect (16–20 hours)

1. **Stage 1 — Subgraphs & Multi-Agent Topologies (6–8 hours):**
   - [`04-patterns/00-subgraphs-and-state-mapping.md`](./04-patterns/00-subgraphs-and-state-mapping.md)
   - [`04-patterns/01-supervisor-multi-agent.md`](./04-patterns/01-supervisor-multi-agent.md)
   - [`04-patterns/02-swarm-and-handoffs.md`](./04-patterns/02-swarm-and-handoffs.md)
   - [`04-patterns/03-hierarchical-teams.md`](./04-patterns/03-hierarchical-teams.md)
2. **Stage 2 — Applied Graph Patterns (4–5 hours):**
   - [`04-patterns/04-agentic-rag.md`](./04-patterns/04-agentic-rag.md)
   - [`04-patterns/05-evaluator-optimizer.md`](./04-patterns/05-evaluator-optimizer.md)
   - [`04-patterns/06-map-reduce.md`](./04-patterns/06-map-reduce.md)
   - [`04-patterns/08-human-review-queues.md`](./04-patterns/08-human-review-queues.md)
3. **Stage 3 — Production Serving, Scaling & Recipes (6–7 hours):**
   - [`05-production/01-evaluating-agent-trajectories.md`](./05-production/01-evaluating-agent-trajectories.md)
   - [`05-production/02-observability-and-tracing.md`](./05-production/02-observability-and-tracing.md)
   - [`05-production/05-deployment-options.md`](./05-production/05-deployment-options.md)
   - [`05-production/06-scaling-and-concurrency.md`](./05-production/06-scaling-and-concurrency.md)
   - [`05-production/08-queue-based-execution-with-redis.md`](./05-production/08-queue-based-execution-with-redis.md)
   - [`06-recipes/README.md`](./06-recipes/README.md)

---

## Path 4: Interview Prep (6–8 hours)

1. **Parity & Core Mechanics (2 hours):**
   - [`00-setup/01-versions-and-migration-guide.md`](./00-setup/01-versions-and-migration-guide.md) & [`00-setup/06-python-vs-typescript-parity-table.md`](./00-setup/06-python-vs-typescript-parity-table.md)
   - [`01-core/00-graph-api-vs-functional-api.md`](./01-core/00-graph-api-vs-functional-api.md), [`01-core/02-reducers-in-depth.md`](./01-core/02-reducers-in-depth.md), [`01-core/05-command-and-send.md`](./01-core/05-command-and-send.md)
2. **Persistence, Interrupts & Patterns (2.5 hours):**
   - [`03-persistence-and-memory/00-checkpointers.md`](./03-persistence-and-memory/00-checkpointers.md) & [`03-persistence-and-memory/03-interrupts-and-resume-patterns.md`](./03-persistence-and-memory/03-interrupts-and-resume-patterns.md)
   - [`04-patterns/01-supervisor-multi-agent.md`](./04-patterns/01-supervisor-multi-agent.md) & [`04-patterns/02-swarm-and-handoffs.md`](./04-patterns/02-swarm-and-handoffs.md)
   - [`05-production/05-deployment-options.md`](./05-production/05-deployment-options.md) (MIT vs Elastic License 2.0)
3. **Rapid Drill & Cheatsheets (1.5–3.5 hours):**
   - [`07-interview/00-langgraph-interview-bank.md`](./07-interview/00-langgraph-interview-bank.md)
   - [`08-cheatsheets/00-langgraph-api-cheatsheet.md`](./08-cheatsheets/00-langgraph-api-cheatsheet.md)
   - [`08-cheatsheets/01-streaming-interrupts-and-patterns.md`](./08-cheatsheets/01-streaming-interrupts-and-patterns.md)

---

**Navigation:** [Track README](./README.md) | [Full Index](./INDEX.md) | [Glossary](./GLOSSARY.md) | [Contributing](./CONTRIBUTING.md)
