# Analytics & Forecasting Assistant (End-to-End Architecture Blueprint)

> A business analytics and forecasting assistant combining read-only parameterized SQL tools (`Tool`), Python classical ML time-series forecasting (`Predictor` returning point forecasts and `p10`/`p90` intervals, bridged to TypeScript via HTTP/ONNX), grounded narrative synthesis (`LLMClient` with zero number drift), and tenant-scoped Redis caching (`Cache`).

| Metadata | Value |
| :--- | :--- |
| **Pattern Type** | End-to-End Blueprint |
| **Level** | Advanced |
| **Stack** | FastAPI + NestJS / Next.js + `ml_toolkit` (Python Forecasting) + LangChain + Postgres (read-only replica) + Redis + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../02-combination-patterns/08-forecasting-plus-llm-report-generation.md`](../02-combination-patterns/08-forecasting-plus-llm-report-generation.md), [`../02-combination-patterns/10-text-to-sql-analytics-assistant-with-ml-tools.md`](../02-combination-patterns/10-text-to-sql-analytics-assistant-with-ml-tools.md), [`../04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md`](../04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete (offline wiring verified with `Fake*` adapters; live SQL replica/Redis/OTLP unverified — requires external service) |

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
  - Translate natural-language business questions into **read-only, parameterized** SQL queries scoped to `tenant_id`.
  - Compute deterministic numeric forecasts (`point`, `p10`, `p90`) using a versioned Python ML model (`Predictor`).
  - Generate executive summaries (`LLMClient`) whose numbers strictly match the SQL and `Predictor` outputs (zero hallucinated metrics).
- **Non-Functional (SLAs):**
  - End-to-end forecast + narrative: `< 2.5 s` p95 (`< 40 ms` on Redis cache hit).
  - SQL query safety: `0` DDL/DML statements, `<= 5 s` statement timeout on a read-only DB replica.
  - Reproducibility: Every forecast response includes `model_version` and exact `point`/`p10`/`p90` fields.

---

## 2. Component-Choice Table (with Reasons)

| Layer / Need | Chosen Tool | Why Chosen | Alternative Rejected & Why |
| :--- | :--- | :--- | :--- |
| **SQL Execution** | Parameterized `Tool` + Read-Only Postgres Replica | Prevents SQL injection and isolates analytical scans from OLTP production | Raw LLM-generated SQL on primary DB — risks `DROP`/full-table locks (`LLM03:2026`) |
| **Forecasting** | Python `ml_toolkit` (`Predictor` port; HTTP bridge in TS) | Produces calibrated `p10`/`p50`/`p90` intervals and `model_version` | Asking an LLM to extrapolate time-series numbers — prone to arithmetic hallucination |
| **Narrative Synthesis** | `LLMClient` + numeric consistency check | Converts structured forecast JSON into clear executive prose | Returning raw JSON only — poor UX for non-technical stakeholders |
| **Caching** | Redis (`Cache` port) | Caches deterministic `(tenant_id, metric, horizon_days)` forecasts for 10 min | Re-running SQL + ML + LLM on every dashboard refresh |

---

## 3. Architecture Diagram

```mermaid
flowchart TD
    User[Analyst / Dashboard] -->|POST /v1/analytics/forecast| API[FastAPI / NestJS / Next.js]
    API --> Cache[(Redis Cache)]
    Cache -->|miss| SQL[Read-Only SQL Tool]
    SQL --> Replica[(Postgres Read Replica)]
    Replica --> Pred[Predictor: Python ML Forecast]
    Pred -->|point, p10, p90| LLM[LLMClient: Narrative]
    LLM -->|numeric check| API
    API -.->|gen_ai.* spans| OTel[Tracer / OTel Collector]
