# Monorepo & Docker Compose Layout (AI Integration Pattern)

> Structure a polyglot AI monorepo (`apps/web-ts`, `services/ml-py`, `workers/`, `contracts/`) and wire local + CI orchestration with Docker Compose healthchecks, internal service discovery, Redis, and OpenTelemetry trace propagation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Language Bridging |
| **Level** | Intermediate |
| **Tools Involved** | Docker Compose + FastAPI (`services/ml-py`) + Express/Next.js (`apps/web-ts`) + BullMQ/`arq` (`workers/`) + Redis |
| **Prerequisites** | [`../00-foundations/06-project-layout-fastapi.md`](../00-foundations/06-project-layout-fastapi.md), [`../00-foundations/07-project-layout-nestjs-and-nextjs.md`](../00-foundations/07-project-layout-nestjs-and-nextjs.md), [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md) |
| **Time to Implement** | 30–45 minutes |
| **Status** | Complete (offline `/healthz`, `/readyz`, and BFF trace-forwarding verified; live `docker compose up` / Redis / OTLP unverified — requires external service) |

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
- **Use When:** Your product combines a TypeScript web/BFF tier (`apps/web-ts`) with Python ML/RAG/agent services (`services/ml-py`) and background workers (`workers/`), and you want one atomic PR to update `contracts/`, Python models, TS types, and Compose wiring together.
- **Avoid / Simplify When:** A single-language repository suffices (see [`./05-when-to-stay-in-one-language.md`](./05-when-to-stay-in-one-language.md)), or when independent platform teams require separate release lifecycles and dedicated repositories.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **`apps/web-ts`** | Next.js / Express BFF + SSE edge | Keeps auth, UI, and streaming edge in TypeScript | HTTP / SSE Edge |
| **`services/ml-py`** | FastAPI ML & RAG/Agent service | Runs `scikit-learn`, `onnxruntime`, LlamaIndex/LangGraph natively | `Predictor`, `AgentRunner` |
| **`workers/` (`py-worker` / `ts-worker`)** | Async ingestion & batch scoring | Offloads slow jobs via Redis queues without blocking HTTP | `Queue` |
| **`contracts/`** | Shared `openapi.json` & `.proto` files | Single source of truth checked in CI before containers build | Boundary Contracts |
| **Docker Compose** | Local & CI multi-service orchestration | Enforces `service_healthy` startup order and isolated bridge networking (see [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md)) | Infra Wiring |
| **Redis** | Shared cache + BullMQ/`arq` broker | One low-latency store for both caching and queue dispatch | `Cache`, `Queue` |

---

## 3. Architecture & Data Flow

```text
ai-app-monorepo/
├── apps/
│   └── web-ts/                 # Express/NestJS/Next.js BFF (port 3000)
├── services/
│   └── ml-py/                  # FastAPI ML/RAG service (port 8000)
├── workers/
│   ├── py-worker/              # arq / Celery ML & ingestion worker
│   └── ts-worker/              # BullMQ notification & webhook worker
├── contracts/
│   ├── contract_schemas.json   # Exported from services/ml-py Pydantic v2
│   └── inference.proto         # Optional gRPC contract
└── docker-compose.yml          # Unified local/CI stack
```

```mermaid
flowchart LR
    Browser -->|"HTTP / SSE :3000"| WebTS[apps/web-ts]
    WebTS -->|"http://ml-py:8000 + traceparent"| MLPy[services/ml-py]
    WebTS -->|"Cache / BullMQ"| Redis[(Redis :6379)]
    MLPy -->|"Cache / arq"| Redis
    Redis --> PyWorker[workers/py-worker]
    Redis --> TsWorker[workers/ts-worker]
    WebTS -.->|"OTLP :4317"| OTel[otel-collector]
    MLPy -.->|"OTLP :4317"| OTel
```

