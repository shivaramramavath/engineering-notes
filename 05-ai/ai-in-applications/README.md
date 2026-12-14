# AI in Applications (`ai-in-applications/`)

> **Scope:** Production **integration & architecture** track showing how **Classical ML** (`scikit-learn`, `LightGBM`, `ONNX`), **LangChain**, **LangGraph**, and **LlamaIndex** work **alone and together** inside real **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** backends—using a shared 13-port hexagonal architecture, Redis caching/queues, OpenTelemetry (`gen_ai.*`), and deterministic contract tests.

---

## Core Design Philosophy: Integration, Not Re-Teaching

This track does **not** re-teach library fundamentals. For tool internals, start in the dedicated tracks and return here for **ports, adapters, HTTP/queue boundaries, failure modes, language bridging, and system blueprints**:

| Tool / Track | What It Owns | Link to Fundamentals |
| :--- | :--- | :--- |
| **Classical ML** | Tabular prediction, classification, forecasting, anomaly detection, embeddings + clustering, SHAP | [`../machine-learning/README.md`](../machine-learning/README.md) |
| **LangChain** | Model/provider abstraction (`init_chat_model`), structured extraction, LCEL chains, tool calling, middleware | [`../langchain/README.md`](../langchain/README.md) |
| **LlamaIndex** | Document ingestion, chunking, indexing, hybrid retrieval, reranking, query engines | [`../llamaindex/README.md`](../llamaindex/README.md) |
| **LangGraph** | Stateful cyclic graphs (`StateGraph`), durable checkpointers, HITL `interrupt()`, multi-agent orchestration | [`../langgraph/README.md`](../langgraph/README.md) |

---

## 13-Port Hexagonal Architecture

Every pattern and blueprint in this track decouples HTTP/queue delivery from AI/ML vendor SDKs behind **13 shared ports** defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md) and backed by deterministic fake adapters in [`00-foundations/05-fake-adapters-and-contract-tests.md`](./00-foundations/05-fake-adapters-and-contract-tests.md):

| Category | Ports |
| :--- | :--- |
| **LLM & Generation** | `LLMClient`, `Tool`, `AgentRunner` |
| **Retrieval & Ingestion** | `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `DocumentStore` |
| **Classical ML** | `Predictor`, `FeatureExtractor` |
| **Platform & Ops** | `Cache` (Redis), `Queue` (BullMQ / arq / Celery), `Tracer` (OpenTelemetry `gen_ai.*`) |

```mermaid
flowchart LR
    Client["Web / Mobile / Batch Client"] -->|"REST / SSE / WS"| API["Backend Boundary (FastAPI / Express / NestJS / Next.js)"]
    API -->|"Sync / Stream"| App["Application Use-Case Service"]
    API -->|"Async Enqueue"| QueuePort["Queue Port (Redis: BullMQ / arq / Celery)"]
    QueuePort --> Worker["Background Worker"]
    Worker --> App
    App --> Ports["13 Shared Ports (LLMClient, Predictor, Retriever, AgentRunner, Cache, Tracer...)"]
    Ports --> Adapters["Adapters: ML / LangChain / LlamaIndex / LangGraph / Redis / OTel / Fakes"]
