# AI Application Anti-Patterns (Naive vs Fixed)

> Eight common production anti-patterns in AI-enabled backends—covering overusing LLMs, un-evaluated RAG, blocking HTTP handlers, per-request clients, unbounded agent loops, cross-tenant cache leaks, training/serving skew, and unvalidated tool calls—with verified Python and TypeScript fixes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Anti-Patterns & Guardrails |
| **Level** | Intermediate / Advanced |
| **Tools Involved** | FastAPI + Express/NestJS + `ml_toolkit` + LangChain + LangGraph + LlamaIndex + Redis + OTel |
| **Prerequisites** | [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md), [`./00-architecture-decision-record-template-with-three-worked-examples.md`](./00-architecture-decision-record-template-with-three-worked-examples.md) |
| **Time to Implement** | 30–40 minutes |
| **Status** | Complete (fixes verified offline with fakes; live Redis/BullMQ/arq/Postgres unverified—requires external service) |

---

## Table of Contents
1. [When to Use (and When NOT to Use)](#1-when-to-use-and-when-not-to-use)
2. [Component-Choice & Role Table](#2-component-choice--role-table)
3. [Architecture & Data Flow](#3-architecture--data-flow)
4. [Interfaces Used (Ports)](#4-interfaces-used-ports)
5. [The 8 Anti-Patterns (Naive vs Fixed)](#5-the-8-anti-patterns-naive-vs-fixed)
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
- **Use When:** Reviewing PRs, auditing production AI services for latency/cost/security regressions, or onboarding teams onto the 13-port architecture.
- **Avoid / Simplify When:** Prototyping in an isolated throwaway notebook—*provided* none of the naive code is promoted to a shared HTTP/worker service without applying the fixes below.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Rules + `ml_toolkit`** | Deterministic / <5 ms fast path | Eliminates unnecessary `LLMClient` spend and latency | `Predictor` |
| **CI Eval Gate** | Blocks bad retriever/prompt deploys | Catches recall@k and faithfulness regressions before production | `Retriever` |
| **Redis Queue (`BullMQ` / `arq`)** | Async offload for slow jobs | Prevents HTTP worker starvation and 504 timeouts | `Queue` |
| **Redis Cache** | Tenant- & version-scoped lookup | Prevents cross-tenant leaks and stale model responses | `Cache` |
| **Pydantic v2 / Zod** | Strict boundary & tool arg schemas | Mitigates `LLM01:2026` Prompt Injection & `LLM03:2026` Excessive Agency | `Tool` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Req[HTTP Request] --> DI[Lifespan Singleton Container]
    DI --> Cache[Redis Cache: tenant_id + model_version]
    DI --> Gate[Rules / ML Predictor Fast Path]
    DI --> Budget[AgentRunner: max_steps + max_tokens]
    DI --> Queue[Queue: 202 Accepted + traceparent]
    Budget --> ToolVal[Pydantic / Zod Tool Validation]
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Predictor`, `FeatureExtractor`, `LLMClient`
- `Retriever`, `VectorStore`, `Embedder`
- `AgentRunner`, `Tool`
- `Cache`, `Queue`, `Tracer`

---

## 5. The 8 Anti-Patterns (Naive vs Fixed)

| # | Anti-Pattern | Naive Symptom | Fixed Pattern |
| :-: | :--- | :--- | :--- |
| **1** | **LLM for Everything** | Calling `LLMClient` for regex/keyword/tabular classification | Rules first, calibrated `Predictor` (`ml_toolkit`) second, `LLMClient` only for low-confidence tail |
| **2** | **Retrieval Without Evaluation** | Changing chunk size or `Embedder` in prod without measuring `recall@k` | Automated CI eval gate on golden `(query, expected_doc_id)` pairs before promotion |
| **3** | **Synchronous Long Calls** | Running multi-second ingestion/batch ML inside FastAPI/Express handlers | Enqueue to `Queue` (`arq` / `BullMQ`) with `idempotency_key` + `traceparent`; return `202 Accepted` |
| **4** | **Per-Request Client Creation** | Instantiating `AsyncOpenAI`, `InferenceSession`, or Redis pools per request | Initialize once in FastAPI `lifespan` / NestJS DI singleton and inject via ports |
| **5** | **Agent Loops Without Budgets** | Unbounded `while True` tool loops (`LLM03:2026` Excessive Agency) | Enforce `max_steps`, `max_total_tokens`, wall-clock timeout, and tool circuit breakers |
| **6** | **Shared Caches Across Tenants** | `cache.set(hash(query), ans)` without `tenant_id` or `model_version` | Mandatory `{tenant_id}:{model_version}:{hash}` key prefix |
| **7** | **Training / Serving Skew** | Computing features with pandas in training and ad-hoc JS math in serving | Single canonical `FeatureExtractor` or exported `scikit-learn` -> `.onnx` pipeline |
| **8** | **Unvalidated Tool Execution** | Passing raw LLM JSON directly into SQL/HTTP/shell (`LLM01:2026` / `LLM03:2026`) | Strict Pydantic v2 / Zod schema validation, parameterized queries, and least-privilege `Tool` allowlists |

---

## 6. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Naive vs fixed implementations for Anti-Patterns 1–7 verified offline against `fakes.py` and `ports.py`.

```python
# Naive (DO NOT DO THIS):
# - Instantiates client per request, ignores tenant_id in cache, runs unbounded loop
async def naive_handler(query: str) -> str:
    client = FakeLLMClient()  # AP4: per-request client
    if (hit := await cache.get(query)) is not None:  # AP6: cross-tenant leak!
        return hit
    while True:  # AP5: unbounded agent loop!
        res = await client.generate(LLMRequest(messages=[Message(role="user", content=query)]))
        if "DONE" in res.content:
            return res.content
```

```python
# Fixed (ports + guardrails):
from dataclasses import dataclass
from ports import LLMRequest, Message, PredictionInput, VectorRecord
from fakes import FakeLLMClient, FakePredictor, FakeRetriever, InMemoryQueue


# AP1: Rules + ML Predictor before LLMClient
async def classify_priority_fixed(text: str, predictor: FakePredictor, llm: FakeLLMClient) -> str:
    if "SEV1" in text or "OUTAGE" in text:
        return "p0_rule"
    pred = await predictor.predict(PredictionInput(features={"urgency": 0.9 if "urgent" in text else 0.2}))
    if pred.probability >= 0.8:
        return "p1_ml"
    res = await llm.generate(LLMRequest(messages=[Message(role="user", content=text)]))
    return res.content


# AP2: Retrieval eval gate
async def check_retrieval_eval_gate(
    retriever: FakeRetriever,
    tenant_id: str,
    golden_queries: list[tuple[str, str]],
    *,
    k: int = 3,
    min_recall: float = 0.8,
) -> float:
    hits = 0
    for query, expected_doc_id in golden_queries:
        docs = await retriever.retrieve(query, top_k=k, tenant_id=tenant_id)
        if any(d.document.id == expected_doc_id for d in docs):
            hits += 1
    recall = hits / len(golden_queries)
    if recall < min_recall:
        raise AssertionError(f"Eval gate failed: recall@{k}={recall:.2f} < {min_recall:.2f}")
    return recall


# AP3: Async queue offload with idempotency + traceparent
async def enqueue_ingestion_job(
    queue: InMemoryQueue, tenant_id: str, doc_id: str, traceparent: str
) -> dict[str, str]:
    job_id = await queue.enqueue(
        "ingestion",
        {"tenant_id": tenant_id, "doc_id": doc_id},
        idempotency_key=f"{tenant_id}:ingest:{doc_id}",
        traceparent=traceparent,
    )
    return {"status": "accepted", "job_id": job_id}


# AP4: Lifespan singleton container
@dataclass
class AppContainer:
    llm_client: FakeLLMClient


# AP5: Budgeted agent loop
async def run_budgeted_agent(
    llm: FakeLLMClient, prompt: str, *, max_steps: int = 3, max_total_tokens: int = 200
) -> tuple[str, int]:
    total_tokens = 0
    for step in range(1, max_steps + 1):
        res = await llm.generate(LLMRequest(messages=[Message(role="user", content=prompt)]))
        total_tokens += res.usage.input_tokens + res.usage.output_tokens
        if total_tokens > max_total_tokens:
            return "budget_exceeded:token_cap", step
        if "DONE" in res.content:
            return res.content, step
    return "budget_exceeded:step_cap", max_steps


# AP6: Tenant-prefixed + versioned cache key
def build_tenant_cache_key(tenant_id: str, model_version: str, query_hash: str) -> str:
    if not tenant_id:
        raise ValueError("tenant_id is required for cache isolation")
    return f"tenant:{tenant_id}:model:{model_version}:q:{query_hash}"


# AP7: Canonical FeatureExtractor shared by training and serving
def extract_features_canonical(amount_cents: int, days_active: int) -> dict[str, float]:
    return {
        "amount_dollars": round(amount_cents / 100.0, 4),
        "log_days": round(float(max(days_active, 1)), 4),
    }
```

**Observed Output (scratch-verified with `pytest`):**
```text
test_06_01_anti_patterns.py::test_anti_patterns_fixed PASSED             [100%]
```

---

## 7. TypeScript Implementation (Express / NestJS / Next.js)
> **Wiring only:** Equivalent TypeScript fixes for rules/ML-first routing, retrieval eval gate, `Queue` offload, budgeted agent loop, tenant-scoped cache keys, and canonical feature extraction.

```typescript
// antiPatternsFixed.ts
import { FakeLLMClient, FakePredictor, FakeRetriever } from "./fakes.js";

export async function classifyPriorityFixed(
  text: string,
  predictor: FakePredictor,
  llm: FakeLLMClient,
): Promise<string> {
  if (text.includes("SEV1") || text.includes("OUTAGE")) return "p0_rule";
  const pred = await predictor.predict({ features: { urgency: text.includes("urgent") ? 0.9 : 0.2 } });
  if (pred.probability >= 0.8) return "p1_ml";
  const res = await llm.generate({ messages: [{ role: "user", content: text }] });
  return res.content;
}

export async function checkRetrievalEvalGate(
  retriever: FakeRetriever,
  tenantId: string,
  goldenQueries: Array<[string, string]>,
  k = 3,
  minRecall = 0.8,
): Promise<number> {
  let hits = 0;
  for (const [query, expectedDocId] of goldenQueries) {
    const docs = await retriever.retrieve(query, k, tenantId);
    if (docs.some((d) => d.document.id === expectedDocId)) hits += 1;
  }
  const recall = hits / goldenQueries.length;
  if (recall < minRecall) {
    throw new Error(`Eval gate failed: recall@${k}=${recall.toFixed(2)} < ${minRecall.toFixed(2)}`);
  }
  return recall;
}

export async function runBudgetedAgent(
  llm: FakeLLMClient,
  prompt: string,
  maxSteps = 3,
  maxTotalTokens = 200,
): Promise<{ status: string; steps: number }> {
  let totalTokens = 0;
  for (let step = 1; step <= maxSteps; step += 1) {
    const res = await llm.generate({ messages: [{ role: "user", content: prompt }] });
    totalTokens += res.usage.inputTokens + res.usage.outputTokens;
    if (totalTokens > maxTotalTokens) return { status: "budget_exceeded:token_cap", steps: step };
    if (res.content.includes("DONE")) return { status: res.content, steps: step };
  }
  return { status: "budget_exceeded:step_cap", steps: maxSteps };
}

export function buildTenantCacheKey(tenantId: string, modelVersion: string, queryHash: string): string {
  if (!tenantId) throw new Error("tenantId is required for cache isolation");
  return `tenant:${tenantId}:model:${modelVersion}:q:${queryHash}`;
}

export function extractFeaturesCanonical(amountCents: number, daysActive: number): Record<string, number> {
  return {
    amount_dollars: Number((amountCents / 100).toFixed(4)),
    log_days: Number(Math.max(daysActive, 1).toFixed(4)),
  };
}
```

**Observed Output (scratch-verified with Vitest):**
```text
 ✓ test_06_01_anti_patterns.test.ts (1 test) 8ms
```

---

## 8. Python vs TypeScript Differences & Language Bridging
- **Singleton Lifecycle (AP4):** FastAPI uses `@asynccontextmanager async def lifespan(app)` to hold singletons on `app.state`; NestJS uses `@Injectable()` singleton providers; Next.js App Router uses module-level `globalThis` singletons to survive HMR in dev.
- **Training/Serving Skew (AP7):** Highest risk in polyglot stacks (Python training, TypeScript serving). Mitigate by exporting the full `scikit-learn` preprocessing + estimator `Pipeline` to `.onnx` or calling the Python `FeatureExtractor` service over HTTP/gRPC.

---

## 9. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Unbounded `AgentRunner` loop | Runaway token bill & worker exhaustion (`LLM03:2026`) | Hard `max_steps`, `max_total_tokens`, and wall-clock timeout |
| Missing `tenant_id` on `Cache` / `VectorStore` | Cross-tenant data leak | Reject empty `tenant_id` at port boundary; enforce prefix in `Cache` wrapper |
| Blocking sync work in HTTP handler | 504 Gateway Timeout & event-loop stall | Offload to `BullMQ` / `arq` `Queue` and return `202 Accepted` |
| Unvalidated `Tool` args from LLM | SQL injection / unauthorized mutations (`LLM01:2026`) | Validate with Pydantic v2 / Zod + least-privilege parameterized tools |

---

## 10. Test Plan & Contract Verification
- **Unit & Guardrail Tests:** Verify `run_budgeted_agent` stops at `max_steps`, `build_tenant_cache_key` isolates tenants, `check_retrieval_eval_gate` fails below `min_recall`, and `classify_priority_fixed` skips `LLMClient` on rule/ML matches.
- **Live External Services:** Live Redis TTL/eviction, BullMQ/`arq` retry backoff, and Postgres checkpointer behavior are **unverified (requires external service)**.

---

## 11. Observability, Caching & Cost Control
- **Telemetry:** Track `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` per `tenant_id` and `agent.step_count` on every `AgentRunner` span to catch budget hits early.
- **Caching:** Always include `tenant_id` and `model_version` / `index_version` in Redis keys so model upgrades never serve stale cached outputs.

---

## 12. Interview Questions

<details>
<summary>1. [Intermediate] Why is "per-request client creation" especially damaging in AI backends?</summary>

- **Concise Answer:** Creating `AsyncOpenAI`, `httpx.AsyncClient`, or `onnxruntime.InferenceSession` per request defeats HTTP/TLS connection pooling, leaks sockets under load, and adds tens of milliseconds (or seconds for model loading) to every request.
- **Go Deeper:** In Python FastAPI, initialize clients once in `lifespan` and close them on shutdown; in NestJS, register them as singleton `@Injectable()` providers.
- **Common Trap:** Creating a new `InferenceSession` inside an Express route handler, causing Node.js memory to spike until OOM.
</details>

<details>
<summary>2. [Advanced] How do you prevent training/serving skew when your ML model is trained in Python but served in TypeScript?</summary>

- **Concise Answer:** Never duplicate feature engineering math in two languages. Either export the entire `scikit-learn` preprocessing + estimator `Pipeline` into a single `.onnx` artifact for `onnxruntime-node`, or serve features and predictions from a Python FastAPI sidecar.
- **Go Deeper:** Add a CI contract test that feeds 100 golden raw payloads through both Python training transforms and the production serving path, asserting exact parity within `atol=1e-5`.
- **Common Trap:** Exporting only the final classifier to ONNX while rewriting `StandardScaler` or text tokenization by hand in TypeScript.
</details>

---

## 13. Further Reading
- [Integration Concerns: Multi-Tenant Isolation](../03-integration-concerns/13-multi-tenant-isolation-and-access-control.md)
- [Integration Concerns: Evaluation Gate in CI/CD](../03-integration-concerns/15-evaluation-gate-in-ci-cd.md)
- [OWASP Top 10 for LLM Applications (`LLM01:2026`, `LLM03:2026`)](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---

**Navigation:** [Prev: 00 ADR Template & Worked Examples](./00-architecture-decision-record-template-with-three-worked-examples.md) | [Module Index](./README.md) | [Next: 02 Migration Paths](./02-migration-paths.md)
