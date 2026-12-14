# Explaining ML Predictions with an LLM (AI Integration Pattern)

> Score an entity with a `Predictor` that returns calibrated probabilities plus top-$k$ feature attributions (SHAP / linear contributions), then pass **only** those computed facts to `LLMClient.generate()` with a deterministic number-grounding guardrail so the narrative never invents numbers.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express + `ml_toolkit` / scikit-learn + `LLMClient` + Redis |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (FastAPI `TestClient` + `ExplainedSklearnPredictor` + Express/Vitest + `tsc --noEmit` verified offline; live Redis/OTLP marked unverified) |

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
- **Use When:** Business users, underwriters, or support agents need plain-English explanations of an ML score (`high_risk`, churn, credit decision) grounded strictly in SHAP or linear feature attributions.
- **Avoid / Simplify When:**
  - An internal dashboard already renders bar charts of `PredictionOutput.explanations`—skip the LLM call entirely.
  - Sub-50 ms latency is required on every score—return the ML prediction synchronously and generate the LLM narrative only on-demand (or via a background queue) when a user clicks "Explain".

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **scikit-learn / SHAP** | Computes `label`, `probability`, and `explanations` | Exact mathematical attributions (never let an LLM guess feature importance) | `Predictor` |
| **`LLMClient`** | Translates top-$k$ attributions into natural language | Turns numeric deltas into concise stakeholder prose | `LLMClient` |
| **Grounding Validator** | Regex + label post-check | Rejects LLM output if it invents unprovided numbers or omits the predicted label | Deterministic Guardrail |
| **Redis** | Caches `(tenant_id, model_version, fact_hash)` | Identical `(label, probability, top_attributions)` payloads reuse cached prose | `Cache` |
| **OpenTelemetry** | Tracks `guardrail.fallback` and `cache.hit` | Alerts when an LLM upgrade causes grounding violations | `Tracer` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client[Client + Features] --> API[FastAPI / Express]
    API --> Predictor[Predictor.predict -> label, prob, explanations]
    Predictor --> TopK[Select Top-K Attributions]
    TopK --> CacheCheck{Redis Cache Hit?}
    CacheCheck -->|Yes| ReturnCached[Return Cached Narrative]
    CacheCheck -->|No| LLM[LLMClient.generate with Grounding Prompt]
    LLM --> Guard[verify_grounded_narrative]
    Guard -->|Pass| CacheSet[Cache.set + Return Narrative]
    Guard -->|Fail| Fallback[Deterministic Template Fallback]
    Fallback --> CacheSet
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (`model_version`, `predict`) — populates `PredictionOutput.explanations`
- `LLMClient` (`generate`)
- `Cache` (`get`, `set`)
- `Tracer` (`start_span`)

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_06_explain_ml_llm.py
import hashlib
import json
import re
from typing import Any

from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Scalar, Tracer

NUMBER_PATTERN = re.compile(r"(?<![a-zA-Z0-9_])-?\d+(?:\.\d+)?(?![a-zA-Z0-9_])")

EXPLANATION_SYSTEM_PROMPT = (
    "You are an ML explanation assistant. Summarize the prediction using ONLY the "
    "provided label, probability, and feature attributions. NEVER invent new numbers, "
    "percentages, or features not present in the JSON payload."
)


def verify_grounded_narrative(narrative: str, allowed_numbers: set[str], expected_label: str) -> tuple[bool, list[str]]:
    """Deterministic guardrail: reject narratives that invent numbers or omit label."""
    violations: list[str] = []
    if expected_label not in narrative:
        violations.append(f"missing_label:{expected_label}")
    for match in NUMBER_PATTERN.findall(narrative):
        if match not in allowed_numbers:
            violations.append(f"ungrounded_number:{match}")
    return (len(violations) == 0, violations)


