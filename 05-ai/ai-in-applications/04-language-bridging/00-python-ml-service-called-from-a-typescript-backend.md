# Python ML Service Called from a TypeScript Backend (Language Bridging)

> Bridges a Python classical ML `Predictor` (FastAPI / `ml_toolkit`) into a TypeScript backend (Express / NestJS) over typed HTTP (`openapi-typescript` v7.13.0), gRPC (`@grpc/grpc-js` / `grpcio`), or Redis queues (`BullMQ` / `arq`), preserving port isolation and `traceparent` propagation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Pydantic v2 + Express/NestJS + Zod + `openapi-typescript` v7.13.0 + `@grpc/grpc-js` + Redis (`BullMQ` / `arq`) |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 30–45 minutes |
| **Status** | Complete (HTTP + FastAPI OpenAPI + `InMemoryQueue` verified; gRPC & live Redis marked unverified) |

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
- **Use When:** Your product API, auth, and BFF live in TypeScript (Express / NestJS / Next.js), while classical ML (`scikit-learn`, `XGBoost`, `LightGBM`, custom `ml_toolkit` feature pipelines) lives in Python and cannot be trivially exported to ONNX.
- **Avoid / Simplify When:**
  - The model is a pure numeric tree/linear pipeline with no Python-only text/date feature engineering—export to ONNX and run in-process via [`01-onnx-runtime-in-node-when-and-how.md`](./01-onnx-runtime-in-node-when-and-how.md).
  - The entire team is already in Python—serve the product API directly in FastAPI ([`05-when-to-stay-in-one-language.md`](./05-when-to-stay-in-one-language.md)).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **FastAPI + Pydantic v2** | Python ML HTTP boundary & OpenAPI generator | Auto-generates `/openapi.json` for `openapi-typescript` | `Predictor` |
