# Migration Paths: Prototype-to-Production, Port Swaps & Shadow Cutover

> Practical migration playbooks for evolving an AI prototype into a production service, swapping frameworks/providers behind the 13 ports, and executing zero-downtime dual-write and shadow cutovers.

| Metadata | Value |
| :--- | :--- |
| **Category** | Migration & Evolution Strategy |
| **Level** | Intermediate / Advanced |
| **Tools Involved** | FastAPI + Express/NestJS + `ml_toolkit` + LangChain + LangGraph + LlamaIndex + Redis + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`../00-foundations/05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete (dual-write & shadow-predict verified offline with fakes; live Postgres/Qdrant/Redis cutover unverified—requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [Three Migration Playbooks](#5-three-migration-playbooks)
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
- **Use When:** Graduating a notebook/POC into production, migrating LLM providers or vector databases without downtime, or upgrading a `Predictor` / `AgentRunner` implementation safely under real traffic.
- **Avoid / Simplify When:** Performing a greenfield launch with zero existing production traffic or persisted index state—simply bind the target adapter directly in DI and verify with contract tests.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **13 Shared Ports** | Stability boundary | Isolates application services from SDK/framework churn | All 13 ports |
| **Dual-Write Wrapper** | Zero-downtime index migration | Keeps old and new `VectorStore` / `DocumentStore` synchronized during backfill | `VectorStore`, `DocumentStore` |
| **Shadow Runner** | Safe model/agent evaluation | Compares candidate `Predictor` / `LLMClient` against primary without affecting user responses | `Predictor`, `LLMClient`, `AgentRunner` |
| **OTel `Tracer`** | Divergence & error telemetry | Measures `shadow.label_match` and `shadow.prob_delta` before traffic flip | `Tracer` |
| **Redis** | Feature flags / cutover % + cache | Instant rollback via config without redeploying containers | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req[Incoming Request] --> Router[Shadow / Cutover Wrapper]
    Router --> Primary[Primary Adapter: e.g. v1]
    Router -. Async / Non-Blocking .-> Candidate[Candidate Adapter: e.g. v2]
    Primary --> Resp[Return Primary Response Immediately]
    Primary --> Tracer[OTel Tracer: Compare Labels & Latency]
    Candidate --> Tracer
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `VectorStore`, `DocumentStore` (Dual-write migration)
- `Predictor`, `LLMClient`, `AgentRunner` (Shadow cutover & framework swap)
- `Tracer`, `Cache` (Telemetry & rollback flags)

---

## 5. Three Migration Playbooks

### 5.1 Prototype-to-Production Evolution (4 Stages)
1. **Stage 1 (Notebook / Script):** Direct SDK calls (`OpenAI`, `scikit-learn`, `StateGraph`) to validate feasibility on 50–100 sample inputs.
2. **Stage 2 (Ports & Fakes):** Extract `LLMClient`, `Predictor`, `Retriever`, and `AgentRunner` ports; wire FastAPI/Express with fake adapters for deterministic CI tests.
3. **Stage 3 (Durable Infra & Guardrails):** Swap fakes for Redis `Cache`, `BullMQ`/`arq` `Queue`, Postgres checkpointer, OTel `gen_ai.*` spans, and CI eval gates.
4. **Stage 4 (Scale & Polyglot):** Introduce `onnxruntime-node` or Python ML sidecars, multi-tenant isolation, and automated retraining loops.

### 5.2 Swapping a Framework or Provider Behind the 13 Ports

| Migration | Port Boundary | What Changes | What Stays Untouched |
| :--- | :--- | :--- | :--- |
| **OpenAI -> Anthropic / Local vLLM** | `LLMClient` | Adapter class + `MODEL_NAME` env var | HTTP routes, prompts, caching, `Tracer` |
| **InMemory / pgvector -> Qdrant** | `VectorStore` | Adapter `upsert`/`query`/`delete` | `Retriever`, chunking, tenant filters |
| **LangChain `create_agent` -> LangGraph `StateGraph`** | `AgentRunner` | Graph definition + Postgres checkpointer | FastAPI/NestJS SSE streaming endpoint |
| **`SklearnPredictor` -> `OnnxPredictor` / Sidecar** | `Predictor` | `predict()` / `predict_batch()` adapter | Feature schema, confidence routing |

### 5.3 Dual-Write & Shadow Cutover Sequence
1. **Dual-Write:** Write all new/updated documents to both `primary` and `candidate` `VectorStore` (swallowing/logging candidate write errors so primary writes never fail).
2. **Backfill:** Run an offline `Queue` job to copy historical records from `primary` to `candidate`.
3. **Shadow Read / Predict:** Execute `candidate` alongside `primary`, return `primary` immediately to the caller, and emit `shadow.label_match` and `shadow.prob_delta` to `Tracer`.
4. **Canary & Flip:** Shift traffic (1% -> 10% -> 50% -> 100%) via config; keep `primary` warm for instant rollback during the soak window.

---

## 6. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Dual-write `VectorStore` and shadow `Predictor` comparison using shared ports and `InMemoryTracer`.

```python
# service/migration_wrappers.py
from ports import PredictionInput, Predictor, Tracer, VectorRecord, VectorStore


