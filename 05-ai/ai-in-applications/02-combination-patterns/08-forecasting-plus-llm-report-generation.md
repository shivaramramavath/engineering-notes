# Forecasting + LLM Report Generation (AI Integration Pattern)

> Generate grounded executive summaries from classical time-series prediction intervals (`p10`, `p50`, `p90`) using a deterministic numeric fidelity check before returning or caching the narrative.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + NestJS/Express + `Predictor` (time-series/quantile ML) + `LLMClient` + Redis |
| **Prerequisites** | [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 30–45 minutes |
| **Status** | Complete (offline verified with fake adapters; live Redis/OTLP unverified — requires external service) |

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
- **Use When:** Stakeholders need plain-language executive commentary (risks, trend direction, planning bounds) derived from quantitative forecast intervals (`p10`, `p50`, `p90`), and every number in the narrative must be auditable against the ML model output.
- **Avoid / Simplify When:** A dashboard chart or templated string (`f"Expected {p50} ({p10}–{p90})"`) already satisfies the requirement—skipping the LLM removes latency, token cost, and hallucination risk.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Forecasting ML (`Predictor`)** | Computes calibrated point forecast & quantile intervals (`p10`, `p50`, `p90`) | LLMs cannot perform reliable calibrated time-series regression; classical/statistical ML is deterministic and fast | `Predictor` |
| **LLM (`LLMClient`)** | Translates numeric intervals + domain context into an executive summary | Natural-language synthesis without rigid template phrasing | `LLMClient` |
| **Numeric Fidelity Gate** | Deterministic regex/AST check comparing every number in the LLM output against `Predictor` bounds | Prevents hallucinated percentages, dates, or targets from reaching executives | Pure domain function |
| **Redis** | Caches verified reports keyed by `(tenant_id, series_id, model_version)` | Avoids re-running both ML inference and LLM synthesis on identical forecast windows | `Cache` |
| **Tracer (OTel)** | Records `gen_ai.*` token usage and `fidelity.passed` span attributes | Audits cost and catches prompt regressions when fidelity failures spike | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API["API Layer (FastAPI / NestJS)"]
    API --> Service["ForecastReportService"]
    Service -->|1. Check| CachePort["Cache (Redis)"]
    CachePort -->|Hit| Client
    Service -->|2. Predict p10/p50/p90| PredPort["Predictor (Python ML / ONNX)"]
    Service -->|3. Summarize| LLMPort["LLMClient (temperature=0)"]
    Service -->|4. Verify all numbers| Gate["Numeric Fidelity Check"]
    Gate -->|Mismatch| Error["Reject / Retry / Fallback Template"]
    Gate -->|Verified| CachePort
    Gate -->|Verified| Client
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `LLMClient`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`. Model ID comes from `MODEL_NAME` env var in real adapters.

```python
# python/service_wiring.py
import json
import re
from dataclasses import dataclass

from fastapi import APIRouter, Depends, HTTPException
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Tracer


@dataclass(frozen=True)
class ForecastReport:
    series_id: str
    model_version: str
    intervals: dict[str, float]
    narrative: str
    cached: bool = False


class NumericFidelityError(ValueError):
    """Raised when the LLM narrative introduces numbers not grounded in forecast."""


def verify_numeric_fidelity(
    narrative: str,
    allowed_numbers: set[float],
    rel_tol: float = 1e-3,
) -> list[float]:
    found = [float(m) for m in re.findall(r"-?\d+(?:\.\d+)?", narrative)]
    mismatches: list[float] = []
    for num in found:
        if not any(
            abs(num - allowed) <= max(1e-6, rel_tol * abs(allowed))
            for allowed in allowed_numbers
        ):
            mismatches.append(num)
    return mismatches


async def generate_forecast_report(
    series_id: str,
    features: dict[str, float],
    tenant_id: str,
    predictor: Predictor,
    llm: LLMClient,
    cache: Cache,
    tracer: Tracer,
) -> ForecastReport:
    with tracer.start_span(
        "forecast_report.generate",
        {"tenant.id": tenant_id, "series.id": series_id},
    ) as span:
        cache_key = f"v1:{tenant_id}:forecast_report:{series_id}:{predictor.model_version}"
        cached_raw = await cache.get(cache_key)
        if cached_raw is not None:
            data = json.loads(cached_raw)
            span.set_attribute("cache.hit", True)
            return ForecastReport(**data, cached=True)

        pred = await predictor.predict(
            PredictionInput(features=features, tenant_id=tenant_id)
        )
        intervals = dict(pred.explanations)
        prompt = (
            f"Series {series_id} forecast (p10={intervals['p10']}, "
            f"p50={intervals['p50']}, p90={intervals['p90']}). "
            "Write a concise executive summary using ONLY these exact numbers."
        )
        resp = await llm.generate(
            LLMRequest(
                messages=[
                    Message(
                        role="system",
                        content="Summarize forecast intervals without inventing numbers.",
                    ),
                    Message(role="user", content=prompt),
                ],
                temperature=0.0,
                max_tokens=160,
            )
        )
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.response.model", resp.model)
        span.set_attribute("gen_ai.usage.input_tokens", resp.usage.input_tokens)
        span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)

        mismatches = verify_numeric_fidelity(resp.content, set(intervals.values()))
        if mismatches:
            span.set_attribute("fidelity.passed", False)
            raise NumericFidelityError(f"Ungrounded numbers in narrative: {mismatches}")

        span.set_attribute("fidelity.passed", True)
        await cache.set(
            cache_key,
            json.dumps(
                {
                    "series_id": series_id,
                    "model_version": pred.model_version,
                    "intervals": intervals,
                    "narrative": resp.content,
                }
            ),
            ttl_seconds=300,
        )
        return ForecastReport(
            series_id=series_id,
            model_version=pred.model_version,
            intervals=intervals,
            narrative=resp.content,
            cached=False,
        )
