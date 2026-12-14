# LangGraph Long-Running Agents with Queues (AI Integration Pattern)

> Offload multi-minute LangGraph agent executions behind `202 Accepted`, a Redis `Queue` port (`arq` / BullMQ), a background worker running `AgentRunner` + checkpointer, and `GET /runs/{thread_id}` status polling.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + LangGraph (`AgentRunner` + Checkpointer) + Redis (`Queue` / `Cache`) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 35–45 minutes |
| **Status** | Complete (`InMemoryQueue` verified offline; live Redis `arq`/BullMQ unverified) |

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
- **Use When:** Agent graphs take > 10–30 seconds (deep research, multi-tool batch audits, code generation) and would hit HTTP gateway/load-balancer timeouts (60s) if executed synchronously.
- **Avoid / Simplify When:** The agent responds in < 5 seconds and users expect live token streaming — use SSE streaming directly from `POST /runs` instead of `202` + polling.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Redis Queue (`arq` / BullMQ)** | Durable job dispatch | Decouples HTTP request lifecycle from long-running agent execution; carries `traceparent` | `Queue` |
| **LangGraph** | Multi-step agent + checkpointer | Resumes cleanly on worker retry if a step fails mid-run (see [`../../langgraph/README.md`](../../langgraph/README.md)) | `AgentRunner` |
| **Redis (`Cache`)** | Run status & result store | Sub-ms `queued -> running -> completed/failed` lookups for `GET /runs/{thread_id}` | `Cache` |
| **FastAPI / Express** | `202 Accepted` & Polling API | Enforces `X-Tenant-Id`, writes initial `queued` state, and serves `GET /runs/{thread_id}` | HTTP Boundary |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"1. POST /runs"| API[FastAPI / Express API]
    API -->|"2. Set status=queued"| Cache[Cache Port]
    API -->|"3. Enqueue + traceparent"| Queue[Queue Port]
    API -->|"4. 202 Accepted + status_url"| Client
    Queue -->|"5. Dequeue job"| Worker[Agent Worker]
    Worker -->|"6. status=running"| Cache
    Worker -->|"7. Run graph + checkpointer"| Agent[AgentRunner Port]
    Worker -->|"8. status=completed + ack"| Cache
    Client -->|"9. GET /runs/thread_id"| API
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Queue`
- `AgentRunner`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_09_queued_agent.py
import json
from typing import Literal

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

from ports import AgentRequest, AgentRunner, Cache, Queue, Tracer


def _status_key(tenant_id: str, thread_id: str) -> str:
    return f"agent_run:{tenant_id}:{thread_id}"


class EnqueueRunBody(BaseModel):
    thread_id: str = Field(min_length=1)
    input: str = Field(min_length=1)


class EnqueueRunResponse(BaseModel):
    thread_id: str
    job_id: str
    status: Literal["queued"]
    status_url: str


class RunStatusResponse(BaseModel):
    thread_id: str
    status: Literal["queued", "running", "completed", "failed"]
    output: str | None = None
    steps: int | None = None
    error: str | None = None


async def process_agent_job(
    queue: Queue, cache: Cache, runner: AgentRunner, tracer: Tracer
) -> bool:
    job = await queue.dequeue("agent_runs")
    if job is None:
        return False

    thread_id = str(job.payload["thread_id"])
    tenant_id = str(job.payload["tenant_id"])
    key = _status_key(tenant_id, thread_id)

    with tracer.start_span(
        "agent.worker.execute", {"job.id": job.id, "thread.id": thread_id}
    ) as span:
        await cache.set(key, json.dumps({"thread_id": thread_id, "status": "running"}), ttl_seconds=3600)
        try:
            resp = await runner.run(
                AgentRequest(input=str(job.payload["input"]), thread_id=thread_id, tenant_id=tenant_id)
            )
            await cache.set(
                key,
                json.dumps(
                    {"thread_id": thread_id, "status": "completed", "output": resp.output, "steps": resp.steps}
                ),
                ttl_seconds=3600,
            )
        except Exception as exc:
            span.record_exception(exc)
            await cache.set(
                key,
                json.dumps({"thread_id": thread_id, "status": "failed", "error": str(exc)}),
                ttl_seconds=3600,
            )
        finally:
            await queue.ack(job.id)
    return True


def create_queued_agent_app(queue: Queue, cache: Cache, tracer: Tracer) -> FastAPI:
    app = FastAPI(title="Long-Running Queued Agent API")

    @app.post("/runs", status_code=status.HTTP_202_ACCEPTED, response_model=EnqueueRunResponse)
    async def enqueue_run(
        body: EnqueueRunBody, x_tenant_id: str = Header(..., alias="X-Tenant-Id")
    ) -> EnqueueRunResponse:
        with tracer.start_span("agent.run.enqueue", {"thread.id": body.thread_id}) as span:
            await cache.set(
                _status_key(x_tenant_id, body.thread_id),
                json.dumps({"thread_id": body.thread_id, "status": "queued"}),
                ttl_seconds=3600,
            )
            job_id = await queue.enqueue(
                "agent_runs",
                {"thread_id": body.thread_id, "tenant_id": x_tenant_id, "input": body.input},
                idempotency_key=f"{x_tenant_id}:{body.thread_id}",
                traceparent=f"00-{span.trace_id}-{span.span_id}-01",
            )
            return EnqueueRunResponse(
                thread_id=body.thread_id,
                job_id=job_id,
                status="queued",
                status_url=f"/runs/{body.thread_id}",
            )

    @app.get("/runs/{thread_id}", response_model=RunStatusResponse)
    async def get_run_status(
        thread_id: str, x_tenant_id: str = Header(..., alias="X-Tenant-Id")
    ) -> RunStatusResponse:
        raw = await cache.get(_status_key(x_tenant_id, thread_id))
        if raw is None:
            raise HTTPException(status_code=404, detail="Run not found for tenant")
        return RunStatusResponse(**json.loads(raw))

    return app
```