async def dual_write_records(
    primary: VectorStore,
    candidate: VectorStore,
    records: list[VectorRecord],
    tracer: Tracer,
) -> None:
    span = tracer.start_span("migration.dual_write", {"record_count": len(records)})
    try:
        await primary.upsert(records)
        try:
            await candidate.upsert(records)
            span.set_attribute("candidate.write_ok", True)
        except Exception as exc:  # noqa: BLE001
            span.set_attribute("candidate.write_ok", False)
            span.record_exception(exc)
    finally:
        span.end()


async def shadow_predict(
    primary: Predictor,
    candidate: Predictor,
    payload: PredictionInput,
    tracer: Tracer,
) -> tuple[str, float]:
    """Return primary prediction immediately; compare candidate in shadow."""
    span = tracer.start_span("migration.shadow_predict", {"primary_model": primary.model_version})
    try:
        prim_out = await primary.predict(payload)
        try:
            cand_out = await candidate.predict(payload)
            span.set_attribute("shadow.candidate_model", cand_out.model_version)
            span.set_attribute("shadow.label_match", prim_out.label == cand_out.label)
            span.set_attribute("shadow.prob_delta", round(abs(prim_out.probability - cand_out.probability), 4))
        except Exception as exc:  # noqa: BLE001
            span.set_attribute("shadow.error", True)
            span.record_exception(exc)
        return prim_out.label, prim_out.probability
    finally:
        span.end()
```

**Observed Output (scratch-verified with `pytest`):**
```text
test_06_02_migration_paths.py::test_dual_write_and_shadow_predict PASSED [100%]
```

---

## 7. TypeScript Implementation (Express / NestJS / Next.js)
> **Wiring only:** Equivalent TypeScript dual-write and shadow-predict wrappers behind `VectorStore`, `Predictor`, and `Tracer`.

```typescript
// service/migrationWrappers.ts
import type { PredictionInput, Predictor, Tracer, VectorRecord, VectorStore } from "./ports.js";

export async function dualWriteRecords(
  primary: VectorStore,
  candidate: VectorStore,
  records: readonly VectorRecord[],
  tracer: Tracer,
): Promise<void> {
  const span = tracer.startSpan("migration.dual_write", { record_count: records.length });
  try {
    await primary.upsert(records);
    try {
      await candidate.upsert(records);
      span.setAttribute("candidate.write_ok", true);
    } catch (err) {
      span.setAttribute("candidate.write_ok", false);
      span.recordException(err instanceof Error ? err : new Error(String(err)));
    }
  } finally {
    span.end();
  }
}

