# Learning Roadmap (`ROADMAP.md`)

> Three role-based paths through `05-ai/ai-in-applications/` with estimated study time, prerequisites, and verification checkpoints.

---

## Path Comparison

| Track | Target Role | Est. Time | Primary Stack |
| :--- | :--- | :---: | :--- |
| **Path 1** | Python Backend AI Engineer | **18–22 hours** | FastAPI, Pydantic, arq/Celery, Redis, ML + LC/LI/LG |
| **Path 2** | TypeScript Backend AI Engineer | **18–22 hours** | Express/NestJS, Next.js App Router, BullMQ, Zod, `onnxruntime-node` |
| **Path 3** | ML + LLM Architect | **24–30 hours** | Cross-stack system design, 13-port contracts, security, scaling, blueprints |

**Prerequisites:** Basic familiarity with at least one backend framework ([FastAPI](../../03-backend/fastapi/README.md) or [NestJS](../../03-backend/nestjs/README.md) / [Node.js](../../03-backend/nodejs/README.md)) and high-level familiarity with the AI tool tracks ([ML](../machine-learning/README.md), [LangChain](../langchain/README.md), [LlamaIndex](../llamaindex/README.md), [LangGraph](../langgraph/README.md)).

---

## Path 1: Python Backend AI Engineer (~18–22 hours)

Focuses on building production FastAPI AI services, Redis-backed Python workers (`arq`/`Celery`), native classical ML serving, and Python-first LangChain/LlamaIndex/LangGraph integration.

| Phase | Time | Modules & Notes | Checkpoint |
| :--- | :---: | :--- | :--- |
| **1. Foundations & FastAPI Layout** | 4h | [`00-foundations/00`](./00-foundations/00-what-each-tool-is-for.md)–[`06-project-layout-fastapi.md`](./00-foundations/06-project-layout-fastapi.md), [`08-configuration-secrets-and-versioning.md`](./00-foundations/08-configuration-secrets-and-versioning.md) | Run Python fake-adapter contract tests from [`00-foundations/05`](./00-foundations/05-fake-adapters-and-contract-tests.md) |
| **2. Single-Tool Services** | 5h | All of [`01-single-tool-patterns/`](./01-single-tool-patterns/README.md) (ML API, ML batch, ML Redis worker, LC extraction/streaming/tools, LI QA/ingestion, LG stateful & queued agents) | Expose an SSE chat endpoint and a queued ML scoring job |
| **3. Core Combination Patterns** | 5h | [`02-combination-patterns/00`](./02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md), [`01`](./02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md), [`02`](./02-combination-patterns/02-ml-model-as-a-node-in-a-langgraph-workflow.md), [`03`](./02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md), [`06`](./02-combination-patterns/06-explaining-ml-predictions-with-an-llm.md), [`07`](./02-combination-patterns/07-anomaly-detection-plus-llm-triage-agent-with-approval.md), [`12`](./02-combination-patterns/12-conversational-app-with-memory.md) | Build an ML-routed RAG or anomaly-triage flow with HITL approval |
| **4. Production Concerns** | 4h | [`03-integration-concerns/00`](./03-integration-concerns/00-sync-vs-async-vs-streaming-vs-batch.md)–[`06-testing-strategy.md`](./03-integration-concerns/06-testing-strategy.md), [`09-security.md`](./03-integration-concerns/09-security.md) | Add Redis caching, idempotency keys, and OTel `gen_ai.*` spans |
| **5. Blueprint Capstone** | 2–4h | [`05-blueprints/00-support-copilot.md`](./05-blueprints/00-support-copilot.md) or [`05-blueprints/04-anomaly-triage-agent.md`](./05-blueprints/04-anomaly-triage-agent.md) | Trace end-to-end failure modes and test plan |

---

## Path 2: TypeScript Backend AI Engineer (~18–22 hours)

Focuses on Express/NestJS backends, Next.js App Router SSE streaming, BullMQ workers, Zod + `openapi-typescript` contracts, and bridging to Python ML or `onnxruntime-node`.

