# Background Jobs with Redis Queues (Dual-Language Framework Note)

> Offloading slow, non-interactive LLM workloads—offline evals, document ingestion, trace enrichment, and webhook delivery—behind a swappable `JobQueue` port with retry budgets and dead-letter queues (DLQs).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain + Redis Queues (`rq` / `celery` / `bullmq`) |
| **Level** | Intermediate |
| **Prerequisites** | [`03-cost-latency-and-caching-with-redis.md`](./03-cost-latency-and-caching-with-redis.md), [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (live Redis queue unverified: no local Redis server; `InMemoryJobQueue` verified offline) |
| **Python Baseline** | Python `3.14.0` (`Protocol` + `InMemoryJobQueue`; Redis via `redis` / `rq` optional) |
| **TypeScript Baseline** | Node `v24.11.1` (`interface` + `InMemoryJobQueue`; Redis via `ioredis` / `bullmq` optional) |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** A producer/worker decoupling pattern where HTTP handlers enqueue lightweight `BackgroundJob` payloads onto a `JobQueue` port (`Protocol` / `interface`), and separate worker processes execute LLM-heavy tasks asynchronously with bounded retries and a Dead-Letter Queue (DLQ).
- **Why It Exists:** Document chunking + embedding, batch LLM-as-judge evaluations, and webhook retries take seconds to minutes—far too slow for synchronous HTTP request/response lifecycles.
- **Setup Reference:** See [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) for the Redis service & port pattern (`CachePort` / `ioredis` dependency injection).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    API["HTTP API / Agent"] -->|enqueue| Q["JobQueue Port (InMemory / Redis)"]
    Q -->|dequeue| W["Background Worker"]
    W -->|success| Done["Job Complete + Metrics"]
    W -->|transient error & attempts < max| Q
    W -->|attempts >= max| DLQ["Dead-Letter Queue (DLQ)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `InMemoryJobQueue` for offline verification. Production swaps in a Redis-backed adapter (`LPUSH`/`BRPOP` or `rq`) implementing `JobQueue` (**live Redis unverified: no local Redis server**).

```python
from collections import deque
from dataclasses import dataclass, field
from typing import Protocol


@dataclass(frozen=True)
class BackgroundJob:
    job_id: str
    job_type: str
    payload: dict[str, str]
    attempts: int = 0
    max_attempts: int = 2


class JobQueue(Protocol):
    def enqueue(self, job: BackgroundJob) -> None: ...
    def dequeue(self) -> BackgroundJob | None: ...
    def send_to_dlq(self, job: BackgroundJob, error: str) -> None: ...


@dataclass
class InMemoryJobQueue:
    pending: deque[BackgroundJob] = field(default_factory=deque)
    dlq: list[tuple[str, str]] = field(default_factory=list)

    def enqueue(self, job: BackgroundJob) -> None:
        self.pending.append(job)

    def dequeue(self) -> BackgroundJob | None:
        return self.pending.popleft() if self.pending else None

    def send_to_dlq(self, job: BackgroundJob, error: str) -> None:
        self.dlq.append((job.job_id, error))


def process_one(queue: JobQueue, fail_ids: set[str]) -> str:
    job = queue.dequeue()
    if job is None:
        return "empty"
    if job.job_id in fail_ids:
        next_attempt = job.attempts + 1
        if next_attempt >= job.max_attempts:
            queue.send_to_dlq(job, "max_attempts_exceeded")
            return f"dlq:{job.job_id}"
        queue.enqueue(BackgroundJob(job.job_id, job.job_type, job.payload, next_attempt, job.max_attempts))
        return f"retry:{job.job_id}:attempt={next_attempt}"
    return f"done:{job.job_id}:{job.job_type}"


q = InMemoryJobQueue()
q.enqueue(BackgroundJob("job-1", "offline_eval", {"dataset": "support-v1"}))
q.enqueue(BackgroundJob("job-2", "doc_ingest", {"doc_id": "kb-42"}))
print(process_one(q, fail_ids={"job-2"}))
print(process_one(q, fail_ids={"job-2"}))
print(process_one(q, fail_ids={"job-2"}))
print("DLQ:", q.dlq)
```

**Observed Output (Python, scratch-verified with `InMemoryJobQueue`):**
```text
done:job-1:offline_eval
retry:job-2:attempt=1
dlq:job-2
DLQ: [('job-2', 'max_attempts_exceeded')]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `InMemoryJobQueue` for offline verification. Production binds a Redis/BullMQ adapter implementing `JobQueue` (**live Redis unverified: no local Redis server**).

```typescript
export interface BackgroundJob {
  jobId: string;
  jobType: string;
  payload: Record<string, string>;
  attempts: number;
  maxAttempts: number;
}

export interface JobQueue {
  enqueue(job: BackgroundJob): Promise<void>;
  dequeue(): Promise<BackgroundJob | null>;
  sendToDlq(job: BackgroundJob, error: string): Promise<void>;
}

class InMemoryJobQueue implements JobQueue {
  private readonly pending: BackgroundJob[] = [];
  readonly dlq: Array<{ jobId: string; error: string }> = [];

  async enqueue(job: BackgroundJob): Promise<void> {
    this.pending.push(job);
  }

  async dequeue(): Promise<BackgroundJob | null> {
    return this.pending.shift() ?? null;
  }

  async sendToDlq(job: BackgroundJob, error: string): Promise<void> {
    this.dlq.push({ jobId: job.jobId, error });
  }
}

async function processOne(queue: JobQueue, failIds: Set<string>): Promise<string> {
  const job = await queue.dequeue();
  if (!job) return "empty";
  if (failIds.has(job.jobId)) {
    const nextAttempt = job.attempts + 1;
    if (nextAttempt >= job.maxAttempts) {
      await queue.sendToDlq(job, "max_attempts_exceeded");
      return `dlq:${job.jobId}`;
    }
    await queue.enqueue({ ...job, attempts: nextAttempt });
    return `retry:${job.jobId}:attempt=${nextAttempt}`;
  }
  return `done:${job.jobId}:${job.jobType}`;
}

async function main(): Promise<void> {
  const q = new InMemoryJobQueue();
  await q.enqueue({ jobId: "job-1", jobType: "offline_eval", payload: { dataset: "support-v1" }, attempts: 0, maxAttempts: 2 });
  await q.enqueue({ jobId: "job-2", jobType: "doc_ingest", payload: { docId: "kb-42" }, attempts: 0, maxAttempts: 2 });

  console.log(await processOne(q, new Set(["job-2"])));
  console.log(await processOne(q, new Set(["job-2"])));
  console.log(await processOne(q, new Set(["job-2"])));
  console.log("DLQ:", JSON.stringify(q.dlq));
}

main();
```

**Observed Output (TypeScript, scratch-verified with `InMemoryJobQueue`):**
```text
done:job-1:offline_eval
retry:job-2:attempt=1
dlq:job-2
DLQ: [{"jobId":"job-2","error":"max_attempts_exceeded"}]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Popular Redis Queue Libs** | `rq`, `arq` (async), `celery` | `bullmq` (built on `ioredis`) | Both support retries, exponential backoff, and DLQs natively. |
| **Job Payload Contract** | `@dataclass(frozen=True)` / Pydantic | `interface BackgroundJob` / Zod | Validate payloads on dequeue before invoking LLM/embedding pipelines. |
| **Concurrency Model** | Worker processes / `asyncio` tasks | Worker processes / `Worker` concurrency | Keep `concurrency` bounded to avoid tripping LLM provider RPM/TPM limits. |
| **Feature Parity** | Full | Full | Identical `JobQueue` port, retry budget, and DLQ semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Application endpoints depend only on `JobQueue` (`Protocol` / `interface`), enabling fast in-memory unit tests and clean swaps to Redis Streams, BullMQ, or SQS.
- **Idempotency & Caching:** Workers should check an idempotency key (or `LlmCachePort`) before re-embedding or re-running expensive LLM calls on retried jobs so retries don't double-bill or duplicate vector store chunks.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Unbounded retries without a DLQ | Both | Poison-pill job loops forever, burning LLM tokens | Enforce `max_attempts` and move exhausted jobs to a DLQ for inspection. |
| Putting huge raw documents in Redis job payloads | Both | Redis memory bloat and slow serialization | Store document blobs in object storage (S3) and pass only `doc_id` / URI in `payload`. |
| Running 100 concurrent workers against one API key | Both | Constant `429 Too Many Requests` failures | Cap worker concurrency and add exponential backoff with jitter. |
| Non-idempotent ingestion workers | Both | Retried job inserts duplicate vectors into vector DB | Key vector upserts by deterministic `chunk_id` (`doc_id:chunk_idx`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Running document ingestion/chunking, batch evals, webhook delivery, or async summarization that does not need to block the HTTP response.
- **Avoid / Simplify When:** The user is waiting interactively for a streamed token response (use SSE / streaming HTTP directly).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should document ingestion and batch evals run in a background queue instead of an HTTP handler?</summary>

- **Concise Answer:** HTTP handlers have short request timeouts (typically 30–60s) and tie up web server workers; queues return `202 Accepted` immediately and let dedicated workers handle slow embedding/LLM calls with retries.
- **Go Deeper:** Queues also smooth traffic bursts (backpressure) so sudden upload spikes don't overwhelm your LLM rate limits.
- **Common Trap:** Spawning fire-and-forget `asyncio.create_task` / unawaited promises inside a web handler, which lose jobs on process restart or serverless freeze.
</details>

<details>
<summary>2. [Intermediate] What is a Dead-Letter Queue (DLQ) and why is it critical for LLM jobs?</summary>

- **Concise Answer:** A DLQ stores jobs that failed after `max_attempts` retries so they stop consuming worker capacity and LLM tokens while preserving the payload and error for debugging.
- **Go Deeper:** You can inspect DLQ items, fix a schema bug or transient outage, and replay them safely.
- **Common Trap:** Silently dropping failed jobs or retrying infinitely on permanent 400 validation errors.
</details>

<details>
<summary>3. [Advanced] How do you make an LLM ingestion worker idempotent across retries?</summary>

- **Concise Answer:** Derive deterministic `job_id` and vector `chunk_id` values (`{doc_id}:{chunk_index}`), use `upsert` instead of `insert`, and record completion state before acknowledging the job.
- **Go Deeper:** Pair with `LlmCachePort` so if step 2 fails after step 1 generated an expensive summary, the retry hits the cache instead of re-calling the LLM.
- **Common Trap:** Using random UUIDs for vector IDs on every attempt, creating duplicate search results after a retry.
</details>

---

## 10. Further Reading
- [Redis Service & Port Pattern (`02_redis-service.md`)](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 03 Cost, Latency & Caching with Redis](./03-cost-latency-and-caching-with-redis.md) | [Module Index](./README.md) | [Next: 05 Security & Prompt Injection](./05-security-and-prompt-injection.md)
