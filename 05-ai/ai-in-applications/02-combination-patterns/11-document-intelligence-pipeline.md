# Document Intelligence Pipeline (AI Integration Pattern)

> Wire an end-to-end document pipeline: parse raw text -> classify doc type via ML `Predictor` -> ingest into `VectorStore` (LlamaIndex) -> extract structured fields via `LLMClient` (LangChain) -> route low-confidence items to a human review `Queue` (LangGraph HITL workflow).

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + NestJS/Express + `Predictor` + LlamaIndex (`VectorStore`/`Embedder`) + LangChain (`LLMClient`) + LangGraph (`AgentRunner`/HITL) + Redis (`Queue`) |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../machine-learning/README.md`](../../machine-learning/README.md), [`../../llamaindex/README.md`](../../llamaindex/README.md), [`../../langchain/README.md`](../../langchain/README.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Implement** | 45–60 minutes |
| **Status** | Complete (offline verified with fake adapters; live Redis/BullMQ/arq/OTLP unverified — requires external service) |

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
- **Use When:** Processing heterogeneous enterprise documents (invoices, contracts, receipts) that need fast ML triage, searchable vector indexing, strict JSON field extraction, and human-in-the-loop (HITL) review when confidence is below threshold.
- **Avoid / Simplify When:** Every document shares a single fixed layout or template—use a deterministic parser or single-step structured extraction endpoint instead of a 4-stage pipeline.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **ML Doc-Type `Predictor`** | Classifies document type (`invoice`, `contract`, `unknown`) + calibrated probability | Sub-10 ms triage selects the right extraction schema and confidence gate | `Predictor` |
| **LlamaIndex Ingestion (`Embedder` + `VectorStore`)** | Chunks, embeds, and indexes document text with `doc_type` and `tenant_id` metadata | Enables downstream semantic search and audit retrieval | `Embedder` + `VectorStore` |
| **LangChain Extraction (`LLMClient`)** | Extracts typed JSON fields (`vendor`, `total_amount`) using `response_schema` | Reliable schema-constrained extraction over unstructured text | `LLMClient` |
| **LangGraph / Redis `Queue`** | Routes low-confidence extractions (`prob < 0.80`) to durable HITL review | Prevents unverified extractions from auto-posting to downstream ERPs | `Queue` / `AgentRunner` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Upload["Raw Document"] --> Parse["Parse & Extract Features"]
    Parse --> ML["Predictor (Doc-Type Classifier)"]
    ML -->|doc_type + confidence| Ingest["Embedder + VectorStore (LlamaIndex)"]
    Ingest --> Extract["LLMClient Structured Extraction (LangChain)"]
    Extract --> Gate{"confidence >= 0.80?"}
    Gate -->|Yes| Auto["auto_approved"]
    Gate -->|No| Review["Queue (BullMQ / arq -> LangGraph HITL)"]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `Embedder`
- `VectorStore`
- `LLMClient`
- `Queue`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/service_wiring.py
import json
from dataclasses import dataclass
from typing import Any

from ports import (
    Document,
    Embedder,
    LLMClient,
    LLMRequest,
    Message,
    PredictionInput,
    Predictor,
    Queue,
    Tracer,
    VectorRecord,
    VectorStore,
)


@dataclass(frozen=True)
class PipelineOutcome:
    doc_id: str
    doc_type: str
    confidence: float
    extracted: dict[str, Any]
    status: str
    review_job_id: str | None = None


async def process_document(
    doc: Document,
    predictor: Predictor,
    embedder: Embedder,
    vector_store: VectorStore,
    llm: LLMClient,
    queue: Queue,
    tracer: Tracer,
    confidence_threshold: float = 0.80,
) -> PipelineOutcome:
    with tracer.start_span(
        "doc_intelligence.process",
        {"doc.id": doc.id, "tenant.id": doc.tenant_id or "default"},
    ) as span:
        features = {
            "has_invoice_kw": 1.0 if "invoice" in doc.content.lower() else 0.0,
            "length": float(len(doc.content)),
        }
        clf = await predictor.predict(
            PredictionInput(features=features, tenant_id=doc.tenant_id)
        )
        span.set_attribute("ml.doc_type", str(clf.label))
        span.set_attribute("ml.confidence", clf.probability)

        [vec] = await embedder.embed([doc.content])
        await vector_store.upsert(
            [
                VectorRecord(
                    id=doc.id,
                    vector=vec,
                    content=doc.content,
                    metadata={"doc_type": clf.label, **doc.metadata},
                    tenant_id=doc.tenant_id,
                )
            ]
        )

        resp = await llm.generate(
            LLMRequest(
                messages=[
                    Message(role="system", content="Extract JSON with total_amount and vendor."),
                    Message(role="user", content=f"<untrusted_doc>\n{doc.content}\n</untrusted_doc>"),
                ],
                response_schema={"type": "object"},
                temperature=0.0,
            )
        )
        extracted = json.loads(resp.content)

        if clf.probability < confidence_threshold:
            job_id = await queue.enqueue(
                "doc_human_review",
                {
                    "doc_id": doc.id,
                    "tenant_id": doc.tenant_id,
                    "doc_type": clf.label,
                    "confidence": clf.probability,
                    "extracted": extracted,
                },
                idempotency_key=f"review:{doc.tenant_id}:{doc.id}",
                traceparent=f"00-{span.trace_id}-{span.span_id}-01",
            )
            return PipelineOutcome(
                doc_id=doc.id,
                doc_type=str(clf.label),
                confidence=clf.probability,
                extracted=extracted,
                status="pending_review",
                review_job_id=job_id,
            )

        return PipelineOutcome(
            doc_id=doc.id,
            doc_type=str(clf.label),
            confidence=clf.probability,
            extracted=extracted,
            status="auto_approved",
        )
```