**Observed Output (scratch-verified with `InMemoryQueue`; live Redis `arq` unverified — requires external service):**
```text
test_patterns_06_to_09.py::test_pattern_09_queued_agent_lifecycle PASSED [100%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_09_queued_agent.ts
import express from "express";
import type { AgentRunner, Cache, Queue } from "./ports.js";

export function createQueuedAgentRouter(deps: { queue: Queue; cache: Cache }) {
  const app = express();
  app.use(express.json());

  app.post("/runs", async (req, res) => {
    const tenantId = req.header("x-tenant-id") ?? "";
    const { threadId, input } = req.body;
    await deps.cache.set(
      `agent_run:${tenantId}:${threadId}`,
      JSON.stringify({ threadId, status: "queued" }),
      3600,
    );
    const jobId = await deps.queue.enqueue(
      "agent_runs",
      { threadId, tenantId, input },
      { idempotencyKey: `${tenantId}:${threadId}` },
    );
    res.status(202).json({
      threadId,
      jobId,
      status: "queued",
      statusUrl: `/runs/${threadId}`,
    });
  });

  app.get("/runs/:threadId", async (req, res) => {
    const tenantId = req.header("x-tenant-id") ?? "";
    const raw = await deps.cache.get(`agent_run:${tenantId}:${req.params.threadId}`);
    if (!raw) {
      res.status(404).json({ error: "Not found" });
      return;
    }
    res.json(JSON.parse(raw));
  });

  return app;
}

export async function processAgentJobOnce(deps: {
  queue: Queue;
  cache: Cache;
  runner: AgentRunner;
}): Promise<boolean> {
  const job = await deps.queue.dequeue("agent_runs");
  if (!job) return false;
  const threadId = String(job.payload.threadId);
  const tenantId = String(job.payload.tenantId);
  const result = await deps.runner.run({
    threadId,
    tenantId,
    input: String(job.payload.input),
  });
  await deps.cache.set(
    `agent_run:${tenantId}:${threadId}`,
    JSON.stringify({ threadId: result.threadId, status: "completed", output: result.output }),
    3600,
  );
  await deps.queue.ack(job.id);
  return true;
}
```

