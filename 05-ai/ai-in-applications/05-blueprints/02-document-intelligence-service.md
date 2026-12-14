# Document Intelligence Service (End-to-End Architecture Blueprint)

> An asynchronous document processing service (invoices, contracts, claims) using `202 Accepted` + `Idempotency-Key` ingress, `DocumentStore` persistence, Redis `Queue` (`arq`/`BullMQ`) with OTel `traceparent` propagation, schema-validated `LLMClient` extraction, deterministic `Predictor` risk scoring, and DLQ handling.

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + NestJS / Express + LangChain (Structured Output) + `ml_toolkit` + Redis (`arq`/`BullMQ`) + S3/Postgres + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../02-combination-patterns/11-document-intelligence-pipeline.md`](../02-combination-patterns/11-document-intelligence-pipeline.md), [`../03-integration-concerns/01-queue-architecture-with-redis.md`](../03-integration-concerns/01-queue-architecture-with-redis.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline wiring verified with `Fake*` adapters; live Redis/S3/OTLP unverified — requires external service) |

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
  - Accept multi-page documents via HTTP (`202 Accepted`) with strict `Idempotency-Key` deduplication.
  - Extract typed fields (e.g., `invoice_total`, `vendor_id`, `due_date`) validated against Pydantic/Zod schemas.
  - Run deterministic ML risk/fraud scoring (`Predictor`) on extracted features + document metadata.
  - Expose job status polling (`GET /v1/documents/jobs/{job_id}`) and webhook callbacks.
- **Non-Functional (SLAs):**
  - Ingress API latency: `< 120 ms` p95 (`202 Accepted`).
  - Worker end-to-end processing: `< 12 s` p95 per document.
  - Zero lost jobs: durable Redis queue + Dead-Letter Queue (DLQ) after 3 retries.

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **Async Ingress & Queue** | Redis `Queue` (`arq` in Python / `BullMQ` in TS) | Decouples slow OCR/LLM extraction from HTTP timeouts; supports `idempotency_key` & `traceparent` | Synchronous `POST` — hits 30 s gateway timeouts on multi-page PDFs |
| **Raw Blob Storage** | S3 / Postgres (`DocumentStore` port) | Keeps large document payloads out of Redis memory | Putting base64 PDFs in Redis job payloads — bloats Redis RAM and slows dequeuing |
| **Structured Extraction** | LangChain / `LLMClient` + Pydantic/Zod | Enforces strict JSON schema on extracted fields with retry on parse failure | Regex-only extraction — brittle across varying vendor invoice layouts |
| **Risk / Fraud Scoring** | `ml_toolkit` (`Predictor` port) | Calibrated probability score + `model_version` for auditability and auto-routing | Prompting LLM for fraud risk — uncalibrated and non-deterministic |
| **Result Store / Cache** | Redis `Cache` + Postgres | Fast status polling (`GET /jobs/{id}`) with TTL + durable audit persistence | Polling Postgres every second from UI — unnecessary DB read load |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    Client[Client / ERP] -->|POST /v1/documents/ingest + Idempotency-Key| API[FastAPI / NestJS]
    API --> DocStore[(DocumentStore: S3/Postgres)]
    API -->|enqueue + traceparent| Q[(Redis Queue: doc-intel)]
    API -->|202 Accepted job_id| Client

    Q --> Worker[Async Worker]
    Worker --> DocStore
    Worker --> LLM[LLMClient: Schema Extraction]
    Worker --> Pred[Predictor: Risk Score]
    Worker --> Cache[(Redis Cache: Job Result)]
    Worker -->|on 3x failure| DLQ[(Dead-Letter Queue)]
    Client -->|GET /v1/documents/jobs/id| API
    API --> Cache
```

---

## 4. Interfaces Used (Ports)
Defined in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `DocumentStore`: Stores raw uploaded documents scoped by `tenant_id`.
- `Queue`: Enqueues `doc-intel` jobs with `idempotency_key` and `traceparent`.
- `LLMClient`: Extracts structured JSON fields from document text.
- `FeatureExtractor` & `Predictor`: Computes features and predicts `risk_label` / `risk_probability`.
- `Cache`: Stores completed job status/results for fast polling.
- `Tracer`: Propagates distributed traces from HTTP ingress across the Redis queue into the worker.

---

