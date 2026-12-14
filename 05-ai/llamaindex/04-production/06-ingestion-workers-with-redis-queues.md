# Ingestion Workers with Redis Queues (Dual-Language Framework Note)

> Offloading slow document parsing, chunking, embedding, and vector indexing from HTTP request handlers to Redis-backed background queues behind an `IngestionQueuePort` abstraction.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md), [`./03-cost-latency-and-caching-with-redis.md`](./03-cost-latency-and-caching-with-redis.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete (in-memory `IngestionQueuePort` & `SentenceSplitter` indexing verified offline; live Redis Streams / BullMQ / ARQ execution unverified without external Redis service) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `llamaindex ^0.12.1`, Node 22+ LTS, TS 5.x+ |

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
- **What It Is:** Decoupling **upload/enqueue** (fast HTTP `202 Accepted` returning a `job_id`) from **parse -> chunk -> embed -> upsert** (async worker consuming from a Redis queue).
- **Why It Exists:**
  1. **Timeout Prevention:** Parsing a 100-page PDF (e.g., via LlamaParse) and embedding 500 chunks takes seconds to minutes—far longer than a 30s HTTP gateway timeout.
  2. **Backpressure & Rate-Limit Control:** Workers control concurrency and batch sizes against embedding API rate limits without dropping user uploads.
  3. **Idempotent Retries:** Hashing `(tenant_id, source_uri, content)` prevents duplicate vector chunks when a job is retried after a transient failure.
- **Related Redis Service Note:** See [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) for Node.js Redis client lifecycle, pooling, and reconnection patterns.

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Uploader
    participant API as API (TS / FastAPI)
    participant Redis as Redis Queue (Streams / List)
    participant Worker as Ingestion Worker (Python)
    participant VDB as Vector Store

    Client->>API: POST /v1/ingest (source_uri, tenant_id)
    API->>Redis: enqueue(IngestionJob + idempotency_key)
    API-->>Client: 202 Accepted (job_id)
    loop Worker Poll / Consumer Group
        Worker->>Redis: dequeue() / XREADGROUP
        Worker->>Worker: Parse -> SentenceSplitter -> Embed
        Worker->>VDB: Upsert nodes (with doc_id & tenant_id)
        Worker->>Redis: XACK + set job status=done
    end
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md). Swap `InMemoryIngestionQueue` for a Redis Streams / ARQ adapter in production.

```python
import asyncio
import hashlib
from dataclasses import dataclass
from typing import Protocol

from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.node_parser import SentenceSplitter

Settings.llm = MockLLM(max_tokens=32)
Settings.embed_model = MockEmbedding(embed_dim=8)


@dataclass(frozen=True)
class IngestionJob:
    job_id: str
    tenant_id: str
    source_uri: str
    raw_text: str


class IngestionQueuePort(Protocol):
    async def enqueue(self, job: IngestionJob) -> bool: ...
    async def dequeue(self) -> IngestionJob | None: ...


class InMemoryIngestionQueue:
    def __init__(self) -> None:
        self._queue: list[IngestionJob] = []
        self._seen_hashes: set[str] = set()

    async def enqueue(self, job: IngestionJob) -> bool:
        content_hash = hashlib.sha256(
            f"{job.tenant_id}:{job.source_uri}:{job.raw_text}".encode()
        ).hexdigest()
        if content_hash in self._seen_hashes:
            return False
        self._seen_hashes.add(content_hash)
        self._queue.append(job)
        return True

    async def dequeue(self) -> IngestionJob | None:
        return self._queue.pop(0) if self._queue else None


async def main() -> None:
    queue: IngestionQueuePort = InMemoryIngestionQueue()
    job1 = IngestionJob("j-1", "acme", "s3://docs/a.md", "Redis streams decouple ingestion.")
    job_dup = IngestionJob("j-2", "acme", "s3://docs/a.md", "Redis streams decouple ingestion.")

    print("Enqueued j-1:", await queue.enqueue(job1))
    print("Enqueued j-2 (dup):", await queue.enqueue(job_dup))

    splitter = SentenceSplitter(chunk_size=128, chunk_overlap=16)
    indexed_nodes = 0
    while (job := await queue.dequeue()) is not None:
        doc = Document(
            text=job.raw_text,
            doc_id=job.source_uri,
            metadata={"tenant_id": job.tenant_id, "job_id": job.job_id},
        )
        nodes = splitter.get_nodes_from_documents([doc])
        _ = VectorStoreIndex(nodes)
        indexed_nodes += len(nodes)
    print("Processed nodes:", indexed_nodes)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
Enqueued j-1: True
Enqueued j-2 (dup): False
Processed nodes: 1
```
*(Live Redis Streams / ARQ / Celery broker execution unverified: requires external Redis service.)*

---

