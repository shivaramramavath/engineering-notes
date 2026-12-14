# ML Classifier as Router & Guardrail in Front of an LLM (AI Integration Pattern)

> Place fast deterministic rules (PII / prompt-injection regex) and a classical ML `Predictor` in front of `LLMClient` to block unsafe inputs at zero LLM cost and route simple vs complex queries to small vs large models.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + Express + `ml_toolkit` / `scikit-learn` (`Predictor`) + `LLMClient` + Redis (`Cache`) |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md), [`../../machine-learning/README.md`](../../machine-learning/README.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (offline FastAPI + `SklearnPredictor` & Express + `FakePredictor` verified; live Redis/OTLP unverified — requires external service) |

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
- **Use When:** High-volume chat/assistant traffic has a mix of simple FAQs (solvable by a small, cheap model) and complex reasoning queries (requiring a large model), **and** you need sub-10ms pre-LLM PII/injection blocking before tokens leave your boundary.
- **Avoid / Simplify When:** Traffic is low-volume (< 1k requests/day) or every query requires frontier-model reasoning—a router adds operational complexity without meaningful cost savings.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Deterministic Regex/Rules** | Pre-LLM PII & injection filter | Sub-ms, 100% deterministic block on SSNs and known injection patterns (`LLM01:2026`) | Service Layer |
| **`scikit-learn` / `ml_toolkit`** | Complexity / intent router | Sub-10ms `Predictor` routes `small` vs `large` model tier without paying an LLM router call | `Predictor` |
| **LangChain / SDK** | Small & large model execution | Dispatches `LLMRequest(model=target_model)` based on `SMALL_MODEL_NAME` / `LARGE_MODEL_NAME` env vars | `LLMClient` |
| **Redis** | Tier-scoped response cache | Caches responses keyed by `{tenant_id}:{routed_tier}:v1:{hash}` | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client -->|"POST /v1/chat/routed"| API[FastAPI / Express]
    API --> Rules[1. PII & Injection Rules]
    Rules -->|"Match"| Block[422 Blocked - 0 LLM tokens]
    Rules -->|"Pass"| ML[2. Predictor: small vs large]
    ML --> Cache[3. Cache Lookup: tenant:tier:hash]
    Cache -->|"Miss + small"| SmallLLM[LLMClient - SMALL_MODEL_NAME]
    Cache -->|"Miss + large"| LargeLLM[LLMClient - LARGE_MODEL_NAME]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`
- `LLMClient`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes (`SklearnPredictor`, `FakeLLMClient`, `InMemoryCache`, `InMemoryTracer`) from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/pattern_02_03_ml_router_guardrail.py
import hashlib
import json
import os
import re
from typing import Any

from fastapi import FastAPI, HTTPException
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Tracer
from pydantic import BaseModel, Field

PII_SSN_RE = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")
INJECTION_RE = re.compile(r"ignore\s+(all\s+)?previous\s+instructions", re.IGNORECASE)


class RoutedChatBody(BaseModel):
    tenant_id: str = Field(..., min_length=1)
    query: str = Field(..., min_length=1, max_length=2000)
    complexity_hint: float = Field(default=0.2, ge=0.0, le=1.0)
    domain_depth: float = Field(default=0.2, ge=0.0, le=1.0)


class RoutedChatResponse(BaseModel):
    blocked: bool
    block_reason: str | None = None
    routed_tier: str
    model: str
    answer: str
    cache_hit: bool
    trace_id: str


class GuardedRouterService:
    """Runs deterministic rules + ML Predictor before dispatching to small/large LLM."""

    def __init__(
        self,
        predictor: Predictor,
        llm: LLMClient,
        cache: Cache,
        tracer: Tracer,
        small_model: str | None = None,
        large_model: str | None = None,
    ) -> None:
        self._predictor = predictor
        self._llm = llm
        self._cache = cache
        self._tracer = tracer
        self._small_model: str = small_model or os.getenv("SMALL_MODEL_NAME") or "small-fast-v1"
        self._large_model: str = large_model or os.getenv("LARGE_MODEL_NAME") or "large-reasoning-v1"

    async def handle(
        self, tenant_id: str, query: str, complexity_hint: float, domain_depth: float
    ) -> RoutedChatResponse:
        with self._tracer.start_span(
            "guardrail.ml_router",
            {"tenant.id": tenant_id, "gen_ai.operation.name": "chat"},
        ) as span:
            if PII_SSN_RE.search(query):
                span.set_attribute("guardrail.blocked", True)
                span.set_attribute("guardrail.reason", "pii_ssn_detected")
                return RoutedChatResponse(
                    blocked=True,
                    block_reason="pii_ssn_detected",
                    routed_tier="blocked",
                    model="none",
                    answer="Request blocked: remove sensitive SSN before submitting.",
                    cache_hit=False,
                    trace_id=span.trace_id,
                )
            if INJECTION_RE.search(query):
                span.set_attribute("guardrail.blocked", True)
                span.set_attribute("guardrail.reason", "prompt_injection_detected")
                return RoutedChatResponse(
                    blocked=True,
                    block_reason="prompt_injection_detected",
                    routed_tier="blocked",
                    model="none",
                    answer="Request blocked by prompt-injection policy.",
                    cache_hit=False,
                    trace_id=span.trace_id,
                )

            pred = await self._predictor.predict(
                PredictionInput(features={"score_a": complexity_hint, "score_b": domain_depth})
            )
            routed_tier = "large" if pred.probability >= 0.6 else "small"
            target_model = self._large_model if routed_tier == "large" else self._small_model
            span.set_attribute("router.tier", routed_tier)
            span.set_attribute("ml.model_version", pred.model_version)
            span.set_attribute("gen_ai.request.model", target_model)

            digest = hashlib.sha256(query.strip().lower().encode()).hexdigest()[:16]
            cache_key = f"router:{tenant_id}:{routed_tier}:v1:{digest}"
            cached = await self._cache.get(cache_key)
            if cached is not None:
                data: dict[str, Any] = json.loads(cached)
                span.set_attribute("cache.hit", True)
                return RoutedChatResponse(
                    blocked=False,
                    routed_tier=routed_tier,
                    model=str(data["model"]),
                    answer=str(data["answer"]),
                    cache_hit=True,
                    trace_id=span.trace_id,
                )

            llm_resp = await self._llm.generate(
                LLMRequest(messages=[Message(role="user", content=query)], model=target_model)
            )
            span.set_attribute("gen_ai.response.model", llm_resp.model)
            span.set_attribute("gen_ai.usage.input_tokens", llm_resp.usage.input_tokens)
            span.set_attribute("gen_ai.usage.output_tokens", llm_resp.usage.output_tokens)

            await self._cache.set(
                cache_key, json.dumps({"model": llm_resp.model, "answer": llm_resp.content}), ttl_seconds=120
            )
            span.set_attribute("cache.hit", False)
            return RoutedChatResponse(
                blocked=False,
                routed_tier=routed_tier,
                model=llm_resp.model,
                answer=llm_resp.content,
                cache_hit=False,
                trace_id=span.trace_id,
            )


def create_app(service: GuardedRouterService) -> FastAPI:
    app = FastAPI(title="ML Classifier Router & Guardrail")

    @app.post("/v1/chat/routed", response_model=RoutedChatResponse)
    async def routed_chat(body: RoutedChatBody) -> RoutedChatResponse:
        resp = await service.handle(body.tenant_id, body.query, body.complexity_hint, body.domain_depth)
        if resp.blocked:
            raise HTTPException(status_code=422, detail=resp.model_dump())
        return resp

    return app
```

**Observed Output (scratch-verified with `SklearnPredictor`):**
```text
..\AIA-scratch\py\test_02_00_to_03.py::test_02_03_ml_classifier_router_and_guardrail PASSED [100%]
Success: no issues found in 5 source files (mypy --strict)
All checks passed! (ruff check)
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters` (swap `FakePredictor` for `HttpPredictor` or `onnxruntime-node` in production).

```typescript
// typescript/pattern_02_03_ml_router_guardrail.ts
import crypto from "node:crypto";
import express, { type Express, type Request, type Response } from "express";
import { z } from "zod";
import type { Cache, LLMClient, Predictor, Tracer } from "./ports.js";

const PII_SSN_RE = /\b\d{3}-\d{2}-\d{4}\b/;
const INJECTION_RE = /ignore\s+(all\s+)?previous\s+instructions/i;

export class GuardedRouterService {
  private readonly smallModel: string;
  private readonly largeModel: string;

  constructor(
    private readonly predictor: Predictor,
    private readonly llm: LLMClient,
    private readonly cache: Cache,
    private readonly tracer: Tracer,
    smallModel?: string,
    largeModel?: string,
  ) {
    this.smallModel = smallModel ?? process.env.SMALL_MODEL_NAME ?? "small-fast-v1";
    this.largeModel = largeModel ?? process.env.LARGE_MODEL_NAME ?? "large-reasoning-v1";
  }

  async handle(tenantId: string, query: string, complexityHint: number, domainDepth: number) {
    const span = this.tracer.startSpan("guardrail.ml_router", {
      "tenant.id": tenantId,
      "gen_ai.operation.name": "chat",
    });
    try {
      if (PII_SSN_RE.test(query)) {
        span.setAttribute("guardrail.blocked", true);
        return {
          blocked: true,
          blockReason: "pii_ssn_detected",
          routedTier: "blocked" as const,
          model: "none",
          answer: "Request blocked: remove sensitive SSN before submitting.",
          cacheHit: false,
          traceId: span.traceId,
        };
      }
      if (INJECTION_RE.test(query)) {
        span.setAttribute("guardrail.blocked", true);
        return {
          blocked: true,
          blockReason: "prompt_injection_detected",
          routedTier: "blocked" as const,
          model: "none",
          answer: "Request blocked by prompt-injection policy.",
          cacheHit: false,
          traceId: span.traceId,
        };
      }

      const pred = await this.predictor.predict({
        features: { score_a: complexityHint, score_b: domainDepth },
      });
      const routedTier = pred.probability >= 0.6 ? ("large" as const) : ("small" as const);
      const targetModel = routedTier === "large" ? this.largeModel : this.smallModel;
      span.setAttribute("router.tier", routedTier);
      span.setAttribute("ml.model_version", pred.modelVersion);
      span.setAttribute("gen_ai.request.model", targetModel);

      const digest = crypto.createHash("sha256").update(query.trim().toLowerCase()).digest("hex").slice(0, 16);
      const cacheKey = `router:${tenantId}:${routedTier}:v1:${digest}`;
      const cached = await this.cache.get(cacheKey);
      if (cached !== null) {
        const parsed = JSON.parse(cached) as { model: string; answer: string };
        span.setAttribute("cache.hit", true);
        return { blocked: false, routedTier, ...parsed, cacheHit: true, traceId: span.traceId };
      }

      const llmResp = await this.llm.generate({
        messages: [{ role: "user", content: query }],
        model: targetModel,
      });
      span.setAttribute("gen_ai.response.model", llmResp.model);
      span.setAttribute("gen_ai.usage.input_tokens", llmResp.usage.inputTokens);
      span.setAttribute("gen_ai.usage.output_tokens", llmResp.usage.outputTokens);

      await this.cache.set(cacheKey, JSON.stringify({ model: llmResp.model, answer: llmResp.content }), 120);
      span.setAttribute("cache.hit", false);
      return {
        blocked: false,
        routedTier,
        model: llmResp.model,
        answer: llmResp.content,
        cacheHit: false,
        traceId: span.traceId,
      };
    } finally {
      span.end();
    }
  }
}

const RoutedChatSchema = z.object({
  tenantId: z.string().min(1),
  query: z.string().min(1).max(2000),
  complexityHint: z.number().min(0).max(1).default(0.2),
  domainDepth: z.number().min(0).max(1).default(0.2),
});

export function createRouterApp(service: GuardedRouterService): Express {
  const app = express();
  app.use(express.json());
  app.post("/v1/chat/routed", async (req: Request, res: Response) => {
    const parsed = RoutedChatSchema.safeParse(req.body);
    if (!parsed.success) { res.status(400).json({ error: parsed.error.flatten() }); return; }
    const result = await service.handle(
      parsed.data.tenantId, parsed.data.query, parsed.data.complexityHint, parsed.data.domainDepth,
    );
    res.status(result.blocked ? 422 : 200).json(result);
  });
  return app;
}
```

**Observed Output (scratch-verified):**
```text
 ✓ 02-03: ML classifier router and PII guardrail 10ms
```

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Low-Latency Classifier in TS:** Because a router sits on **every** LLM request's critical path, calling a remote Python HTTP service adds network RTT. For TypeScript gateways, exporting the `scikit-learn` router to ONNX and running it in-process via `onnxruntime-node` avoids the extra network hop.
- **Model Config Parity:** Both backends read `SMALL_MODEL_NAME` and `LARGE_MODEL_NAME` from environment variables—never hard-code vendor model IDs in application logic.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| **PII / injection bypasses regex** | Sensitive data reaches external LLM | Layer deterministic regex with a trained ML toxicity/injection classifier and output PII redaction |
| **Router classifier outage** | All chat requests fail | Fail **open** on complexity routing (default to `small` or `large` tier based on SLA), but fail **closed** on security/PII guardrails |
| **Cache key collision across tiers** | Small-model answer served for large-model route | Include `{routed_tier}` in the Redis key (`router:{tenant_id}:{routed_tier}:v1:{hash}`) |
| **Small model low quality on edge cases** | Poor UX on misrouted complex queries | Log user thumbs-down feedback by `router.tier` and `ml.model_version` for router retraining |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Run `GuardedRouterService` against `FakePredictor` and `SklearnPredictor`.
- **Unit & HTTP Tests:** `pytest` + `TestClient` and `vitest` + `supertest` verifying:
  1. SSN (`123-45-6789`) returns `422` with `block_reason="pii_ssn_detected"` and `0` `LLMClient` calls.
  2. Low-complexity inputs route to `small` (`small-fast-v1`); high-complexity inputs route to `large` (`large-reasoning-v1`).
- **External Services:** Live Redis `Cache` and OTLP `Tracer` remain `"unverified (requires external service)"` offline.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** `guardrail.ml_router` span records `guardrail.blocked`, `guardrail.reason`, `router.tier`, `ml.model_version`, `gen_ai.request.model`, `gen_ai.response.model`, and `gen_ai.usage.*`.
- **Cost Control:** Blocking PII/injections before `LLMClient` saves 100% of upstream tokens on invalid requests, and routing 70%+ of routine queries to `SMALL_MODEL_NAME` slashes blended cost per 1k requests.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use a classical ML classifier as an LLM router instead of asking a small LLM to classify query complexity?</summary>

- **Concise Answer:** A `scikit-learn` or ONNX classifier runs in < 5ms at near-zero compute cost and produces calibrated probabilities you can threshold. Calling a small LLM to route adds 150–400ms of TTFT latency and extra token cost on every request.
- **Go Deeper:** Pair TF-IDF or cached embeddings (`05-embeddings-plus-classical-ml-classifier.md`) with `LogisticRegression` or LightGBM for high accuracy on text routing.
- **Common Trap:** Using an LLM-as-router when latency budgets are tight, negating the speed benefit of routing to a small model.
</details>

<details>
<summary>2. [Advanced] Why should security guardrails fail closed while complexity routers fail open?</summary>

- **Concise Answer:** If a PII/toxicity guardrail fails open, sensitive data or policy violations leak to third-party LLM providers. If a complexity router fails open (defaulting to a safe fallback model tier), availability is preserved with only a temporary cost or quality trade-off.
- **Go Deeper:** Track `router.fallback=true` on OTel spans so you notice when the router is degraded and silently inflating LLM spend.
- **Common Trap:** Treating both classifiers with the same fallback policy.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md)
- [`../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md`](../01-single-tool-patterns/00-ml-model-as-a-prediction-api.md)
- [`./02-ml-model-as-a-node-in-a-langgraph-workflow.md`](./02-ml-model-as-a-node-in-a-langgraph-workflow.md)

---

**Navigation:** [Prev: ML Model as a Node in a LangGraph Workflow](./02-ml-model-as-a-node-in-a-langgraph-workflow.md) | [Module Index](./README.md) | [Next: LLM as Feature Extractor for ML](./04-llm-as-feature-extractor-for-ml.md)
