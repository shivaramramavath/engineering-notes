# Scaling and Capacity Planning (AI Integration Pattern)

> Size AI systems for token-per-minute (TPM) quotas, KV-cache/memory limits, adaptive batching, Redis semantic/exact caching, and queue-depth backpressure (`429` / `503`) rather than naive RPS alone.

| Metadata | Value |
| :--- | :--- |
| **Category** | Integration Concern |
| **Level** | Advanced |
| **Tools Involved** | FastAPI + Express/NestJS + Redis (Rate Limit / Cache / Queue) + `Predictor` / `LLMClient` |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../../07-cs-fundamentals/system-design-fundamentals/README.md) |
| **Time to Implement** | 25–40 minutes |
| **Status** | Complete (offline `pytest` + `vitest` + `tsc --noEmit` verified for TPM limiter & queue backpressure; live Redis/OTLP/GPU benchmarks marked unverified) |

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
  - Upstream LLM providers enforce strict TPM/RPM quotas and one noisy tenant can starve all other tenants.
  - Long-running streams hold open HTTP connections, risking event-loop or worker-pool exhaustion under burst traffic.
  - Classical ML (`Predictor.predict_batch`) or `Embedder.embed_batch` throughput improves 5–10x with micro-batching.
- **Avoid / Simplify When:** Low-traffic internal tools (`< 10 RPM`) where a simple per-user rate limit and provider retry-with-backoff suffice.

---

## 2. Component-Choice & Role Table

| Mechanism / Component | Capacity Bottleneck Addressed | Why This Approach | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Tenant Token Limiter (`429`)** | Upstream TPM/RPM quota exhaustion | Enforces per-tenant token budgets before calling `LLMClient` | `Cache` (Redis token bucket) |
| **Queue-Depth Shedding (`503`)** | Worker pool / memory saturation | Rejects excess work with `Retry-After` instead of OOMing workers | `Queue` |
| **Redis Exact / Semantic Cache** | Repeated prompts & high P95 latency | Eliminates redundant `LLMClient` / `Predictor` calls | `Cache` |
| **Micro-Batching (`predict_batch`)** | Per-request overhead on ML/Embedder | Amortizes BLAS/ONNX/HTTP overhead across `N` items | `Predictor`, `Embedder` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req[Tenant Request] --> Depth{Queue Depth < Max?}
    Depth -->|No| S503[503 Retry-After]
    Depth -->|Yes| Lim{Tenant TPM OK?}
    Lim -->|No| S429[429 Retry-After]
    Lim -->|Yes| Cache{Redis Cache Hit?}
    Cache -->|Hit| Fast[Return Cached]
    Cache -->|Miss| Exec[LLMClient / Batch Predictor]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Cache`
- `Queue`
- `LLMClient`
- `Predictor`
- `Embedder`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# py/test_03_06_to_10.py (excerpt: per-tenant token limiter + queue-depth backpressure)
from fastapi import FastAPI
from fastapi.responses import JSONResponse


class TenantTokenLimiter:
    def __init__(self, max_tokens: int) -> None:
        self.max_tokens = max_tokens
        self.used: dict[str, int] = {}

    def consume(self, tenant_id: str, tokens: int) -> bool:
        current = self.used.get(tenant_id, 0)
        if current + tokens > self.max_tokens:
            return False
        self.used[tenant_id] = current + tokens
        return True


def create_capacity_app(limiter: TenantTokenLimiter, queue_depth: dict[str, int], max_depth: int) -> FastAPI:
    app = FastAPI()

    @app.post("/v1/generate")
    def generate(tenant_id: str = "t1", est_tokens: int = 60) -> JSONResponse:
        if queue_depth["value"] >= max_depth:
            return JSONResponse({"error": "overloaded"}, status_code=503, headers={"Retry-After": "5"})
        if not limiter.consume(tenant_id, est_tokens):
            return JSONResponse({"error": "tpm_exceeded"}, status_code=429, headers={"Retry-After": "10"})
        return JSONResponse({"status": "ok"})

    return app
```

**Observed Output (scratch-verified via `pytest` + `TestClient`):**
```text
test_03_06_to_10.py::test_10_scaling_rate_limit_and_backpressure PASSED  [100%]
```
*(Live Redis distributed token bucket and GPU/CPU load benchmarks: unverified (requires external service).)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// ts/test_03_06_to_10.test.ts (excerpt: Express tenant TPM limiter + 503 backpressure)
import express from "express";

