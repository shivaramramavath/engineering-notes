# LangGraph Stateful Agent API (AI Integration Pattern)

> Expose stateful, human-in-the-loop (HITL) agent workflows over `POST /runs` and `POST /runs/{thread_id}/resume` using LangGraph `interrupt()` / `Command(resume=...)` behind a `StatefulAgentRunner` port in FastAPI and Express.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express + LangGraph (`StateGraph`, `interrupt`, `Command`, Checkpointer) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 35–45 minutes |
| **Status** | Complete (offline HTTP + HITL verified; live Postgres checkpointer/OTLP unverified) |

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
- **Use When:** An agent can propose state-changing actions (deletes, transfers, emails) that require human approval (`interrupt()`) and must resume later from the exact graph node (`Command(resume=...)`).
- **Avoid / Simplify When:** The workflow is a stateless single-turn tool call or deterministic pipeline — use a stateless `LLMClient` or simple `AgentRunner.run()` without checkpointer overhead.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LangGraph** | Stateful graph + `interrupt()` / `Command(resume=...)` | First-class durable checkpointing and mid-node pause/resume (see [`../../langgraph/README.md`](../../langgraph/README.md)) | `AgentRunner` / `StatefulAgentRunner` |
| **FastAPI / Express** | HTTP Run & Resume API | Validates `thread_id`, enforces `X-Tenant-Id` ownership, and maps interrupts to clean JSON | HTTP Boundary |
| **Postgres / Redis Checkpointer** | Durable thread state | Survives server restarts between `POST /runs` and `POST /runs/{thread_id}/resume` | Adapter internal to `StatefulAgentRunner` |

---

## 3. Architecture & Data Flow

```mermaid
sequenceDiagram
    participant Client
    participant API as FastAPI / Express
    participant Runner as StatefulAgentRunner (LangGraph)
    participant Ckpt as Checkpointer (Postgres/InMemory)

    Client->>API: POST /runs {thread_id, input} + X-Tenant-Id
    API->>Runner: start(AgentRequest)
    Runner->>Ckpt: Save state at interrupt()
    Runner-->>API: status="interrupted", pending_action
    API-->>Client: 200 {status: "interrupted", interrupt_id}

    Client->>API: POST /runs/{thread_id}/resume {approved: true} + X-Tenant-Id
    API->>Runner: resume(thread_id, tenant_id, decision)
    Runner->>Ckpt: Verify tenant_id & load checkpoint
    Runner-->>API: Command(resume=decision) -> completed
    API-->>Client: 200 {status: "completed", output}
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `AgentRunner` (extended via `StatefulAgentRunner` for `start()` / `resume()` without breaking stateless callers)
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_08_stateful_agent.py
from dataclasses import dataclass
from typing import Any, Literal, Protocol

from fastapi import FastAPI, Header, HTTPException, status
from pydantic import BaseModel, Field

from ports import AgentEvent, AgentRequest, AgentResponse, AgentRunner, Tracer


@dataclass(frozen=True, slots=True)
class InterruptPayload:
    interrupt_id: str
    action: str
    args: dict[str, Any]


@dataclass(frozen=True, slots=True)
class StatefulRunResult:
    status: Literal["completed", "interrupted"]
    response: AgentResponse | None = None
    interrupt: InterruptPayload | None = None


class StatefulAgentRunner(AgentRunner, Protocol):
    async def start(self, request: AgentRequest) -> StatefulRunResult: ...
    async def resume(
        self, thread_id: str, tenant_id: str, decision: dict[str, Any]
    ) -> StatefulRunResult: ...


class FakeInterruptibleAgentRunner:
    """In-memory checkpointer + interrupt() / Command(resume=...) simulator."""

    def __init__(self) -> None:
        self._checkpoints: dict[str, dict[str, Any]] = {}

    async def run(self, request: AgentRequest) -> AgentResponse:
        res = await self.start(request)
        if res.response is not None:
            return res.response
        return AgentResponse(output="interrupted", thread_id=request.thread_id, steps=1)

    async def stream(self, request: AgentRequest):
        resp = await self.run(request)
        yield AgentEvent(type="final", payload={"output": resp.output})

    async def start(self, request: AgentRequest) -> StatefulRunResult:
        if "delete" in request.input.lower() or "transfer" in request.input.lower():
            interrupt_id = f"int-{request.thread_id}"
            self._checkpoints[request.thread_id] = {
                "tenant_id": request.tenant_id,
                "input": request.input,
                "interrupt_id": interrupt_id,
            }
            return StatefulRunResult(
                status="interrupted",
                interrupt=InterruptPayload(
                    interrupt_id=interrupt_id,
                    action="sensitive_tool_execution",
                    args={"requested_input": request.input},
                ),
            )
        return StatefulRunResult(
            status="completed",
            response=AgentResponse(
                output=f"completed:{request.input}", thread_id=request.thread_id, steps=2
            ),
        )

    async def resume(
        self, thread_id: str, tenant_id: str, decision: dict[str, Any]
    ) -> StatefulRunResult:
        ckpt = self._checkpoints.get(thread_id)
        if ckpt is None:
            raise KeyError(f"Unknown thread_id: {thread_id}")
        if ckpt["tenant_id"] != tenant_id:
            raise PermissionError("Cross-tenant thread access denied")
        approved = bool(decision.get("approved", False))
        del self._checkpoints[thread_id]
        output = (
            f"approved_and_executed:{ckpt['input']}"
            if approved
            else f"rejected_by_human:{decision.get('reason', 'denied')}"
        )
        return StatefulRunResult(
            status="completed",
            response=AgentResponse(output=output, thread_id=thread_id, steps=3),
        )


class StartRunBody(BaseModel):
    thread_id: str = Field(min_length=1)
    input: str = Field(min_length=1)


class ResumeRunBody(BaseModel):
    approved: bool
    reason: str = Field(default="")


class RunApiResponse(BaseModel):
    thread_id: str
    status: Literal["completed", "interrupted"]
    output: str | None = None
    interrupt_id: str | None = None
    pending_action: str | None = None
    trace_id: str


def create_stateful_agent_app(runner: StatefulAgentRunner, tracer: Tracer) -> FastAPI:
    app = FastAPI(title="Stateful Agent API")

    @app.post("/runs", response_model=RunApiResponse)
    async def start_run(
        body: StartRunBody, x_tenant_id: str = Header(..., alias="X-Tenant-Id")
    ) -> RunApiResponse:
        with tracer.start_span(
            "agent.run.start", {"gen_ai.agent.name": "stateful-graph", "thread.id": body.thread_id}
        ) as span:
            result = await runner.start(
                AgentRequest(input=body.input, thread_id=body.thread_id, tenant_id=x_tenant_id)
            )
            if result.status == "interrupted" and result.interrupt is not None:
                return RunApiResponse(
                    thread_id=body.thread_id,
                    status="interrupted",
                    interrupt_id=result.interrupt.interrupt_id,
                    pending_action=result.interrupt.action,
                    trace_id=span.trace_id,
                )
            assert result.response is not None
            return RunApiResponse(
                thread_id=body.thread_id,
                status="completed",
                output=result.response.output,
                trace_id=span.trace_id,
            )

    @app.post("/runs/{thread_id}/resume", response_model=RunApiResponse)
    async def resume_run(
        thread_id: str,
        body: ResumeRunBody,
        x_tenant_id: str = Header(..., alias="X-Tenant-Id"),
    ) -> RunApiResponse:
        with tracer.start_span(
            "agent.run.resume", {"gen_ai.agent.name": "stateful-graph", "thread.id": thread_id}
        ) as span:
            try:
                result = await runner.resume(
                    thread_id=thread_id,
                    tenant_id=x_tenant_id,
                    decision={"approved": body.approved, "reason": body.reason},
                )
            except KeyError as exc:
                raise HTTPException(status_code=404, detail=str(exc)) from exc
            except PermissionError as exc:
                raise HTTPException(status_code=403, detail=str(exc)) from exc

            assert result.response is not None
            return RunApiResponse(
                thread_id=thread_id,
                status="completed",
                output=result.response.output,
                trace_id=span.trace_id,
            )

    return app
```