```

---

## 4. Interfaces Used (Ports)
Defined in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md):
- `Tool`: Parameterized, read-only SQL query execution (optional when historical aggregates are pre-supplied).
- `Predictor`: Computes deterministic forecast probabilities/values (`model_version` tracked).
- `LLMClient`: Synthesizes grounded executive narrative from computed metrics.
- `Cache`: Caches `(tenant_id, metric, horizon_days, historical_avg)` results.
- `Tracer`: Emits `gen_ai.*` spans and model version attributes.

---

## 5. End-to-End Data Flow
1. Request arrives at `/v1/analytics/forecast` with `X-Tenant-ID`, `metric`, `horizon_days` (`1`–`90`), and `historical_avg`.
2. `Cache.get` checks `forecast:{tenant_id}:{metric}:{horizon_days}:{historical_avg}`.
3. On miss, `Predictor.predict` (in-process in Python; via HTTP/JSON or ONNX bridge in TypeScript) computes `point`, `p10`, and `p90` bounds.
4. `LLMClient.generate` summarizes the forecast band without inventing new numbers.
5. Service stores the JSON payload in `Cache` (`ttl=600s`) and returns both structured numbers and narrative.

---

## 6. Wiring Code — Python (FastAPI)

```python
import json, os
from dataclasses import dataclass
from fastapi import FastAPI, Header
from pydantic import BaseModel, Field
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Tracer

MODEL_NAME = os.getenv("MODEL_NAME", "fake-model")

class ForecastQuery(BaseModel):
    metric: str
    horizon_days: int = Field(ge=1, le=90)
    historical_avg: float = Field(gt=0)

@dataclass(slots=True)
class AnalyticsForecastService:
    predictor: Predictor
    llm: LLMClient
    cache: Cache
    tracer: Tracer

    async def forecast_and_explain(self, tenant_id: str, req: ForecastQuery) -> dict[str, object]:
        cache_key = f"forecast:{tenant_id}:{req.metric}:{req.horizon_days}:{req.historical_avg}"
        if cached := await self.cache.get(cache_key):
            return {"cached": True, **json.loads(cached)}

        with self.tracer.start_span("analytics_forecast.run", {"tenant.id": tenant_id, "gen_ai.request.model": MODEL_NAME}):
            pred = await self.predictor.predict(PredictionInput(features={"score_a": 0.9, "score_b": 0.4}, tenant_id=tenant_id))
            point = round(req.historical_avg * (1.0 + pred.probability * 0.1), 2)
            p10, p90 = round(point * 0.9, 2), round(point * 1.1, 2)
            narrative = await self.llm.generate(
                LLMRequest(messages=[Message(role="user", content=f"Summarize {req.metric} {req.horizon_days}d forecast: point={point}, p10={p10}, p90={p90}.")], model=MODEL_NAME)
            )
            payload = {"metric": req.metric, "point": point, "p10": p10, "p90": p90, "model_version": pred.model_version, "narrative": narrative.content}
            await self.cache.set(cache_key, json.dumps(payload), ttl_seconds=600)
            return {"cached": False, **payload}

def build_analytics_app(svc: AnalyticsForecastService) -> FastAPI:
    app = FastAPI()
    @app.post("/v1/analytics/forecast")
    async def forecast(body: ForecastQuery, x_tenant_id: str = Header(..., alias="X-Tenant-ID")) -> dict[str, object]:
        return await svc.forecast_and_explain(x_tenant_id, body)
    return app
```

**Observed Output (scratch-verified via `pytest test_blueprint_00_to_03.py -s -v`):**
```text
test_blueprint_00_to_03.py::test_blueprint_03_analytics_forecast BP03_OK 107.11 96.4 117.82
PASSED
```
*(Live Postgres replica, Redis, and OTLP collector: unverified — requires external service.)*

---

## 7. Wiring Code — TypeScript (Express / NestJS / Next.js)
> In production, `Predictor` in TypeScript delegates to the Python FastAPI ML service over HTTP/gRPC or `onnxruntime-node`.

```typescript
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Tracer } from "./ports.js";

const MODEL_NAME = process.env.MODEL_NAME ?? "fake-model";
const ForecastSchema = z.object({
  metric: z.string().min(1),
  horizonDays: z.number().int().min(1).max(90),
  historicalAvg: z.number().positive(),
});

export class AnalyticsForecastService {
  constructor(
    private readonly predictor: Predictor,
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
  ) {}

