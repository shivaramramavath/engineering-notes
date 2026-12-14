# Queue-Based Execution with Redis (Dual-Language Framework Note)

> Decouple HTTP request ingestion from long-running LangGraph execution: the API enqueues `{ thread_id, input }` to a Redis queue and returns `202 Accepted`, while background workers dequeue jobs, acquire per-thread locks, and execute the graph against a shared checkpointer.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./README.md`](./README.md), [`./06-scaling-and-concurrency.md`](./06-scaling-and-concurrency.md), [`../03-persistence-and-memory/00-checkpointers.md`](../03-persistence-and-memory/00-checkpointers.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`InMemoryJobQueue` + `AsyncSqliteSaver`/`SqliteSaver` flow scratch-verified; live Redis / BullMQ / `redis.asyncio` adapter **unverified — requires external service: Redis**) |
| **Python Baseline** | `langgraph >= 1.0`, `langgraph-checkpoint-sqlite >= 3.0`, `aiosqlite >= 0.20`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `@langchain/langgraph-checkpoint-sqlite >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** An asynchronous **Producer–Queue–Worker** architecture where:
  1. **API Producer** validates input, generates/accepts a `thread_id`, pushes `{ thread_id, input }` onto a Redis queue (e.g., Redis Lists/Streams, ARQ, Celery, or BullMQ), and immediately returns `202 Accepted` with `{ thread_id }`.
  2. **Graph Worker** dequeues the job, invokes `graph.ainvoke(input, { configurable: { thread_id } })` against a shared checkpointer (`PostgresSaver` or `RedisSaver`), and persists checkpoints after every superstep.
  3. **Status / Resume API** reads progress via `graph.aget_state(config)` / `graph.getState(config)` or streams updates via Redis Pub/Sub.
