# Scaling and Concurrency (Dual-Language Framework Note)

> Scale LangGraph horizontally across stateless workers backed by a shared `PostgresSaver` or `RedisSaver`, enforce per-thread locking to prevent concurrent `thread_id` races, and avoid the `InMemorySaver` / `MemorySaver` horizontal-scale pitfall.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./README.md`](./README.md), [`../03-persistence-and-memory/00-checkpointers.md`](../03-persistence-and-memory/00-checkpointers.md), [`./05-deployment-options.md`](./05-deployment-options.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (shared-DB multi-worker simulation & per-thread locking scratch-verified via `AsyncSqliteSaver`/`SqliteSaver`; `PostgresSaver` & Redis distributed locks unverified — requires external service) |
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
- **What It Is:** Horizontal scaling in LangGraph relies on **stateless compute workers** sharing a **centralized checkpointer** (`PostgresSaver` / `AsyncPostgresSaver` or `RedisSaver`) so any worker can execute any superstep or resume any `thread_id`.
- **Why `InMemorySaver` / `MemorySaver` Fails at Scale:** `InMemorySaver` (Python) and `MemorySaver` (TS) store checkpoints in process RAM. With 2+ replicas behind a load balancer, a second request for `thread_id="t-42"` routed to Worker B sees an empty history—breaking multi-turn memory and `interrupt()`/`Command(resume=...)`.
- **Per-Thread Locking (Double-Texting & Race Conditions):** If two concurrent requests arrive for the **same** `thread_id`, two workers can read the same parent checkpoint and overwrite each other's state updates ("lost update" race). Production systems serialize execution **per `thread_id`** using:
  - In-process `asyncio.Lock` / promise-chain mutex (single-worker concurrency), or
  - Distributed Redis lock (`SET lock:thread:{id} NX PX 30000`) / Postgres advisory lock (`pg_advisory_lock`) across multiple workers.
- **Setup Reference:** Checkpointer backends are introduced in [`../03-persistence-and-memory/00-checkpointers.md`](../03-persistence-and-memory/00-checkpointers.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TB
    LB["Load Balancer"] --> W1["Stateless Worker A"]
    LB --> W2["Stateless Worker B"]
    W1 -->|"1. Acquire lock(thread_id)"| Lock["Distributed Lock (Redis / Postgres)"]
    W2 -->|"2. Wait for lock(thread_id)"| Lock
    W1 -->|"3. Read & Write Checkpoint"| DB["Shared Checkpointer (PostgresSaver / RedisSaver)"]
    W2 -->|"4. Read latest Checkpoint after W1"| DB
```

---

## 3. Python Implementation
> **Setup:** Uses `AsyncSqliteSaver` over a shared temporary DB file to simulate two independent workers (`worker_a` and `worker_b`) sharing one checkpointer, serialized with a `PerThreadLockPool`. In multi-container production, swap `AsyncSqliteSaver` for `AsyncPostgresSaver` and `asyncio.Lock` for a Redis distributed lock.