**Compose Service-Wiring Blueprint (`docker-compose.yml` — unverified, requires Docker daemon):**
```yaml
services:
  redis:
    image: redis:7-alpine
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  ml-py:
    build: ./services/ml-py
    environment:
      MODEL_NAME: ${MODEL_NAME:-fake-predictor-v1}
      REDIS_URL: redis://redis:6379/0
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
    depends_on:
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:8000/readyz')"]
      interval: 10s
      timeout: 3s
      retries: 5

  web-ts:
    build: ./apps/web-ts
    ports:
      - "3000:3000"
    environment:
      ML_SERVICE_URL: http://ml-py:8000
      REDIS_URL: redis://redis:6379/0
      OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector:4317
    depends_on:
      ml-py:
        condition: service_healthy
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`services/ml-py` implements in-process; `apps/web-ts` implements via HTTP/gRPC adapter)
- `Cache` (Redis-backed across both services with distinct key prefixes)
- `Queue` (BullMQ in `ts-worker`, `arq`/Celery in `py-worker`)
- `Tracer` (W3C `traceparent` + `X-Request-Id` propagation across container hops)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
from __future__ import annotations

import os
from dataclasses import dataclass

from fastapi import FastAPI, Header, HTTPException


@dataclass
class ServiceHealthState:
    model_loaded: bool = True
    redis_reachable: bool = True


def create_ml_service(state: ServiceHealthState) -> FastAPI:
    app = FastAPI(title="services/ml-py", version="1.0.0")

    @app.get("/healthz")
    def healthz() -> dict[str, str]:
        return {"status": "alive"}

    @app.get("/readyz")
    def readyz() -> dict[str, str]:
        if not state.model_loaded or not state.redis_reachable:
            raise HTTPException(status_code=503, detail="dependencies not ready")
        return {
            "status": "ready",
            "model_name": os.getenv("MODEL_NAME", "fake-predictor-v1"),
        }

    @app.post("/v1/predict")
    def predict(
        payload: dict[str, float],
        x_request_id: str = Header(default="missing"),
        traceparent: str | None = Header(default=None),
    ) -> dict[str, object]:
        if not state.model_loaded:
            raise HTTPException(status_code=503, detail="model not loaded")
        score = round(sum(payload.values()) / max(len(payload), 1), 4)
        return {
            "score": score,
            "request_id": x_request_id,
            "traceparent_received": traceparent is not None,
        }

    return app
```

