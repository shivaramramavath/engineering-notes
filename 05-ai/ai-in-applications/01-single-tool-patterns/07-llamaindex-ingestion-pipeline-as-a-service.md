# LlamaIndex Ingestion Pipeline-as-a-Service (AI Integration Pattern)

> Decouple document uploads from chunking, deduplication, embedding, and vector upsert using `202 Accepted`, a `Queue` port, and `doc_id` + SHA-256 content-hash idempotency across `DocumentStore` and `VectorStore`.

| Metadata | Value |
| :--- | :--- |
| **Category** | Single-Tool Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express + LlamaIndex (`IngestionPipeline`) + Redis (`Queue`) + `DocumentStore` + `VectorStore` |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../llamaindex/README.md`](../../llamaindex/README.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (offline HTTP + worker verified; live Redis/OTLP unverified) |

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
- **Use When:** Documents arrive via user uploads, webhooks, or batch syncs; embedding APIs are too slow or rate-limited for synchronous HTTP; and re-uploads of unchanged files must not re-bill embedding tokens or leave orphan chunks.
- **Avoid / Simplify When:** You only index a static seed dataset once at build time — a one-off CLI script calling `Embedder` + `VectorStore` is simpler than a queued ingestion service.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **LlamaIndex** | Chunking & pipeline transformations | Built-in `SentenceSplitter`, metadata extractors, and docstore deduplication (see [`../../llamaindex/README.md`](../../llamaindex/README.md)) | `Embedder`, `VectorStore`, `DocumentStore` |
| **Redis Queue (`arq` / BullMQ)** | Async job buffer & idempotency | Absorbs upload bursts, retries 429s, and deduplicates jobs via `idempotency_key` | `Queue` |
| **DocumentStore** | Canonical source & `content_hash` registry | Tracks `(tenant_id, doc_id) -> content_hash, chunk_count` to skip no-ops and clean stale chunks | `DocumentStore` |
| **VectorStore** | Chunk vector index | Stores deterministic `f"{doc_id}::chunk-{i}"` records for retrieval | `VectorStore` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /documents (X-Tenant-Id)"| API[Upload API]
    API -->|"1. sha256(content) + DocumentStore.get"| DocStore[DocumentStore Port]
    API -->|"2a. Hash match: 202 deduplicated=true"| Client
    API -->|"2b. New/changed: enqueue(idempotency_key)"| Queue[Queue Port]
    Queue --> Worker[Ingestion Worker]
    Worker -->|"3. Delete stale chunks if updated"| VectorStore[VectorStore Port]
    Worker -->|"4. Chunk + Embedder.embed"| Embedder[Embedder Port]
    Worker -->|"5. Upsert chunks + put Document"| DocStore
    Worker --> VectorStore
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Queue`
- `DocumentStore`
- `Embedder`
- `VectorStore`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_07_ingestion.py
import hashlib
from typing import Any

from fastapi import FastAPI, Header, status
from pydantic import BaseModel, Field

from ports import Document, DocumentStore, Embedder, Queue, Tracer, VectorRecord, VectorStore


class UploadRequest(BaseModel):
    doc_id: str = Field(min_length=1)
    content: str = Field(min_length=1)
    chunk_size: int = Field(default=80, ge=20, le=2000)
    chunk_overlap: int = Field(default=16, ge=0, le=200)
    metadata: dict[str, Any] = Field(default_factory=dict)


class UploadResponse(BaseModel):
    doc_id: str
    content_hash: str
    job_id: str | None
    deduplicated: bool


def deterministic_chunks(text: str, chunk_size: int, overlap: int) -> list[str]:
    if overlap >= chunk_size:
        raise ValueError("chunk_overlap must be smaller than chunk_size")
    step = chunk_size - overlap
    chunks: list[str] = []
    for start in range(0, len(text), step):
        piece = text[start : start + chunk_size]
        if piece:
            chunks.append(piece)
        if start + chunk_size >= len(text):
            break
    return chunks


async def run_ingestion_worker_once(
    queue: Queue,
    doc_store: DocumentStore,
    embedder: Embedder,
    vector_store: VectorStore,
    tracer: Tracer,
) -> int:
    job = await queue.dequeue("doc_ingestion")
    if job is None:
        return 0

    p = job.payload
    doc_id, tenant_id = str(p["doc_id"]), str(p["tenant_id"])
    content, content_hash = str(p["content"]), str(p["content_hash"])

    with tracer.start_span("ingestion.worker", {"job.id": job.id, "doc.id": doc_id}) as span:
        existing = await doc_store.get(doc_id, tenant_id=tenant_id)
        if existing and existing.metadata.get("content_hash") == content_hash:
            await queue.ack(job.id)
            span.set_attribute("ingestion.deduplicated", True)
            return 0

        if existing:
            old_count = int(existing.metadata.get("chunk_count", 0))
            if old_count > 0:
                await vector_store.delete(
                    [f"{doc_id}::chunk-{i}" for i in range(old_count)], tenant_id=tenant_id
                )

        chunks = deterministic_chunks(content, int(p["chunk_size"]), int(p["chunk_overlap"]))
        vectors = await embedder.embed(chunks)
        records = [
            VectorRecord(
                id=f"{doc_id}::chunk-{idx}",
                vector=vec,
                content=chunk,
                metadata={**dict(p.get("metadata", {})), "doc_id": doc_id, "content_hash": content_hash},
                tenant_id=tenant_id,
            )
            for idx, (chunk, vec) in enumerate(zip(chunks, vectors, strict=True))
        ]
        await vector_store.upsert(records)
        await doc_store.put([
            Document(
                id=doc_id,
                content=content,
                metadata={"content_hash": content_hash, "chunk_count": len(chunks)},
                tenant_id=tenant_id,
            )
        ])
        await queue.ack(job.id)
        span.set_attribute("ingestion.chunks_upserted", len(records))
        return len(records)


