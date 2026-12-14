# Module 04: Production Engineering (`04-production/`)

> Operate, test, observe, cache, secure, and serve LlamaIndex applications in production—covering OpenTelemetry-style instrumentation, offline `pytest`/`vitest` suites, CI evaluation gates, Redis caching/queues, security guardrails, async streaming, and FastAPI + TypeScript edge serving.

## Prerequisites

Before starting this module, complete [`../02-rag/README.md`](../02-rag/README.md) (RAG pipelines, retrievers, and evaluation modules) and [`../00-setup/README.md`](../00-setup/README.md) (`Settings`, `MockLLM`/`FakeLLM`, and `MockEmbedding`/`FakeEmbedding`).

---

## Notes Index (`00`–`07`)

| # | Note | Core Abstractions | TS Parity |
| :--- | :--- | :--- | :--- |
| `00` | [Tracing and Observability](./00-tracing-and-observability.md) | `llama_index.core.instrumentation` (`Dispatcher`, `BaseSpanHandler`, `BaseEventHandler`), `SpanExporter` port | Partial (`Settings.callbackManager` + `SpanExporter` `interface`; fewer built-in span events) |
| `01` | [Testing with Mock LLMs](./01-testing-with-mock-llms.md) | `pytest` + `MockLLM`/`MockEmbedding`, prompt spy subclasses, deterministic fixtures | Full via `vitest` + `FakeLLM`/`FakeEmbedding` (`BaseLLM`/`BaseEmbedding` subclasses) |
| `02` | [Evaluation in CI](./02-evaluation-in-ci.md) | `RetrieverEvaluator` (`hit_rate`, `mrr`), `FaithfulnessEvaluator`, threshold exit-code gates | Partial (custom `JudgePort` + deterministic retrieval metrics in TS; no native `RetrieverEvaluator`) |
| `03` | [Cost, Latency, and Caching with Redis](./03-cost-latency-and-caching-with-redis.md) | `CachePort` (`Protocol` / `interface`), `RedisCacheAdapter`, versioned SHA-256 keys, TTL, token/cost accounting | Full at `CachePort` boundary (`ioredis` / `redis` in TS; `redis.asyncio` in Python) |
| `04` | [Security, Prompt Injection, and Guardrails](./04-security.md) | Input sanitization, PII redaction, tenant metadata isolation, output guardrails | Partial (shared boundary patterns; Python guardrails ecosystem richer) |
| `05` | [Serving with FastAPI and TypeScript Edge](./05-serving.md) | FastAPI RAG/Workflow service + Next.js/TS typed API edge, SSE streaming, health checks | Hybrid Architecture (recommended for `PropertyGraphIndex`, `BM25Retriever`, `AgentWorkflow`) |
| `06` | [Ingestion Workers with Redis Queues](./06-ingestion-workers-with-redis-queues.md) | Redis-backed worker queues, async document ingestion, retries, backpressure | Language-agnostic queue boundary + Python/TS workers |
| `07` | [Deployment Options and Scaling](./07-deployment-options.md) | Horizontal scaling, index versioning, containerization, rollout checklists | Language-agnostic infrastructure + service boundaries |

---

## Learning Path

```mermaid
flowchart LR
    P["02-rag (Pipelines & Evaluators)"] --> N0["00: Tracing & Observability"]
    N0 --> N1["01: Testing with Mock LLMs"]
    N1 --> N2["02: Evaluation in CI"]
    N2 --> N3["03: Cost, Latency & Redis Cache"]
    N3 --> N4["04: Security & Guardrails"]
    N4 --> N5["05: Serving (FastAPI + TS Edge)"]
    N5 --> N6["06: Ingestion Workers (Redis)"]
    N6 --> N7["07: Deployment Options"]
```

---

**Navigation:** [Prev: RAG Module](../02-rag/README.md) | [LlamaIndex Track](../README.md) | [Next: 00 - Tracing and Observability](./00-tracing-and-observability.md)
