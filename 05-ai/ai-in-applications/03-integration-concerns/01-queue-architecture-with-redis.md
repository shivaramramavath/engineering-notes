# Queue Architecture with Redis (AI Integration Pattern)

> Decoupling slow or bursty AI workloads (LLM workflows, ingestion, ML batch jobs) from HTTP APIs using Redis-backed queues (`BullMQ` + `bullmq-otel` in TypeScript; `arq` / `RQ` / `Celery` in Python) behind the `Queue`, `Cache`, and `Tracer` ports.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express / NestJS + Redis (`BullMQ`, `arq` / `Celery`) + OpenTelemetry |
| **Prerequisites** | [`./00-sync-vs-async-vs-streaming-vs-batch.md`](./00-sync-vs-async-vs-streaming-vs-batch.md), [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) |
| **Time to Implement** | 30–45 minutes |
| **Status** | Complete (offline verified with `InMemoryQueue`; live Redis/BullMQ/`arq`/Celery unverified — requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Python Implementation (FastAPI / Service Layer)](#5-python-implementation-fastapi--service-layer)
6. [TypeScript Implementation (NestJS / Express / Next.js)](#6-typescript-implementation-nestjs--express--nextjs)
7. [Python vs TypeScript Differences & Language Bridging](#7-python-vs-typescript-differences--language-bridging)
8. [Failure Modes, Retries & Guardrails](#8-failure-modes-retries--guardrails)
9. [Test Plan & Contract Verification](#9-test-plan--contract-verification)
10. [Observability, Caching & Cost Control](#10-observability-caching--cost-control)
11. [Interview Questions](#11-interview-questions)
12. [Further Reading](#12-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** AI execution takes `> 5 s` (document ingestion, multi-step agents, bulk ML scoring), upstream LLM rate limits require smooth concurrency control, or you need automatic retries and Dead-Letter Queues (DLQ).
- **Avoid / Simplify When:** Latency is `< 1 s` (classical ML online scoring, short classification) or the user requires token-by-token SSE streaming directly from the API process.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **BullMQ + `bullmq-otel`** (TS) | Redis-backed job queue + W3C `traceparent` propagation | Native TypeScript, backoff/DLQ, automatic OTel context injection/extraction | `Queue` |
| **`arq` / `RQ` / `Celery`** (Python) | Async (`arq`) or distributed (`Celery`) Python workers | `arq` fits FastAPI `async/await`; `Celery` has `opentelemetry-instrumentation-celery` | `Queue` |
| **Redis** | Broker + job status/result store | Sub-ms operations; shared by `Queue` and `Cache` (see [Node.js Redis Service](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)) | `Queue` / `Cache` |
| **OpenTelemetry Tracer** | Correlates API enqueue span with worker execution span | Propagates `traceparent` across Redis boundary | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API["API Service"]
    API -->|"1. enqueue(idempotencyKey, traceparent)"| RedisQ["Redis Queue (BullMQ / arq / Celery)"]
    API -->|"2. set status=queued"| RedisC["Redis Cache"]
    API -->|"3. 202 Accepted (job_id)"| Client
    RedisQ -->|"4. dequeue(job + traceparent)"| Worker["AI Worker Pool"]
    Worker -->|"5. LLMClient / Predictor"| AI["AI Model / Adapter"]
    Worker -->|"6. set status=completed / ack"| RedisC
    Worker -->|"On max retries"| DLQ["Dead-Letter Queue"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Queue` (`enqueue` with `idempotency_key` & `traceparent`, `dequeue`, `ack`)
- `Cache` (tenant-scoped job status & output store: `job:{tenant_id}:{job_id}`)
- `Tracer` (child span linked via `traceparent`)
- `LLMClient` (or `Predictor` / `AgentRunner`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. In production, `Queue` wraps `arq` (injecting `traceparent` in the job dict) or `Celery` (`opentelemetry-instrumentation-celery`).

```python
import json
import os

from ports import Cache, LLMClient, LLMRequest, Message, Queue, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-llm-v1")


async def run_queue_worker_once(
    queue: Queue, cache: Cache, llm: LLMClient, tracer: Tracer
) -> str | None:
    job = await queue.dequeue("ai.jobs")
    if job is None:
        return None
    tenant_id = str(job.payload["tenant_id"])
    status_key = f"job:{tenant_id}:{job.id}"
    with tracer.start_span(
        "worker.process_job",
        {"job.id": job.id, "traceparent": job.traceparent or ""},
    ) as span:
        try:
            await cache.set(
                status_key, json.dumps({"status": "running"}), ttl_seconds=3600
            )
            resp = await llm.generate(
                LLMRequest(
                    messages=[Message(role="user", content=str(job.payload["prompt"]))],
                    model=MODEL_NAME,
                )
            )
            await cache.set(
                status_key,
                json.dumps({"status": "completed", "output": resp.content}),
                ttl_seconds=3600,
            )
            await queue.ack(job.id)
            span.set_attribute("job.status", "completed")
            return job.id
        except Exception as exc:
            await cache.set(
                status_key,
                json.dumps({"status": "failed", "error": str(exc)}),
                ttl_seconds=3600,
            )
            await queue.enqueue(
                "ai.jobs.dlq", {"original_job_id": job.id, "error": str(exc)}
            )
            span.record_exception(exc)
            return None
```

**Observed Output (scratch-verified with `InMemoryQueue`):**
```text
test_03_00_to_05.py::test_01_queue_worker_and_traceparent PASSED         [ 33%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. In production, `Queue` wraps **BullMQ** (`Queue` + `Worker`) instrumented with `bullmq-otel` / `opentelemetry-instrumentation-bullmq` for automatic `traceparent` propagation.

```typescript
import type { Cache, LLMClient, Queue, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-llm-v1";

export async function enqueueAndProcessJob(
  queue: Queue,
  cache: Cache,
  llm: LLMClient,
  tracer: Tracer,
  tenantId: string,
  prompt: string,
  idempotencyKey: string,
  traceparent: string,
): Promise<string> {
  const jobId = await queue.enqueue(
    "ai.jobs",
    { tenantId, prompt },
    { idempotencyKey, traceparent },
  );

  const job = await queue.dequeue("ai.jobs");
  if (!job) throw new Error("Expected queued job");

  const span = tracer.startSpan("bullmq.process", {
    "job.id": job.id,
    traceparent: job.traceparent ?? "",
  });
  try {
    const resp = await llm.generate({
      messages: [{ role: "user", content: String(job.payload.prompt) }],
      model: MODEL_NAME,
    });
    await cache.set(
      `job:${tenantId}:${job.id}`,
      JSON.stringify({ status: "completed", output: resp.content }),
      3600,
    );
    await queue.ack(job.id);
    return jobId;
  } catch (err) {
    span.recordException(err);
    await queue.enqueue("ai.jobs.dlq", {
      originalJobId: job.id,
      error: String(err),
    });
    throw err;
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified with `InMemoryQueue`):**
```text
✓ 01: processes queued job with idempotency and traceparent propagation 1ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Library Choice:** TypeScript standardizes on **BullMQ** (+ `bullmq-otel`); Python uses **`arq`** for lightweight `asyncio` workers or **Celery** (+ `opentelemetry-instrumentation-celery`) for complex workflows and beat schedules.
- **Cross-Language Queueing:** A NestJS API can enqueue JSON jobs to Redis (or BullMQ) consumed by a Python ML worker, provided both agree on a versioned JSON payload schema (see `04-language-bridging/`).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Duplicate client retries enqueue twice | Double LLM spend / duplicate side effects | Pass `idempotency_key` to `Queue.enqueue` (`jobId` in BullMQ) |
| Poison-pill job crashes worker infinitely | Worker starvation | Cap `attempts` (e.g. 3–5) and route exhausted jobs to `*.dlq` |
| Lost trace context across Redis | Disconnected API and worker traces | Inject W3C `traceparent` on enqueue; extract on worker start |
| Unbounded result growth in Redis | Redis OOM | Store large outputs in object storage / `DocumentStore` and put only a pointer + TTL in `Cache` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Queue` deduplicates on `idempotency_key`, preserves `traceparent`, and tracks `ack`.
- **Worker Tests:** Assert status transitions (`queued` -> `running` -> `completed` / `failed`), DLQ routing on exception, and `traceparent` attribute on worker span.
- **Live Redis / BullMQ / `arq` / Celery:** `unverified (requires external service)`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** `bullmq-otel` (TS) and `opentelemetry-instrumentation-celery` (Python) link producer and consumer spans automatically; for `arq`, propagate `traceparent` explicitly in the job payload.
- **Caching & Cost Control:** Store completed job outputs in `Cache` with a bounded TTL (`3600s`) so repeated status polls never re-trigger work.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] How do you prevent duplicate AI jobs when a client retries a timed-out POST request?</summary>

- **Concise Answer:** Require an `Idempotency-Key` header and pass it as the deterministic job ID (e.g., BullMQ `jobId` or `InMemoryQueue` `idempotency_key`) so Redis rejects or returns the existing job instead of enqueueing a second one.
- **Go Deeper:** Scope the key by `tenant_id` (`{tenant_id}:{idempotency_key}`) to prevent cross-tenant collisions.
- **Common Trap:** Generating a random UUID inside the API handler before checking idempotency.
</details>

<details>
<summary>2. [Advanced] Why store job results in `Cache` (with TTL) instead of keeping them indefinitely inside the queue?</summary>

- **Concise Answer:** Queues (BullMQ / Celery) are optimized for active work scheduling, not long-term key-value reads; keeping completed job payloads in Redis queue structures bloats memory and slows `LRANGE`/Lua scripts.
- **Go Deeper:** In BullMQ, set `removeOnComplete: { count: 1000, age: 3600 }` and write large AI outputs to `DocumentStore` or `Cache` with explicit TTLs.
- **Common Trap:** Returning raw Redis queue internals to clients instead of a tenant-scoped status endpoint.
</details>

---

## 12. Further Reading
- [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
- [`../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md`](../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md)
- [`../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md`](../01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md)

---

**Navigation:** [Prev: Sync vs Async vs Streaming vs Batch](./00-sync-vs-async-vs-streaming-vs-batch.md) | [Module Index](./README.md) | [Next: Caching Layers](./02-caching-layers.md)