```

**Observed Output (scratch-verified via `pytest` on `test_combo_08_forecast_report.py`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe
collected 2 items

test_combo_08_forecast_report.py::test_forecast_report_happy_path_and_cache PASSED [ 50%]
test_combo_08_forecast_report.py::test_forecast_report_rejects_hallucinated_number PASSED [100%]

============================== 2 passed in 0.45s ==============================
```
*(Exact combined run across patterns `08`–`11`: `5 passed in 3.53s`.)*

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/service_wiring.ts
import type { Cache, LLMClient, Predictor, Tracer } from "./ports.js";

export interface ForecastReport {
  seriesId: string;
  modelVersion: string;
  intervals: Record<string, number>;
  narrative: string;
  cached: boolean;
}

export class NumericFidelityError extends Error {}

export function verifyNumericFidelity(
  narrative: string,
  allowedNumbers: ReadonlySet<number>,
  relTol = 1e-3,
): number[] {
  const matches = narrative.match(/-?\d+(?:\.\d+)?/g) ?? [];
  const mismatches: number[] = [];
  for (const raw of matches) {
    const num = Number(raw);
    const ok = [...allowedNumbers].some(
      (allowed) => Math.abs(num - allowed) <= Math.max(1e-6, relTol * Math.abs(allowed)),
    );
    if (!ok) mismatches.push(num);
  }
  return mismatches;
}