class ExplainedPredictionService:
    """Composes Predictor (with attributions) -> grounded LLMClient + Cache."""

    def __init__(self, predictor: Predictor, llm: LLMClient, cache: Cache, tracer: Tracer, top_k_features: int = 3) -> None:
        self._predictor = predictor
        self._llm = llm
        self._cache = cache
        self._tracer = tracer
        self._top_k = top_k_features

    async def predict_and_explain(self, features: dict[str, Scalar], tenant_id: str) -> dict[str, Any]:
        with self._tracer.start_span("explained_ml.predict_and_explain", {"tenant.id": tenant_id, "ml.model_version": self._predictor.model_version}) as span:
            pred = await self._predictor.predict(PredictionInput(features=features, tenant_id=tenant_id))
            sorted_contribs = sorted(pred.explanations.items(), key=lambda kv: abs(kv[1]), reverse=True)[: self._top_k]
            top_explanations = dict(sorted_contribs)

            fact_payload = {
                "label": pred.label,
                "probability": pred.probability,
                "model_version": pred.model_version,
                "top_attributions": top_explanations,
            }
            cache_digest = hashlib.sha256(json.dumps(fact_payload, sort_keys=True).encode("utf-8")).hexdigest()[:16]
            cache_key = f"explain_ml:{tenant_id}:{pred.model_version}:{cache_digest}"

            cached = await self._cache.get(cache_key)
            if cached is not None:
                span.set_attribute("cache.hit", True)
                return {**json.loads(cached), "cached": True}

            span.set_attribute("cache.hit", False)
            resp = await self._llm.generate(
                LLMRequest(
                    messages=[
                        Message(role="system", content=EXPLANATION_SYSTEM_PROMPT),
                        Message(role="user", content=f"Explain this prediction:\n{json.dumps(fact_payload)}"),
                    ],
                    temperature=0.0,
                )
            )
            allowed = {str(pred.probability)} | {str(v) for v in top_explanations.values()}
            grounded, violations = verify_grounded_narrative(resp.content, allowed_numbers=allowed, expected_label=str(pred.label))
            narrative = resp.content
            if not grounded:
                span.set_attribute("guardrail.fallback", True)
                parts = [f"{k} ({v:+.4f})" for k, v in top_explanations.items()]
                narrative = f"Prediction is {pred.label} (probability {pred.probability}). Top drivers: {', '.join(parts)}."

            result = {**fact_payload, "narrative": narrative, "grounded": grounded, "violations": violations, "cached": False}
            await self._cache.set(cache_key, json.dumps(result), ttl_seconds=300)
            return result
```

**Observed Output (scratch-verified with FastAPI `TestClient` + `ExplainedSklearnPredictor`):**
```text
test_02_06_explain_ml_llm.py::test_grounded_explanation_passes_guardrail PASSED [ 60%]
test_02_06_explain_ml_llm.py::test_hallucinated_number_triggers_deterministic_fallback PASSED [ 70%]
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/pattern_02_06_explain_ml_llm.ts
import crypto from "node:crypto";
import type { Cache, LLMClient, Predictor, Scalar, Tracer } from "./ports";

const NUMBER_PATTERN = /(?<![a-zA-Z0-9_])-?\d+(?:\.\d+)?(?![a-zA-Z0-9_])/g;

export function verifyGroundedNarrative(
  narrative: string,
  allowedNumbers: Set<string>,
  expectedLabel: string,
): { grounded: boolean; violations: string[] } {
  const violations: string[] = [];
  if (!narrative.includes(expectedLabel)) violations.push(`missing_label:${expectedLabel}`);
  for (const num of narrative.match(NUMBER_PATTERN) ?? []) {
    if (!allowedNumbers.has(num)) violations.push(`ungrounded_number:${num}`);
  }
  return { grounded: violations.length === 0, violations };
}

export class ExplainedPredictionService {
  constructor(
    private readonly predictor: Predictor,
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    private readonly topK = 3,
    private readonly ttlSeconds = 300,
  ) {}

  async predictAndExplain(features: Record<string, Scalar>, tenantId: string): Promise<Record<string, unknown>> {
    const span = this.tracer.startSpan("explained_ml.predict_and_explain", {
      "tenant.id": tenantId,
      "ml.model_version": this.predictor.modelVersion,
    });
    try {
      const pred = await this.predictor.predict({ features, tenantId });
      const topEntries = Object.entries(pred.explanations ?? {})
        .sort((a, b) => Math.abs(b[1]) - Math.abs(a[1]))
        .slice(0, this.topK);
      const topAttributions = Object.fromEntries(topEntries);
      const factPayload = { label: pred.label, probability: pred.probability, modelVersion: pred.modelVersion, topAttributions };
      const digest = crypto.createHash("sha256").update(JSON.stringify(factPayload)).digest("hex").slice(0, 16);
      const key = `explain_ml:${tenantId}:${pred.modelVersion}:${digest}`;

      const cached = await this.cache.get(key);
      if (cached !== null) {
        span.setAttribute("cache.hit", true);
        return { ...JSON.parse(cached), cached: true };
      }

      span.setAttribute("cache.hit", false);
      const resp = await this.llm.generate({
        messages: [
          { role: "system", content: "Summarize the ML prediction using ONLY provided numbers and feature attributions." },
          { role: "user", content: JSON.stringify(factPayload) },
        ],
        temperature: 0,
      });

      const allowed = new Set<string>([String(pred.probability), ...Object.values(topAttributions).map(String)]);
      const check = verifyGroundedNarrative(resp.content, allowed, String(pred.label));
      let narrative = resp.content;
      if (!check.grounded) {
        span.setAttribute("guardrail.fallback", true);
        const parts = topEntries.map(([k, v]) => `${k} (${v >= 0 ? "+" : ""}${v})`);
        narrative = `Prediction is ${pred.label} (probability ${pred.probability}). Top drivers: ${parts.join(", ")}.`;
      }

      const result = { ...factPayload, narrative, grounded: check.grounded, violations: check.violations, cached: false };
      await this.cache.set(key, JSON.stringify(result), this.ttlSeconds);
      return result;
    } finally {
      span.end();
    }
  }
}
```

**Observed Output (scratch-verified with Vitest + `supertest` + `tsc --noEmit`):**
```text
 ✓ test_02_06_explain_ml_llm.test.ts (1 test) 77ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **SHAP / Attribution Computation:** Python computes `explanations` alongside `predict()` inside the FastAPI ML service (using linear coefficients or `shap.TreeExplainer`), returning `PredictionOutput.explanations` over HTTP so TypeScript never needs to run SHAP natively.