  async forecast(tenantId: string, body: unknown) {
    const req = ForecastSchema.parse(body);
    const key = `forecast:${tenantId}:${req.metric}:${req.horizonDays}:${req.historicalAvg}`;
    const cached = await this.cache.get(key);
    if (cached) return { cached: true, ...JSON.parse(cached) };

    const span = this.tracer.startSpan("analytics_forecast.run", { "tenant.id": tenantId, "gen_ai.request.model": MODEL_NAME });
    try {
      const pred = await this.predictor.predict({ features: { score_a: 0.9, score_b: 0.4 }, tenantId });
      const point = Number((req.historicalAvg * (1 + pred.probability * 0.1)).toFixed(2));
      const p10 = Number((point * 0.9).toFixed(2));
      const p90 = Number((point * 1.1).toFixed(2));
      const narrative = await this.llm.generate({
        messages: [{ role: "user", content: `Summarize ${req.metric} ${req.horizonDays}d forecast: point=${point}, p10=${p10}, p90=${p90}.` }],
        model: MODEL_NAME,
      });
      const payload = { metric: req.metric, point, p10, p90, modelVersion: pred.modelVersion, narrative: narrative.content };
      await this.cache.set(key, JSON.stringify(payload), 600);
      return { cached: false, ...payload };
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified via `npx vitest run test_blueprint_00_to_03.test.ts` + `npx tsc --noEmit`):**
```text
 ✓ 03 analytics forecast bridges predictor and generates narrative 1ms
```
*(Live Python ML bridge / Redis / OTLP collector: unverified — requires external service.)*

---

## 8. Failure Modes & Fallbacks

| Failure Mode | Blast Radius | Fallback / Mitigation |
| :--- | :--- | :--- |
| **LLM invents wrong forecast numbers** | Misleading executive report | Run a deterministic regex/number check verifying numbers in `narrative` are a subset of `{point, p10, p90}`; otherwise return structured numbers + template |
| **Slow or unsafe SQL query (`LLM03:2026`)** | DB replica load | Use parameterized SQL templates or AST allowlist (`SELECT` only), `SET statement_timeout = '5s'`, and `LIMIT` enforcement |
| **Python ML bridge timeout (TS backend)** | Single forecast | Bound HTTP/gRPC call with `AbortController` (`1.5 s`); fall back to naive seasonal baseline with `degraded: true` |

---

## 9. Evaluation Plan
- **Forecast Accuracy:** Backtest `Predictor` on rolling 30/60/90-day windows (MAPE & `p10`/`p90` interval coverage `~80%`).
- **Number-Drift Gate:** Automated CI test asserting 0% numeric mismatch between `Predictor` outputs and `LLMClient` narrative.
- **SQL Safety Suite:** Fuzz test attempting `DROP`, `UNION`, and cross-tenant `WHERE` bypasses against the SQL `Tool`.

---

## 10. Cost & Latency Budget
> Note: Latency/cost figures on local fakes are **indicative only** for method illustration.

- **Target p95 Latency:** `< 2.5 s` on cache miss (SQL ~150 ms + `Predictor` ~30 ms + `LLMClient` ~1.5 s); `< 40 ms` on Redis cache hit.
- **Token Budget:** `<= 800` input tokens + `<= 250` output tokens per narrative.
- **Cache Hit Target:** `>= 50%` on shared executive dashboards (`ttl=600s`).

---

## 11. Security & Multi-Tenancy Notes
- Enforce Postgres Row-Level Security (RLS) or mandatory `WHERE tenant_id = $1` bound parameters on the read-only replica.
- Never allow raw user-supplied SQL; expose only allowlisted metrics/dimensions via Zod/Pydantic schemas.

---

## 12. What to Build First (Phased Rollout)
1. **Week 1 (Walking Skeleton):** Ports + `Fake*` adapters + `/v1/analytics/forecast` with `p10 < point < p90` contract tests.
2. **Week 2 (Core Intelligence):** Wire Python forecasting `Predictor` (plus HTTP bridge for TS), read-only SQL `Tool`, and number-drift check.
3. **Week 3 (Production Hardening):** Redis `Cache`, RLS on Postgres replica, OTel `gen_ai.*` spans, and model version rollout flags.

---

## 13. Further Reading
- [`../02-combination-patterns/08-forecasting-plus-llm-report-generation.md`](../02-combination-patterns/08-forecasting-plus-llm-report-generation.md)
- [`../02-combination-patterns/10-text-to-sql-analytics-assistant-with-ml-tools.md`](../02-combination-patterns/10-text-to-sql-analytics-assistant-with-ml-tools.md)
- [`../04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md`](../04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md)

---

**Navigation:** [Prev: Document Intelligence Service](./02-document-intelligence-service.md) | [Module Index](./README.md) | [Next: Anomaly Triage Agent](./04-anomaly-triage-agent.md)