**Observed Output (scratch-verified):**
```text
test_patterns_06_to_09.py::test_pattern_08_stateful_agent_interrupt_and_resume PASSED [ 75%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_08_stateful_agent.ts
import express from "express";
import type { AgentEvent, AgentRequest, AgentResponse, AgentRunner } from "./ports.js";

export class FakeInterruptibleAgentRunner implements AgentRunner {
  private readonly checkpoints = new Map<string, { tenantId: string; input: string }>();

  async run(req: AgentRequest): Promise<AgentResponse> {
    return { output: `completed:${req.input}`, threadId: req.threadId, steps: 2 };
  }

  async *stream(req: AgentRequest): AsyncIterable<AgentEvent> {
    const res = await this.run(req);
    yield { type: "final", payload: { output: res.output } };
  }

  async start(req: AgentRequest) {
    if (req.input.toLowerCase().includes("delete")) {
      this.checkpoints.set(req.threadId, { tenantId: req.tenantId, input: req.input });
      return {
        status: "interrupted" as const,
        interruptId: `int-${req.threadId}`,
        pendingAction: "sensitive_tool_execution",
      };
    }
    return { status: "completed" as const, response: await this.run(req) };
  }

  async resume(threadId: string, tenantId: string, approved: boolean) {
    const ckpt = this.checkpoints.get(threadId);
    if (!ckpt) throw new Error("NOT_FOUND");
    if (ckpt.tenantId !== tenantId) throw new Error("FORBIDDEN");
    this.checkpoints.delete(threadId);
    return {
      status: "completed" as const,
      output: approved ? `approved:${ckpt.input}` : `rejected:${ckpt.input}`,
    };
  }
}

export function createStatefulAgentRouter(runner: FakeInterruptibleAgentRunner) {
  const app = express();
  app.use(express.json());

  app.post("/runs", async (req, res) => {
    const tenantId = req.header("x-tenant-id") ?? "";
    const out = await runner.start({
      threadId: req.body.threadId,
      input: req.body.input,
      tenantId,
    });
    res.json(out);
  });

  app.post("/runs/:threadId/resume", async (req, res) => {
    const tenantId = req.header("x-tenant-id") ?? "";
    try {
      const out = await runner.resume(
        req.params.threadId,
        tenantId,
        Boolean(req.body.approved),
      );
      res.json(out);
    } catch (err) {
      const msg = err instanceof Error ? err.message : "";
      res.status(msg === "FORBIDDEN" ? 403 : 404).json({ error: msg });
    }
  });

  return app;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_06_to_09.test.ts (4 tests) 107ms
   ✓ Patterns 06-09 Express & Worker Contracts > 08: handles interrupt() and tenant-checked resume()
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **LangGraph Parity:** Both Python (`langgraph`) and TypeScript (`@langchain/langgraph`) support `interrupt()` and `Command({ resume })` with `thread_id` in `configurable`. However, if your tools call Python-only ML/data libraries, run LangGraph in FastAPI and have Express/Next.js proxy `POST /runs` and `POST /runs/{thread_id}/resume`.
- **Thread ID Namespacing:** In production, store `thread_id` as `{tenant_id}:{client_thread_id}` in the checkpointer `configurable` dict so two tenants can never collide even if they both send `thread_id="default"`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Excessive Agency (`LLM03:2026`)** | Agent deletes/transfers without consent | Gate state-changing tools behind `interrupt()` and require explicit `approved=true` in `POST /runs/{thread_id}/resume` |
| **Cross-tenant thread hijacking** | Tenant B resumes Tenant A's paused run | Bind `tenant_id` into checkpoint metadata and return `403 Forbidden` on mismatch |
| **Double-resume race condition** | Two reviewers click Approve simultaneously | Delete/consume the pending interrupt token atomically inside the checkpointer transaction |
| **Non-idempotent node before `interrupt()`** | Side effects re-run when LangGraph replays node | Keep side-effecting calls in a separate node *after* `interrupt()` returns |

---

## 9. Test Plan & Contract Verification
- **Verified Offline Assertions (`pytest` + `vitest`):**
  - `POST /runs` with `"delete expired invoices"` pauses and returns `status="interrupted"` + `pending_action="sensitive_tool_execution"`.
  - `POST /runs/{thread_id}/resume` with a mismatched `X-Tenant-Id` returns `403 Forbidden`.
  - `POST /runs/{thread_id}/resume` with matching `X-Tenant-Id` and `approved=true` completes and returns `approved_and_executed:...`.
- **External Services:** Live PostgresSaver (`langgraph-checkpoint-postgres`) and OTLP collector are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Tag `agent.run.start` and `agent.run.resume` spans with `gen_ai.agent.name`, `thread.id`, and `tenant.id`. Persist `trace_id` in the checkpoint so resumed turns link back to the original request.
- **Cost Control:** Never cache stateful `POST /runs` responses globally; instead, use checkpointer persistence so interrupted runs do not re-execute earlier LLM planning steps on resume.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why must side-effecting tool calls happen AFTER interrupt() rather than in the same node before interrupt()?</summary>

- **Concise Answer:** When LangGraph resumes from `interrupt()`, it re-executes the interrupted node from the top until `interrupt()` returns the `Command(resume=...)` value. Any side effect placed before `interrupt()` would execute twice.
- **Go Deeper:** Place `interrupt()` in a dedicated `approval_gate` node, or at line 1 of the tool-execution node before any external HTTP/DB mutation.
- **Common Trap:** Logging or charging a payment in the same node right above `interrupt()`.
</details>

<details>
<summary>2. [Advanced] How do you secure POST /runs/{thread_id}/resume against IDOR (Insecure Direct Object Reference) attacks?</summary>

- **Concise Answer:** Never trust `thread_id` alone as a bearer token. Derive `tenant_id` (and optionally `user_id` / `role`) from verified auth headers/JWTs, namespace the checkpointer key as `{tenant_id}:{thread_id}`, and reject mismatches with `403`/`404`.
- **Go Deeper:** For multi-user approvals, also record `required_role` in the interrupt payload and verify the resuming principal holds that role.
- **Common Trap:** Using sequential or predictable `thread_id` values without server-side tenant binding.
</details>

---

## 12. Further Reading
- [LangGraph Track Overview](../../langgraph/README.md)
- [OWASP Top 10 for LLM Applications (`LLM03:2026` Excessive Agency)](https://genai.owasp.org/llm-top-10/)

---

**Navigation:** [Prev: 07-llamaindex-ingestion-pipeline-as-a-service](./07-llamaindex-ingestion-pipeline-as-a-service.md) | [Module Index](./README.md) | [Next: 09-langgraph-long-running-agents-with-queues](./09-langgraph-long-running-agents-with-queues.md)