```

- **Dual-Language Backends:** Every pattern shows **Python (FastAPI)** and **TypeScript (Express/NestJS + Next.js App Router)**. Classical ML (`Predictor`) runs natively in Python or behind a Python HTTP/gRPC/queue service (or `onnxruntime-node`) when consumed from TypeScript.
- **Redis by Default:** `Cache` (exact, semantic, feature, and embedding caches) and `Queue` (BullMQ in TS; arq/Celery in Python) default to Redis with W3C `traceparent` propagation.
- **Security Baseline (OWASP LLM Top 10 2025/2026):** Mitigates `LLM01:2026` (Prompt Injection) and `LLM03:2026` (Excessive Agency) via `<untrusted_context>` isolation, least-privilege parameterized tools, scoped per-user tokens, and HITL approval gates.

---

## Module Map (`00`–`08`)

| # | Module | Focus | Link |
| :-: | :--- | :--- | :--- |
| **00** | `00-foundations/` | Tool roles, overlap map, ML vs LLM vs RAG vs Agent guide, 13-port architecture, Python/TS interfaces, fake adapters & contract tests, FastAPI & NestJS/Next.js layouts, config/secrets/versioning (9 notes) | [`00-foundations/README.md`](./00-foundations/README.md) |
| **01** | `01-single-tool-patterns/` | Standalone HTTP, streaming, batch, and Redis-queued services for ML, LangChain, LlamaIndex, and LangGraph (10 notes) | [`01-single-tool-patterns/README.md`](./01-single-tool-patterns/README.md) |
| **02** | `02-combination-patterns/` | Multi-tool integration: LlamaIndex + LangChain, LangGraph + ML nodes, ML routers/guardrails, SHAP + LLM explainers, anomaly triage, forecasting reports, recommender reranking, text-to-SQL, multi-tenancy, feedback & eval (16 notes) | [`02-combination-patterns/README.md`](./02-combination-patterns/README.md) |
| **03** | `03-integration-concerns/` | Sync/async/streaming/batch, Redis queues, caching layers, idempotency/retries/timeouts, rate-limiting & cost control, OTel `gen_ai.*` observability, testing strategy, versioning, deployment, security, scaling (11 notes) | [`03-integration-concerns/README.md`](./03-integration-concerns/README.md) |
| **04** | `04-language-bridging/` | Calling Python ML from TS, `onnxruntime-node`, SSE/WebSocket agent streaming, shared Pydantic + Zod schemas (`openapi-typescript`), monorepo + Docker Compose, when to stay in one language (6 notes) | [`04-language-bridging/README.md`](./04-language-bridging/README.md) |
| **05** | `05-blueprints/` | End-to-end production blueprints: Support Copilot, Internal Knowledge Assistant, Document Intelligence, Analytics & Forecasting, Anomaly Triage Agent, Recommendation Assistant, Multi-Tenant AI SaaS (7 blueprints) | [`05-blueprints/README.md`](./05-blueprints/README.md) |
| **06** | `06-decision-records-and-anti-patterns/` | Architecture Decision Records (3 worked examples), AI integration anti-patterns, migration paths (3 notes) | [`06-decision-records-and-anti-patterns/README.md`](./06-decision-records-and-anti-patterns/README.md) |
| **07** | `07-interview/` | Scenario-based AI system design & integration interview bank | [`07-interview/README.md`](./07-interview/README.md) |
| **08** | `08-cheatsheets/` | Tool-selection, 13-port interface, queue, cache, and deployment checklists | [`08-cheatsheets/README.md`](./08-cheatsheets/README.md) |

---

## Navigation & Track Guides

- **Complete File Index:** [`INDEX.md`](./INDEX.md)
- **Role-Based Learning Paths:** [`ROADMAP.md`](./ROADMAP.md) (Python Backend AI Engineer · TypeScript Backend AI Engineer · ML + LLM Architect)
- **A–Z Architecture Glossary:** [`GLOSSARY.md`](./GLOSSARY.md)
- **Authoring & Verification Rules:** [`CONTRIBUTING.md`](./CONTRIBUTING.md) · [`AIA_CONVENTIONS.md`](./AIA_CONVENTIONS.md) · [`AIA_FACTS.md`](./AIA_FACTS.md)

---

## Cross-Track Links

| Domain | Track | Link |
| :--- | :--- | :--- |
| **AI & ML** | Classical ML, LangChain, LangGraph, LlamaIndex | [`../machine-learning/README.md`](../machine-learning/README.md) · [`../langchain/README.md`](../langchain/README.md) · [`../langgraph/README.md`](../langgraph/README.md) · [`../llamaindex/README.md`](../llamaindex/README.md) |
| **Backend** | FastAPI, NestJS, Node.js | [`../../03-backend/fastapi/README.md`](../../03-backend/fastapi/README.md) · [`../../03-backend/nestjs/README.md`](../../03-backend/nestjs/README.md) · [`../../03-backend/nodejs/README.md`](../../03-backend/nodejs/README.md) |
| **Frontend** | Next.js App Router | [`../../02-frontend/nextjs/README.md`](../../02-frontend/nextjs/README.md) |
| **DevOps & Architecture** | Docker, Project Patterns, System Design | [`../../04-devops/docker/README.md`](../../04-devops/docker/README.md) · [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md) · [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md) |

---

**Navigation:** [Index](./INDEX.md) · [Roadmap](./ROADMAP.md) · [Glossary](./GLOSSARY.md) · [Contributing](./CONTRIBUTING.md) · [00 Foundations →](./00-foundations/README.md)