| Phase | Time | Modules & Notes | Checkpoint |
| :--- | :---: | :--- | :--- |
| **1. Foundations & NestJS/Next.js Layout** | 4h | [`00-foundations/00`](./00-foundations/00-what-each-tool-is-for.md)–[`05`](./00-foundations/05-fake-adapters-and-contract-tests.md), [`07-project-layout-nestjs-and-nextjs.md`](./00-foundations/07-project-layout-nestjs-and-nextjs.md), [`08`](./00-foundations/08-configuration-secrets-and-versioning.md) | Run Vitest fake-adapter contract tests from [`00-foundations/05`](./00-foundations/05-fake-adapters-and-contract-tests.md) |
| **2. TS Single-Tool Services** | 4h | [`01-single-tool-patterns/03`](./01-single-tool-patterns/03-langchain-structured-extraction-endpoint.md)–[`09-langgraph-long-running-agents-with-queues.md`](./01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md) | Stream LangGraph updates via Next.js `ReadableStream` & NestJS `@Sse()` |
| **3. Language Bridging & ML** | 5h | All of [`04-language-bridging/`](./04-language-bridging/README.md) (Python ML over HTTP/gRPC, `onnxruntime-node`, SSE/WS streaming, Pydantic ↔ Zod, Docker Compose, single-language decision) | Call a Python ML service from TS with generated OpenAPI/Zod types |
| **4. Production Concerns** | 3h | [`03-integration-concerns/01-queue-architecture-with-redis.md`](./03-integration-concerns/01-queue-architecture-with-redis.md)–[`05-observability.md`](./03-integration-concerns/05-observability.md), [`09-security.md`](./03-integration-concerns/09-security.md) | Propagate OTel `traceparent` across BullMQ job boundaries |
| **5. Blueprint Capstone** | 2–4h | [`05-blueprints/05-recommendation-assistant.md`](./05-blueprints/05-recommendation-assistant.md) or [`05-blueprints/06-multi-tenant-ai-saas-backend.md`](./05-blueprints/06-multi-tenant-ai-saas-backend.md) | Design tenant-isolated rate limits, caches, and streaming UI |

---

## Path 3: ML + LLM Architect (~24–30 hours)

Focuses on tool-selection tradeoffs, hybrid ML + LLM architectures, multi-tenancy, cross-component evaluation, security, capacity planning, ADRs, and full-system blueprints.

| Phase | Time | Modules & Notes | Checkpoint |
| :--- | :---: | :--- | :--- |
| **1. Tool Selection & 13-Port Core** | 4h | All of [`00-foundations/`](./00-foundations/README.md) | Map a real product requirement to ports and tool choices |
| **2. All 16 Combination Patterns** | 8h | All of [`02-combination-patterns/`](./02-combination-patterns/README.md) | Design a hybrid pipeline (ML router + LlamaIndex RAG + LangGraph HITL + eval) |
| **3. Cross-Cutting Concerns & Bridging** | 6h | All of [`03-integration-concerns/`](./03-integration-concerns/README.md) + [`04-language-bridging/00`](./04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md), [`04`](./04-language-bridging/04-monorepo-and-docker-compose-layout.md), [`05`](./04-language-bridging/05-when-to-stay-in-one-language.md) | Produce a capacity, cost-control, and OWASP LLM01/LLM03 threat model |
| **4. Blueprints & ADRs** | 6h | All of [`05-blueprints/`](./05-blueprints/README.md) + [`06-decision-records-and-anti-patterns/`](./06-decision-records-and-anti-patterns/README.md) | Write an ADR and audit a system against the anti-patterns list |
| **5. Interview & Cheatsheet Review** | 2–4h | [`07-interview/`](./07-interview/README.md) + [`08-cheatsheets/`](./08-cheatsheets/README.md) | Complete timed architecture walkthroughs |

---

**Navigation:** [← README](./README.md) · [Index](./INDEX.md) · [Glossary](./GLOSSARY.md) · [Contributing](./CONTRIBUTING.md)