**Observed Output (scratch-verified with `InMemoryQueue`; live BullMQ unverified — requires external service):**
```text
 ✓ test_patterns_06_to_09.test.ts (4 tests) 107ms
   ✓ Patterns 06-09 Express & Worker Contracts > 09: returns 202 Accepted, processes via queue, and serves GET /runs/:threadId
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Queue Adapters:** Python workers typically use `arq` (async Redis) or Celery (`opentelemetry-instrumentation-celery`), while TypeScript workers use **BullMQ** (`bullmq-otel`). Both map cleanly to the shared `Queue` port (`enqueue`, `dequeue`, `ack`).
- **Cross-Language Dispatch:** An Express/Next.js frontend API can push JSON jobs into Redis and let a Python LangGraph worker consume them—as long as both sides agree on the JSON payload schema and `traceparent` header format.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Worker crash mid-graph** | Job lost or stuck in `running` | Use checkpointer per step + visibility timeout / BullMQ stalled-job recovery + `ack()` only in `finally` |
| **Duplicate `POST /runs` submit** | Same long agent runs twice | Pass `idempotency_key=f"{tenant_id}:{thread_id}"` to `Queue.enqueue()` |
| **Cross-tenant status polling** | Tenant B reads Tenant A's run output | Key status in Redis by `agent_run:{tenant_id}:{thread_id}` and require `X-Tenant-Id` on `GET /runs/{thread_id}` |
| **Infinite agent loop** | Runaway token spend in background | Enforce `recursion_limit` in LangGraph config + wall-clock timeout in worker |

---

## 9. Test Plan & Contract Verification
- **Verified Offline Assertions (`pytest` + `vitest` using `InMemoryQueue` & `InMemoryCache`):**
  - `POST /runs` returns `202 Accepted` with `status="queued"`.
  - `GET /runs/{thread_id}` immediately returns `status="queued"`.
  - After worker processes one job, `GET /runs/{thread_id}` returns `status="completed"` with the agent's output.
  - Cross-tenant `GET /runs/{thread_id}` returns `404`.
- **External Services:** Live Redis (`arq` / BullMQ), Postgres checkpointer, and OTLP collector are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Inject W3C `traceparent` into `Job.traceparent` on `POST /runs` and extract it in `agent.worker.execute` so API and worker spans appear in one distributed trace with `gen_ai.agent.name` and `thread.id`.
- **Caching & TTL:** Expire `agent_run:{tenant_id}:{thread_id}` entries after a bounded TTL (e.g., 3600s) in Redis, and archive long-term audit trails to Postgres.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why write status="queued" to Cache BEFORE calling Queue.enqueue()?</summary>

- **Concise Answer:** A fast client polling `GET /runs/{thread_id}` milliseconds after receiving `202 Accepted` would get a `404` if the status key were only written by the worker.
- **Go Deeper:** Writing `queued` before `enqueue()` guarantees immediate read-your-writes consistency for polling clients.
- **Common Trap:** Writing `queued` *after* `enqueue()` — a fast worker can finish and write `completed` before the API overwrites it with `queued`.
</details>

<details>
<summary>2. [Advanced] How do you combine Pattern 08 (interrupt/resume) with Pattern 09 (queued execution)?</summary>

- **Concise Answer:** When the queued worker hits `interrupt()`, it writes `status="interrupted"` + `pending_action` to the status store and `ack()`s the job instead of blocking a worker slot. `POST /runs/{thread_id}/resume` then enqueues a new resume job with `Command(resume=...)`.
- **Go Deeper:** Never `await` human input inside a queue worker — that starves worker concurrency and hits job lock timeouts.
- **Common Trap:** Holding a BullMQ/arq worker process open while waiting hours for a human approval click.
</details>

---

## 12. Further Reading
- [LangGraph Track Overview](../../langgraph/README.md)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

**Navigation:** [Prev: 08-langgraph-stateful-agent-api](./08-langgraph-stateful-agent-api.md) | [Module Index](./README.md) | [Next: ../02-combination-patterns/README.md](../02-combination-patterns/README.md)