| **`openapi-typescript` (v7.13.0)** | Generates TS types from FastAPI OpenAPI spec | Zero-runtime-overhead compile-time contract parity | `Predictor` |
| **`@grpc/grpc-js` (v1.14.7) / `grpcio`** | Optional binary RPC transport | Lower serialization overhead for high-QPS internal hops | `Predictor` |
| **Redis (`BullMQ` / `arq`)** | Async durable bridge for slow/batch scoring | Decouples TS request lifecycle from Python worker capacity | `Queue` |
| **Redis (`Cache`)** | Feature/prediction memoization | Avoids repeat cross-service hops for identical inputs | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> TSAPI[TypeScript API: Express / NestJS]
    TSAPI --> Port[Predictor / Queue Port]
    Port -->|Sync HTTP + Zod / OpenAPI| PyAPI[FastAPI ML Service]
    Port -->|Sync Binary RPC| PyGRPC[Python grpcio Server]
    Port -->|Async Job + traceparent| Redis[(Redis Queue)]
    Redis --> PyWorker[Python arq / Celery Worker]
    PyAPI --> Model[ml_toolkit / sklearn Predictor]
    PyGRPC --> Model
    PyWorker --> Model
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`predict`, `predictBatch` / `predict_batch`)
- `Queue` (`enqueue`, `dequeue`, `ack` with `traceparent` + `idempotencyKey`)
- `Cache` (`get`, `set`)
- `Tracer` (`startSpan` / `start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes `Predictor` and `Queue` ports from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/ml_bridge_service.py
from fastapi import FastAPI, Request
from pydantic import BaseModel, Field
from ports import PredictionInput, Predictor, Queue


class PredictBody(BaseModel):
    features: dict[str, float | int | str | bool]
    model_version: str = Field(default="v1")
    tenant_id: str | None = None


class PredictResponse(BaseModel):
    label: str | int
    probability: float
    model_version: str


def build_ml_app(predictor: Predictor, queue: Queue) -> FastAPI:
    app = FastAPI(title="ML Predictor Service", version="1.0.0")

    @app.post("/v1/predict", response_model=PredictResponse)
    async def predict(body: PredictBody) -> PredictResponse:
        out = await predictor.predict(
            PredictionInput(
                features=body.features,
                model_version=body.model_version,
                tenant_id=body.tenant_id,
            )
        )
        return PredictResponse(
            label=out.label,
            probability=out.probability,
            model_version=out.model_version,
        )

    @app.post("/v1/predict/async")
    async def enqueue_predict(body: PredictBody, request: Request) -> dict[str, str]:
        job_id = await queue.enqueue(
            "ml.predict",
            body.model_dump(),
            traceparent=request.headers.get("traceparent"),
        )
        return {"job_id": job_id, "status": "queued"}

    return app
```

Optional gRPC server skeleton (`unverified (requires grpcio)`):

```python
# unverified (requires grpcio): python/ml_grpc_server.py
# Generated from predictor.proto: Predict(PredictRequest) returns (PredictReply)
class PredictorServicer:
    def __init__(self, predictor: Predictor) -> None:
        self._predictor = predictor

    async def Predict(self, request, context):
        out = await self._predictor.predict(
            PredictionInput(features=dict(request.features), tenant_id=request.tenant_id)
        )
        return {"label": str(out.label), "probability": out.probability, "model_version": out.model_version}
```

**Observed Output (scratch-verified with `FakePredictor` + `InMemoryQueue`):**
```text
test_04_bridging.py::test_04_00_fastapi_ml_service_and_openapi[asyncio] PASSED [ 33%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes `Predictor` port from `00-foundations/04-shared-interfaces`.

1. **Generate OpenAPI types from FastAPI** (`unverified (requires openapi-typescript)`):
```text
npx openapi-typescript http://ml-service:8000/openapi.json -o src/generated/ml-api.d.ts
```

2. **HTTP `Predictor` adapter with bounded timeout + Zod response validation + Express route:**
```typescript
// typescript/http_predictor_adapter.ts
import express from "express";
import { z } from "zod";
import type { PredictionInput, PredictionOutput, Predictor } from "./ports.js";

const PredictResponseSchema = z.object({
  label: z.union([z.string(), z.number()]),
  probability: z.number().min(0).max(1),
  model_version: z.string(),
});

export class HttpPredictorAdapter implements Predictor {
  readonly modelVersion: string;
  constructor(
    private readonly baseUrl: string,
    modelVersion = "v1",
    private readonly timeoutMs = 1500,
  ) {
    this.modelVersion = modelVersion;
  }

  async predict(item: PredictionInput): Promise<PredictionOutput> {
    const res = await fetch(`${this.baseUrl.replace(/\/$/, "")}/v1/predict`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({
        features: item.features,
        model_version: item.modelVersion ?? this.modelVersion,
        tenant_id: item.tenantId,
      }),
      signal: AbortSignal.timeout(this.timeoutMs),
    });
    if (!res.ok) throw new Error(`ML service HTTP ${res.status}`);
    const parsed = PredictResponseSchema.parse(await res.json());
    return {
      label: parsed.label,
      probability: parsed.probability,
      modelVersion: parsed.model_version,
    };
  }

  async predictBatch(items: readonly PredictionInput[]): Promise<PredictionOutput[]> {
    return Promise.all(items.map((item) => this.predict(item)));
  }
}
```

3. **Optional gRPC & BullMQ bridges** (`unverified (requires @grpc/grpc-js / external Redis)`):
- **gRPC (`@grpc/grpc-js` v1.14.7):** Use `new PredictorClient(addr, credentials.createInsecure())` with a per-call `deadline: Date.now() + 1500` when binary framing and HTTP/2 multiplexing are needed inside a VPC.
- **Redis Queue (`BullMQ` -> Python `arq`/`Celery`):** Enqueue a JSON payload with `traceparent` and `idempotency_key`; Python worker consumes the job and writes the `PredictionOutput` to `Cache` under `ml:result:{job_id}`.

**Observed Output (scratch-verified with Vitest + `supertest` + local HTTP mock):**
```text
 ✓ test_04_bridging.test.ts (4 tests) 150ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging

