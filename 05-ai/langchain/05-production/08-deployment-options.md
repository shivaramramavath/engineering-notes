# Deployment Options: Containers, Serverless & Worker Separation (Dual-Language Framework Note)

> Choosing between long-lived containers, streaming-capable serverless functions, and separated API/worker tiers for LangChain workloads.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `langchain-core` / `langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md), [06-serving.md](./06-serving.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain >= 1.6.0`, Python `3.12+` |
| **TypeScript Baseline** | `langchain >= 1.6.11`, Node `22 LTS`, TS `5.x+` |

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
- **What It Is:** Selecting the right runtime topology—containers (Docker/Kubernetes/Cloud Run), serverless functions (Lambda/Edge), or split API + background worker tiers—based on streaming duration, cold-start budget, and ingestion workload.
- **Why It Exists:** LLM agents are I/O-bound and long-running (5–60s+), whereas document ingestion, embeddings, and batch evals are CPU/memory-heavy. Putting both in a single serverless function hits execution timeouts and memory limits.
- **Container Reference:** For multi-stage Dockerfiles, non-root users, and container hardening, see [Docker Notes](../../../04-devops/docker/README.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Client["Client (Web / Mobile)"] -->|SSE Chat| API["Thin API Tier (Containers / Streaming Serverless)"]
    Client -->|POST /ingest| API
    API -->|Enqueue Job| Redis["Redis Queue (ARQ / Celery / BullMQ)"]
    API -->|Read / Write State| DB["Postgres Checkpointer + Vector Store"]
    Worker["Background Worker Tier (Containers)"] -->|Pop Job| Redis
    Worker -->|Embed & Upsert| DB
```

---

## 3. Python Implementation
> **Setup:** Uses `asyncio.Queue` as an in-memory stand-in for a Redis-backed worker queue (`ARQ` / `Celery`); provider setup lives in [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
from dataclasses import dataclass
from typing import Protocol


@dataclass
class IngestJob:
    job_id: str
    doc_uri: str
    status: str = "queued"


class JobQueue(Protocol):
    async def enqueue(self, job: IngestJob) -> None: ...
    async def dequeue(self) -> IngestJob: ...


class InMemoryJobQueue:
    """Swap with Redis-backed ARQ/Celery producer in production."""

    def __init__(self) -> None:
        self._q: asyncio.Queue[IngestJob] = asyncio.Queue()

    async def enqueue(self, job: IngestJob) -> None:
        await self._q.put(job)

    async def dequeue(self) -> IngestJob:
        return await self._q.get()


async def main() -> None:
    queue: JobQueue = InMemoryJobQueue()
    job = IngestJob(job_id="job-101", doc_uri="s3://docs/handbook.pdf")
    await queue.enqueue(job)
    # Thin API returns HTTP 202 immediately without blocking on chunking/embeddings
    print(f"API accepted: {job.job_id} status={job.status}")

    # Worker process drains queue independently (e.g., inside a Docker worker container)
    picked = await queue.dequeue()
    picked.status = "completed"
    print(f"Worker finished: {picked.job_id} status={picked.status}")


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
API accepted: job-101 status=queued
Worker finished: job-101 status=completed
```

---

## 4. TypeScript Implementation
> **Setup:** Demonstrates the same thin-API / background-worker separation (`BullMQ` / Redis in production); provider setup lives in [04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
interface IngestJob {
  jobId: string;
  docUri: string;
  status: "queued" | "completed";
}

interface JobQueue {
  enqueue(job: IngestJob): Promise<void>;
  dequeue(): Promise<IngestJob | undefined>;
}

class InMemoryJobQueue implements JobQueue {
  private items: IngestJob[] = [];
  async enqueue(job: IngestJob): Promise<void> {
    this.items.push(job);
  }
  async dequeue(): Promise<IngestJob | undefined> {
    return this.items.shift();
  }
}

const queue: JobQueue = new InMemoryJobQueue();
const job: IngestJob = { jobId: "job-101", docUri: "s3://docs/handbook.pdf", status: "queued" };
await queue.enqueue(job);
console.log(`API accepted: ${job.jobId} status=${job.status}`);

const picked = await queue.dequeue();
if (picked) {
  picked.status = "completed";
  console.log(`Worker finished: ${picked.jobId} status=${picked.status}`);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
API accepted: job-101 status=queued
Worker finished: job-101 status=completed
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Container Footprint** | Larger images if `numpy`/ML libs are bundled | Slim Node 22 Alpine/Distroless images | Use multi-stage Docker builds ([Docker README](../../../04-devops/docker/README.md)) and slim wheels. |
| **Serverless Cold Start** | Slower with heavy `pydantic`/RAG imports | Fast on Node/Edge, but watch bundle size | Lazy-import heavy document loaders only in worker containers. |
| **Worker Ecosystems** | `ARQ` (async Redis), `Celery`, `Dramatiq` | `BullMQ` (Redis), `Trigger.dev`, `Inngest` | Keep `JobQueue` behind an interface so local dev runs in-memory. |
| **Graceful Shutdown** | Handle `SIGTERM` in `uvicorn`/ASGI lifespan | Handle `SIGTERM` (`server.close()` + DB pool drain) | Wait for active SSE streams to finish before killing container. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Hide queue transport behind `JobQueue` (`Protocol` / `interface`) and state storage behind LangGraph's checkpointer interface (`MemorySaver` locally, Postgres in containers).
- **Caching & Queues:** Redis serves dual duty: (1) caching repeated embedding/LLM lookups across stateless API replicas, and (2) backing `ARQ`/`BullMQ` queues so ingestion, evals, and webhook retries run in isolated worker containers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Serverless gateway 30s timeout on agents | Both | Multi-step agent SSE stream drops with `504 Gateway Timeout` | Use streaming-enabled runtimes or long-lived containers behind ALB/Nginx. |
| Using `MemorySaver` in multi-replica containers | Both | Conversation history disappears on round-robin requests | Use Postgres-backed LangGraph checkpointer in multi-instance deploys. |
| Running PDF/OCR ingestion inside API pods | Both | API pods OOM-kill and drop live user chat streams | Offload ingestion to dedicated worker containers via Redis queue. |
| Missing `SIGTERM` stream draining | Both | Rolling deploys abruptly cut off active user responses | Set `terminationGracePeriodSeconds` > max stream timeout and close pools cleanly. |

---

## 8. When to Use (and When NOT to Use)
- **Containers (ECS / Cloud Run / Kubernetes):** Default choice for stateful LangGraph agents, long SSE streams, and background workers.
- **Serverless (Lambda / Vercel / Workers):** Great for lightweight, fast-TTFT chat proxies with external Postgres/Redis state—avoid for heavy local embeddings or >30s synchronous workflows.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should document ingestion and embedding jobs be separated from the interactive chat API tier?</summary>

- **Concise Answer:** Ingestion is CPU/memory-intensive and bursty, whereas chat serving is latency-sensitive (TTFT); separating them prevents ingestion spikes from starving or OOM-killing live user streams.
- **Go Deeper:** The API tier validates uploads, returns `202 Accepted`, and pushes a job ID onto a Redis queue (`ARQ` / `BullMQ`). Worker containers scale independently on queue depth.
- **Common Trap:** Running `await ingest_pdf()` inside a FastAPI/Next.js `POST` handler and hitting HTTP request timeouts.
</details>

<details>
<summary>2. [Intermediate] What breaks when you scale a LangChain app from 1 container to 3 containers behind a load balancer?</summary>

- **Concise Answer:** In-memory state (`InMemorySaver` / `MemorySaver`, in-memory rate limits, local caches) becomes inconsistent across replicas.
- **Go Deeper:** Move LangGraph checkpoints to Postgres, response/embedding caches and queues to Redis, and verify SSE sticky-session or stateless `thread_id` hydration works across pods.
- **Common Trap:** Relying on sticky sessions instead of externalized state—sticky sessions break during autoscaling and rolling restarts.
</details>

<details>
<summary>3. [Advanced] How do serverless streaming timeouts affect LangGraph human-in-the-loop (HITL) workflows?</summary>

- **Concise Answer:** Never hold a serverless connection open waiting for human approval; instead, `interrupt()` checkpoints state to Postgres and returns immediately, then a separate HTTP request resumes via `Command(resume=...)`.
- **Go Deeper:** This decouples human think-time (minutes/hours) from compute execution limits (seconds), making HITL safe on both serverless and container platforms.
- **Common Trap:** Polling or sleeping inside a request handler while waiting for approval.
</details>

---

## 10. Further Reading
- [Docker Engineering Notes](../../../04-devops/docker/README.md)
- [LangChain Python Docs](https://python.langchain.com/docs/introduction/)
- [LangChain TypeScript Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Observability with OpenTelemetry](./07-observability-with-opentelemetry.md) | [Module Index](./README.md) | [Next: Resilience Patterns](./09-resilience-patterns.md)