- **Why It Exists:** Long-running agent graphs (30s–10m) exceed HTTP gateway timeouts (ALB/Cloudflare/Nginx 60s–120s limits) and tie up API event-loop connections. Queuing also smooths traffic spikes and caps concurrent LLM/DB load to the worker pool size.
- **Related Cross-Link:** Redis service wrapper patterns in Node.js: [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI / Express API
    participant Redis as Redis Queue (LPUSH / BullMQ)
    participant Worker as Graph Worker
    participant CP as Shared Checkpointer (Postgres / Redis)

    Client->>API: POST /jobs { thread_id, input }
    API->>Redis: Enqueue { thread_id, input }
    API-->>Client: 202 Accepted { thread_id }
    Worker->>Redis: Dequeue job (BRPOP / BullMQ)
    Worker->>CP: graph.ainvoke(input, { thread_id })
    CP-->>Worker: Checkpoint persisted per superstep
    Client->>API: GET /jobs/{thread_id}
    API->>CP: graph.get_state({ thread_id })
    CP-->>API: StateSnapshot (status / values / interrupts)
    API-->>Client: 200 OK { values, next }
```

---

## 3. Python Implementation
> **Setup:** Uses a swappable `JobQueue` `Protocol` verified offline with `InMemoryJobQueue` + `AsyncSqliteSaver`. Swap `InMemoryJobQueue` for a Redis-backed queue (e.g., `redis.asyncio.Redis.lpush`/`brpop` or ARQ — **unverified: requires external Redis**) and `AsyncSqliteSaver` for `AsyncPostgresSaver`.

```python
import asyncio
from typing import Protocol, TypedDict

from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver
from langgraph.graph import END, START, StateGraph


class JobPayload(TypedDict):
    thread_id: str
    user_input: str


class JobQueue(Protocol):
    async def enqueue(self, job: JobPayload) -> None: ...
    async def dequeue(self) -> JobPayload: ...


class InMemoryJobQueue:
    def __init__(self) -> None:
        self._q: asyncio.Queue[JobPayload] = asyncio.Queue()

    async def enqueue(self, job: JobPayload) -> None:
        await self._q.put(job)

    async def dequeue(self) -> JobPayload:
        return await self._q.get()


class WorkflowState(TypedDict):
    user_input: str
    status: str


async def main() -> None:
    queue: JobQueue = InMemoryJobQueue()

    async with AsyncSqliteSaver.from_conn_string(":memory:") as checkpointer:
        def process(state: WorkflowState) -> dict:
            return {"status": f"completed:{state['user_input']}"}

        graph = (
            StateGraph(WorkflowState)
            .add_node("process", process)
            .add_edge(START, "process")
            .add_edge("process", END)
            .compile(checkpointer=checkpointer)
        )

        # 1. API handler enqueues job & returns 202 immediately
        await queue.enqueue({"thread_id": "job-900", "user_input": "generate-report"})
        print("API: 202 Accepted (queued job-900)")

        # 2. Background worker dequeues & executes graph
        job = await queue.dequeue()
        config = {"configurable": {"thread_id": job["thread_id"]}, "recursion_limit": 10}
        await graph.ainvoke({"user_input": job["user_input"], "status": "pending"}, config=config)

        # 3. Status endpoint reads checkpointed state
        snapshot = await graph.aget_state(config)
        print("Worker state:", snapshot.values)


if __name__ == "__main__":
    asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
API: 202 Accepted (queued job-900)
Worker state: {'user_input': 'generate-report', 'status': 'completed:generate-report'}
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent `JobQueue` interface verified offline with `InMemoryJobQueue` + `SqliteSaver`. In production, swap `InMemoryJobQueue` for BullMQ or a Redis-backed queue (see [`02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) — **unverified: requires external Redis**).

```typescript
import { Annotation, END, START, StateGraph } from '@langchain/langgraph';
import { SqliteSaver } from '@langchain/langgraph-checkpoint-sqlite';

interface JobPayload {
  threadId: string;
  userInput: string;
}

interface JobQueue {
  enqueue(job: JobPayload): Promise<void>;
  dequeue(): Promise<JobPayload | undefined>;
}

class InMemoryJobQueue implements JobQueue {
  private items: JobPayload[] = [];
  async enqueue(job: JobPayload) {
    this.items.push(job);
  }
  async dequeue() {
    return this.items.shift();
  }
}

const WorkflowState = Annotation.Root({
  userInput: Annotation<string>(),
  status: Annotation<string>(),
});

const queue: JobQueue = new InMemoryJobQueue();
const checkpointer = SqliteSaver.fromConnString(':memory:');

const graph = new StateGraph(WorkflowState)
  .addNode('process', (s) => ({ status: `completed:${s.userInput}` }))
  .addEdge(START, 'process')
  .addEdge('process', END)
  .compile({ checkpointer });

// 1. API handler enqueues job & returns 202 immediately
await queue.enqueue({ threadId: 'job-900', userInput: 'generate-report' });
console.log('API: 202 Accepted (queued job-900)');

// 2. Background worker dequeues & executes graph
const job = await queue.dequeue();
if (job) {
  const config = { configurable: { thread_id: job.threadId }, recursionLimit: 10 };
  await graph.invoke({ userInput: job.userInput, status: 'pending' }, config);

  // 3. Status endpoint reads checkpointed state
  const snapshot = await graph.getState(config);
  console.log('Worker state:', snapshot.values);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
API: 202 Accepted (queued job-900)
Worker state: { userInput: 'generate-report', status: 'completed:generate-report' }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Queue Libraries** | `redis.asyncio` (Lists/Streams), ARQ, Celery | BullMQ, `ioredis` / `node-redis` Streams | BullMQ provides built-in retries, backoff, and per-group concurrency out of the box. |
| **State Inspection** | `await graph.aget_state(config)` | `await graph.getState(config)` | Both return `values`, `next`, `tasks` (including pending `interrupt` payloads). |
| **Worker Crash Recovery** | Re-queue or resume from last checkpoint via `ainvoke(None, config)` | Re-queue or resume via `invoke(null, config)` | Superstep checkpoints let a restarted worker resume mid-graph instead of restarting from `START`. |
| **Feature Parity** | Full | Full | Identical producer–queue–worker pattern. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Queue Interface:** Keeping `JobQueue` behind `Protocol` (Python) / `interface` (TS) lets you test the full API -> Worker -> Checkpointer lifecycle in-memory without Docker or Redis, then plug in Redis Streams / BullMQ in staging and production.
- **Redis Dual Role:** In production, Redis often serves three roles simultaneously: (1) job queue (`LPUSH`/BullMQ), (2) per-thread distributed lock (`SET NX PX`), and (3) `BaseCache` for `CachePolicy` (or Pub/Sub channel for streaming worker tokens back to an SSE gateway).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Putting large binary/secret payloads in the Redis queue message | Both | Redis memory bloat and secrets leaked in queue logs | Enqueue only `{ thread_id, input_ref }` (keep payloads small and JSON-serializable; set `LANGGRAPH_STRICT_MSGPACK=true`). |
| Retrying a failed job from `START` instead of resuming | Both | Duplicate LLM/tool calls for already-completed supersteps | On worker retry, check `graph.get_state(config).next`—if non-empty, resume with `None` / `null` (or `Command(resume=...)` for interrupts). |
| Non-idempotent side effects before `interrupt()` | Both | Re-queued or resumed worker executes side effect twice | Remember `Command(resume=...)` **re-executes the interrupted node from its start**; wrap side effects in `@task` / `task` or idempotency keys. |
| Missing Dead-Letter Queue (DLQ) & `recursion_limit` | Both | Poison-pill job loops forever, starving workers | Always set `recursion_limit` / `recursionLimit`, max retry count, and route exhausted jobs to a DLQ. |

---

## 8. When to Use (and When NOT to Use)
- **Use Redis Queue-Based Execution When:** Graph runs take >5–10 seconds, hit rate-limited external APIs, or experience bursty traffic that would overwhelm synchronous HTTP workers.
- **Avoid / Simplify When:** Responses complete in <2 seconds and clients expect immediate synchronous HTTP/SSE streaming directly from the API pod.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why decouple HTTP ingestion from LangGraph execution using a Redis queue?</summary>

- **Concise Answer:** It prevents HTTP gateway timeouts on long-running graphs, smooths traffic spikes via backpressure, and bounds concurrent LLM/DB connections to the worker pool size.
- **Go Deeper:** The API returns `202 Accepted` with `thread_id`, and clients poll `GET /jobs/{thread_id}` (reading `graph.get_state`) or subscribe to Redis Pub/Sub for live tokens.
- **Common Trap:** Using `InMemorySaver` in the worker—the API pod wouldn't be able to read the worker's checkpointed state.
</details>

<details>
<summary>2. [Intermediate] How does a worker safely recover if it crashes halfway through a multi-step graph?</summary>

- **Concise Answer:** Because LangGraph persists a checkpoint after every superstep, a restarted worker can inspect `get_state(config)` and resume from the last committed superstep (`ainvoke(None, config)`) rather than restarting from `START`.
- **Go Deeper:** Use Redis Streams (`XACK`) or BullMQ job acknowledgments so a crashed worker's unacknowledged job is reclaimed by another worker after a visibility timeout.
- **Common Trap:** Passing the original initial input again on retry, which can re-append or overwrite state instead of resuming `next`.
</details>

<details>
<summary>3. [Advanced] How do you handle `interrupt()` in a queue-based worker architecture?</summary>

- **Concise Answer:** When the worker hits `interrupt()`, it persists the checkpoint and exits cleanly. The status endpoint sees the pending interrupt in `get_state(config)`, collects user approval, and enqueues `{ thread_id, resume: user_input }` for a worker to call `Command(resume=...)`.
- **Go Deeper:** Because `Command(resume=...)` re-executes the interrupted node from its start, any non-idempotent work before `interrupt()` must be wrapped in `@task` / `task` or guarded by an idempotency key.
- **Common Trap:** Keeping the worker blocked waiting for human input—holding a queue slot and DB connection open for hours.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [Node.js Redis Service Pattern](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)

---

**Navigation:** [Prev: Cost Control](./07-cost-control.md) | [Module Index](./README.md) | [Next: Recipes](../06-recipes/README.md)
