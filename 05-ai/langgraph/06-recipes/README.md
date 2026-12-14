# 06 — Production Recipes (`06-recipes/`)

> End-to-end, dual-language (Python and TypeScript) production recipes built on LangGraph v1.x: human-in-the-loop escalation, parallel `Send` research, self-correcting SQL analysis, supervisor content pipelines, durable background job queues, deferred code review, and declarative workflow compilation.

| Metadata | Value |
| :--- | :--- |
| **Module** | `06-recipes/` |
| **Prerequisites** | [`../04-patterns/README.md`](../04-patterns/README.md) |
| **Python Baseline** | `langgraph 1.3.3`, `langgraph-checkpoint-sqlite 3.2.0`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/langgraph-checkpoint-sqlite ^1.1.1`, Node `v24.11.1` |

---

## Module Index (`00`–`06`)

| # | Recipe | Key Primitives | Status |
| :---: | :--- | :--- | :---: |
| `00` | [Customer Support Agent with Escalation](./00-customer-support-agent-with-escalation.md) | `Command(goto=...)`, `interrupt()`, `Command(resume=...)`, `InMemorySaver`/`MemorySaver` | Complete |
| `01` | [Research Agent with Human Approval](./01-research-agent-with-human-approval.md) | `Send` fan-out, `interrupt()`, `Command(resume=...)`, `SearchProvider` | Complete |
| `02` | [SQL Analyst Agent](./02-sql-analyst-agent.md) | Schema inspection, read-only SQL guard, bounded self-correction loop | Complete |
| `03` | [Multi-Agent Content Pipeline](./03-multi-agent-content-pipeline.md) | Supervisor `Command` routing, `Researcher`/`Writer`/`Editor`, `max_revisions` | Complete |
| `04` | [Long-Running Job Agent with Redis Queue](./04-long-running-job-agent-with-redis-queue.md) | `JobQueue` port (`InMemoryJobQueue` verified; live Redis unverified), `SqliteSaver` | Complete |
| `05` | [Code Review Assistant](./05-code-review-assistant.md) | Parallel `Send` reviewers, `defer=True` aggregator, deterministic checks | Complete |
| `06` | [Workflow Engine on LangGraph](./06-workflow-engine-on-langgraph.md) | Declarative JSON/dict spec compiled dynamically to `StateGraph` | Complete |

---

## Recommended Reading Order

1. Start with [`00-customer-support-agent-with-escalation.md`](./00-customer-support-agent-with-escalation.md) and [`01-research-agent-with-human-approval.md`](./01-research-agent-with-human-approval.md) to see `interrupt()` / `Command(resume=...)` gates in real workflows.
2. Study [`02-sql-analyst-agent.md`](./02-sql-analyst-agent.md) and [`03-multi-agent-content-pipeline.md`](./03-multi-agent-content-pipeline.md) for bounded cyclic self-correction and supervisor orchestration.
3. Review [`04-long-running-job-agent-with-redis-queue.md`](./04-long-running-job-agent-with-redis-queue.md) for durable queue-backed background execution with `SqliteSaver`.
4. Finish with [`05-code-review-assistant.md`](./05-code-review-assistant.md) and [`06-workflow-engine-on-langgraph.md`](./06-workflow-engine-on-langgraph.md) for `defer=True` fan-in and dynamic graph compilation.

---

**Navigation:** [Prev: Patterns Module](../04-patterns/README.md) | [Track Root](../README.md) | [Next: Customer Support Agent](./00-customer-support-agent-with-escalation.md)