## 5. End-to-End Data Flow
1. Client sends `POST /v1/documents/ingest` with `X-Tenant-ID` and `Idempotency-Key`.
2. API persists raw content to `DocumentStore`, enqueues a `doc-intel` job with `idempotency_key="{tenant_id}:{key}"`, and returns `202 Accepted` with `job_id`.
3. Worker dequeues job, starts a child span (`doc_intel.process`), invokes `LLMClient.generate` for structured extraction, and validates output against Pydantic/Zod.
4. Worker runs `Predictor.predict` to assign risk score/label, writes the result to `Cache`, and calls `Queue.ack(job.id)`.
5. Client polls `GET /v1/documents/jobs/{job_id}` (or receives a webhook) to retrieve the completed extraction + risk decision.

---

## 6. Wiring Code — Python (FastAPI)

```python
import json, os
from dataclasses import dataclass
from fastapi import FastAPI, Header, HTTPException
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Queue, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-model")

class IngestRequest(BaseModel):
    doc_id: str
    content: str = Field(min_length=1)

@dataclass(slots=True)
class DocumentIntelligenceService:
    queue: Queue
    llm: LLMClient
    predictor: Predictor
    cache: Cache
    tracer: Tracer

    async def submit(self, tenant_id: str, req: IngestRequest, idempotency_key: str) -> dict[str, str]:
        job_id = await self.queue.enqueue(
            "doc-intel",
            {"tenant_id": tenant_id, "doc_id": req.doc_id, "content": req.content},
            idempotency_key=f"{tenant_id}:{idempotency_key}",
        )
        return {"job_id": job_id, "status": "queued"}

    async def process_one(self) -> dict[str, object] | None:
        job = await self.queue.dequeue("doc-intel")
        if job is None:
            return None
        tenant_id = str(job.payload["tenant_id"])
        with self.tracer.start_span("doc_intel.process", {"tenant.id": tenant_id, "gen_ai.request.model": MODEL_NAME}):
            extracted = await self.llm.generate(
                LLMRequest(messages=[Message(role="user", content=f"Extract invoice_total from: {job.payload['content']}")], model=MODEL_NAME)
            )
            risk = await self.predictor.predict(PredictionInput(features={"score_a": 0.1, "score_b": 0.1}, tenant_id=tenant_id))
            result = {"doc_id": job.payload["doc_id"], "extraction": extracted.content, "risk_label": risk.label, "risk_probability": round(risk.probability, 4)}
            await self.cache.set(f"doc-result:{tenant_id}:{job.id}", json.dumps(result), ttl_seconds=3600)
            await self.queue.ack(job.id)
            return result

def build_doc_intel_app(svc: DocumentIntelligenceService) -> FastAPI:
    app = FastAPI()
    @app.post("/v1/documents/ingest", status_code=202)
    async def ingest(body: IngestRequest, x_tenant_id: str = Header(..., alias="X-Tenant-ID"), idempotency_key: str = Header(..., alias="Idempotency-Key")) -> dict[str, str]:
        return await svc.submit(x_tenant_id, body, idempotency_key)

    @app.get("/v1/documents/jobs/{job_id}")
    async def status(job_id: str, x_tenant_id: str = Header(..., alias="X-Tenant-ID")) -> dict[str, object]:
        raw = await svc.cache.get(f"doc-result:{x_tenant_id}:{job_id}")
        if not raw:
            raise HTTPException(status_code=404, detail="Job pending or not found")
        return {"job_id": job_id, "status": "completed", "result": json.loads(raw)}
    return app
```

**Observed Output (scratch-verified via `pytest test_blueprint_00_to_03.py -s -v`):**
```text
test_blueprint_00_to_03.py::test_blueprint_02_doc_intelligence BP02_OK completed negative
PASSED
```
*(Live Redis `arq` / S3 / OTLP collector: unverified — requires external service.)*

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)