| Dimension | HTTP + `openapi-typescript` | gRPC (`@grpc/grpc-js` / `grpcio`) | Redis Queue (`BullMQ` / `arq`) |
| :--- | :--- | :--- | :--- |
| **Latency** | ~2–8 ms VPC hop | ~1–3 ms VPC hop (binary protobuf) | ~10–100+ ms (async) |
| **Schema Contract** | FastAPI `/openapi.json` + Zod | `.proto` file compiled to TS & Python | Shared JSON Schema / Pydantic + Zod |
| **Streaming / Batch** | Chunked JSON / batch endpoint | Bidirectional / server streaming | Durable retries + backpressure |
| **Ops Complexity** | Lowest (standard HTTP/1.1 or HTTP/2) | Medium (protobuf codegen + HTTP/2 LB) | Medium (Redis + worker fleet) |

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Python ML service timeout / 503 | TS request hangs or cascades | `AbortSignal.timeout(1500)` + circuit breaker + fallback default score |
| Schema drift between FastAPI and TS | Silent `undefined` fields in TS | CI check regenerating `openapi-typescript` types + Zod runtime parse |
| Training / serving skew | Wrong feature types/units sent from TS | Validate feature map in Pydantic v2 (`extra="forbid"`) and log `model_version` |
| Cross-tenant cache/result leak | Tenant A reads Tenant B prediction | Prefix Redis keys with `{tenant_id}:{model_version}:{input_hash}` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run the `Predictor` contract suite against `FakePredictor` in TS/Python and against `HttpPredictorAdapter` pointed at the FastAPI app.
- **Unit & HTTP Tests:** `pytest` + `httpx.ASGITransport` (Python); `vitest` + `supertest` + local `http.createServer` mock (TypeScript).
- **Live External Services:** Live gRPC (`@grpc/grpc-js` / `grpcio`), `openapi-typescript` CLI codegen, and live Redis (`BullMQ` / `arq`) are marked unverified in scratch (no external broker/codegen installed).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Propagate W3C `traceparent` and `x-request-id` headers from Express/NestJS into FastAPI (or into Redis job payloads) so OTel spans (`gen_ai.*` / `ml.predict`, `model_version`) form a single distributed trace.
- **Caching:** Memoize deterministic `Predictor` calls in Redis (`Cache` port) keyed by `ml:{tenant_id}:{model_version}:{sha256(features)}` with bounded TTL before crossing the network to Python.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] When should a TypeScript backend call a Python ML service over HTTP vs Redis Queue vs gRPC?</summary>

- **Concise Answer:** Use HTTP + `openapi-typescript` for synchronous, sub-100 ms predictions; gRPC when high-QPS internal hops or binary payloads make JSON parsing a bottleneck; and Redis Queue (`BullMQ`/`arq`) when scoring is slow (>1–2 s), bursty, or batch-oriented.
- **Go Deeper:** HTTP/JSON works seamlessly through standard L7 load balancers and API gateways, whereas gRPC requires HTTP/2-aware load balancing (e.g., Envoy/ALB gRPC target groups).
- **Common Trap:** Adopting gRPC prematurely for a low-QPS internal service and paying the `.proto` build/toolchain tax without measuring JSON overhead.
</details>

<details>
<summary>2. [Advanced] How do you prevent silent schema drift between a FastAPI ML service and a TypeScript caller?</summary>

- **Concise Answer:** Treat FastAPI's `/openapi.json` as the single source of truth, generate TypeScript types in CI with `openapi-typescript` (fail the build on uncommitted diff), and validate responses at the TS boundary with Zod.
- **Go Deeper:** Pair compile-time OpenAPI types with a consumer-driven contract test that boots the FastAPI app (or replays its OpenAPI fixtures) against `HttpPredictorAdapter`.
- **Common Trap:** Hand-maintaining duplicate TypeScript interfaces and Pydantic models separately until a renamed field causes `NaN` features in production.
</details>

---

## 12. Further Reading
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md)
- [`../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md`](../01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md)
- [`openapi-typescript` Documentation](https://openapi-ts.dev/)
- [`@grpc/grpc-js` on npm](https://www.npmjs.com/package/@grpc/grpc-js)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: ONNX Runtime in Node: When and How](./01-onnx-runtime-in-node-when-and-how.md)