def create_ingestion_app(queue: Queue, doc_store: DocumentStore, tracer: Tracer) -> FastAPI:
    app = FastAPI(title="Ingestion Pipeline Service")

    @app.post("/documents", status_code=status.HTTP_202_ACCEPTED, response_model=UploadResponse)
    async def upload_document(
        body: UploadRequest, x_tenant_id: str = Header(..., alias="X-Tenant-Id")
    ) -> UploadResponse:
        content_hash = hashlib.sha256(body.content.encode("utf-8")).hexdigest()
        with tracer.start_span("ingestion.enqueue", {"doc.id": body.doc_id}) as span:
            existing = await doc_store.get(body.doc_id, tenant_id=x_tenant_id)
            if existing and existing.metadata.get("content_hash") == content_hash:
                return UploadResponse(
                    doc_id=body.doc_id, content_hash=content_hash, job_id=None, deduplicated=True
                )
            job_id = await queue.enqueue(
                "doc_ingestion",
                {
                    "doc_id": body.doc_id,
                    "content": body.content,
                    "content_hash": content_hash,
                    "chunk_size": body.chunk_size,
                    "chunk_overlap": body.chunk_overlap,
                    "metadata": body.metadata,
                    "tenant_id": x_tenant_id,
                },
                idempotency_key=f"{x_tenant_id}:{body.doc_id}:{content_hash}",
                traceparent=f"00-{span.trace_id}-{span.span_id}-01",
            )
            return UploadResponse(
                doc_id=body.doc_id, content_hash=content_hash, job_id=job_id, deduplicated=False
            )

    return app
