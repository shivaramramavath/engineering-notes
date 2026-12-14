# Long-Running Job Agent with Redis Queue (Production Pattern Recipe)

> Decouple HTTP request intake from long-running LangGraph execution using a `JobQueue` port (`InMemoryJobQueue` verified offline; `RedisJobQueue` adapter for production) and durable `SqliteSaver` checkpoints.

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Advanced |
| **Prerequisites** | [Reliability](../05-production/03-reliability.md), [Patterns Module](../04-patterns/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (`InMemoryJobQueue` + `SqliteSaver` verified; live Redis unverified — requires external service) |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Batch ingestion or multi-minute agent workflows exceed HTTP request timeouts. An API server must enqueue jobs immediately, while background workers dequeue them and execute a checkpointed `StateGraph` that can pause (`interrupt()`) and resume across worker restarts.
- **Success Criteria:** Queue interface swappability (`InMemoryJobQueue` vs `RedisJobQueue`), durable `SqliteSaver` checkpointing, and safe pause/resume semantics.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    API[API Producer] -->|enqueue job_id| Queue[(JobQueue: InMemory / Redis)]
    Queue -->|dequeue| Worker[Background Worker]
    Worker --> Graph["StateGraph (validate -> process_batch -> finalize)"]
    Graph <-->|checkpoint| DB[(SqliteSaver / PostgresSaver)]
```

---

## 3. Components & Interfaces Used
- **Queue Port:** `JobQueue` (`Protocol` in Python, `interface` in TypeScript) with `InMemoryJobQueue` (verified) and `RedisJobQueue` (unverified — requires external Redis server).
- **Checkpointer:** `SqliteSaver` (`langgraph-checkpoint-sqlite` / `@langchain/langgraph-checkpoint-sqlite`), hardened with `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 4. Step-by-Step Implementation

> **Interrupt Semantics Note:** When resumed via `Command(resume=...)`, `process_batch` **re-executes from its start**. In production, wrap expensive batch writes in an idempotent `@task` / `task` or guard with a `job_id` idempotency key.

### Python Implementation

```python
from __future__ import annotations

from collections import deque
from typing import Protocol, TypedDict

from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class JobQueue(Protocol):
    def enqueue(self, job: dict) -> None: ...
    def dequeue(self) -> dict | None: ...


class InMemoryJobQueue:
    def __init__(self) -> None:
        self._q: deque[dict] = deque()

    def enqueue(self, job: dict) -> None:
        self._q.append(job)

    def dequeue(self) -> dict | None:
        return self._q.popleft() if self._q else None


# Production adapter (unverified: requires external Redis server)
class RedisJobQueue:
    def __init__(self, redis_client, key: str = "lg:jobs") -> None:
        self._redis = redis_client
        self._key = key

    def enqueue(self, job: dict) -> None:
        import json
        self._redis.rpush(self._key, json.dumps(job))

    def dequeue(self) -> dict | None:
        import json
        raw = self._redis.lpop(self._key)
        return json.loads(raw) if raw else None


class JobState(TypedDict):
    job_id: str
    payload: str
    stage: str
    processed_count: int
    status: str


def build_job_graph(checkpointer: SqliteSaver):
    def validate_job(state: JobState) -> dict:
        if not state["payload"]:
            raise ValueError("Empty payload")
        return {"stage": "validated", "status": "running"}

    def process_batch(state: JobState) -> dict:
        # On resume via Command(resume=...), this node re-executes from its start.
        count = 1000
        gate = interrupt({"job_id": state["job_id"], "processed": count, "action": "commit?"})
        return {"stage": f"processed:{gate}", "processed_count": count}

    def finalize_job(state: JobState) -> dict:
        return {"stage": "completed", "status": "done"}

    builder = StateGraph(JobState)
    builder.add_node("validate_job", validate_job)
    builder.add_node("process_batch", process_batch)
    builder.add_node("finalize_job", finalize_job)
    builder.add_edge(START, "validate_job")
    builder.add_edge("validate_job", "process_batch")
    builder.add_edge("process_batch", "finalize_job")
    builder.add_edge("finalize_job", END)
    return builder.compile(checkpointer=checkpointer)
```

### TypeScript Implementation

```typescript
import { SqliteSaver } from "@langchain/langgraph-checkpoint-sqlite";
import { Annotation, Command, END, interrupt, START, StateGraph } from "@langchain/langgraph";

export interface JobPayload {
  jobId: string;
  payload: string;
}

export interface JobQueue {
  enqueue(job: JobPayload): void;
  dequeue(): JobPayload | undefined;
}

export class InMemoryJobQueue implements JobQueue {
  private readonly items: JobPayload[] = [];
  enqueue(job: JobPayload): void {
    this.items.push(job);
  }
  dequeue(): JobPayload | undefined {
    return this.items.shift();
  }
}

const JobState = Annotation.Root({
  jobId: Annotation<string>(),
  payload: Annotation<string>(),
  stage: Annotation<string>({ reducer: (_, y) => y, default: () => "queued" }),
  processedCount: Annotation<number>({ reducer: (_, y) => y, default: () => 0 }),
  status: Annotation<string>({ reducer: (_, y) => y, default: () => "pending" }),
});

export function buildJobGraph(checkpointer: SqliteSaver) {
  const validateJob = async (state: typeof JobState.State) => {
    if (!state.payload) throw new Error("Empty payload");
    return { stage: "validated", status: "running" };
  };

  const processBatch = async (state: typeof JobState.State) => {
    // On resume via new Command({ resume }), this node re-executes from its start.
    const count = 1000;
    const gate = interrupt({ jobId: state.jobId, processed: count, action: "commit?" });
    return { stage: `processed:${gate}`, processedCount: count };
  };

  const finalizeJob = async () => ({ stage: "completed", status: "done" });

  return new StateGraph(JobState)
    .addNode("validate_job", validateJob)
    .addNode("process_batch", processBatch)
    .addNode("finalize_job", finalizeJob)
    .addEdge(START, "validate_job")
    .addEdge("validate_job", "process_batch")
    .addEdge("process_batch", "finalize_job")
    .addEdge("finalize_job", END)
    .compile({ checkpointer });
}
```

---

## 5. Verification & Expected Output

**Python (`InMemoryJobQueue` + `SqliteSaver`, scratch-verified):**
```text
Paused at: {'job_id': 'job-99', 'processed': 1000, 'action': 'commit?'}
Final stage: completed | status: done | count: 1000
```

**TypeScript (`InMemoryJobQueue` + `SqliteSaver`, scratch-verified):**
```text
Paused at: {"jobId":"job-99","processed":1000,"action":"commit?"}
Final stage: completed | status: done | count: 1000
```

**Live Redis (`RedisJobQueue` / `RedisSaver`):** `unverified (requires external service)` — requires a running Redis 8.0+ or Redis Stack server.

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Worker crashes mid-batch | Job stuck in `running` | Use Redis `BLMOVE` to a processing list with visibility timeout + DLQ |
| Poison-pill payload | Infinite worker crash loop | Track retry count per `job_id`; move to dead-letter queue after 3 failures |
| Corrupt/untrusted checkpoint | Deserialization risk | Set `LANGGRAPH_STRICT_MSGPACK=true` in worker environment |

---

## 7. Performance, Cost & Caching
- **Durable Checkpointing:** `SqliteSaver` works well for single-node deployments; swap to `PostgresSaver` for multi-worker horizontal scaling.
- **Queue Backpressure:** Cap worker concurrency and monitor queue depth before accepting new jobs.

---

## 8. Related Recipes & Further Reading
- [Reliability & Dead-Letter Queues](../05-production/03-reliability.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Multi-Agent Content Pipeline](./03-multi-agent-content-pipeline.md) | [Module Index](./README.md) | [Next: Code Review Assistant](./05-code-review-assistant.md)
