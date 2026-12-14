# Versioning Models, Prompts, Indices, and Schemas (AI Integration Pattern)

> Treat `model_version`, `prompt_version`, `index_version`, and `schema_version` as a single immutable release tuple so cache keys, rollbacks, and API contracts never drift out of sync.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Pydantic v2 + Express/NestJS + Zod + Redis |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`./06-testing-strategy.md`](./06-testing-strategy.md) |
| **Time to Implement** | 20–30 minutes |
| **Status** | Complete (offline FastAPI `TestClient` + Express/Vitest + `tsc --noEmit` verified; live Redis/vector index swap marked unverified) |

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
- **Use When:**
  - Updating a prompt template, swapping an embedding model, or re-chunking a vector index can silently invalidate cached answers or break downstream JSON consumers.
  - You need instant, deterministic rollback of AI behavior without redeploying application code or flushing all of Redis.
  - Multiple clients consume structured extraction outputs and require explicit `schema_version` negotiation.
- **Avoid / Simplify When:**
  - Prototyping a single internal script with no Redis cache, no persisted vector index, and no external API consumers.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`VersionBundle` DTO** | Binds `(model, prompt, index, schema)` versions into one immutable unit | Prevents partial rollbacks (e.g., new prompt paired with old embedding index) | `LLMClient`, `Retriever` |
| **Redis (Versioned Keys)** | Namespaces cached responses by full version tuple | Zero-downtime cache invalidation on deploy—old keys expire naturally via TTL | `Cache` |
| **Pydantic v2 / Zod** | Enforces `schema_version` at the HTTP boundary (`422` on mismatch) | Fails fast before spending LLM tokens on incompatible client payloads | — |
| **Vector Index Alias** | Points `index_version` to immutable collection (`docs_v3`) | Enables blue/green re-indexing without downtime | `VectorStore` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API[API Boundary: Validate schema_version]
    API --> Bundle[VersionBundle: model + prompt + index + schema]
    Bundle --> CacheKey[Redis Key: v:tenant:m:p:idx:sch:hash]
    CacheKey -->|Hit| Resp[Return + X-AI-Version Header]
    CacheKey -->|Miss| Pipe[Retriever idx + LLM m with prompt p]
    Pipe --> Store[Write Cache + Return]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `LLMClient`
- `VectorStore` / `Retriever`
- `Predictor`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# py/test_03_06_to_10.py (excerpt: immutable VersionBundle + FastAPI schema/cache gate)
import hashlib, json
from dataclasses import dataclass
from fastapi import FastAPI, Header, HTTPException
from fastapi.responses import JSONResponse
from pydantic import BaseModel
from fakes import FakeLLMClient, InMemoryCache
from ports import LLMRequest, Message


@dataclass(frozen=True)
class VersionBundle:
    model_version: str
    prompt_version: str
    index_version: str
    schema_version: str

    def cache_key(self, tenant_id: str, query: str) -> str:
        digest = hashlib.sha256(query.encode()).hexdigest()[:12]
        return (
            f"v:{tenant_id}:{self.model_version}:{self.prompt_version}:"
            f"{self.index_version}:{self.schema_version}:{digest}"
        )


class AskBody(BaseModel):
    query: str
    schema_version: str = "1.0"


def create_versioned_app(bundle: VersionBundle, cache: InMemoryCache, llm: FakeLLMClient) -> FastAPI:
    app = FastAPI()

    @app.post("/v1/ask")
    async def ask(body: AskBody, x_tenant_id: str = Header("default")) -> JSONResponse:
        if body.schema_version != bundle.schema_version:
            raise HTTPException(
                status_code=422,
                detail=f"Unsupported schema_version={body.schema_version}, expected={bundle.schema_version}",
            )
        key = bundle.cache_key(x_tenant_id, body.query)
        cached = await cache.get(key)
        if cached:
            data = json.loads(cached)
            data["cache_hit"] = True
            return JSONResponse(data, headers={"X-AI-Version": f"{bundle.model_version}/{bundle.prompt_version}"})
        resp = await llm.generate(LLMRequest(messages=[Message(role="user", content=body.query)]))
        payload = {"answer": resp.content, "index_version": bundle.index_version, "cache_hit": False}
        await cache.set(key, json.dumps(payload), ttl_seconds=60)
        return JSONResponse(payload, headers={"X-AI-Version": f"{bundle.model_version}/{bundle.prompt_version}"})

    return app
