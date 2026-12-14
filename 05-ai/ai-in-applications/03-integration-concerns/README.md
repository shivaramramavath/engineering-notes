# Module 03: Integration Concerns (`03-integration-concerns/`)

> Cross-cutting production engineering for AI applications—execution modes (sync, async, streaming, batch), Redis queue architectures, multi-layer caching, idempotency/retries/timeouts, per-tenant rate limits & cost control, OpenTelemetry `gen_ai.*` observability, testing, versioning, deployment topologies, security, and capacity planning—wired into **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** using the 13 shared ports.

---

## Prerequisites

Before reading this module, review the application foundations and patterns:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md))
- **Single-Tool & Combination Patterns:** [`../01-single-tool-patterns/README.md`](../01-single-tool-patterns/README.md) | [`../02-combination-patterns/README.md`](../02-combination-patterns/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`10`)

| # | Note | Primary Ports / Infrastructure | Focus | Link |
| :-: | :--- | :--- | :--- | :--- |
| **00** | **Sync vs Async vs Streaming vs Batch** | `LLMClient`, `Predictor`, `Queue`, `Cache` | Choosing HTTP sync, SSE streaming, Redis queue async, or chunked batch | [`00-sync-vs-async-vs-streaming-vs-batch.md`](./00-sync-vs-async-vs-streaming-vs-batch.md) |
| **01** | **Queue Architecture with Redis** | `Queue`, `Cache`, `Tracer` (`BullMQ`, `arq`/`Celery`) | Producer/worker split, `traceparent` propagation, DLQ, status polling | [`01-queue-architecture-with-redis.md`](./01-queue-architecture-with-redis.md) |
| **02** | **Caching Layers** | `Cache`, `Embedder`, `Retriever`, `Predictor`, `LLMClient` | Embedding, retrieval, prediction, and LLM caches; tenant-prefixed versioned keys | [`02-caching-layers.md`](./02-caching-layers.md) |
| **03** | **Idempotency, Retries & Timeouts** | `Cache`, `Queue`, `LLMClient`, `Predictor` | `Idempotency-Key` replay, bounded `asyncio.wait_for`/`AbortController`, jittered backoff | [`03-idempotency-retries-and-timeouts.md`](./03-idempotency-retries-and-timeouts.md) |
| **04** | **Rate Limiting, Quotas & Cost Control** | `Cache`, `LLMClient`, `Tracer` | Per-tenant RPM windows, daily token/budget reservation, `429`/`402` enforcement | [`04-rate-limiting-quotas-and-cost-control.md`](./04-rate-limiting-quotas-and-cost-control.md) |
| **05** | **Observability** | `Tracer`, `Queue`, `LLMClient` | OpenTelemetry `gen_ai.*` conventions, `traceparent` across queues, PII redaction | [`05-observability.md`](./05-observability.md) |
| **06** | **Testing Strategy** | All 13 Ports + `Fake*` Adapters | Contract tests, HTTP/SSE integration tests, deterministic eval gates in CI | [`06-testing-strategy.md`](./06-testing-strategy.md) |
| **07** | **Versioning Models, Prompts, Indices & Schemas** | `Predictor`, `LLMClient`, `Cache`, `VectorStore` | Prompt/model/index/schema versioning, canary/shadow traffic, rollback | [`07-versioning-models-prompts-indices-and-schemas.md`](./07-versioning-models-prompts-indices-and-schemas.md) |
| **08** | **Deployment Topologies** | FastAPI + NestJS/Next.js + Redis + Workers | Monolith vs split API/worker/ML-service topologies, autoscaling signals | [`08-deployment-topologies.md`](./08-deployment-topologies.md) |
| **09** | **Security & Guardrails** | `Tool`, `Retriever`, `LLMClient`, `Predictor` | OWASP `LLM01:2026` & `LLM03:2026`, tenant isolation, scoped tokens, HITL | [`09-security.md`](./09-security.md) |
| **10** | **Scaling & Capacity Planning** | `LLMClient`, `Predictor`, `Queue`, `VectorStore` | Concurrency, connection pools, GPU/CPU worker sizing, token/sec budgets | [`10-scaling-and-capacity.md`](./10-scaling-and-capacity.md) |

---

**Navigation:** [Prev: Module 02 Combination Patterns](../02-combination-patterns/README.md) | [First Note: Sync vs Async vs Streaming vs Batch](./00-sync-vs-async-vs-streaming-vs-batch.md)
