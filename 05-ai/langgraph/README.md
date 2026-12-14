# LangGraph (`langgraph/`)

> **Scope:** Dual-language (**Python & TypeScript**) stateful agent orchestration with **LangGraph v1.x**: shared setup written once, `StateGraph` & Functional API (`@entrypoint` / `@task`), typed state schemas & reducers, `Command` / `Send` control flow, durable checkpointers, `interrupt` / `Command(resume=...)` human-in-the-loop workflows, streaming modes, subgraphs, multi-agent architectures, and production deployment.

---

## Verified Baseline (`E:\Learning\LG-scratch\`)

| Runtime | Core Packages | Supporting Packages |
| :--- | :--- | :--- |
| **Python `3.14.0`** | `langgraph 1.3.3`, `langchain-core 1.9.4` | `langgraph-checkpoint-sqlite 3.2.0`, `pydantic 2.14.4` |
| **Node `v24.11.1`** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4` | `@langchain/langgraph-checkpoint-sqlite ^1.1.1`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2` |

- **Setup Once, Link Everywhere:** Package installation, `.env` loading (`MODEL_NAME` — never hard-coded model IDs), provider `Protocol`/`interface` boundaries, and deterministic fake/mock models live **once** in [`00-setup/`](./00-setup/README.md). Topic notes import or reference those shared helpers without repeating boilerplate.
- **Current v1.x Paradigm:** Build custom workflows with `StateGraph` or the Functional API (`@entrypoint` / `@task`), or use `create_agent` / `createAgent` ([`../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)) for standard middleware-driven loops. Legacy `create_react_agent` / `createReactAgent` is **deprecated**.
- **MIT Core vs. Elastic License 2.0 Server:**
  - Core `langgraph` (Python) and `@langchain/langgraph` (TypeScript) are **MIT-licensed** open-source libraries. Wrapping MIT `langgraph` in FastAPI or Express/NestJS with Postgres/Redis is 100% open source.
  - **LangGraph Agent Server / Platform (`langgraph-api`)** is source-available under the **Elastic License 2.0**; self-hosting in production requires `LANGGRAPH_CLOUD_LICENSE_KEY`. See [`05-production/05-deployment-options.md`](./05-production/05-deployment-options.md).

---

## Module Map (`00`–`08`)

| # | Module | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | `00-setup/` | Ecosystem fit, v1.x migration, Python & TS setup, provider `Protocol`/`interface` & fake models, Studio/Mermaid tooling, parity table | [`00-setup/README.md`](./00-setup/README.md) |
| **01** | `01-core/` | Graph API vs Functional API, state schemas (`TypedDict`/Pydantic/`Annotation.Root`/Zod), reducers, nodes & edges, `Command`/`Send`, `recursion_limit`, retries, caching & deferred nodes, config/runtime context | [`01-core/README.md`](./01-core/README.md) |
| **02** | `02-agents/` | `ToolNode` & tool-calling loops, prebuilt vs custom `StateGraph` agents, streaming modes (`values`, `updates`, `messages`, `custom`, `debug`), structured output, MCP tools, planning & reflection loops | [`02-agents/README.md`](./02-agents/README.md) |
| **03** | `03-persistence-and-memory/` | Checkpointers (`InMemorySaver`, SQLite, Postgres, Redis), `thread_id` multi-tenancy, durable execution, `interrupt()` & `Command(resume=...)`, approval/edit workflows, long-term `Store`, state trimming, time-travel & forking, state migrations | [`03-persistence-and-memory/README.md`](./03-persistence-and-memory/README.md) |
| **04** | `04-patterns/` | Subgraphs & state mapping, supervisor, swarm/handoffs, hierarchical teams, agentic RAG, evaluator-optimizer, map-reduce (`Send`), router & guardrails, human review queues, background agents | [`04-patterns/README.md`](./04-patterns/README.md) |
| **05** | `05-production/` | Testing graphs, trajectory evaluation, observability & tracing, reliability, security (`LANGGRAPH_STRICT_MSGPACK`), deployment & licensing, scaling/concurrency, cost control, Redis-backed queues | [`05-production/README.md`](./05-production/README.md) |
| **06** | `06-recipes/` | End-to-end dual-language recipes combining persistence, HITL, streaming, and multi-agent orchestration | [`06-recipes/README.md`](./06-recipes/README.md) |
| **07** | `07-interview/` | Dual-language LangGraph v1.x interview question bank (core, interrupts, persistence, multi-agent, production) | [`07-interview/README.md`](./07-interview/README.md) |
| **08** | `08-cheatsheets/` | LangGraph v1.x API quick-reference cheatsheet & streaming, interrupts, and multi-agent patterns guide | [`08-cheatsheets/README.md`](./08-cheatsheets/README.md) |

---

## Track Navigation & Guides

- **Full Topic Index:** [`INDEX.md`](./INDEX.md)
- **Role-Based Learning Paths:** [`ROADMAP.md`](./ROADMAP.md)
- **A–Z Terminology:** [`GLOSSARY.md`](./GLOSSARY.md)
- **Authoring & Verification Rules:** [`CONTRIBUTING.md`](./CONTRIBUTING.md)

---

## Prerequisites & Cross-Track Links

### AI & ML Foundations
- **LangChain v1.x (Runnables, Tools, `create_agent`):** [`05-ai/langchain/README.md`](../langchain/README.md)
- **LlamaIndex (Data Ingestion & Advanced Indexing):** [`05-ai/llamaindex/README.md`](../llamaindex/README.md)
- **Machine Learning Foundations:** [`05-ai/machine-learning/README.md`](../machine-learning/README.md)
- **Autonomous Agent Architectures:** `ai-agents (planned)`

### Backend Serving & Infrastructure
- **FastAPI AI & ML Serving (Python):** [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- **Node.js Redis Service (Caching & Queues):** [`03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)

---

**Navigation:** [Prev Track: LangChain](../langchain/README.md) | [05-ai Index](../INDEX.md) | [Next Track: LlamaIndex](../llamaindex/README.md)