- **Guardrail Parity:** Both Python and TypeScript run the identical `verify_grounded_narrative` regex check before returning or caching the LLM response.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| LLM invents a percentage or count (`99.9%`, `42 logins`) | Misleads operators/customers | `verify_grounded_narrative` detects ungrounded numbers and swaps in deterministic template |
| LLM contradicts predicted label | Compliance/trust failure | Assert `expected_label in narrative`; fall back on mismatch |
| LLM timeout / 429 | Prediction blocked by explanation | Serve ML prediction first or fall back immediately to deterministic template |
| Too many features in prompt | High token cost & noisy prose | Slice to `top_k` by `abs(contribution)` before calling `LLMClient` |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Verify `Predictor` populates `explanations: dict[str, float]` and `ExplainedPredictionService` preserves `label` and `probability`.
- **Unit & HTTP Tests:**
  - Grounded LLM reply passes `verify_grounded_narrative` (`grounded: true`, `violations: []`) and caches on second call.
  - Hallucinated LLM reply (`"99.9% certainty due to 42 logins"`) triggers `grounded: false` and deterministic fallback narrative.
- **Live External Dependencies:** Live Redis and OTLP exporter are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Track `guardrail.fallback` boolean attribute on `explained_ml.predict_and_explain` spans so you can alert if fallback rate spikes.
- **Caching:** Cache keyed by `explain_ml:{tenant_id}:{model_version}:{sha256(fact_payload)}` avoids re-generating prose for identical attribution summaries (*indicative only*).
- **Cost Control:** Send only the compact `top_k` JSON (`top_attributions`) rather than raw user documents.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why not ask the LLM to compute feature importance directly from the raw input features?</summary>

- **Concise Answer:** LLMs cannot reliably reconstruct a scikit-learn/XGBoost decision boundary and will hallucinate plausible-sounding but mathematically false reasons.
- **Go Deeper:** Compute exact attributions (SHAP or linear log-odds) in Python inside `Predictor`, then restrict the LLM to verbalizing those numbers.
- **Common Trap:** Allowing the LLM to output percentages like `"85% confidence"` when `probability` is `0.85`—normalize formatting or include both representations in `allowed_numbers` if you permit percentages.
</details>

<details>
<summary>2. [Advanced] How do you handle `verify_grounded_narrative` when feature names themselves contain digits (e.g., `tickets_30d`)?</summary>

- **Concise Answer:** Use negative lookbehind/lookahead (`(?<![a-zA-Z0-9_])...(?![a-zA-Z0-9_])`) so digits embedded inside identifiers like `tickets_30d` are not flagged as ungrounded standalone numbers.
- **Go Deeper:** Even better, return structured JSON (`{"summary": "..."}`) and validate numeric tokens against `allowed_numbers` before rendering.
- **Common Trap:** Using a naive `\d+` regex that false-positives on `tickets_30d` or `v1`.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Model interpretability & feature attributions
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md) — Serving `Predictor` over FastAPI

---

**Navigation:** [Prev: Embeddings + ML Clustering, Classification & Anomaly Detection](./05-embeddings-plus-ml-clustering-classification-and-anomaly-detection.md) | [Module Index](./README.md) | [Next: Anomaly Detection + LLM Triage Agent with Approval](./07-anomaly-detection-plus-llm-triage-agent-with-approval.md)