**Observed Output (scratch-verified via `pytest` in `E:\Learning\AIA-scratch\py\`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
collected 1 item

..\AIA-scratch\py\test_04_04_monorepo_wiring.py::test_ml_py_health_readiness_and_trace_forwarding PASSED [100%]

======================== 1 passed, 1 warning in 0.68s =========================
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
import express from "express";

export interface MlClient {
  predict(
    features: Record<string, number>,
    headers: { requestId: string; traceparent?: string },
  ): Promise<{ score: number }>;
}

export function createWebBff(mlClient: MlClient, mlServiceUrl: string) {
  const app = express();
  app.use(express.json());

  app.get("/healthz", (_req, res) => {
    res.json({ status: "alive", mlServiceUrl });
  });

  app.post("/api/score", async (req, res) => {
    const requestId = (req.header("x-request-id") ?? "gen-req-1").toString();
    const traceparent = req.header("traceparent");
    try {
      const result = await mlClient.predict(req.body.features ?? {}, {
        requestId,
        traceparent,
      });
      res.json({ ...result, requestId });
    } catch {
      res.status(503).json({
        error: "ml_service_unavailable",
        requestId,
      });
    }
  });

  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` in `E:\Learning\AIA-scratch\ts\`):**
```text
 RUN  v5.1.2 E:/Learning/AIA-scratch/ts

 ✓ test_04_04_monorepo_wiring.test.ts (2 tests) 81ms

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Duration  691ms (import 72%, tests 18%, transform 9%, worker 2%)
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Liveness vs Readiness Probes:** `ml-py` takes longer to boot (loading `scikit-learn` / `onnxruntime` weights into memory). Separate `/healthz` (process alive) from `/readyz` (model + Redis ready) so Docker Compose `depends_on: condition: service_healthy` holds `web-ts` until `ml-py` can actually serve traffic.
- **Internal DNS vs Localhost:** Inside Compose, `web-ts` reaches Python via `http://ml-py:8000` (service name), never `http://localhost:8000`. Always inject `ML_SERVICE_URL` via environment variables.
- **Separate Dependency Graphs:** Keep `pyproject.toml` / `.venv` inside `services/ml-py` and `package.json` inside `apps/web-ts` so Docker BuildKit layer caching invalidates only the service whose lockfile changed.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| `web-ts` starts before `ml-py` finishes loading model | Initial requests fail with `ECONNREFUSED` | Use `/readyz` healthcheck + `depends_on: condition: service_healthy` |
| Unbounded HTTP timeout between `web-ts` and `ml-py` | Node event loop / connection pool exhaustion | Enforce `AbortSignal.timeout(2000)` on BFF calls + return structured `503` |
| Container image bloat from ML wheels | Slow CI builds and cold starts | Multi-stage Dockerfiles (`python:3.14-slim`, `node:22-alpine`), CPU-only ONNX/torch wheels |
| Missing `traceparent` across container hop | Broken distributed traces in Grafana/Jaeger | Forward `X-Request-Id` and W3C `traceparent` headers on every internal HTTP/queue call |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `contracts/contract_schemas.json` parity in CI (see [`./03-shared-schemas-pydantic-and-zod.md`](./03-shared-schemas-pydantic-and-zod.md)) before building container images.
- **Unit & HTTP Tests:** `pytest` + `TestClient` testing `/healthz`, `/readyz` (`200` vs `503`), and `traceparent` receipt; `vitest` + `supertest` testing `X-Request-Id` forwarding and `503` fallback when `ml-py` is down.
- **Compose Smoke Test:** `docker compose up --build -d` + `curl http://localhost:3000/healthz` (`unverified — requires external service`).

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Both `web-ts` and `ml-py` export OTLP spans (`gen_ai.*` attributes + `service.name`) to a shared `otel-collector` service in Compose (live OTLP collector unverified — requires external service).
- **Caching & Queues:** One shared `redis` container handles tenant-scoped `Cache` keys (`web:` and `ml:` prefixes) and `Queue` jobs (BullMQ / `arq`) so local dev mirrors production topology without external cloud dependencies (live Redis unverified — requires external service).

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why is depends_on alone insufficient in Docker Compose for an AI monorepo?</summary>

- **Concise Answer:** `depends_on` without `condition: service_healthy` only waits for the container process to start, not for FastAPI to finish loading ML weights or connecting to Redis.
- **Go Deeper:** Loading embeddings or ONNX/scikit-learn artifacts can take 5–30 seconds. Pairing `/readyz` with `condition: service_healthy` prevents `web-ts` from sending traffic into a booting Python worker.
- **Common Trap:** Using `/healthz` (which always returns `200`) as the Compose healthcheck instead of `/readyz`.
</details>

<details>
<summary>2. [Advanced] How do you structure a polyglot monorepo so CI does not rebuild Python ML containers on every frontend CSS change?</summary>

- **Concise Answer:** Isolate lockfiles and Dockerfiles per service (`apps/web-ts/`, `services/ml-py/`, `workers/`) and use path-filtered CI triggers plus BuildKit layer caching.
- **Go Deeper:** Only changes to `contracts/` or `services/ml-py/` trigger the Python Docker build and `pytest` suite; changes to `apps/web-ts/` only rebuild Node and run `vitest` + contract parity checks against the committed `contracts/` snapshot.
- **Common Trap:** Putting a single root `Dockerfile` or copying the entire monorepo root (`COPY . .`) before dependency installation (`uv sync` / `npm ci`), which busts Docker layer caches on every commit.
</details>

---

## 12. Further Reading
- [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md) — Docker & Compose fundamentals in this repository
- [Docker Compose `depends_on` & Healthcheck Spec](https://docs.docker.com/compose/how-tos/startup-order/)
- [`03-shared-schemas-pydantic-and-zod.md`](./03-shared-schemas-pydantic-and-zod.md)

---

**Navigation:** [Prev: Shared Schemas: Pydantic v2 & Zod](./03-shared-schemas-pydantic-and-zod.md) | [Module Index](./README.md) | [Next: When to Stay in One Language](./05-when-to-stay-in-one-language.md)