export function createCapacityApp(maxTokens: number, getQueueDepth: () => number, maxDepth: number) {
  const used = new Map<string, number>();
  const app = express();

  app.post("/v1/generate", (req, res) => {
    if (getQueueDepth() >= maxDepth) {
      res.status(503).setHeader("Retry-After", "5").json({ error: "overloaded" });
      return;
    }
    const tenantId = String(req.query.tenantId ?? "t1");
    const estTokens = Number(req.query.estTokens ?? 60);
    const curr = used.get(tenantId) ?? 0;
    if (curr + estTokens > maxTokens) {
      res.status(429).setHeader("Retry-After", "10").json({ error: "tpm_exceeded" });
      return;
    }
    used.set(tenantId, curr + estTokens);
    res.json({ status: "ok" });
  });
  return app;
}
```

**Observed Output (scratch-verified via `vitest` + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_03_06_to_10.test.ts > 03-integration-concerns (06-10) > 10: tenant token limiter and queue backpressure 47ms
```
*(Live Redis sliding-window limiter: unverified (requires external service).)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Concurrency Model:** TypeScript/Node handles thousands of concurrent open SSE connections on a single event loop with low memory overhead; Python `uvicorn` workers consume more RAM per process, especially when holding ML models—scale them independently.
- **Batching Across Languages:** When TypeScript receives bursty scoring requests, coalesce them into `predictBatch` calls to the Python ML service rather than firing 100 individual HTTP requests.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **Noisy-neighbor tenant exhausts shared TPM** | All tenants receive upstream `429`s | Enforce per-tenant Redis token-bucket quotas (`429 Retry-After`) before calling `LLMClient` |
| **Unbounded queue growth during outage** | OOM crash and multi-hour stale backlog | Shed load with `503 Retry-After` when `queue_depth >= max_depth` |
| **Blind client retries amplify thundering herd** | Cascading outage | Return `Retry-After` headers and use exponential backoff with full jitter |
| **Autoscaling on CPU alone for I/O-bound LLM API** | Pods never scale during slow streams | Scale API pods on active concurrent connections / queue depth, not CPU% |

---

## 9. Test Plan & Contract Verification
- **TPM Quota Test:** Send two `60`-token requests for `t1` with `max_tokens=100`; assert first returns `200` and second returns `429` with `Retry-After: 10`.
- **Backpressure Test:** Set `queue_depth == max_depth`; assert `POST /v1/generate` returns `503` with `Retry-After: 5`.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Track `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, queue depth, and `429`/`503` rejection counts in OTel metrics (*OTLP export unverified (requires external service)*).
- **Caching & Cost Control:** Redis caching with tenant- and version-scoped keys cuts upstream token spend and protects TPM headroom during traffic spikes.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why is RPS (requests per second) a poor capacity metric for LLM services compared to TPM and concurrency?</summary>

- **Concise Answer:** A 10-token classification request and a 12,000-token RAG summary both count as 1 RPS, yet differ by 1000x in upstream TPM quota and connection hold time.
- **Go Deeper:** Size rate limiters in estimated tokens per minute (TPM) and autoscale API gateways on concurrent open streams / queue depth rather than CPU utilization.
- **Common Trap:** Setting Kubernetes HPA solely on CPU `70%` for an I/O-bound LLM proxy.
</details>

<details>
<summary>2. [Advanced] How do you prevent a retry storm when an upstream LLM provider starts returning 429s?</summary>

- **Concise Answer:** Shed excess load early at the gateway (`503 Retry-After`), enforce per-tenant token buckets (`429`), use circuit breakers with fallback models/cached responses, and apply exponential backoff with jitter.
- **Go Deeper:** In worker fleets (`BullMQ` / `arq`), move rate-limited jobs to a delayed state rather than busy-looping retries.
- **Common Trap:** Retrying synchronously inside the HTTP handler 3–5 times without jitter, multiplying upstream load by 5x.
</details>

---

## 12. Further Reading
- [`../../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../../07-cs-fundamentals/system-design-fundamentals/README.md)
- [`./08-deployment-topologies.md`](./08-deployment-topologies.md)

---

**Navigation:** [Prev: Security](./09-security.md) | [Module Index](./README.md) | [Next: Language Bridging](../04-language-bridging/README.md)