```python
import asyncio
import operator
import os
import tempfile
from typing import Annotated, TypedDict

from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver
from langgraph.graph import END, START, StateGraph


class ThreadState(TypedDict):
    events: Annotated[list[str], operator.add]


class PerThreadLockPool:
    def __init__(self) -> None:
        self._locks: dict[str, asyncio.Lock] = {}

    def get(self, thread_id: str) -> asyncio.Lock:
        return self._locks.setdefault(thread_id, asyncio.Lock())


def build_graph(checkpointer: AsyncSqliteSaver):
    def step(state: ThreadState) -> dict:
        return {"events": [f"processed:{len(state['events']) + 1}"]}

    return (
        StateGraph(ThreadState)
        .add_node("step", step)
        .add_edge(START, "step")
        .add_edge("step", END)
        .compile(checkpointer=checkpointer)
    )


async def main() -> None:
    with tempfile.TemporaryDirectory() as tmp:
        db_path = os.path.join(tmp, "shared.db")
        locks = PerThreadLockPool()

        async with (
            AsyncSqliteSaver.from_conn_string(db_path) as cp_a,
            AsyncSqliteSaver.from_conn_string(db_path) as cp_b,
        ):
            worker_a = build_graph(cp_a)
            worker_b = build_graph(cp_b)

            async def run_on_worker(worker, tid: str, label: str) -> list[str]:
                async with locks.get(tid):
                    res = await worker.ainvoke(
                        {"events": [label]},
                        config={"configurable": {"thread_id": tid}},
                    )
                    return res["events"]

            r1, r2 = await asyncio.gather(
                run_on_worker(worker_a, "t-42", "req1"),
                run_on_worker(worker_b, "t-42", "req2"),
            )
            print("Worker A result:", r1)
            print("Worker B result:", r2)


if __name__ == "__main__":
    asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
Worker A result: ['req1', 'processed:2']
Worker B result: ['req1', 'processed:2', 'req2', 'processed:4']
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent multi-worker simulation in TypeScript using `SqliteSaver` on a shared file path and a `PerThreadLockPool` promise-chain mutex.

```typescript
import { mkdtempSync } from 'node:fs';
import { join } from 'node:path';
import { tmpdir } from 'node:os';
import { Annotation, END, START, StateGraph } from '@langchain/langgraph';
import { SqliteSaver } from '@langchain/langgraph-checkpoint-sqlite';