export async function shadowPredict(
  primary: Predictor,
  candidate: Predictor,
  payload: PredictionInput,
  tracer: Tracer,
): Promise<{ label: string; probability: number }> {
  const span = tracer.startSpan("migration.shadow_predict", { primary_model: primary.modelVersion });
  try {
    const primOut = await primary.predict(payload);
    try {
      const candOut = await candidate.predict(payload);
      span.setAttribute("shadow.candidate_model", candOut.modelVersion);
      span.setAttribute("shadow.label_match", primOut.label === candOut.label);
      span.setAttribute("shadow.prob_delta", Number(Math.abs(primOut.probability - candOut.probability).toFixed(4)));
    } catch (err) {
      span.setAttribute("shadow.error", true);
      span.recordException(err instanceof Error ? err : new Error(String(err)));
    }
    return { label: primOut.label, probability: primOut.probability };
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified with Vitest):**
```text
 ✓ test_06_02_migration_paths.test.ts (1 test) 4ms
```

---

## 8. Python vs TypeScript Differences & Language Bridging
- **Background Shadowing:** For expensive `LLMClient` or `AgentRunner` shadow runs, fire-and-forget via `asyncio.create_task` (Python) or `Queue` (`BullMQ` / `arq`) rather than awaiting the candidate inline, so user-facing p99 latency is unaffected.
- **Cross-Language Cutover:** When migrating a `Predictor` from a Python sidecar to `onnxruntime-node` in TypeScript, run `shadowPredict` in NestJS comparing the HTTP sidecar (`primary`) against `OnnxPredictor` (`candidate`) before flipping traffic.

---

## 9. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Candidate failure breaks primary path | User-facing 500s during migration | Wrap candidate write/predict in `try/except` (`try/catch`) and log to `Tracer` |
| Shadowing doubles LLM spend | Unexpected 2x token bill | Sample shadow traffic (e.g., 5%–10%) and cap with `max_tokens` |
| Unversioned cache during cutover | `v1` cached answers served after `v2` flip | Include `model_version` / `index_version` in every Redis `Cache` key |
| Incomplete backfill before flip | Missing documents in `candidate` `VectorStore` | Verify record counts & golden retrieval recall@k before shifting read traffic |

---

## 10. Test Plan & Contract Verification
- **Contract Tests:** Run the shared contract suite against both `primary` and `candidate` adapters before enabling dual-write.
- **Shadow Fault Injection:** Verify that when `candidate` throws an exception, `shadow_predict` still returns `primary` cleanly and sets `shadow.error = True`.
- **Live External Services:** Live Qdrant/pgvector backfill, Redis cutover flags, and OTLP collector export are **unverified (requires external service)**.

---

## 11. Observability, Caching & Cost Control
- **Telemetry:** Record `shadow.label_match`, `shadow.prob_delta`, and `gen_ai.usage.*` (when shadowing LLMs) in OTel spans to build a pre-cutover confidence dashboard.
- **Cost Control:** Keep shadow sampling at 5%–10% for paid `LLMClient` migrations; 100% shadowing is cheap and safe for local `Predictor` (`ml_toolkit` / ONNX) models.

---

## 12. Interview Questions

<details>
<summary>1. [Intermediate] How do you migrate from one vector database to another without downtime?</summary>

- **Concise Answer:** Use a 4-step dual-write and shadow-read cutover behind the `VectorStore` port: (1) dual-write new records to primary + candidate, (2) backfill historical vectors asynchronously via `Queue`, (3) shadow-query candidate and compare recall/latency in `Tracer`, and (4) flip read traffic via config while keeping primary warm for rollback.
- **Go Deeper:** Never fail the primary request if the candidate write fails during phase 1; track `candidate.write_ok` and reconcile via idempotent backfill.
- **Common Trap:** Changing the `Embedder` model at the same time as the `VectorStore` without re-embedding the corpus—cosine scores across different embedding spaces are incompatible.
</details>

<details>
<summary>2. [Advanced] What makes swapping LangChain `create_agent` for LangGraph `StateGraph` safe in production?</summary>

- **Concise Answer:** Both sit behind the `AgentRunner` port (`run` and `stream`), so HTTP routes, SSE streaming, and auth middleware do not change. You can run contract tests against both implementations and shadow/canary traffic by `tenant_id`.
- **Go Deeper:** The main behavioral difference is checkpoint persistence (`thread_id` in Postgres), which must be provisioned before shifting stateful HITL traffic.
- **Common Trap:** Leaking LangChain-specific message objects or LangGraph state dicts directly into HTTP responses instead of mapping to shared `AgentEvent` / `AgentResponse` DTOs.
</details>

---

## 13. Further Reading
- [Shared Interfaces in Python and TypeScript (The 13 Ports)](../00-foundations/04-shared-interfaces-in-python-and-typescript.md)
- [Fake Adapters and Contract Tests](../00-foundations/05-fake-adapters-and-contract-tests.md)
- [Configuration, Secrets & Versioning](../00-foundations/08-configuration-secrets-and-versioning.md)

---

**Navigation:** [Prev: 01 Anti-Patterns](./01-anti-patterns.md) | [Module Index](./README.md) | [Next: Module 07 Interview](../07-interview/README.md)
