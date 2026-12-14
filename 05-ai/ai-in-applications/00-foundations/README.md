# Module 00: Foundations (`00-foundations/`)

> Architectural foundations for integrating **classical ML (`ml_toolkit`)**, **LangChain**, **LangGraph**, and **LlamaIndex** into production **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** backends using Ports & Adapters, Redis caching/queues, and OpenTelemetry `gen_ai.*` observability.

---

## Prerequisites

Before reading this module, review the fundamentals in the four tool tracks and repository conventions:

- **Classical ML & `ml_toolkit`:** [`../../machine-learning/README.md`](../../machine-learning/README.md)
- **LangChain v1.x (Runnables, Structured Output, `create_agent`):** [`../../langchain/README.md`](../../langchain/README.md)
- **LangGraph v1.x (`StateGraph`, Checkpointing, `interrupt`):** [`../../langgraph/README.md`](../../langgraph/README.md)
- **LlamaIndex (Ingestion, `VectorStoreIndex`, `Workflow`):** [`../../llamaindex/README.md`](../../llamaindex/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`08`)

| # | Note | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | **What Each Tool Is For** | Role, strengths, and explicit non-goals of `ml_toolkit`, LangChain, LangGraph, and LlamaIndex | [`00-what-each-tool-is-for.md`](./00-what-each-tool-is-for.md) |
| **01** | **Overlap Map & How to Choose** | LangChain vs LlamaIndex retrieval; LangGraph vs LangChain `create_agent` vs LlamaIndex `Workflow` | [`01-overlap-map-and-how-to-choose.md`](./01-overlap-map-and-how-to-choose.md) |
| **02** | **ML vs LLM vs RAG vs Agent** | Decision flowchart, requirements-to-solution matrix, when rules or small ML beat LLMs | [`02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](./02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md) |
| **03** | **Reference Architecture** | API layer -> Application Service -> Ports -> Adapters (Ports & Adapters / Hexagonal) | [`03-reference-architecture-ports-and-adapters.md`](./03-reference-architecture-ports-and-adapters.md) |
| **04** | **Shared Interfaces** | Canonical definitions of all 13 shared ports in Python (`Protocol`) and TypeScript (`interface`) | [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) |
| **05** | **Fake Adapters & Contract Tests** | Deterministic in-memory fakes and verified contract test suites for all 13 ports | [`05-fake-adapters-and-contract-tests.md`](./05-fake-adapters-and-contract-tests.md) |
| **06** | **FastAPI Project Layout** | FastAPI project structure, dependency injection, SSE streaming, and `arq`/Celery wiring | [`06-project-layout-fastapi.md`](./06-project-layout-fastapi.md) |
| **07** | **NestJS & Next.js Project Layout** | Express/NestJS DI containers, Next.js App Router SSE route handlers, and BullMQ wiring | [`07-project-layout-nestjs-and-nextjs.md`](./07-project-layout-nestjs-and-nextjs.md) |
| **08** | **Configuration, Secrets & Versioning** | `MODEL_NAME` env config, prompt/model/index versioning, and secret management | [`08-configuration-secrets-and-versioning.md`](./08-configuration-secrets-and-versioning.md) |

---

## Core Design Principles

1. **Integration, Not Re-Teaching:** Tool internals live in their respective tracks; `ai-in-applications/` covers ports, adapters, HTTP/SSE/queue boundaries, failure modes, and observability.
2. **Ports Defined Once:** All 13 ports are defined once in [`04-shared-interfaces-in-python-and-typescript.md`](./04-shared-interfaces-in-python-and-typescript.md) and tested in [`05-fake-adapters-and-contract-tests.md`](./05-fake-adapters-and-contract-tests.md).
3. **Redis by Default:** Use Redis for response/embedding caching (`Cache` port) and Redis-backed queues (`BullMQ` in TypeScript; `arq` or `Celery` in Python) for slow or durable work.
4. **Dual-Language Parity:** Every pattern supports Python (FastAPI) and TypeScript (Express/NestJS/Next.js), with classical ML (`Predictor`) running in Python or via `onnxruntime-node` / HTTP / gRPC bridges.

---

**Navigation:** [Track Conventions](../AIA_CONVENTIONS.md) | [First Note: What Each Tool Is For](./00-what-each-tool-is-for.md)
