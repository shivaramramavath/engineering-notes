# Anomaly Triage Agent (End-to-End Architecture Blueprint)

> Real-time telemetry anomaly detection, runbook-grounded root-cause triage, and human-in-the-loop (HITL) remediation with deterministic ML gating and idempotent queue execution.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + Express/NestJS + `ml_toolkit` (IsolationForest) + LlamaIndex + LangGraph + Redis (`arq`/BullMQ) + Postgres + OTel |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`02-combination-patterns/07-anomaly-detection-plus-llm-triage-agent-with-approval.md`](../02-combination-patterns/07-anomaly-detection-plus-llm-triage-agent-with-approval.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline-verified with fakes; live Redis/Postgres/OTLP unverified (requires external service)) |

---

## Table of Contents
1. [Requirements & Constraints](#1-requirements--constraints)
2. [Component-Choice Table (with Reasons)](#2-component-choice-table-with-reasons)
3. [Architecture Diagram](#3-architecture-diagram)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [End-to-End Data Flow](#5-end-to-end-data-flow)
6. [Wiring Code — Python (FastAPI)](#6-wiring-code--python-fastapi)
7. [Wiring Code — TypeScript (Express / NestJS / Next.js)](#7-wiring-code--typescript-express--nestjs--nextjs)
8. [Failure Modes & Fallbacks](#8-failure-modes--fallbacks)
9. [Evaluation Plan](#9-evaluation-plan)
10. [Cost & Latency Budget](#10-cost--latency-budget)
11. [Security & Multi-Tenancy Notes](#11-security--multi-tenancy-notes)
12. [What to Build First (Phased Rollout)](#12-what-to-build-first-phased-rollout)
13. [Further Reading](#13-further-reading)

---

## 1. Requirements & Constraints
- **Functional:**
  - Score incoming service telemetry events (`error_rate`, `latency_ms`, saturation) in real time.
  - Suppress normal events (`anomaly_score < 0.7`) without invoking an LLM.
  - For anomalous events, retrieve tenant-scoped runbooks/postmortems and propose a bounded remediation action.
  - Pause in `awaiting_approval` until an on-call operator explicitly approves or rejects; execute approved actions asynchronously via an idempotent job queue.
- **Non-Functional (SLAs):**
  - ML scoring gate: `< 15 ms` p95.
  - End-to-end triage proposal (on anomaly): `< 2.5 s` p95.
  - Zero unapproved state-changing actions (`LLM03:2026` Excessive Agency mitigation).
  - Deduplicate repeated alert storms via Redis `Cache` and `idempotency_key`.

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Web API** | FastAPI (Python) + Express/NestJS (TS) | Native Pydantic v2 / Zod boundary validation and async I/O | Django/Flask: slower async SSE/streaming ergonomics |
| **ML / Scoring** | `ml_toolkit` / `scikit-learn` (`Predictor` port) | Deterministic sub-15 ms anomaly scoring gates 95%+ of normal traffic | LLM-as-anomaly-detector: too slow, expensive, and non-deterministic |
| **Retrieval** | LlamaIndex (`Retriever` port) | Clean tenant-filtered hybrid retrieval over runbooks and past incidents | Raw SQL `LIKE`: misses semantic synonyms across incident descriptions |
| **Orchestration** | LangGraph (`AgentRunner` / `interrupt()`) | First-class durable checkpointing and HITL approval pause/resume | Ad-hoc `while` loop: fragile state recovery across restarts |
| **Cache / Queue** | Redis (`Cache`, `arq` / BullMQ) | Sub-millisecond alert deduplication + reliable async remediation workers | In-process `asyncio.create_task`: loses approved jobs on pod restart |
| **Audit / State** | Postgres | ACID audit trail of `incident_id`, `proposed_action`, and `approved_by` | Redis-only state: volatile under eviction for compliance records |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    Ingest[Telemetry Webhook] --> API[FastAPI / Express API]
    API --> Cache[(Redis Cache: Dedup)]
    API --> ML[Predictor Port: Anomaly Gate]
    ML -->|score < 0.7| Normal[Return normal]
    ML -->|score >= 0.7| Ret[Retriever Port: Runbooks]
    Ret --> LLM[LLMClient Port: Propose Action]
    LLM --> Store[(Postgres: awaiting_approval)]
    Operator[On-Call Approval] --> API
    API --> Queue[(Redis Queue: arq / BullMQ)]
    Queue --> Worker[Remediation Worker]
    API -.-> OTel[Tracer Port: gen_ai.*]
```

---

## 4. Interfaces Used (Ports)
Defined in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `Predictor`: Scores telemetry features (`PredictionInput` -> `PredictionOutput`).
- `Retriever`: Fetches tenant-scoped runbook snippets (`ScoredDocument[]`).
- `LLMClient`: Synthesizes a bounded remediation proposal from retrieved runbooks.
- `Cache`: Deduplicates repeated `event_id` triage calls per tenant.
- `Queue`: Enqueues approved remediation jobs with `idempotency_key` and `traceparent`.
- `Tracer`: Emits `anomaly.triage` spans with `ml.anomaly_score` and `gen_ai.usage.*`.

---

## 5. End-to-End Data Flow
1. Telemetry event arrives at `POST /v1/triage` with `X-Tenant-Id`.
2. Service checks Redis `Cache` (`v1:{tenant_id}:triage:{event_id}`). On hit, returns cached state.
3. `Predictor.predict` scores normalized `error_rate` and `latency_ms`. If `< 0.7`, caches and returns `normal`.
4. If `>= 0.7`, `Retriever.retrieve` fetches top-k tenant runbooks; `LLMClient.generate` proposes one action citing runbook IDs inside `<untrusted_runbooks>` tags.
5. State is persisted as `awaiting_approval` (never auto-executed).
6. Operator calls `POST /v1/triage/approve`; if `approved=True`, `Queue.enqueue` dispatches the remediation job with `idempotency_key="{tenant_id}:{incident_id}"`.

---

## 6. Wiring Code — Python (FastAPI)
> Full port/fake definitions live in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md).

```python
import json, os
from fastapi import FastAPI, Header, HTTPException
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Queue, Retriever, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-triage-llm")

class TelemetryEvent(BaseModel):
    event_id: str
    service: str
    error_rate: float = Field(ge=0.0, le=1.0)
    latency_ms: float = Field(ge=0.0)

class ApprovalRequest(BaseModel):
    incident_id: str
    approved: bool
    operator: str

def build_triage_app(
    predictor: Predictor, retriever: Retriever, llm: LLMClient,
    cache: Cache, queue: Queue, tracer: Tracer,
) -> FastAPI:
    app = FastAPI(title="Anomaly Triage Agent")
    incidents: dict[str, dict[str, object]] = {}

    @app.post("/v1/triage")
    async def triage_event(payload: TelemetryEvent, x_tenant_id: str = Header(..., alias="X-Tenant-Id")):
        with tracer.start_span("anomaly.triage", {"tenant.id": x_tenant_id}) as span:
            key = f"v1:{x_tenant_id}:triage:{payload.event_id}"
            if (cached := await cache.get(key)) is not None:
                return json.loads(cached)

            pred = await predictor.predict(PredictionInput(
                features={"score_a": payload.error_rate * 2.0, "score_b": min(1.0, payload.latency_ms / 1000.0)}
            ))
            score = round(pred.probability, 4)
            span.set_attribute("ml.anomaly_score", score)
            if score < 0.7:
                res = {"incident_id": payload.event_id, "status": "normal", "anomaly_score": score}
                await cache.set(key, json.dumps(res), ttl_seconds=60)
                return res

            docs = await retriever.retrieve(f"{payload.service} high error_rate", top_k=2, tenant_id=x_tenant_id)
            ctx = "\n".join(f"- [{d.document.id}] {d.document.content}" for d in docs)
            llm_resp = await llm.generate(LLMRequest(
                model=MODEL_NAME,
                messages=[
                    Message(role="system", content="Propose one safe remediation action citing runbook IDs."),
                    Message(role="user", content=f"Service={payload.service}\n<untrusted_runbooks>\n{ctx}\n</untrusted_runbooks>"),
                ],
                temperature=0.0,
            ))
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)

            state = {
                "incident_id": payload.event_id, "status": "awaiting_approval",
                "anomaly_score": score, "proposed_action": llm_resp.content,
                "runbook_refs": [d.document.id for d in docs],
            }
            incidents[payload.event_id] = state
            await cache.set(key, json.dumps(state), ttl_seconds=300)
            return state

    @app.post("/v1/triage/approve")
    async def approve_action(body: ApprovalRequest, x_tenant_id: str = Header(..., alias="X-Tenant-Id")):
        if (state := incidents.get(body.incident_id)) is None:
            raise HTTPException(status_code=404, detail="Incident not found")
        if not body.approved:
            return {"incident_id": body.incident_id, "status": "rejected"}
        job_id = await queue.enqueue(
            "remediation",
            {"tenant_id": x_tenant_id, "incident_id": body.incident_id, "action": state["proposed_action"], "approved_by": body.operator},
            idempotency_key=f"{x_tenant_id}:{body.incident_id}",
        )
        return {"incident_id": body.incident_id, "status": "queued", "job_id": job_id}

    return app
```

**Observed Output (scratch-verified via `TestClient` + fakes):**
```text
triage_status: awaiting_approval score: 0.9714
approve_status: queued job_id: job-1
```

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)
> In TypeScript backends, `Predictor` calls a Python ML service over HTTP/gRPC or `onnxruntime-node` ([`04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md`](../04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md)). In NestJS, wrap the same `deps` in an `@Injectable()` service; in Next.js, call it from a Route Handler.

```typescript
import express from "express";
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Queue, Retriever, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-triage-llm";
const TelemetrySchema = z.object({
  eventId: z.string().min(1), service: z.string().min(1),
  errorRate: z.number().min(0).max(1), latencyMs: z.number().min(0),
});
const ApprovalSchema = z.object({
  incidentId: z.string().min(1), approved: z.boolean(), operator: z.string().min(1),
});

export function buildTriageRouter(deps: {
  predictor: Predictor; retriever: Retriever; llm: LLMClient;
  cache: Cache; queue: Queue; tracer: Tracer;
}): express.Express {
  const app = express();
  app.use(express.json());
  const incidents = new Map<string, { proposedAction: string }>();

  app.post("/v1/triage", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "Missing X-Tenant-Id" });
    const parsed = TelemetrySchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() });

    const { eventId, service, errorRate, latencyMs } = parsed.data;
    const span = deps.tracer.startSpan("anomaly.triage", { "tenant.id": tenantId, service });
    try {
      const key = `v1:${tenantId}:triage:${eventId}`;
      const cached = await deps.cache.get(key);
      if (cached !== null) return res.json(JSON.parse(cached));

      const pred = await deps.predictor.predict({
        features: { score_a: errorRate * 2.0, score_b: Math.min(1.0, latencyMs / 1000.0) },
      });
      const anomalyScore = Math.round(pred.probability * 1e4) / 1e4;
      if (anomalyScore < 0.7) {
        const normal = { incidentId: eventId, status: "normal", anomalyScore };
        await deps.cache.set(key, JSON.stringify(normal), 60);
        return res.json(normal);
      }

      const docs = await deps.retriever.retrieve(`${service} high error_rate`, 2, tenantId);
      const ctx = docs.map((d) => `- [${d.document.id}] ${d.document.content}`).join("\n");
      const llmResp = await deps.llm.generate({
        model: MODEL_NAME,
        messages: [
          { role: "system", content: "Propose one safe remediation action citing runbook IDs." },
          { role: "user", content: `Service=${service}\n<untrusted_runbooks>\n${ctx}\n</untrusted_runbooks>` },
        ],
        temperature: 0,
      });
      const state = {
        incidentId: eventId, status: "awaiting_approval", anomalyScore,
        proposedAction: llmResp.content, runbookRefs: docs.map((d) => d.document.id),
      };
      incidents.set(eventId, { proposedAction: llmResp.content });
      await deps.cache.set(key, JSON.stringify(state), 300);
      return res.json(state);
    } finally {
      span.end();
    }
  });

  app.post("/v1/triage/approve", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) return res.status(400).json({ error: "Missing X-Tenant-Id" });
    const parsed = ApprovalSchema.safeParse(req.body);
    if (!parsed.success) return res.status(400).json({ error: parsed.error.flatten() });
    const state = incidents.get(parsed.data.incidentId);
    if (!state) return res.status(404).json({ error: "Incident not found" });
    if (!parsed.data.approved) return res.json({ incidentId: parsed.data.incidentId, status: "rejected" });

    const jobId = await deps.queue.enqueue(
      "remediation",
      { tenantId, incidentId: parsed.data.incidentId, action: state.proposedAction, approvedBy: parsed.data.operator },
      { idempotencyKey: `${tenantId}:${parsed.data.incidentId}` },
    );
    return res.json({ incidentId: parsed.data.incidentId, status: "queued", jobId });
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ blueprint_04_anomaly_triage.test.ts (1 test) 75ms
EXIT:0
TSC:0
```

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **Alert storm (10k duplicate events)** | Queue & LLM quota exhaustion | Redis `Cache` dedup key `v1:{tenant_id}:triage:{event_id}` + `Queue` `idempotency_key` |
| **LLM provider timeout / 5xx** | Missing remediation text | Return `awaiting_approval` with raw `runbook_refs` and deterministic fallback template |
| **Prompt injection in runbook/log** | Unsafe remediation command (`LLM01:2026`) | Wrap retrieved text in `<untrusted_runbooks>`, restrict actions to an allowlisted enum, require HITL |
| **Double-click on `/approve`** | Duplicate restart/rollback job | `Queue` deduplicates by `idempotency_key="{tenant_id}:{incident_id}"` |

---

## 9. Evaluation Plan
- **Offline Golden Dataset:** 50 labeled telemetry incidents (normal, transient spike, true outage) verifying ML precision/recall (`>= 0.90`) and runbook citation accuracy (`100%` grounded IDs).
- **Contract Tests:** Run `pytest` / `vitest` against `FakePredictor`, `FakeRetriever`, `FakeLLMClient`, `InMemoryQueue` in CI.
- **Online Shadow & Monitoring:** Log operator approval vs rejection rate; alert if rejection rate exceeds `15%` (indicates stale runbooks or drift).

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

| Stage | Target p95 Latency | Token / Compute Budget | Cache / Gate |
| :--- | :--- | :--- | :--- |
| **ML Anomaly Gate** | `< 15 ms` | CPU-only (`scikit-learn` / ONNX) | Filters ~95% of normal traffic |
| **Runbook Retrieval** | `< 80 ms` | Top-k = 2–4 chunks | Tenant-scoped vector filter |
| **LLM Triage Proposal** | `< 1.8 s` | `<= 1,200` input / `<= 250` output tokens | Redis dedup TTL `300 s` |
| **Approval + Enqueue** | `< 50 ms` | Async worker execution | Idempotent `arq` / BullMQ job |

---

## 11. Security & Multi-Tenancy Notes
- **OWASP `LLM03:2026` (Excessive Agency):** The agent **never** holds direct infrastructure credentials; it only writes a proposal. The remediation worker executes allowlisted actions only after a signed `approved=True` record.
- **OWASP `LLM01:2026` (Prompt Injection):** Telemetry logs and runbooks are untrusted inputs delimited in `<untrusted_runbooks>`.
- **Tenant Isolation:** `tenant_id` is extracted from authenticated headers/JWT, passed to `Retriever.retrieve(..., tenant_id=...)`, and prefixed on every Redis key.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** Wire `FastAPI` / `Express` endpoints with `FakePredictor`, `FakeRetriever`, `FakeLLMClient`, and `InMemoryQueue` + CI contract tests.
2. **Week 2 (Core Intelligence):** Swap in `SklearnPredictor` (IsolationForest), pgvector/LlamaIndex runbook index, and Postgres incident table; run offline golden eval.
3. **Week 3 (Production Hardening):** Enable Redis `Cache` + `arq`/BullMQ workers (unverified here; requires external Redis), OTel `gen_ai.*` spans, and PagerDuty/Slack HITL webhook.

---

## 13. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Classical ML anomaly detection (`IsolationForest`)
- [`../../langgraph/README.md`](../../langgraph/README.md) — Durable HITL `interrupt()` workflows
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — Runbook indexing & retrieval
- [`../03-integration-concerns/01-queue-architecture-with-redis.md`](../03-integration-concerns/01-queue-architecture-with-redis.md) — Redis `arq` / BullMQ idempotency & `traceparent`

---

**Navigation:** [Prev: Analytics and Forecasting Assistant](./03-analytics-and-forecasting-assistant.md) | [Module Index](./README.md) | [Next: Recommendation Assistant](./05-recommendation-assistant.md)