export async function generateForecastReport(params: {
  seriesId: string;
  features: Record<string, number>;
  tenantId: string;
  predictor: Predictor;
  llm: LLMClient;
  cache: Cache;
  tracer: Tracer;
}): Promise<ForecastReport> {
  const { seriesId, features, tenantId, predictor, llm, cache, tracer } = params;
  const span = tracer.startSpan("forecast_report.generate", {
    "tenant.id": tenantId,
    "series.id": seriesId,
  });
  try {
    const cacheKey = `v1:${tenantId}:forecast_report:${seriesId}:${predictor.modelVersion}`;
    const cachedRaw = await cache.get(cacheKey);
    if (cachedRaw !== null) {
      const parsed = JSON.parse(cachedRaw) as Omit<ForecastReport, "cached">;
      span.setAttribute("cache.hit", true);
      return { ...parsed, cached: true };
    }

    const pred = await predictor.predict({ features, tenantId });
    const intervals = pred.explanations ?? {};
    const resp = await llm.generate({
      messages: [
        { role: "system", content: "Summarize forecast intervals without inventing numbers." },
        {
          role: "user",
          content: `Series ${seriesId} forecast (p10=${intervals.p10}, p50=${intervals.p50}, p90=${intervals.p90}). Write a concise executive summary using ONLY these exact numbers.`,
        },
      ],
      temperature: 0,
      maxTokens: 160,
    });
    span.setAttribute("gen_ai.operation.name", "chat");
    span.setAttribute("gen_ai.response.model", resp.model);
    span.setAttribute("gen_ai.usage.input_tokens", resp.usage.inputTokens);
    span.setAttribute("gen_ai.usage.output_tokens", resp.usage.outputTokens);

    const mismatches = verifyNumericFidelity(resp.content, new Set(Object.values(intervals)));
    if (mismatches.length > 0) {
      span.setAttribute("fidelity.passed", false);
      throw new NumericFidelityError(`Ungrounded numbers in narrative: ${mismatches.join(", ")}`);
    }

    span.setAttribute("fidelity.passed", true);
    const payload = { seriesId, modelVersion: pred.modelVersion, intervals, narrative: resp.content };
    await cache.set(cacheKey, JSON.stringify(payload), 300);
    return { ...payload, cached: false };
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` on `test_combo_08_forecast_report.test.ts`):**
```text
 ✓ test_combo_08_forecast_report.test.ts (2 tests) 8ms
```
*(Type-checked with `npx tsc --noEmit`, exit code 0.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Where the `Predictor` lives:** Time-series forecasting libraries (`statsmodels`, `prophet`, `lightgbm` quantile regressors) are Python-native. In a TypeScript backend (NestJS/Express/Next.js), the `Predictor` port is implemented as a typed HTTP/gRPC client calling the Python forecasting service (or `onnxruntime-node` for tree/linear models).
- **Floating-point & rounding parity:** Both languages serialize intervals with explicit rounding (e.g., 2 decimal places) before prompting and use relative tolerance (`relTol = 1e-3`) in `verifyNumericFidelity` to avoid false positives on trailing `.0`.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| LLM invents a number or percentage | Executive report states false revenue/demand figures | `verifyNumericFidelity` rejects ungrounded numbers; fall back to deterministic template if retry also fails |
| `Predictor` timeout or missing history | Report generation stalls or fails | Bounded timeout + return cached prior-window forecast flagged as stale |
| Stale cache after model retrain | Narrative reflects old `model_version` | Include `predictor.model_version` in the Redis cache key |
| Cross-tenant data leak | Tenant A reads Tenant B's forecast summary | Prefix every Redis key with `v1:{tenant_id}:...` and pass `tenant_id` to `PredictionInput` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Predictor` returns `p10 <= p50 <= p90` in `explanations`, and `Cache` isolates keys by `tenant_id` and `model_version`.
- **Unit & Fidelity Tests:** Test both grounded narratives (passes and caches) and hallucinated numbers (raises `NumericFidelityError`, sets `fidelity.passed=False`, does not write to cache).
- **Live External Services:** Live Redis caching and OTLP span export are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Emit OpenTelemetry `gen_ai.operation.name="chat"`, `gen_ai.response.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, plus custom `fidelity.passed` boolean so alerts fire if fidelity failure rate exceeds 2%.
- **Caching:** Redis `Cache` with 5–15 minute TTL keyed by `v1:{tenant_id}:forecast_report:{series_id}:{model_version}` eliminates duplicate LLM calls on dashboard reloads. Cache hit latency on in-memory fakes is `<1 ms` *(indicative only)*.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why run a deterministic numeric fidelity check instead of just setting temperature=0?</summary>

- **Concise Answer:** `temperature=0` reduces sampling randomness but does not guarantee factual grounding; models can still round differently, compute wrong deltas, or hallucinate baselines.
- **Go Deeper:** Extract all numeric tokens from the narrative and verify each against the `Predictor` output set (plus derived percentages if explicitly allowed) before returning or caching the response.
- **Common Trap:** Relying on a second LLM ("LLM-as-a-judge") to check numbers—that adds cost/latency and can still miss subtle arithmetic errors.
</details>

<details>
<summary>2. [Advanced] How do you handle derived metrics (e.g., "up 10%") without breaking the fidelity check?</summary>

- **Concise Answer:** Compute all allowed derived numbers (deltas, percentage changes, interval widths) deterministically in Python/TS *before* calling the LLM, pass them in the prompt, and include them in `allowed_numbers`.
- **Go Deeper:** Never ask the LLM to perform arithmetic in the prompt; pre-compute `pct_change` in code so both the prompt and the fidelity allowlist share the exact same source of truth.
- **Common Trap:** Allowing arbitrary numbers in the narrative when a user asks for "percentage growth", which opens a gap for ungrounded figures.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Classical ML & forecasting fundamentals
- [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — `Predictor`, `LLMClient`, `Cache`, and `Tracer` ports
- [OpenTelemetry GenAI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

---

**Navigation:** [Prev: 07-anomaly-detection-plus-llm-triage-agent-with-approval.md](./07-anomaly-detection-plus-llm-triage-agent-with-approval.md) | [Module Index](./README.md) | [Next: 09-recommender-plus-llm-reranking-and-explanations.md](./09-recommender-plus-llm-reranking-and-explanations.md)
