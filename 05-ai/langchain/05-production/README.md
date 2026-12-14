# 05-production: Tracing, Evals, Caching, Queues & Security (`00`–`10`)

> **Scope:** Dual-language (**Python & TypeScript**) production engineering for LangChain v1.x applications: LangSmith tracing and datasets, deterministic offline evals (`pytest` / `vitest`), fake-model testing, Redis response/embedding caching, Redis-backed background job queues, prompt-injection defense, serving, streaming APIs, rate limiting, observability, and version upgrades.
> **Prerequisites:** [`../03-agents-and-tools/README.md`](../03-agents-and-tools/README.md) (agents, tools, middleware) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (swappable `ChatProvider` / fake models).

---

## Module Index (`00`–`10`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-langsmith-tracing-and-datasets.md`](./00-langsmith-tracing-and-datasets.md) | `langsmith` tracing, tags/metadata, local callback capture, dataset uploads | Complete (cloud upload unverified: needs `LANGSMITH_API_KEY`) |
| 01 | [`01-offline-evals-and-regression-tests.md`](./01-offline-evals-and-regression-tests.md) | Deterministic `pytest` & `vitest` eval suites over JSON fixtures | Complete |
| 02 | [`02-testing-with-fakes.md`](./02-testing-with-fakes.md) | `ChatProvider` / `FakeListChatModel` / scripted tool turns offline | Complete |
| 03 | [`03-cost-latency-and-caching-with-redis.md`](./03-cost-latency-and-caching-with-redis.md) | `LlmCachePort` / `interface`, TTL, prompt/model key versioning | Complete (live Redis unverified: no local Redis server) |
| 04 | [`04-background-jobs-with-redis-queues.md`](./04-background-jobs-with-redis-queues.md) | Offloading evals, ingestion & webhooks behind `JobQueue` + DLQ | Complete (live Redis unverified: no local Redis server) |
| 05 | [`05-security-and-prompt-injection.md`](./05-security-and-prompt-injection.md) | Defensive framing, strict output schemas, least-privilege tool allowlists | Complete |
| 06 | [`06-serving.md`](./06-serving.md) | HTTP serving, Server-Sent Events (SSE) streaming boundaries | Complete |
| 07 | [`07-observability-with-opentelemetry.md`](./07-observability-with-opentelemetry.md) | OpenTelemetry spans, correlation IDs, pre-export PII redaction | Complete |
| 08 | [`08-deployment-options.md`](./08-deployment-options.md) | Containers, streaming-capable serverless, API/worker separation | Complete |
| 09 | [`09-resilience-patterns.md`](./09-resilience-patterns.md) | Timeouts, bounded retries, circuit breakers, model fallbacks | Complete |
| 10 | [`10-upgrades-and-version-pinning.md`](./10-upgrades-and-version-pinning.md) | Lockfiles, `langchain-classic` isolation, CI regression gating | Complete |

---

## Learning Outcomes
After completing Part 1 (`00`–`05`), you will be able to:
1. Capture structured trace events, tags, and prompt-version metadata locally and export traces/datasets to LangSmith.
2. Gate CI/CD pull requests with deterministic, zero-cost `pytest` and `vitest` regression eval suites.
3. Test multi-turn tool-calling workflows offline using swappable `ChatProvider` ports and scripted fake models.
4. Cut LLM cost and tail latency using versioned Redis keys and TTLs behind `LlmCachePort`.
5. Offload slow evals, ingestion, and webhooks to Redis-backed queues with retry budgets and dead-letter queues (DLQs).
6. Defend against indirect prompt injection using untrusted-context delimiters, strict schema validation, and least-privilege tool allowlists.

---

**Navigation:** [Prev Module: 04-memory](../04-memory/README.md) | [LangChain Track](../README.md) | [Start: 00 LangSmith Tracing & Datasets](./00-langsmith-tracing-and-datasets.md)
