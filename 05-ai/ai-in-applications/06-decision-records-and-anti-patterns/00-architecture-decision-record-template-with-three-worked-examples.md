# Architecture Decision Record (ADR) Template & Three Worked Examples

> A lightweight, AI-specific ADR template plus three complete worked ADRs covering ML-vs-LLM routing, Python sidecar vs `onnxruntime-node`, and LangGraph `StateGraph` + Postgres vs LangChain `create_agent` for HITL workflows.

| Metadata | Value |
| :--- | :--- |
| **Category** | Decision Records & Architecture Governance |
| **Level** | Intermediate / Advanced |
| **Tools Involved** | FastAPI + Express/NestJS + `ml_toolkit` + `onnxruntime-node` + LangChain + LangGraph + Redis |
| **Prerequisites** | [`../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md), [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (routing wiring verified offline with fakes; Postgres/Redis/ONNX live runtime unverified—requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [AI ADR Template & Three Worked Examples](#5-ai-adr-template--three-worked-examples)
6. [Python Implementation (FastAPI / Service Layer)](#6-python-implementation-fastapi--service-layer)
7. [TypeScript Implementation (Express / NestJS / Next.js)](#7-typescript-implementation-express--nestjs--nextjs)
8. [Python vs TypeScript Differences & Language Bridging](#8-python-vs-typescript-differences--language-bridging)
9. [Failure Modes, Retries & Guardrails](#9-failure-modes-retries--guardrails)
10. [Test Plan & Contract Verification](#10-test-plan--contract-verification)
11. [Observability, Caching & Cost Control](#11-observability-caching--cost-control)
12. [Interview Questions](#12-interview-questions)
13. [Further Reading](#13-further-reading)

---

## 1. When to Use (and When NOT to Use)
- **Use When:** Choosing between competing AI/ML architectures (e.g., classical ML vs LLM, in-process ONNX vs Python microservice, stateful `StateGraph` vs `create_agent`) where latency, cost, compliance, or operational complexity create lasting trade-offs.
- **Avoid / Simplify When:** Making trivial, easily reversible local choices (e.g., renaming a DTO field or adjusting a prompt template string that is already versioned behind `LLMClient`).

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **ADR Markdown Log (`docs/adr/`)** | Immutable decision history | Captures context, cost/latency drivers, and revisit triggers alongside code | N/A |
| **Classical ML (`ml_toolkit` / ONNX)** | Fast, deterministic routing/scoring | Sub-10 ms p99 latency, $0 marginal token cost, calibrated probabilities | `Predictor` |
| **LLM (`LLMClient`)** | Ambiguous/long-tail fallback | Handles unseen phrasing without retraining when ML confidence is low | `LLMClient` |
| **LangGraph `StateGraph` + Postgres** | Durable HITL orchestration | Native `interrupt()` + persistent checkpoints across hours/days | `AgentRunner` |
| **Redis** | Tenant-scoped decision cache | Sub-ms lookup for repeated ticket/request classifications | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req[HTTP Request] --> CacheCheck{Redis Cache Hit?}
    CacheCheck -- Yes --> Resp[Return Cached Route]
    CacheCheck -- No --> Pred[Predictor Port: ML Classifier]
    Pred --> Gate{Confidence >= 0.85 or <= 0.15?}
    Gate -- Yes --> WriteCache[Cache + OTel Span] --> Resp
    Gate -- No --> LLM[LLMClient Port: Fallback]
    LLM --> WriteCache
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor` (ADR-001, ADR-002)
- `LLMClient` (ADR-001)
- `AgentRunner` (ADR-003)
- `Cache` (ADR-001)
- `Tracer` (ADR-001, ADR-002, ADR-003)

---

## 5. AI ADR Template & Three Worked Examples

### 5.1 Standardized AI ADR Template

```markdown
# ADR-NNN: [Short Title of Decision]

- **Status:** Proposed | Accepted | Superseded by ADR-XXX
- **Date:** YYYY-MM-DD
- **Owners:** [Team / Role]
- **Ports Affected:** [`Predictor`, `LLMClient`, ...]

## Context
[What business/technical problem are we solving? Include traffic volume, p99 latency SLO, compliance/tenant constraints, and baseline metrics.]

## Decision Drivers
1. [Latency / Throughput SLO]
2. [Unit Cost ($ per 1k requests)]
3. [Determinism / Explainability / Auditability]
4. [Operational Complexity & Team Language]

## Considered Options
1. **Option A:** ...
2. **Option B:** ...

## Decision
We choose **Option [X]** because [concrete justification tied to drivers].

## Consequences
- **Positive:** ...
- **Negative / Trade-offs:** ...
- **Mitigations:** ...

## Revisit Triggers (Eval & Cost Thresholds)
- Re-evaluate if [e.g., fallback rate > 25%, p99 > 150 ms, or monthly token spend > $X].
```

---

### 5.2 Worked Example 1 — ADR-001: Small ML Classifier (`Predictor`) vs LLM (`LLMClient`) for Ticket Routing

- **Status:** Accepted
- **Date:** 2026-12-14
- **Owners:** Platform AI & Support Engineering
- **Ports Affected:** `Predictor`, `LLMClient`, `Cache`, `Tracer`

#### Context
Support receives 120k tickets/month across 40+ B2B tenants and must route each ticket into `billing_urgent` or `general_support` within a 100 ms p95 API budget. Sending every ticket to an LLM (`LLMClient`) costs ~$0.002/ticket (~$240/month at current volume, scaling linearly) and adds 400–900 ms p95 latency.

#### Decision Drivers
1. **Latency:** Routing runs synchronously on ticket creation (p95 < 100 ms).
2. **Cost:** Marginal cost per ticket should stay near $0 as volume grows 10x.
3. **Accuracy:** Minimum 94% routing precision on `billing_urgent` (verified on golden eval set).
4. **Adaptability:** Long-tail/ambiguous phrasing must still route accurately.

#### Considered Options
1. **Pure LLM (`LLMClient`):** Zero training data required, handles novel phrasing, but violates 100 ms p95 SLO and incurs per-token cost on every request.
2. **Pure Classical ML (`Predictor` via `ml_toolkit` TF-IDF + calibrated LogisticRegression):** < 5 ms inference, $0 token cost, deterministic, but misclassifies novel edge cases (~12% of volume).
3. **Hybrid ML-First + LLM Fallback (Confidence-Gated):** Run `Predictor` first; accept predictions when `probability >= 0.85` or `probability <= 0.15`; fall back to `LLMClient` only for the uncertain `[0.15, 0.85]` band.

#### Decision
We choose **Option 3 (Hybrid ML-First + LLM Fallback)** behind the `Predictor` and `LLMClient` ports.

#### Consequences
- **Positive:** ~85–88% of tickets resolve in < 5 ms via `Predictor` with zero LLM token spend; ambiguous tickets still get LLM reasoning.
- **Negative / Trade-offs:** Requires maintaining a labeled ticket dataset and periodic retraining in `ml_toolkit`.
- **Mitigations:** Log low-confidence tickets via `Tracer` (`routing.source = "llm_fallback"`) to feed the next retraining batch; cache repeated ticket IDs in tenant-scoped Redis `Cache`.

#### Revisit Triggers
- Revisit if `llm_fallback` rate exceeds 25% for 7 consecutive days or `billing_urgent` precision drops below 94% on weekly golden evals.

---

### 5.3 Worked Example 2 — ADR-002: Python FastAPI ML Sidecar vs `onnxruntime-node` in TypeScript Backend

- **Status:** Accepted
- **Date:** 2026-12-14
- **Owners:** Core Backend (TypeScript) & ML Engineering
- **Ports Affected:** `Predictor`, `FeatureExtractor`, `Tracer`

#### Context
Our primary customer-facing API is a TypeScript (NestJS) monorepo. We need to run a tabular fraud/risk binary classifier (`scikit-learn` `Pipeline` trained in Python) on every checkout request (500 RPS peak, 25 ms p99 budget for scoring).

#### Decision Drivers
1. **Latency:** In-process scoring avoids HTTP/gRPC serialization and network hops.
2. **Training/Serving Parity:** Zero feature skew between Python training and TypeScript serving.
3. **Ops Footprint:** Minimize extra services unless Python-only libraries are strictly required.

#### Considered Options
1. **Python FastAPI ML Sidecar (HTTP/gRPC):** Full `scikit-learn`/`pandas` parity, independent GPU/CPU scaling, but adds a network hop (+5–15 ms p99), extra container deployment, and `openapi-typescript` / proto contract maintenance.
2. **`onnxruntime-node` In-Process in NestJS:** Export the `scikit-learn` pipeline to `.onnx` during CI, verify numerical parity (`atol=1e-5`) against Python `onnxruntime`, and run `InferenceSession` in-process in Node.js (`v1.32.0`) behind the TS `Predictor` port.

#### Decision
We choose **Option 2 (`onnxruntime-node` In-Process)** for fixed-shape tabular/embedding models in our NestJS backend, while reserving **Option 1 (Python FastAPI ML Sidecar)** for models that require stateful Python-only preprocessing (`spacy`, `pandas` windowing) or GPU inference.

#### Consequences
- **Positive:** < 3 ms in-process scoring, zero network hop, single NestJS deployment unit.
- **Negative / Trade-offs:** Custom Python transforms not supported by `skl2onnx` cannot be exported directly.
- **Mitigations:** Enforce a CI parity test comparing Python `SklearnPredictor` vs Node `OnnxPredictor` outputs on 100 golden vectors before publishing `.onnx` artifacts.

#### Revisit Triggers
- Split into a Python FastAPI sidecar if the model requires multi-modal/transformer encoders, GPU acceleration, or non-ONNX-exportable feature transforms.

---

### 5.4 Worked Example 3 — ADR-003: LangGraph Custom `StateGraph` + Postgres vs LangChain `create_agent` for HITL Workflow

- **Status:** Accepted
- **Date:** 2026-12-14
- **Owners:** Workflow & AI Automation Team
- **Ports Affected:** `AgentRunner`, `Tool`, `Queue`, `Tracer`

#### Context
Enterprise finance users submit refund/escalation requests that require: (1) automated policy lookup, (2) draft action preparation, (3) **human manager approval** (which may take 5 minutes to 48 hours), and (4) deterministic execution of the approved action with full auditability.

#### Decision Drivers
1. **Durability:** Workflows must survive pod restarts and multi-day human wait times.
2. **Safety (OWASP `LLM03:2026`):** State-changing tools must never execute without explicit human approval.
3. **Debuggability:** Replayable state transitions per `thread_id` and `tenant_id`.

#### Considered Options
1. **LangChain `create_agent`:** Fast to wire for short-lived, single-request ReAct loops, but lacks first-class durable multi-day pause/resume state graphs without custom persistence plumbing.
2. **LangGraph Custom `StateGraph` + Postgres Checkpointer:** Explicit typed state nodes, native `interrupt()` before state-changing `Tool` execution, and durable Postgres checkpointing keyed by `tenant_id:thread_id`.

#### Decision
We choose **Option 2 (LangGraph Custom `StateGraph` + Postgres Checkpointer)** behind the `AgentRunner` port for all multi-step HITL workflows, while keeping `create_agent` for stateless, read-only Q&A tool loops.

#### Consequences
- **Positive:** Pod restarts do not lose pending approvals; strict graph edges guarantee human approval before side effects.
- **Negative / Trade-offs:** Higher upfront graph design and Postgres checkpointer schema migrations.
- **Mitigations:** Wrap `CompiledStateGraph` behind `AgentRunner` so the FastAPI/NestJS API layer only sees `run()` and `stream()`.

#### Revisit Triggers
- Revisit if workflow steps become purely linear without branching or human pauses (in which case a queued job + deterministic state machine is simpler).

---

## 6. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Demonstrates ADR-001 hybrid routing (`Predictor` fast path -> `LLMClient` fallback) using the shared ports and fakes from `00-foundations/`.

```python
# service/ticket_router.py
from dataclasses import dataclass
from ports import Cache, LLMClient, LLMRequest, Message, PredictionInput, Predictor, Tracer


@dataclass(frozen=True, slots=True)
class TicketRouteResult:
    route: str
    source: str
    confidence: float
    cached: bool = False


async def route_ticket(
    ticket_id: str,
    tenant_id: str,
    features: dict[str, float | int | str | bool],
    text: str,
    *,
    predictor: Predictor,
    llm: LLMClient,
    cache: Cache,
    tracer: Tracer,
    confidence_threshold: float = 0.85,
) -> TicketRouteResult:
    cache_key = f"{tenant_id}:route:v1:{ticket_id}"
    if (cached_val := await cache.get(cache_key)) is not None:
        return TicketRouteResult(route=cached_val, source="cache", confidence=1.0, cached=True)

    span = tracer.start_span("ticket.route", {"tenant_id": tenant_id, "ticket_id": ticket_id})
    try:
        pred = await predictor.predict(PredictionInput(features=features))
        if pred.probability >= confidence_threshold or pred.probability <= (1.0 - confidence_threshold):
            route = "billing_urgent" if pred.label == "positive" else "general_support"
            span.set_attribute("routing.source", "ml_predictor")
            span.set_attribute("routing.model_version", pred.model_version)
            await cache.set(cache_key, route, ttl_seconds=300)
            return TicketRouteResult(route=route, source="ml_predictor", confidence=pred.probability)

        res = await llm.generate(
            LLMRequest(
                messages=[
                    Message(role="system", content="Classify ticket into billing_urgent or general_support."),
                    Message(role="user", content=text),
                ],
                temperature=0.0,
                max_tokens=32,
            )
        )
        span.set_attribute("routing.source", "llm_fallback")
        span.set_attribute("gen_ai.usage.input_tokens", res.usage.input_tokens)
        span.set_attribute("gen_ai.usage.output_tokens", res.usage.output_tokens)
        route = res.content.strip()
        await cache.set(cache_key, route, ttl_seconds=300)
        return TicketRouteResult(route=route, source="llm_fallback", confidence=pred.probability)
    finally:
        span.end()
```

**Observed Output (scratch-verified with `FakePredictor`, `FakeLLMClient`, `InMemoryCache`, `InMemoryTracer`):**
```text
test_06_00_adr_routing.py::test_adr_001_ml_fast_path_skips_llm PASSED    [ 50%]
test_06_00_adr_routing.py::test_adr_001_ambiguous_ticket_falls_back_to_llm PASSED [100%]
```

---

## 7. TypeScript Implementation (Express / NestJS / Next.js)
> **Wiring only:** Identical ADR-001 hybrid routing contract in TypeScript behind `Predictor`, `LLMClient`, `Cache`, and `Tracer`.

```typescript
// service/ticketRouter.ts
import type { Cache, LLMClient, Predictor, Scalar, Tracer } from "./ports.js";

export interface TicketRouteResult {
  route: string;
  source: string;
  confidence: number;
  cached?: boolean;
}

export async function routeTicket(
  ticketId: string,
  tenantId: string,
  features: Record<string, Scalar>,
  text: string,
  deps: { predictor: Predictor; llm: LLMClient; cache: Cache; tracer: Tracer },
  confidenceThreshold = 0.85,
): Promise<TicketRouteResult> {
  const cacheKey = `${tenantId}:route:v1:${ticketId}`;
  const cachedVal = await deps.cache.get(cacheKey);
  if (cachedVal !== null) {
    return { route: cachedVal, source: "cache", confidence: 1.0, cached: true };
  }

  const span = deps.tracer.startSpan("ticket.route", { tenant_id: tenantId, ticket_id: ticketId });
  try {
    const pred = await deps.predictor.predict({ features });
    if (pred.probability >= confidenceThreshold || pred.probability <= 1.0 - confidenceThreshold) {
      const route = pred.label === "positive" ? "billing_urgent" : "general_support";
      span.setAttribute("routing.source", "ml_predictor");
      span.setAttribute("routing.model_version", pred.modelVersion);
      await deps.cache.set(cacheKey, route, 300);
      return { route, source: "ml_predictor", confidence: pred.probability };
    }

    const res = await deps.llm.generate({
      messages: [
        { role: "system", content: "Classify ticket into billing_urgent or general_support." },
        { role: "user", content: text },
      ],
      temperature: 0,
      maxTokens: 32,
    });
    span.setAttribute("routing.source", "llm_fallback");
    span.setAttribute("gen_ai.usage.input_tokens", res.usage.inputTokens);
    span.setAttribute("gen_ai.usage.output_tokens", res.usage.outputTokens);
    const route = res.content.trim();
    await deps.cache.set(cacheKey, route, 300);
    return { route, source: "llm_fallback", confidence: pred.probability };
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified with Vitest):**
```text
 ✓ test_06_00_adr_routing.test.ts (2 tests) 6ms
```

---

## 8. Python vs TypeScript Differences & Language Bridging
- **ADR-002 Bridging Boundary:** Python owns `ml_toolkit` training and `.onnx` export; TypeScript (`onnxruntime-node` `v1.32.0`) executes fixed-shape models in-process, or calls a Python FastAPI sidecar via `openapi-typescript` (`v7.13.0`) / `@grpc/grpc-js` (`v1.14.7`) when Python-only preprocessing is needed.
- **ADR-003 Runtime Split:** LangGraph `StateGraph` + Postgres checkpointer runs in Python (or LangGraph JS); if the web BFF is Next.js/NestJS, it streams `AgentRunner` events over SSE from the Python service.

---

## 9. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| ADR-001: Uncalibrated ML probabilities | Too many tickets hit fast path with wrong labels, or 90% fall back to LLM | Calibrate probabilities (`CalibratedClassifierCV`) in `ml_toolkit`; monitor `routing.source` ratio |
| ADR-002: ONNX vs `scikit-learn` numerical drift | Silent prediction divergence in Node.js | CI parity gate (`atol=1e-5`) on 100 golden vectors before `.onnx` release |
| ADR-003: Unapproved tool execution | State-changing action runs without human sign-off (`LLM03:2026`) | Enforce `interrupt()` node before tool execution + deterministic argument validation |
| Stale or cross-tenant route cache | Wrong routing or tenant data leak | Prefix Redis keys with `{tenant_id}:route:{version}:{ticket_id}` |

---

## 10. Test Plan & Contract Verification
- **Contract Tests:** Run identical `Predictor`, `LLMClient`, `Cache`, and `Tracer` assertions against both fakes and real adapters.
- **ADR Gate Tests:** Verify high-confidence ML inputs make **0** `LLMClient` calls and ambiguous inputs trigger `llm_fallback` with `gen_ai.usage.*` attributes recorded.
- **Live External Services:** Live Redis, Postgres checkpointer, and `onnxruntime-node` production load tests are **unverified (requires external service)**.

---

## 11. Observability, Caching & Cost Control
- **Telemetry:** Emit OpenTelemetry `gen_ai.*` attributes (`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.request.model`) on fallback spans and `routing.source` (`ml_predictor` vs `llm_fallback` vs `cache`) to track revisit triggers.
- **Caching:** Tenant-prefixed versioned Redis keys (`{tenant_id}:route:v1:{ticket_id}`) eliminate duplicate scoring on retries.

---

## 12. Interview Questions

<details>
<summary>1. [Intermediate] Why record "Revisit Triggers" in an AI Architecture Decision Record?</summary>

- **Concise Answer:** AI workloads drift—ticket phrasing, token pricing, and model capabilities change over time. Revisit triggers define quantitative thresholds (e.g., fallback rate > 25% or p99 > 150 ms) that tell the team when an accepted ADR is no longer optimal.
- **Go Deeper:** Tying revisit triggers to `Tracer` metrics (`routing.source`, `gen_ai.usage.*`) turns ADR governance into automated alerting rather than guesswork.
- **Common Trap:** Treating an ADR as permanent dogma and continuing to pay LLM costs (or maintain a complex sidecar) after traffic patterns change.
</details>

<details>
<summary>2. [Advanced] When does `onnxruntime-node` beat a Python FastAPI ML sidecar, and when should you split?</summary>

- **Concise Answer:** `onnxruntime-node` wins for fixed-shape tabular or embedding models in a TypeScript backend because it eliminates network hops and extra container ops. Split into a Python FastAPI sidecar when inference requires GPU, heavy `pandas`/`spacy` preprocessing, or models that cannot be exported to ONNX.
- **Go Deeper:** Always pair `.onnx` exports with a CI numerical parity test against Python `SklearnPredictor` to prevent training/serving skew.
- **Common Trap:** Re-implementing feature normalization manually in TypeScript instead of exporting the entire `scikit-learn` preprocessing + estimator `Pipeline` to ONNX.
</details>

---

## 13. Further Reading
- [Decision Guide: ML vs LLM vs RAG vs Agent](../00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md)
- [ONNX Runtime in Node: When & How](../04-language-bridging/01-onnx-runtime-in-node-when-and-how.md)
- [LangGraph Track Fundamentals](../../langgraph/README.md)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: 01 Anti-Patterns](./01-anti-patterns.md)