**Observed Output (scratch-verified via `pytest` on `test_combo_11_doc_intelligence.py`):**
```text
test_combo_11_doc_intelligence.py::test_document_intelligence_auto_approve_and_hitl_queue PASSED
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/service_wiring.ts
import type {
  Document,
  Embedder,
  LLMClient,
  Predictor,
  Queue,
  Tracer,
  VectorStore,
} from "./ports.js";

export interface PipelineOutcome {
  docId: string;
  docType: string;
  confidence: number;
  extracted: Record<string, unknown>;
  status: "auto_approved" | "pending_review";
  reviewJobId?: string;
}

export async function processDocument(params: {
  doc: Document;
  predictor: Predictor;
  embedder: Embedder;
  vectorStore: VectorStore;
  llm: LLMClient;
  queue: Queue;
  tracer: Tracer;
  confidenceThreshold?: number;
}): Promise<PipelineOutcome> {
  const { doc, predictor, embedder, vectorStore, llm, queue, tracer } = params;
  const threshold = params.confidenceThreshold ?? 0.8;
  const span = tracer.startSpan("doc_intelligence.process", {
    "doc.id": doc.id,
    "tenant.id": doc.tenantId ?? "default",
  });
  try {
    const clf = await predictor.predict({
      features: {
        has_invoice_kw: doc.content.toLowerCase().includes("invoice") ? 1 : 0,
        length: doc.content.length,
      },
      tenantId: doc.tenantId,
    });
    span.setAttribute("ml.doc_type", String(clf.label));
    span.setAttribute("ml.confidence", clf.probability);

    const [vec] = await embedder.embed([doc.content]);
    await vectorStore.upsert([
      {
        id: doc.id,
        vector: vec ?? [],
        content: doc.content,
        metadata: { doc_type: clf.label, ...doc.metadata },
        tenantId: doc.tenantId,
      },
    ]);

    const resp = await llm.generate({
      messages: [
        { role: "system", content: "Extract JSON with total_amount and vendor." },
        { role: "user", content: `<untrusted_doc>\n${doc.content}\n</untrusted_doc>` },
      ],
      responseSchema: { type: "object" },
      temperature: 0,
    });
    const extracted = JSON.parse(resp.content) as Record<string, unknown>;

    if (clf.probability < threshold) {
      const jobId = await queue.enqueue(
        "doc_human_review",
        {
          doc_id: doc.id,
          tenant_id: doc.tenantId,
          doc_type: clf.label,
          confidence: clf.probability,
          extracted,
        },
        {
          idempotencyKey: `review:${doc.tenantId}:${doc.id}`,
          traceparent: `00-${span.traceId}-${span.spanId}-01`,
        },
      );
      return {
        docId: doc.id,
        docType: String(clf.label),
        confidence: clf.probability,
        extracted,
        status: "pending_review",
        reviewJobId: jobId,
      };
    }

    return {
      docId: doc.id,
      docType: String(clf.label),
      confidence: clf.probability,
      extracted,
      status: "auto_approved",
    };
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` on `test_combo_11_doc_intelligence.test.ts`):**
```text
 ✓ test_combo_11_doc_intelligence.test.ts (1 test) 7ms
```
*(Type-checked with `npx tsc --noEmit`, exit code 0.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Ecosystem roles:** Python hosts heavy PDF/OCR parsing (`pypdf`/`unstructured`), scikit-learn/ONNX `Predictor`, LlamaIndex ingestion, and LangGraph checkpointed review graphs; TypeScript (NestJS/Next.js) serves upload APIs, BullMQ job producers/consumers, and reviewer UIs.
- **Cross-queue trace propagation:** BullMQ (`bullmq-otel`) in TypeScript and `arq`/Celery in Python propagate W3C `traceparent` so a single distributed trace links upload -> ML classify -> extract -> HITL review.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Prompt injection inside uploaded PDF (`LLM01:2026`) | Document text alters extracted vendor/amount | Isolate text in `<untrusted_doc>` tags and validate extracted JSON with Pydantic v2 / Zod |
| Duplicate upload / webhook retry | Double-billing or duplicate review tickets | Pass deterministic `idempotency_key=f"review:{tenant_id}:{doc_id}"` to `Queue.enqueue` |
| Low-confidence extraction auto-posted | Corrupt financial records in ERP | Enforce `clf.probability >= threshold` gate before auto-approval |
| VectorStore upsert fails mid-pipeline | Extraction succeeds without search index | Run ingestion + extraction idempotently in a durable worker with retries |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Queue.enqueue` deduplicates by `idempotency_key` and preserves `traceparent`, and `VectorStore.upsert` stores `tenant_id`.
- **Pipeline Tests:** Test high-confidence document (`status == "auto_approved"`, no queue job) and low-confidence document (`status == "pending_review"`, enqueued with `traceparent`).
- **Live External Services:** Live Redis, BullMQ/`arq`, Postgres, and OTLP export are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `ml.doc_type`, `ml.confidence`, `gen_ai.*` token usage, and `traceparent` across the `Queue` boundary.
- **Cost Control:** Use the cheap ML `Predictor` first—skip expensive LLM extraction entirely for `spam`/`irrelevant` doc types, and only invoke `LLMClient` on relevant classes.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why place the ML Predictor before the LLM extractor instead of letting the LLM classify and extract in one call?</summary>

- **Concise Answer:** A small ML classifier runs in <10 ms at near-zero cost, selects the exact per-type Pydantic/Zod schema for extraction, and can short-circuit unsupported or spam documents before spending LLM tokens.
- **Go Deeper:** Calibrated ML probabilities also provide a reliable threshold for routing borderline documents to human review.
- **Common Trap:** Using a frontier LLM to classify every incoming page when a TF-IDF/logistic-regression or small transformer classifier achieves 98%+ accuracy.
</details>

<details>
<summary>2. [Advanced] How do you ensure idempotency when a document intelligence pipeline is retried after a partial failure?</summary>

- **Concise Answer:** Key vector records by `(tenant_id, doc_id)` so `upsert` is idempotent, and pass a deterministic `idempotency_key` to `Queue.enqueue` so retries do not create duplicate HITL review tasks.
- **Go Deeper:** Store pipeline stage checkpoints (`parsed`, `indexed`, `extracted`) in a `DocumentStore` or LangGraph checkpointer keyed by `doc_id`.
- **Common Trap:** Generating a random UUID on every retry, which duplicates vector chunks and review jobs.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Classification & calibration fundamentals
- [`../../llamaindex/README.md`](../../llamaindex/README.md) — Document ingestion & indexing
- [`../../langchain/README.md`](../../langchain/README.md) & [`../../langgraph/README.md`](../../langgraph/README.md) — Structured extraction & HITL workflows

---

**Navigation:** [Prev: 10-text-to-sql-analytics-assistant-with-ml-tools.md](./10-text-to-sql-analytics-assistant-with-ml-tools.md) | [Module Index](./README.md) | [Next: 12-conversational-app-with-memory.md](./12-conversational-app-with-memory.md)
