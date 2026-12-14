# Long-Running Background Agents (Dual-Language Framework Note)

> Decoupling HTTP request lifecycles from multi-minute agent runs using Redis queue dispatch, async background workers, and durable checkpoint status polling via `get_state` / `aget_state`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Advanced |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../03-persistence-and-memory/00-checkpointers.md`](../03-persistence-and-memory/00-checkpointers.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (in-memory async polling verified; Redis dispatch marked unverified without external server) |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** An API endpoint accepts a job request, generates a `thread_id`, enqueues the job onto a Redis queue, and immediately returns `202 Accepted` with the `thread_id`. A background worker dequeues the job and runs `graph.ainvoke(..., config={"configurable": {"thread_id": ...}})` against a shared durable checkpointer (Postgres or Redis). Clients poll a status endpoint that reads `aget_state(config)` / `getState(config)` to report `status` and `progress`.
- **Why It Exists:** Long-running research, code-migration, or batch-ingestion agents exceed standard HTTP gateway timeouts (30–60s) and need crash recovery across worker restarts.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Client App
    participant API as HTTP API
    participant Redis as Redis Job Queue
    participant Worker as Background Worker
    participant CP as Shared Checkpointer

    Client->>API: POST /jobs (payload)
    API->>Redis: LPUSH job { thread_id, input }
    API-->>Client: 202 Accepted { thread_id }

    Worker->>Redis: BRPOP job
    Worker->>CP: ainvoke(input, thread_id)
    loop Every node boundary
        Worker->>CP: Save checkpoint (status, progress)
    end

    Client->>API: GET /jobs/{thread_id}
    API->>CP: aget_state(thread_id)
    CP-->>API: { status: "ingested", progress: 50 }
    API-->>Client: 200 OK { status, progress }
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md). The in-process `asyncio` dispatch + checkpoint polling below is scratch-verified; the Redis queue snippet is marked unverified (requires external Redis server).

```python
import asyncio
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver


class JobState(TypedDict):
    job_id: str
    status: str
    progress: int
    result: str


async def step_ingest(state: JobState) -> dict:
    await asyncio.sleep(0.05)
    return {"status": "ingested", "progress": 50}


async def step_finalize(state: JobState) -> dict:
    await asyncio.sleep(0.05)
    return {
        "status": "completed",
        "progress": 100,
        "result": f"Processed job {state['job_id']} successfully.",
    }


checkpointer = InMemorySaver()
builder = StateGraph(JobState)
builder.add_node("ingest", step_ingest)
builder.add_node("finalize", step_finalize)
builder.add_edge(START, "ingest")
builder.add_edge("ingest", "finalize")
builder.add_edge("finalize", END)
graph = builder.compile(checkpointer=checkpointer)


async def main() -> None:
    cfg = {"configurable": {"thread_id": "job-9001"}}
    # Dispatch background execution (in production, a Redis queue worker runs ainvoke)
    worker_task = asyncio.create_task(
        graph.ainvoke(
            {"job_id": "job-9001", "status": "queued", "progress": 0, "result": ""},
            config=cfg,
        )
    )

    # Poll checkpointed state until terminal status
    while True:
        snap = await graph.aget_state(cfg)
        vals = snap.values or {"status": "queued", "progress": 0}
        print(f"Poll status={vals.get('status')} progress={vals.get('progress')}%")
        if vals.get("status") == "completed":
            break
        await asyncio.sleep(0.03)

    final_state = await worker_task
    print("Final result:", final_state["result"])


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
Poll status=queued progress=0%
Poll status=queued progress=0%
Poll status=queued progress=0%
Poll status=ingested progress=50%
Poll status=completed progress=100%
Final result: Processed job job-9001 successfully.
```

**Production Redis Queue Dispatch (Python — unverified, requires external Redis server):**
```python
# unverified (requires external service): Redis queue producer/worker pattern
# import json, redis.asyncio as redis
# r = redis.asyncio.from_url("redis://localhost:6379")
# await r.lpush("langgraph:jobs", json.dumps({"thread_id": "job-9001", "input": payload}))
# # Worker process (with shared AsyncPostgresSaver or RedisSaver):
# _, raw = await r.brpop("langgraph:jobs")
# job = json.loads(raw)
# await graph.ainvoke(job["input"], config={"configurable": {"thread_id": job["thread_id"]}})
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md). The async background execution + checkpoint polling below is scratch-verified; the Redis queue snippet is marked unverified (requires external Redis server).

```typescript
import { Annotation, StateGraph, START, END, MemorySaver } from "@langchain/langgraph";

const JobState = Annotation.Root({
  jobId: Annotation<string>(),
  status: Annotation<string>(),
  progress: Annotation<number>(),
  result: Annotation<string>(),
});

const delay = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

const stepIngest = async (_state: typeof JobState.State) => {
  await delay(50);
  return { status: "ingested", progress: 50 };
};

const stepFinalize = async (state: typeof JobState.State) => {
  await delay(50);
  return {
    status: "completed",
    progress: 100,
    result: `Processed job ${state.jobId} successfully.`,
  };
};

const checkpointer = new MemorySaver();
const graph = new StateGraph(JobState)
  .addNode("ingest", stepIngest)
  .addNode("finalize", stepFinalize)
  .addEdge(START, "ingest")
  .addEdge("ingest", "finalize")
  .addEdge("finalize", END)
  .compile({ checkpointer });

const cfg = { configurable: { thread_id: "job-9001" } };

// Dispatch background execution (in production, a Redis queue worker runs invoke)
const workerPromise = graph.invoke(
  { jobId: "job-9001", status: "queued", progress: 0, result: "" },
  cfg,
);

// Poll checkpointed state until terminal status
while (true) {
  const snap = await graph.getState(cfg);
  const vals = snap.values?.status ? snap.values : { status: "queued", progress: 0 };
  console.log(`Poll status=${vals.status} progress=${vals.progress}%`);
  if (vals.status === "completed") break;
  await delay(30);
}

const finalState = await workerPromise;
console.log("Final result:", finalState.result);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Poll status=queued progress=0%
Poll status=queued progress=0%
Poll status=queued progress=0%
Poll status=ingested progress=50%
Poll status=completed progress=100%
Final result: Processed job job-9001 successfully.
```

