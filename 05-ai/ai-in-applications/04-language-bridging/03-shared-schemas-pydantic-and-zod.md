# Shared Schemas: Pydantic v2 & Zod (AI Integration Pattern)

> Enforce end-to-end type and runtime contract parity between Python (FastAPI + Pydantic v2) and TypeScript (Express/NestJS/Next.js + Zod v4 + `openapi-typescript`) using JSON Schema exports and automated CI drift tests.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Pydantic v2 + Express/NestJS + Zod v4 + `openapi-typescript` (v7.13.0) |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline Pydantic v2 + Zod v4 parity/drift tests verified; `openapi-typescript` CLI generation & live OTLP/Redis unverified — requires external tooling/service) |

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
- **Use When:** Your TypeScript BFF/frontend (`apps/web-ts`) calls a Python ML/AI service (`services/ml-py`) over HTTP or Redis queues, and silent field renames, enum mismatches, or missing bounds would cause runtime `422` errors or corrupted LLM/ML payloads.
- **Avoid / Simplify When:** The entire application runs in a single language (see [`./05-when-to-stay-in-one-language.md`](./05-when-to-stay-in-one-language.md)), or when you use Protobuf/gRPC with `protoc` as the sole binary schema source of truth (see [`./00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md)).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Pydantic v2 (`model_json_schema`)** | Python boundary validation & JSON Schema source | Native to FastAPI; emits Draft 2020-12 JSON Schema directly from typed models | HTTP / Queue Boundary |
| **`openapi-typescript` (v7.13.0)** | Compile-time TS types from OpenAPI | Zero-runtime `.d.ts` generation straight from FastAPI `/openapi.json` | Compile-time Contract |
| **Zod v4 (`z.strictObject` / `z.toJSONSchema`)** | Runtime TS validation & JSON Schema parity | Built-in `z.toJSONSchema()` enables automated CI drift checks against Python exports | HTTP / Queue Boundary |
| **Redis** | Schema-versioned response cache | Prevents stale cached payloads from violating updated contracts | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    PyModels[Pydantic v2 Models in Python] -->|"1. model_json_schema / openapi.json"| Contract[contracts/contract_schemas.json]
    Contract -->|"2a. openapi-typescript"| TSTypes[schema.d.ts - Compile Time]
    Contract -->|"2b. CI Drift Test"| ZodCheck[Zod v4 z.toJSONSchema - Runtime Parity]
    WebTS[TypeScript BFF - Zod v4] -->|"3. Validated HTTP/Queue Payload"| MLPy[FastAPI Service - Pydantic v2]
    MLPy -->|"4. Validated Response"| WebTS
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (boundary DTOs for `PredictionRequest` / `PredictionResponse`)
- `LLMClient` (structured extraction / response schemas)
- `Cache` (version-keyed JSON payloads)
- `Tracer` (recording `schema.version` and validation error spans)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
from __future__ import annotations

import json
from datetime import UTC, datetime
from pathlib import Path
from typing import Literal

from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, Field


class PredictionRequest(BaseModel):
    model_config = ConfigDict(extra="forbid")

    tenant_id: str = Field(min_length=1, max_length=64)
    request_id: str = Field(min_length=1, max_length=64)
    features: dict[str, float]
    top_k: int = Field(default=3, ge=1, le=20)


class PredictionResponse(BaseModel):
    model_config = ConfigDict(extra="forbid")

    request_id: str
    label: Literal["approve", "review", "reject"]
    score: float = Field(ge=0.0, le=1.0)
    model_version: str
    generated_at: datetime


app = FastAPI(title="ML Contract Service", version="1.0.0")


@app.post("/v1/predict", response_model=PredictionResponse)
def predict(req: PredictionRequest) -> PredictionResponse:
    avg = sum(req.features.values()) / max(len(req.features), 1)
    score = max(0.0, min(1.0, avg))
    label: Literal["approve", "review", "reject"] = (
        "approve" if score >= 0.7 else "review" if score >= 0.4 else "reject"
    )
    return PredictionResponse(
        request_id=req.request_id,
        label=label,
        score=round(score, 4),
        model_version="churn-v2.1",
        generated_at=datetime(2026, 12, 14, 17, 0, 0, tzinfo=UTC),
    )


def export_contract_schemas(out_dir: Path) -> Path:
    """Export OpenAPI + per-model JSON Schemas for TS codegen and drift tests."""
    out_dir.mkdir(parents=True, exist_ok=True)
    bundle = {
        "openapi": app.openapi(),
        "schemas": {
            "PredictionRequest": PredictionRequest.model_json_schema(),
            "PredictionResponse": PredictionResponse.model_json_schema(),
        },
    }
    target = out_dir / "contract_schemas.json"
    target.write_text(json.dumps(bundle, indent=2), encoding="utf-8")
    return target
```

**Observed Output (scratch-verified via `pytest` in `E:\Learning\AIA-scratch\py\`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
collected 1 item

..\AIA-scratch\py\test_04_03_shared_schemas.py::test_pydantic_contract_and_schema_export PASSED [100%]

======================== 1 passed, 1 warning in 0.62s =========================
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import { z } from "zod";

export const PredictionRequestSchema = z.strictObject({
  tenant_id: z.string().min(1).max(64),
  request_id: z.string().min(1).max(64),
  features: z.record(z.string(), z.number()),
  top_k: z.number().int().min(1).max(20).default(3),
});

export const PredictionResponseSchema = z.strictObject({
  request_id: z.string(),
  label: z.enum(["approve", "review", "reject"]),
  score: z.number().min(0).max(1),
  model_version: z.string(),
  generated_at: z.iso.datetime(),
});

// CI Drift Check: compare Zod v4 JSON Schema (input view) against Python's exported JSON Schema
export function assertSchemaParity(
  pythonSchemas: Record<string, Record<string, unknown>>,
): void {
  const zodReqJson = z.toJSONSchema(PredictionRequestSchema, { io: "input" }) as Record<
    string,
    unknown
  >;
  const pyReq = pythonSchemas.PredictionRequest;
  if (zodReqJson.additionalProperties !== pyReq.additionalProperties) {
    throw new Error("Schema drift: additionalProperties mismatch on PredictionRequest");
  }
  if (JSON.stringify(zodReqJson.required) !== JSON.stringify(pyReq.required)) {
    throw new Error("Schema drift: required fields mismatch on PredictionRequest");
  }
}
```

**Compile-time OpenAPI type generation workflow (unverified CLI — requires `openapi-typescript` v7.13.0 in project `devDependencies`):**
```text
npx openapi-typescript ./contracts/openapi.json -o ./apps/web-ts/src/contracts/schema.d.ts
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` in `E:\Learning\AIA-scratch\ts\`):**
```text
 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ test_04_03_shared_schemas.test.ts (2 tests) 12ms

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Duration  424ms (import 73%, transform 17%, tests 6%, worker 4%)
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Default Values & `required` Arrays in JSON Schema:** Pydantic v2 omits fields with defaults (`top_k: int = Field(default=3, ...)`) from JSON Schema `required`. In Zod v4, `z.toJSONSchema(schema)` defaults to the **output** type (where defaulted fields are required); you **must** pass `{ io: "input" }` (`z.toJSONSchema(schema, { io: "input" })`) when comparing against Python's input JSON Schema!
- **Strict Extra-Field Rejection:** Python uses `ConfigDict(extra="forbid")` (`additionalProperties: false`); Zod v4 uses `z.strictObject({...})` instead of `z.object({...})` (which strips unknown keys by default).
- **Datetimes:** Python `datetime` serializes to ISO-8601 strings with `Z` or `+00:00` offset; Zod v4 validates this with `z.iso.datetime()`.
- **Enums vs `Literal`:** Python `Literal["a", "b"]` maps 1:1 to `z.enum(["a", "b"])` in JSON Schema (`"enum": ["a", "b"]`).

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Python adds a required field without updating TS | TS BFF sends requests that fail with `422 Unprocessable Entity` | Run `export_contract_schemas` + Zod parity test in CI on every PR |
| Defaulted field mismatch (`io: "input"` vs `"output"`) | False-positive drift failure or missing optional field in TS client | Standardize drift checks on `z.toJSONSchema(schema, { io: "input" })` |
| Stale Redis cached JSON after schema bump | TS or Python fails to parse cached payload | Prefix Redis keys with schema version (`pred:v2:{tenant}:{hash}`) |
| Prompt injection / malformed LLM JSON | Downstream parser crashes on unexpected keys | Validate LLM output with `ConfigDict(extra="forbid")` / `z.strictObject` before returning |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Export `contract_schemas.json` from FastAPI/Pydantic v2 and assert structural parity (`required`, `additionalProperties`, `enum`, `minimum`/`maximum`) against `z.toJSONSchema(..., { io: "input" })` in Vitest.
- **Unit & HTTP Tests:** `pytest` + `TestClient` (`httpx`) verifying `200` on valid payloads and `422` on unknown keys or out-of-range numbers; `vitest` + `tsc --noEmit` verifying Zod `safeParse` rejections.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Attach `schema.version` and `gen_ai.operation.name` attributes on OpenTelemetry spans; log validation error field paths (never raw PII values) when `422` occurs (live OTLP export unverified — requires external collector).
- **Caching & Queues:** Version Redis cache keys (`v1` -> `v2`) alongside schema changes; validate BullMQ / `arq` job payloads at both producer (TS) and consumer (Python) boundaries (live Redis/BullMQ/`arq` unverified — requires external service).

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use both openapi-typescript AND Zod if TypeScript already checks types at compile time?</summary>

- **Concise Answer:** `openapi-typescript` erases all types at runtime; Zod validates untrusted network/queue JSON at runtime so malformed responses or external payloads fail fast with clear diagnostics.
- **Go Deeper:** In polyglot systems, compile-time types only protect against static mismatches if `schema.d.ts` was freshly regenerated. Runtime Zod validation catches stale deployments, Redis cache skew, and third-party webhook drift.
- **Common Trap:** Hand-maintaining Zod schemas separately from Pydantic without a CI drift test—they will inevitably diverge.
</details>

<details>
<summary>2. [Advanced] What subtle JSON Schema discrepancy occurs between Pydantic v2 and Zod v4 when fields have default values?</summary>

- **Concise Answer:** Pydantic v2 excludes defaulted fields from JSON Schema `required`, whereas `z.toJSONSchema()` includes them unless `{ io: "input" }` is passed.
- **Go Deeper:** Zod models distinguish between `z.input<T>` (before defaults/transforms) and `z.output<T>` (after parsing). Comparing Python's request schema against Zod's output schema flags defaulted fields as drift.
- **Common Trap:** Using `z.object()` instead of `z.strictObject()` when Python uses `ConfigDict(extra="forbid")`—`z.object()` silently strips extra fields instead of rejecting them.
</details>

---

## 12. Further Reading
- [Pydantic v2 JSON Schema Docs](https://docs.pydantic.dev/latest/concepts/json_schema/)
- [Zod v4 JSON Schema Docs](https://zod.dev/json-schema)
- [`openapi-typescript` Documentation](https://openapi-ts.dev/introduction)
- [`00-python-ml-service-called-from-a-typescript-backend.md`](./00-python-ml-service-called-from-a-typescript-backend.md)

---

**Navigation:** [Prev: Streaming Agents to Web & Mobile Clients](./02-streaming-agents-to-web-and-mobile-clients.md) | [Module Index](./README.md) | [Next: Monorepo & Docker Compose Layout](./04-monorepo-and-docker-compose-layout.md)