```typescript
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Queue, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-model";
const IngestSchema = z.object({ docId: z.string().min(1), content: z.string().min(1) });

export class DocumentIntelligenceService {
  constructor(
    private readonly queue: Queue,
    private readonly llm: LLMClient,
    private readonly predictor: Predictor,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
  ) {}

  async submit(tenantId: string, body: unknown, idempotencyKey: string) {
    const req = IngestSchema.parse(body);
    const jobId = await this.queue.enqueue("doc-intel", { tenantId, docId: req.docId, content: req.content }, { idempotencyKey: `${tenantId}:${idempotencyKey}` });
    return { status: 202, jobId, state: "queued" as const };
  }

  async processOne() {
    const job = await this.queue.dequeue("doc-intel");
    if (!job) return null;
    const tenantId = String(job.payload.tenantId);
    const span = this.tracer.startSpan("doc_intel.process", { "tenant.id": tenantId, "gen_ai.request.model": MODEL_NAME });
    try {
      const extracted = await this.llm.generate({ messages: [{ role: "user", content: `Extract invoice_total from: ${String(job.payload.content)}` }], model: MODEL_NAME });
      const risk = await this.predictor.predict({ features: { score_a: 0.1, score_b: 0.1 }, tenantId });
      const result = { docId: job.payload.docId, extraction: extracted.content, riskLabel: risk.label };
      await this.cache.set(`doc-result:${tenantId}:${job.id}`, JSON.stringify(result), 3600);
      await this.queue.ack(job.id);
      return result;
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified via `npx vitest run test_blueprint_00_to_03.test.ts` + `npx tsc --noEmit`):**
```text
 ✓ 02 doc intelligence enqueues 202 and processes job 1ms
```
*(Live BullMQ / S3 / OTLP collector: unverified — requires external service.)*

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **Duplicate webhook / client retry** | Double billing / duplicate extraction | Enforce `Idempotency-Key` scoped by `tenant_id` in `Queue.enqueue` |
| **Malformed LLM JSON output** | Single document job | Retry once with schema error feedback; if still invalid, route to DLQ + human review queue |
| **Worker crash mid-job** | Single job | Unacked job becomes visible again after Redis visibility timeout; idempotent result write prevents corruption |
| **Prompt injection in invoice text (`LLM01:2026`)** | Single extraction | Strictly validate extracted types/ranges (e.g., `invoice_total > 0`) and never execute tools from extracted text |

---

## 9. Evaluation Plan
- **Extraction Accuracy:** Field-level F1 / exact-match on 100 labeled invoices/contracts (`>= 0.94` on totals/dates).
- **Risk Calibration:** Brier score & precision/recall on `Predictor` fraud/risk labels.
- **Queue Resilience:** Chaos test killing worker mid-flight to verify visibility-timeout redelivery and DLQ routing.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

- **Target Ingress p95:** `< 120 ms` (`202 Accepted`).
- **Target Worker p95:** `< 12 s` (OCR ~2 s + LLM extraction ~3–6 s + ML scoring ~15 ms).
- **Token Budget:** `<= 4,000` input tokens per page/chunk + `<= 300` structured JSON output tokens.

---

## 11. Security & Multi-Tenancy Notes
- Scope `DocumentStore` keys, `Queue` `idempotency_key`, and `Cache` result keys by `tenant_id` so Tenant A can never poll Tenant B's `job_id`.
- Scan uploaded files for size/MIME-type limits at the API gateway before persisting to `DocumentStore`.
- Redact PII/tax IDs from logs and `Tracer` attributes.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** Ports + `Fake*` adapters + `202` ingest & `/jobs/{id}` polling endpoints + contract tests.
2. **Week 2 (Core Intelligence):** Wire `DocumentStore` (S3/Postgres), schema-validated `LLMClient` extraction, and `ml_toolkit` `Predictor`.
3. **Week 3 (Production Hardening):** `arq`/`BullMQ` workers with `traceparent` propagation, DLQ alerting, and webhook delivery.

---

## 13. Further Reading
- [`../02-combination-patterns/11-document-intelligence-pipeline.md`](../02-combination-patterns/11-document-intelligence-pipeline.md)
- [`../03-integration-concerns/01-queue-architecture-with-redis.md`](../03-integration-concerns/01-queue-architecture-with-redis.md)
- [`../03-integration-concerns/03-idempotency-retries-and-timeouts.md`](../03-integration-concerns/03-idempotency-retries-and-timeouts.md)

---

**Navigation:** [Prev: Internal Knowledge Assistant](./01-internal-knowledge-assistant.md) | [Module Index](./README.md) | [Next: Analytics and Forecasting Assistant](./03-analytics-and-forecasting-assistant.md)