**Production Redis Queue Dispatch (TypeScript — unverified, requires external Redis server):**
```typescript
// unverified (requires external service): BullMQ / ioredis worker pattern
// await jobQueue.add("run-agent", { threadId: "job-9001", input: payload });
// // Worker process (with shared PostgresSaver or RedisSaver):
// const worker = new Worker("run-agent", async (job) => {
//   await graph.invoke(job.data.input, { configurable: { thread_id: job.data.threadId } });
// });
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Async Invocation & Polling** | `await graph.ainvoke(...)` / `await graph.aget_state(cfg)` | `await graph.invoke(...)` / `await graph.getState(cfg)` | Python separates sync (`invoke`) and async (`ainvoke`); TS is always async. |
| **Redis Queue Ecosystem** | `redis.asyncio` / Celery / ARQ | `ioredis` / `BullMQ` | Same `thread_id` handoff pattern across both ecosystems. |
| **Shared Checkpointer** | `AsyncPostgresSaver` / `RedisSaver` | `PostgresSaver` / `RedisSaver` | API and worker processes must point to the same checkpointer DB. |
| **Feature Parity** | Full | Full | Identical checkpoint-based progress tracking. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Abstract job submission and status lookup behind a `BackgroundJobRunner` (`Protocol` / `interface`) so local tests use `InMemorySaver` + `asyncio.create_task` / `Promise`, while production uses Redis queues + `PostgresSaver` (100% MIT open source when self-hosted in FastAPI/Express, vs Elastic-licensed `langgraph-api` Server).
- **Caching & Queues:** Redis handles both the job queue (with visibility timeouts and dead-letter queues) and optional SSE/PubSub progress notifications (`PUBLISH job:9001 ...`) so clients can switch from polling to streaming without hammering the checkpointer DB.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `InMemorySaver` across separate API & worker processes | Both | API `get_state` returns empty state while worker runs | Use a shared `PostgresSaver` or `RedisSaver` accessible to both processes. |
| Re-running from `input` on worker crash recovery | Both | Crashed job restarts from step 1 instead of last checkpoint | Resume crashed jobs with `ainvoke(None, config)` (Py) / `invoke(null, config)` (TS). |
| Polling `get_state` in a tight loop without backoff | Both | Saturates Postgres/Redis connections | Use exponential backoff, 1–2s intervals, or Redis Pub/Sub notifications. |
| Storing huge binary blobs in `JobState` | Both | Slow checkpoint writes at every superstep | Store large artifacts in object storage (S3) and keep only URLs/keys in state. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Agent execution takes longer than ~15–30 seconds, involves multi-step tool/API orchestration, or must survive client disconnects and worker restarts.
- **Avoid / Simplify When:** Responses finish in 1–3 seconds and fit cleanly inside a standard synchronous or SSE-streamed HTTP request.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't you use <code>InMemorySaver</code> when an API server enqueues jobs to a separate Redis worker?</summary>

- **Concise Answer:** `InMemorySaver` lives only in the worker's process memory, so the API server's `get_state` call would never see the worker's checkpoints.
- **Go Deeper:** Both the API server (for status polling/resume) and the worker (for execution) must connect to a shared durable store like `PostgresSaver` or `RedisSaver`.
- **Common Trap:** Testing locally in a single process with `InMemorySaver` and assuming it works unchanged in multi-process Docker/Kubernetes deployments.
</details>

<details>
<summary>2. [Intermediate] How does a background worker recover a crashed LangGraph job from its last completed node?</summary>

- **Concise Answer:** Re-invoke the graph with `None` (Python) or `null` (TypeScript) as the input and the same `thread_id` in `configurable`.
- **Go Deeper:** LangGraph loads the latest checkpoint from the shared checkpointer and resumes at the next uncompleted superstep. Side-effecting steps should be wrapped in `@task` / `task` or idempotent.
- **Common Trap:** Passing the original `initial_input` dict on retry, which starts a brand-new run from `START` instead of resuming.
</details>

<details>
<summary>3. [Advanced] Compare self-hosting MIT LangGraph + Redis/FastAPI vs LangGraph Agent Server (`langgraph-api`).</summary>

- **Concise Answer:** Core `langgraph` / `@langchain/langgraph` is MIT-licensed and free to self-host in FastAPI/Express with Redis + Postgres; `langgraph-api` (LangGraph Platform) is Elastic License 2.0 and requires a `LANGGRAPH_CLOUD_LICENSE_KEY` for production self-hosting.
- **Go Deeper:** `langgraph-api` bundles background runs, crons, and `/threads/{id}/runs` out of the box, whereas a custom Redis + FastAPI/BullMQ wrapper gives you full control with zero licensing constraints.
- **Common Trap:** Assuming `langgraph-api` is MIT-licensed like the core `langgraph` library.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Human Review Queues](./08-human-review-queues.md) | [Module Index](./README.md) | [Next: Production](../05-production/README.md)