```

**Observed Output (scratch-verified via `pytest` + `TestClient`):**
```text
test_03_06_to_10.py::test_07_versioned_cache_and_schema_gate PASSED      [ 40%]
```
*(Live Redis cache and live vector index alias swap: unverified (requires external service).)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// ts/test_03_06_to_10.test.ts (excerpt: Express + Zod schema_version gate + versioned cache key)
import { createHash } from "node:crypto";
import express, { type Request, type Response } from "express";
import { z } from "zod";
import type { Cache, LLMClient } from "./ports.js";

const AskSchema = z.object({ query: z.string().min(1), schemaVersion: z.literal("1.0") });

export function makeVersionedApp(
  bundle: { modelVersion: string; promptVersion: string; indexVersion: string; schemaVersion: string },
  cache: Cache,
  llm: LLMClient,
) {
  const app = express();
  app.use(express.json());
  app.post("/v1/ask", async (req: Request, res: Response) => {
    const parsed = AskSchema.safeParse(req.body);
    if (!parsed.success) {
      res.status(422).json({ error: "schema_mismatch" });
      return;
    }
    const tenantId = String(req.header("x-tenant-id") ?? "default");
    const digest = createHash("sha256").update(parsed.data.query).digest("hex").slice(0, 12);
    const key = `v:${tenantId}:${bundle.modelVersion}:${bundle.promptVersion}:${bundle.indexVersion}:${bundle.schemaVersion}:${digest}`;
    const cached = await cache.get(key);
    res.setHeader("X-AI-Version", `${bundle.modelVersion}/${bundle.promptVersion}`);
    if (cached) {
      res.json({ ...JSON.parse(cached), cacheHit: true });
      return;
    }
    const out = await llm.generate({ messages: [{ role: "user", content: parsed.data.query }] });
    const payload = { answer: out.content, indexVersion: bundle.indexVersion, cacheHit: false };
    await cache.set(key, JSON.stringify(payload), 60);
    res.json(payload);
  });
  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_03_06_to_10.test.ts > 03-integration-concerns (06-10) > 07: versioned cache keys and schema gate 1ms
```
*(Live Redis cache: unverified (requires external service).)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Config & Schema Sharing:** Python validates `VersionBundle` via Pydantic v2 / `dataclass(frozen=True)`, while TypeScript validates via Zod. When a TS backend calls a Python ML `Predictor`, pass `model_version` in the request/response DTO so both services log and cache against the same version identifier.
- **Embedding Dimension Changes:** Changing `embedder` or `index_version` in Python ingestion (`01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md`) requires writing to a new vector collection (`docs_v2`) and flipping the active alias only after backfill completes—never overwrite vectors in place.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Cache key omits `prompt_version` or `index_version`** | Stale answers served after prompt/index deploy | Include all 4 version components (`model`, `prompt`, `index`, `schema`) in every Redis key |
| **In-place vector re-indexing with new embedder** | Cosine similarity mixes incompatible vector spaces | Build `index_v{N+1}` alongside `index_v{N}` and atomically swap the alias |
| **Unversioned structured output schema change** | Downstream JSON parsers crash (`500`) | Enforce explicit `schema_version` in request/response and return `422` on unsupported versions |
| **Provider silent model-alias drift (e.g., `-latest`)** | Sudden quality or formatting regression | Pin exact dated model snapshots via `MODEL_NAME` env var and record `resp.model` in telemetry |

---

## 9. Test Plan & Contract Verification
- **Cache Isolation Test:** Verify `POST /v1/ask` hits cache on second call with `p1`, misses cache when `prompt_version` bumps to `p2`, and does not overwrite `p1` entries.
- **Schema Gate Test:** Verify unsupported `schema_version` (`"2.0"`) returns `422` before `LLMClient.generate` is invoked (`len(llm.calls)` unchanged).
- **Header Verification:** Assert `X-AI-Version` response header matches active `VersionBundle`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Attach `gen_ai.request.model`, `ai.prompt.version`, `ai.index.version`, and `ai.schema.version` to every OTel span so quality drops can be bisected by version tuple (*OTLP export unverified (requires external service)*).
- **Caching & Cost Control:** Version-prefixed Redis keys eliminate manual `FLUSHDB` operations during rollouts and allow instant A/B or canary comparisons without cache pollution.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] How do you safely upgrade an embedding model in a production RAG service with zero downtime?</summary>

- **Concise Answer:** Create a new versioned vector collection (`docs_v2`), backfill all documents with the new embedder, run golden retrieval evals against `docs_v2`, and atomically flip the application's `index_version` config (which also busts the Redis cache key).
- **Go Deeper:** Keep `docs_v1` warm during the canary window so rolling back `index_version` takes seconds without re-embedding.
- **Common Trap:** Overwriting vectors in the same collection—during backfill, queries mix old and new vector spaces and return nonsense results.
</details>

<details>
<summary>2. [Advanced] Why should `X-AI-Version` and `resp.model` both be logged even when you pin `MODEL_NAME`?</summary>

- **Concise Answer:** `X-AI-Version` tracks your application's `VersionBundle` (prompt + index + schema), while `resp.model` records the exact snapshot the provider actually executed (which can differ if a provider routes an alias or falls back).
- **Go Deeper:** Correlating both in OTel traces lets you distinguish a prompt regression from an upstream provider model update.
- **Common Trap:** Relying on unpinned `-latest` model aliases in production, making regressions non-reproducible.
</details>

---

## 12. Further Reading
- [`../../machine-learning/17-saving-serving-and-monitoring/README.md`](../../machine-learning/17-saving-serving-and-monitoring/README.md)
- [`../01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md`](../01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md)

---

**Navigation:** [Prev: Testing Strategy](./06-testing-strategy.md) | [Module Index](./README.md) | [Next: Deployment Topologies](./08-deployment-topologies.md)