```

**Observed Output (scratch-verified):**
```text
test_patterns_06_to_09.py::test_pattern_07_ingestion_dedup_and_rechunk PASSED [ 50%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_07_ingestion.ts
import crypto from "node:crypto";
import express from "express";
import { z } from "zod";
import type { DocumentStore, Embedder, Queue, Tracer, VectorStore } from "./ports.js";

export function createIngestionRouter(deps: {
  queue: Queue;
  docStore: DocumentStore;
  tracer: Tracer;
}) {
  const app = express();
  app.use(express.json());
  const UploadSchema = z.object({
    docId: z.string().min(1),
    content: z.string().min(1),
    chunkSize: z.number().int().min(20).max(2000).default(80),
    chunkOverlap: z.number().int().min(0).max(200).default(16),
  });

  app.post("/documents", async (req, res) => {
    const tenantId = req.header("x-tenant-id");
    if (!tenantId) {
      res.status(400).json({ error: "Missing X-Tenant-Id header" });
      return;
    }
    const parsed = UploadSchema.safeParse(req.body);
    if (!parsed.success) {
      res.status(422).json({ error: parsed.error.flatten() });
      return;
    }
    const { docId, content, chunkSize, chunkOverlap } = parsed.data;
    const contentHash = crypto.createHash("sha256").update(content).digest("hex");
    const existing = await deps.docStore.get(docId, tenantId);
    if (existing && existing.metadata.contentHash === contentHash) {
      res.status(202).json({ docId, contentHash, jobId: null, deduplicated: true });
      return;
    }
    const span = deps.tracer.startSpan("ingestion.enqueue", { "doc.id": docId });
    const jobId = await deps.queue.enqueue(
      "doc_ingestion",
      { docId, content, contentHash, chunkSize, chunkOverlap, tenantId },
      {
        idempotencyKey: `${tenantId}:${docId}:${contentHash}`,
        traceparent: `00-${span.traceId}-${span.spanId}-01`,
      },
    );
    span.end();
    res.status(202).json({ docId, contentHash, jobId, deduplicated: false });
  });
  return app;
}

export async function runIngestionWorkerOnce(deps: {
  queue: Queue;
  docStore: DocumentStore;
  embedder: Embedder;
  vectorStore: VectorStore;
}): Promise<number> {
  const job = await deps.queue.dequeue("doc_ingestion");
  if (!job) return 0;
  const docId = String(job.payload.docId);
  const tenantId = String(job.payload.tenantId);
  const content = String(job.payload.content);
  const contentHash = String(job.payload.contentHash);
  const chunkSize = Number(job.payload.chunkSize);
  const chunkOverlap = Number(job.payload.chunkOverlap);

  const chunks: string[] = [];
  const step = chunkSize - chunkOverlap;
  for (let i = 0; i < content.length; i += step) {
    chunks.push(content.slice(i, i + chunkSize));
    if (i + chunkSize >= content.length) break;
  }
  const vectors = await deps.embedder.embed(chunks);
  await deps.vectorStore.upsert(
    chunks.map((c, idx) => ({
      id: `${docId}::chunk-${idx}`,
      vector: vectors[idx] ?? [],
      content: c,
      metadata: { docId, contentHash, chunkIndex: idx },
      tenantId,
    })),
  );
  await deps.docStore.put([
    { id: docId, content, metadata: { contentHash, chunkCount: chunks.length }, tenantId },
  ]);
  await deps.queue.ack(job.id);
  return chunks.length;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ test_patterns_06_to_09.test.ts (4 tests) 107ms
   ✓ Patterns 06-09 Express & Worker Contracts > 07: enqueues, chunks, and deduplicates identical uploads
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Token-Aware Chunking:** Production Python pipelines typically use `tiktoken` or LlamaIndex `SentenceSplitter` inside the worker; if the API gateway is TypeScript (Express/Next.js), keep chunking exclusively in the Python worker so chunk boundaries and `content_hash` calculations never diverge across languages.
- **Binary File Uploads:** For PDF/DOCX uploads, have the API gateway stream raw bytes to object storage (S3/GCS) and enqueue only the `object_key` + `sha256` in Redis rather than putting multi-megabyte base64 strings into Redis job payloads.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Duplicate webhook / retry storm** | Same document embedded multiple times | Check `DocumentStore` hash at API + pass `idempotency_key=f"{tenant_id}:{doc_id}:{content_hash}"` to `Queue` |
| **Orphaned chunks on document update** | Old chunks remain searchable after doc shrinks | Store `chunk_count` in `DocumentStore` metadata and `VectorStore.delete()` stale chunk IDs before upserting new ones |
| **Worker crash mid-upsert** | Partial chunks in `VectorStore`, missing `DocumentStore` record | Write `DocumentStore` **last** (commit marker) and only `ack(job.id)` after both stores succeed |
| **Embedder rate limit (429)** | Batch fails repeatedly | Batch `Embedder.embed()` in slices of 32–64 chunks with exponential backoff and DLQ after max attempts |

---

## 9. Test Plan & Contract Verification
- **Verified Offline Assertions (`pytest` + `vitest`):**
  - Initial upload (`120` chars, `chunk_size=50`, `overlap=10`) enqueues job, worker writes `3` deterministic chunks (`handbook::chunk-0..2`), and persists `content_hash` in `DocumentStore`.
  - Re-uploading identical `(doc_id, content)` returns `202` with `deduplicated=true` and `job_id=null`.
  - Uploading updated content (`40` chars) deletes the `3` stale chunks and leaves `1` chunk in `VectorStore`.
- **External Services:** Live Redis (`arq` / BullMQ), Postgres `DocumentStore`, and OTLP collector are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Propagate W3C `traceparent` in `Job.traceparent` from `POST /documents` to the worker span (`ingestion.worker`), recording `doc.id`, `tenant.id`, `ingestion.deduplicated`, and `ingestion.chunks_upserted`.
- **Cost Control:** Content-hash deduplication prevents redundant `Embedder.embed()` API calls when upstream connectors (SharePoint, Notion, S3 syncs) emit unchanged files.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why check content_hash in BOTH the API handler and the worker?</summary>

- **Concise Answer:** Checking in the API avoids unnecessary queue writes for obvious duplicates, while checking in the worker closes the race condition when two identical uploads arrive concurrently before the first job finishes.
- **Go Deeper:** Combining this with `Queue` `idempotency_key` (`{tenant}:{doc_id}:{hash}`) prevents duplicate in-flight jobs even when `DocumentStore` hasn't been updated yet.
- **Common Trap:** Relying only on `doc_id` without `content_hash` — that silently drops legitimate document updates.
</details>

<details>
<summary>2. [Advanced] How do you prevent orphaned vector chunks when a document is updated and becomes shorter?</summary>

- **Concise Answer:** Persist `chunk_count` (or the list of chunk IDs) in `DocumentStore` alongside `content_hash`. On update, delete `[f"{doc_id}::chunk-{i}" for i in range(old_count)]` (or delete by metadata filter `doc_id`) before upserting the new chunks.
- **Go Deeper:** For zero-downtime updates, upsert new chunks with a `version` metadata tag first, update the active pointer, and then delete the previous version's chunks.
- **Common Trap:** Assuming deterministic chunk IDs (`doc_id::chunk-0`) overwrite everything — if the new document has 2 chunks instead of 5, chunks 2, 3, and 4 remain as stale ghosts in the vector index.
</details>

---

## 12. Further Reading
- [LlamaIndex Track Overview](../../llamaindex/README.md)
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

**Navigation:** [Prev: 06-llamaindex-document-qa-service](./06-llamaindex-document-qa-service.md) | [Module Index](./README.md) | [Next: 08-langgraph-stateful-agent-api](./08-langgraph-stateful-agent-api.md)
