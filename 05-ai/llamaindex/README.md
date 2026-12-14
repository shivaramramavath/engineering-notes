# LlamaIndex (`llamaindex/`)

> **Scope:** Dual-language (**Python reference + TypeScript honest parity**) data-to-LLM engineering with LlamaIndex: shared setup written once, `Document`/`TextNode` ingestion and chunking, index structures, retrievers and postprocessors, hybrid/GraphRAG and evaluation, event-driven `Workflow` and `AgentWorkflow`, production Redis caching/queues, and FastAPI + TypeScript edge serving.

---

## Verified Baseline (`E:\Learning\LI-scratch\`)

| Runtime | Core Packages | Supporting Packages |
| :--- | :--- | :--- |
| **Python `3.14.0`** | `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1` | `pydantic 2.14.4` |
| **Node `v24.11.1`** | `llamaindex ^0.12.1`, `@llamaindex/core ^0.6.22`, `@llamaindex/workflow ^1.1.24` | `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2` |

- **Setup Once, Link Everywhere:** Package installation, `.env` loading (`MODEL_NAME` — never hard-coded model IDs), provider `Protocol`/`interface` boundaries, and deterministic `MockLLM` / `FakeLLM` & fake embeddings live **once** in [`00-setup/`](./00-setup/README.md). Topic notes reference those shared helpers without repeating boilerplate.
- **Current Configuration (`Settings`, Not `ServiceContext`):** Global defaults are configured via `Settings` (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`) or explicit dependency injection. Legacy `ServiceContext` and `set_global_service_context()` are **deprecated** and never taught as current.
- **Honest TypeScript Parity:** LlamaIndex Python (`llama-index-core`) is the reference implementation. `run-llama/LlamaIndexTS` (`llamaindex@0.12.x`, `@llamaindex/core@0.6.x`) is **archived/deprecated upstream** and lacks features such as `PropertyGraphIndex`, native `BM25Retriever`, `SubQuestionQueryEngine`, and `AgentWorkflow`. Every note documents TS parity honestly and provides either a clean `interface`-backed TS equivalent or a **hybrid TypeScript edge + Python FastAPI service** pattern.

---

## Module Map (`00`–`07`)

| # | Module | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | `00-setup/` | LlamaIndex vs LangChain/LangGraph, honest Python vs TS parity matrix, `Settings` migration, Python & TS setup, `Protocol`/`interface` & fake models | [`00-setup/README.md`](./00-setup/README.md) |
| **01** | `01-core/` | `Document` & `TextNode`, node parsers & chunking, index types compared, `StorageContext` & persistence, response synthesizers, query vs chat engines, memory, `instrumentation` | [`01-core/README.md`](./01-core/README.md) |
| **02** | `02-rag/` | Readers & `LlamaParse`, `IngestionPipeline`, swappable vector stores, retrievers & postprocessors, BM25 & hybrid RRF, query fusion, routing, metadata filtering, sub-questions, text-to-SQL, RAG evaluation, `PropertyGraphIndex`, multimodal, incremental caching | [`02-rag/README.md`](./02-rag/README.md) |
| **03** | `03-agents-and-workflows/` | `FunctionTool`, `QueryEngineTool`, event-driven `Workflow` (`@step`, `Event`, `Context`), `AgentWorkflow` multi-agent handoffs, human-in-the-loop, MCP integration, agent memory & state, retries & error handling | [`03-agents-and-workflows/README.md`](./03-agents-and-workflows/README.md) |
| **04** | `04-production/` | Tracing & observability (`instrumentation`), `pytest`/`vitest` with mock LLMs, CI evaluation gates, Redis cost/latency caching, security & guardrails, FastAPI + TS edge serving, Redis ingestion workers, deployment & scaling | [`04-production/README.md`](./04-production/README.md) |
| **05** | `05-recipes/` | End-to-end dual-language recipes (hybrid RAG, FastAPI + TS edge, workflow pipelines, GraphRAG, evaluation) | [`05-recipes/README.md`](./05-recipes/README.md) |
| **06** | `06-interview/` | LlamaIndex engineering interview question bank (core, RAG, workflows, parity, production) | [`06-interview/README.md`](./06-interview/README.md) |
| **07** | `07-cheatsheets/` | LlamaIndex API quick-reference cheatsheet & Python/TS parity choosers | [`07-cheatsheets/README.md`](./07-cheatsheets/README.md) |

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
- **LangGraph v1.x (Stateful Graphs, Checkpointers, HITL):** [`05-ai/langgraph/README.md`](../langgraph/README.md)
- **Machine Learning Foundations:** [`05-ai/machine-learning/README.md`](../machine-learning/README.md)
- **Retrieval-Augmented Generation Deep Dive:** `05-ai/rag/` (planned)

### Backend Serving & Infrastructure
- **FastAPI AI & ML Serving (Python):** [`03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- **Node.js Redis Service (Caching & Queues):** [`03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)

---

**Navigation:** [Prev Track: LangGraph](../langgraph/README.md) | [05-ai Index](../INDEX.md) | [Track Index](./INDEX.md)