## 4. TypeScript Implementation
> **Setup:** TypeScript API gateway enqueues `IngestionJob` via `IngestionQueuePort` (backed by Redis Streams or BullMQ in production; see [`02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)).

```typescript
import { createHash } from "node:crypto";

interface IngestionJob {
  jobId: string;
  tenantId: string;
  sourceUri: string;
  rawText: string;
}

interface IngestionQueuePort {
  enqueue(job: IngestionJob): Promise<boolean>;
  dequeue(): Promise<IngestionJob | null>;
}

class InMemoryIngestionQueue implements IngestionQueuePort {
  private readonly queue: IngestionJob[] = [];
  private readonly seenHashes = new Set<string>();

  async enqueue(job: IngestionJob): Promise<boolean> {
    const hash = createHash("sha256")
      .update(`${job.tenantId}:${job.sourceUri}:${job.rawText}`)
      .digest("hex");
    if (this.seenHashes.has(hash)) return false;
    this.seenHashes.add(hash);
    this.queue.push(job);
    return true;
  }

  async dequeue(): Promise<IngestionJob | null> {
    return this.queue.shift() ?? null;
  }
}

const queue: IngestionQueuePort = new InMemoryIngestionQueue();
const j1: IngestionJob = {
  jobId: "j-1",
  tenantId: "acme",
  sourceUri: "s3://docs/a.md",
  rawText: "Redis streams decouple ingestion.",
};
const jDup: IngestionJob = { ...j1, jobId: "j-2" };

console.log("Enqueued j-1:", await queue.enqueue(j1));
console.log("Enqueued j-2 (dup):", await queue.enqueue(jDup));

let processed = 0;
let job = await queue.dequeue();
while (job !== null) {
  processed += 1;
  job = await queue.dequeue();
}
console.log("Processed jobs:", processed);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Enqueued j-1: true
Enqueued j-2 (dup): false
Processed jobs: 1
```
*(Live Redis / BullMQ broker execution unverified: requires external Redis service.)*

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `redis.asyncio` / `arq` + `llama_index.core` | `ioredis` / `bullmq` (see `02_redis-service.md`) | TS API can enqueue jobs that Python workers consume via shared JSON schema. |
| **Schema / Validation** | `dataclass` / Pydantic v2 | `interface` / Zod | Version your job payload (`schemaVersion: 1`) so rolling deploys don't break workers. |
| **Async / Streaming** | `asyncio` worker loop + `IngestionPipeline.arun()` | `Worker` event loop (`bullmq`) | Python workers have native `LlamaParse`, `SentenceSplitter`, and full `IngestionPipeline` docstore dedup. |
| **Feature Parity** | Full (parsers, splitters, docstore upserts) | Partial (queue producer/orchestrator; fewer TS parsers) | Recommended: TS API enqueues -> Python LlamaIndex worker parses, embeds, and indexes. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** `IngestionQueuePort` (`Protocol` in Python / `interface` in TS) isolates tests (`InMemoryIngestionQueue`) from production (`RedisStreamsIngestionQueue`).
- **Redis Dual Role:** Use Redis both for the **ingestion queue** (Streams/consumer groups with `XACK` + Dead-Letter Queue) and for **embedding/content-hash caching** (`IngestionPipeline` `cache` / `docstore`) so unchanged chunks are never re-embedded.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Embedding large PDFs inside HTTP POST handler | Both | 504 Gateway Timeout & OOM crashes | Return `202 Accepted` with `job_id` and process in a Redis-backed worker. |
| Pushing multi-MB raw file bytes into Redis | Both | Redis memory exhaustion & slow serialization | Store raw files in S3/blob storage; push only `source_uri` + metadata in the Redis job. |
| Non-idempotent retries | Both | Duplicate chunks skewing `top_k` retrieval | Set deterministic `doc_id` / `node_id` and deduplicate via content hash before upsert. |
| No Dead-Letter Queue (DLQ) | Both | Poison-pill PDF crashes worker in an infinite retry loop | Cap `max_retries` (e.g., 3) and move failed jobs to `ingest:dlq` with error context. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Ingesting user-uploaded documents, web crawls, or batch syncs where parsing + embedding takes >1–2 seconds or requires retry/rate-limit control.
- **Avoid / Simplify When:** Seeding a handful of small static Markdown files during a one-off CLI build script—run `IngestionPipeline` directly in the script.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should ingestion jobs store a `source_uri` in Redis instead of the raw PDF bytes?</summary>

- **Concise Answer:** Redis is an in-memory store; pushing large binary payloads bloats RAM, slows network serialization, and risks OOM evictions.
- **Go Deeper:** Upload the raw file to object storage (S3/GCS/MinIO), enqueue `{ job_id, tenant_id, source_uri, content_hash }` in Redis, and have the worker stream the file from object storage.
- **Common Trap:** Base64-encoding 20MB PDFs inside BullMQ/ARQ job payloads.
</details>

<details>
<summary>2. [Intermediate] How do you make a LlamaIndex ingestion worker idempotent across retries?</summary>

- **Concise Answer:** Compute a deterministic `content_hash` (`sha256(tenant_id + source_uri + text)`) and deterministic `doc_id` so retries either skip unchanged documents or upsert cleanly without creating duplicate vectors.
- **Go Deeper:** Pair Redis-level dedup with LlamaIndex's `IngestionPipeline` `docstore` (`UPSERTS` strategy) so updated documents replace old chunks rather than appending duplicates.
- **Common Trap:** Using random UUIDs for every chunk on every retry, causing duplicate search results.
</details>

<details>
<summary>3. [Advanced] How do you handle backpressure when 1,000 users upload documents simultaneously?</summary>

- **Concise Answer:** Use Redis Streams consumer groups with bounded worker concurrency (`max_concurrency`), per-tenant fair queuing or rate limits, and a DLQ for poison pills.
- **Go Deeper:** Monitor queue lag (`XPENDING` / `XLEN`) to autoscale worker replicas, and batch embedding calls (e.g., 64–128 chunks per API call) to stay within provider TPM/RPM quotas.
- **Common Trap:** Spawning unbounded `asyncio.gather()` tasks inside a worker, which triggers `429 Too Many Requests` from the embedding provider.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Ingestion Pipeline](https://docs.llamaindex.ai/en/stable/module_guides/loading/ingestion_pipeline/)
- [Node.js Redis Service Pattern (`02_redis-service.md`)](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
- [Redis Streams Intro](https://redis.io/docs/latest/develop/data-types/streams/)

---

**Navigation:** [Prev: Serving](./05-serving.md) | [Module Index](./README.md) | [Next: Deployment Options](./07-deployment-options.md)