const ThreadState = Annotation.Root({
  events: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

function buildWorker(dbPath: string) {
  const checkpointer = SqliteSaver.fromConnString(dbPath);
  return new StateGraph(ThreadState)
    .addNode('step', (s) => ({ events: [`processed:${s.events.length + 1}`] }))
    .addEdge(START, 'step')
    .addEdge('step', END)
    .compile({ checkpointer });
}

class PerThreadLockPool {
  private locks = new Map<string, Promise<void>>();
  async runLocked<T>(threadId: string, fn: () => Promise<T>): Promise<T> {
    const prev = this.locks.get(threadId) ?? Promise.resolve();
    let release!: () => void;
    const next = new Promise<void>((res) => { release = res; });
    this.locks.set(threadId, prev.then(() => next));
    await prev;
    try {
      return await fn();
    } finally {
      release();
    }
  }
}

const tmp = mkdtempSync(join(tmpdir(), 'lg-scale-'));
const db = join(tmp, 'shared.db');
const workerA = buildWorker(db);
const workerB = buildWorker(db);
const locks = new PerThreadLockPool();

const [r1, r2] = await Promise.all([
  locks.runLocked('t-42', () =>
    workerA.invoke({ events: ['req1'] }, { configurable: { thread_id: 't-42' } })
  ),
  locks.runLocked('t-42', () =>
    workerB.invoke({ events: ['req2'] }, { configurable: { thread_id: 't-42' } })
  ),
]);
console.log('Worker A result:', r1.events);
console.log('Worker B result:', r2.events);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Worker A result: [ 'req1', 'processed:2' ]
Worker B result: [ 'req1', 'processed:2', 'req2', 'processed:4' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Process Per-Thread Lock** | `asyncio.Lock` per `thread_id` | Promise-chain mutex in `Map<string, Promise<void>>` | Neither works across separate containers—use Redis `SET NX` or Postgres advisory locks for multi-pod locking. |
| **Shared Checkpointer** | `AsyncPostgresSaver` (`psycopg` pool) / `RedisSaver` | `PostgresSaver` (`pg` `Pool`) / `RedisSaver` | Keep `max_size` / `max` pool size tuned to `(workers * pool_max) < postgres_max_connections`. |
| **Parallel Nodes vs Multi-Request** | Pregel fans out parallel nodes safely in-memory | Same Pregel superstep barrier | Parallel **nodes** within one run are safe; concurrent **requests** to the same `thread_id` need a lock. |
| **Feature Parity** | Full | Full | Identical superstep checkpoint semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Lock Interface:** Define a `ThreadLock` `Protocol` (Python) / `interface` (TS) with `acquire(thread_id)` / `runLocked(threadId, fn)` so local tests use in-memory locks while Kubernetes pods use Redis Redlock or Postgres advisory locks.
- **Keep Workers Stateless:** Never cache `thread_id` state in module-level globals (`dict` / `Map`); always let the checkpointer be the single source of truth so Kubernetes HPA or ECS can scale workers up and down freely.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `InMemorySaver` / `MemorySaver` in multi-replica prod | Both | Intermittent "missing conversation history" and broken `interrupt()` resumes | Always use `PostgresSaver` or `RedisSaver` in any multi-worker deployment. |
| Unbounded `PerThreadLockPool` memory growth | Both | Slow memory leak as millions of unique `thread_id`s are created | Evict idle locks (e.g., `WeakValueDictionary` / delete after `release` when queue is empty) or use Redis TTL locks. |
| Unbounded DB connection pools across N pods | Both | `FATAL: remaining connection slots are reserved` in Postgres | Cap pool size per pod and/or front Postgres with PgBouncer (transaction pooling carefully configured for prepared statements). |
| Ignoring double-texting (rapid user retries) | Both | Overlapping runs corrupt or duplicate assistant messages | Enforce per-thread locking or queue-and-coalesce (enqueue, reject with `409 Conflict`, or interrupt/replace). |

---

## 8. When to Use (and When NOT to Use)
- **Use Stateless Workers + Shared Checkpointer + Per-Thread Lock When:** You run 2+ API/worker replicas and serve multi-turn, long-running, or human-in-the-loop workflows.
- **Simplify When:** Your graph is single-turn and stateless (no checkpointer needed at all)—then you can scale horizontally with zero checkpointer or per-thread locking overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does `InMemorySaver` / `MemorySaver` break horizontal scaling?</summary>

- **Concise Answer:** `InMemorySaver` stores checkpoints in a single process's RAM. When a load balancer routes consecutive requests for the same `thread_id` to different replicas, the second replica has no checkpoint history.
- **Go Deeper:** Even with sticky sessions, container restarts, rolling deploys, or autoscaling scale-in events wipe in-memory checkpoints.
- **Common Trap:** Relying on sticky sessions as a "fix" instead of moving state to `PostgresSaver` or `RedisSaver`.
</details>

<details>
<summary>2. [Intermediate] What happens if two concurrent requests invoke the same `thread_id` simultaneously without a lock?</summary>

- **Concise Answer:** Both workers read the same starting checkpoint, execute independently, and race when writing back—causing lost updates or duplicate side effects.
- **Go Deeper:** A per-thread lock (Redis `SET NX PX` or Postgres `pg_advisory_lock`) serializes execution per `thread_id` while allowing different `thread_id`s to run in full parallel.
- **Common Trap:** Using a single global lock across *all* threads, which destroys throughput.
</details>

<details>
<summary>3. [Advanced] How do you size Postgres connection pools when scaling LangGraph workers horizontally?</summary>

- **Concise Answer:** Ensure `num_workers * pool_max_size` stays safely below Postgres `max_connections` (leaving headroom for migrations and monitoring).
- **Go Deeper:** For spiky workloads, decouple HTTP ingestion from graph execution via a Redis queue (see [`08-queue-based-execution-with-redis.md`](./08-queue-based-execution-with-redis.md)) so the worker count—and therefore DB connection count—is bounded and predictable.
- **Common Trap:** Using `SqliteSaver` in multi-pod Kubernetes deployments—SQLite locks on concurrent writes across network filesystems.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [Checkpointers Overview](../03-persistence-and-memory/00-checkpointers.md)

---

**Navigation:** [Prev: Deployment Options](./05-deployment-options.md) | [Module Index](./README.md) | [Next: Cost Control](./07-cost-control.md)
