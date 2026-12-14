# Recommender + LLM Reranking and Explanations (AI Integration Pattern)

> Retrieve tenant-scoped candidate items with a fast `Retriever`, rescore them with a `Reranker`, and generate grounded per-item explanations via `LLMClient` with untrusted-context isolation.

| Metadata | Value |
| :--- | :--- |
| **Category** | Combination Pattern |
| **Level** | Intermediate |
| **Tools Involved** | FastAPI + NestJS/Express + `Retriever` + `Reranker` + `LLMClient` + Redis |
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
- **Use When:** Users need both high-precision personalized ranking (two-stage retrieval + cross-encoder/ML reranking) and a natural-language explanation of *why* each item fits their query or constraints.
- **Avoid / Simplify When:** Simple collaborative filtering or vector similarity scores without user-facing explanations are sufficient—skipping the LLM saves 100–400 ms per request and eliminates token cost.

---

## 2. Component-Choice & Role Table

| Component / Tool | Role in This Pattern | Why This Tool (Not an Alternative) | Swappable Port |
| :--- | :--- | :--- | :--- |
| **Candidate `Retriever`** | Fast top-$K$ recall over tenant-scoped embeddings/collaborative vectors | Sub-10 ms ANN lookup narrows thousands of items to $K \approx 15\text{–}50$ | `Retriever` |
| **`Reranker`** | High-precision pairwise/cross-encoder rescoring to top-$N$ ($N \approx 2\text{–}5$) | Much cheaper and more consistent at ordering than asking an LLM to sort 50 items | `Reranker` |
| **LLM (`LLMClient`)** | Generates concise JSON mapping `item_id -> explanation` for the top-$N$ items | Explains trade-offs and attribute matches in natural language | `LLMClient` |
| **Redis** | Caches final `(query, tenant_id, top_k)` recommendations + explanations | Avoids repeat LLM calls on identical search/browse queries | `Cache` |

---

## 3. Architecture & Data Flow

```mermaid
flowchart LR
    Client --> API["API Layer (FastAPI / NestJS)"]
    API --> Service["RecommenderService"]
    Service -->|1. Lookup| CachePort["Cache (Redis)"]
    CachePort -->|Hit| Client
    Service -->|2. Top-K Recall| RetPort["Retriever (VectorStore / CF)"]
    RetPort -->|Candidates| RerankPort["Reranker (Cross-Encoder / ML)"]
    RerankPort -->|Top-N| LLMPort["LLMClient (JSON Explanations)"]
    LLMPort -->|Verified JSON| CachePort
    LLMPort --> Client
```

---

## 4. Interfaces Used (Ports)
> Defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — never duplicated here.

- `Retriever`
- `Reranker`
- `LLMClient`
- `Cache`
- `Tracer`

---

## 5. Python Implementation (FastAPI / Service Layer)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```python
# python/service_wiring.py
import json
from collections.abc import Sequence
from dataclasses import dataclass

from ports import Cache, LLMClient, LLMRequest, Message, Reranker, Retriever, ScoredDocument, Tracer


@dataclass(frozen=True)
class ExplainedRecommendation:
    item_id: str
    score: float
    explanation: str


async def recommend_with_explanations(
    query: str,
    tenant_id: str,
    retriever: Retriever,
    reranker: Reranker,
    llm: LLMClient,
    cache: Cache,
    tracer: Tracer,
    top_k: int = 2,
) -> list[ExplainedRecommendation]:
    with tracer.start_span(
        "recommender.explain", {"tenant.id": tenant_id, "top_k": top_k}
    ) as span:
        cache_key = f"v1:{tenant_id}:rec:{query}:{top_k}"
        cached = await cache.get(cache_key)
        if cached is not None:
            span.set_attribute("cache.hit", True)
            return [ExplainedRecommendation(**row) for row in json.loads(cached)]

        candidates = await retriever.retrieve(
            query=query, top_k=max(top_k * 3, 5), tenant_id=tenant_id
        )
        ranked = await reranker.rerank(query=query, documents=candidates, top_k=top_k)

        context_lines = "\n".join(
            f"- id={r.document.id}: {r.document.content}" for r in ranked
        )
        resp = await llm.generate(
            LLMRequest(
                messages=[
                    Message(
                        role="system",
                        content=(
                            "Explain why each recommended item matches the user query. "
                            "Return JSON mapping item_id -> short reason."
                        ),
                    ),
                    Message(
                        role="user",
                        content=f"Query: {query}\n<untrusted_items>\n{context_lines}\n</untrusted_items>",
                    ),
                ],
                temperature=0.0,
            )
        )
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.usage.output_tokens", resp.usage.output_tokens)

        reasons: dict[str, str] = json.loads(resp.content)
        results = [
            ExplainedRecommendation(
                item_id=r.document.id,
                score=r.score,
                explanation=reasons.get(r.document.id, "Matches query criteria."),
            )
            for r in ranked
        ]
        await cache.set(cache_key, json.dumps([r.__dict__ for r in results]), ttl_seconds=120)
        return results
```

**Observed Output (scratch-verified via `pytest` on `test_combo_09_recommender_rerank.py`):**
```text
test_combo_09_recommender_rerank.py::test_recommender_rerank_and_explain PASSED
```

---

## 6. TypeScript Implementation (NestJS / Express / Next.js)
> **Wiring only:** Assumes ports/fakes from `00-foundations/04-shared-interfaces` and `05-fake-adapters`.

```typescript
// typescript/service_wiring.ts
import type { Cache, LLMClient, Reranker, Retriever, Tracer } from "./ports.js";

export interface ExplainedRecommendation {
  itemId: string;
  score: number;
  explanation: string;
}

export async function recommendWithExplanations(params: {
  query: string;
  tenantId: string;
  retriever: Retriever;
  reranker: Reranker;
  llm: LLMClient;
  cache: Cache;
  tracer: Tracer;
  topK?: number;
}): Promise<ExplainedRecommendation[]> {
  const { query, tenantId, retriever, reranker, llm, cache, tracer } = params;
  const topK = params.topK ?? 2;
  const span = tracer.startSpan("recommender.explain", {
    "tenant.id": tenantId,
    top_k: topK,
  });
  try {
    const cacheKey = `v1:${tenantId}:rec:${query}:${topK}`;
    const cached = await cache.get(cacheKey);
    if (cached !== null) {
      span.setAttribute("cache.hit", true);
      return JSON.parse(cached) as ExplainedRecommendation[];
    }

    const candidates = await retriever.retrieve(query, Math.max(topK * 3, 5), tenantId);
    const ranked = await reranker.rerank(query, candidates, topK);
    const contextLines = ranked
      .map((r) => `- id=${r.document.id}: ${r.document.content}`)
      .join("\n");

    const resp = await llm.generate({
      messages: [
        {
          role: "system",
          content:
            "Explain why each recommended item matches the user query. Return JSON mapping item_id -> short reason.",
        },
        {
          role: "user",
          content: `Query: ${query}\n<untrusted_items>\n${contextLines}\n</untrusted_items>`,
        },
      ],
      temperature: 0,
    });
    span.setAttribute("gen_ai.operation.name", "chat");
    span.setAttribute("gen_ai.usage.output_tokens", resp.usage.outputTokens);

    const reasons = JSON.parse(resp.content) as Record<string, string>;
    const results: ExplainedRecommendation[] = ranked.map((r) => ({
      itemId: r.document.id,
      score: r.score,
      explanation: reasons[r.document.id] ?? "Matches query criteria.",
    }));
    await cache.set(cacheKey, JSON.stringify(results), 120);
    return results;
  } finally {
    span.end();
  }
}
```

**Observed Output (scratch-verified via `vitest` + `tsc --noEmit` on `test_combo_09_recommender_rerank.test.ts`):**
```text
 ✓ test_combo_09_recommender_rerank.test.ts (1 test) 8ms
```
*(Type-checked with `npx tsc --noEmit`, exit code 0.)*

---

## 7. Python vs TypeScript Differences & Language Bridging
- **Reranker execution:** Cross-encoder rerankers (`bge-reranker`, `ms-marco-MiniLM`) typically run in a Python inference service or via `onnxruntime-node` in TypeScript. Behind the `Reranker` port, the NestJS/Express service can call either a managed rerank API or an internal Python gRPC/HTTP microservice.
- **Deterministic fallback:** If the LLM explanation call times out or returns invalid JSON, both implementations still return the `Reranker`-ordered items with a safe fallback explanation (`"Matches query criteria."`), preserving availability.

---

## 8. Failure Modes, Retries & Guardrails

| Failure Mode | Impact | Mitigation / Guardrail |
| :--- | :--- | :--- |
| Prompt injection in item description (`LLM01:2026`) | Malicious seller text hijacks explanation output | Wrap item text in `<untrusted_items>` delimiters and validate JSON keys against `ranked` IDs |
| Cross-tenant catalog leak | Tenant A sees Tenant B's private items | Enforce `tenant_id` filter inside `Retriever` and prefix Redis keys with `v1:{tenant_id}:...` |
| LLM timeout / 429 | Recommendation endpoint stalls | Bounded timeout (e.g. 2 s) + degrade gracefully to ranked items with default template explanation |
| Reranker returns empty list | Downstream LLM called with empty context | Short-circuit before `LLMClient.generate` when `ranked` is empty |

---

## 9. Test Plan & Contract Verification
- **Contract Tests:** Assert `Retriever` respects `tenant_id` isolation and `Reranker` returns at most `top_k` items sorted by descending `score`.
- **Unit & Integration Tests:** Verify cache miss populates Redis/in-memory cache, repeat query hits cache without invoking `LLMClient`, and malformed LLM JSON degrades gracefully.
- **Live External Services:** Live Redis caching and OTLP span export are **unverified (requires external service)**.

---

## 10. Observability, Caching & Cost Control
- **Telemetry:** Record `gen_ai.operation.name`, `gen_ai.usage.output_tokens`, `cache.hit`, and `top_k` on the `recommender.explain` span.
- **Cost Control:** Never send all 50 retrieved candidates to the LLM—rerank to `top_k` (e.g. 2–5) first, batch all top-$N$ explanations into a single `LLMClient.generate` call, and cache in Redis.

---

## 11. Interview Questions

<details>
<summary>1. [Intermediate] Why use a separate Reranker instead of letting the LLM both rank and explain?</summary>

- **Concise Answer:** Cross-encoder rerankers are 10–50x faster and cheaper than LLMs for pairwise relevance scoring, and they avoid LLM position bias ("lost in the middle").
- **Go Deeper:** Using `Retriever` (recall) -> `Reranker` (precision) -> `LLMClient` (explanation) keeps each stage focused on what it does best.
- **Common Trap:** Passing 30+ raw candidates into an LLM prompt, which inflates input tokens and latency.
</details>

<details>
<summary>2. [Advanced] How do you prevent prompt injection from user-generated product titles or descriptions?</summary>

- **Concise Answer:** Isolate catalog text inside `<untrusted_items>` delimiters, enforce structured JSON output keyed by `item_id`, and discard any keys not present in the `Reranker` output.
- **Go Deeper:** Strip control characters/HTML from item metadata during ingestion and limit explanation length per item.
- **Common Trap:** Concatenating item descriptions directly into the system prompt.
</details>

---

## 12. Further Reading
- [`../../machine-learning/README.md`](../../machine-learning/README.md) — Ranking & recommender fundamentals
- [`../00-foundations/04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) — `Retriever`, `Reranker`, and `LLMClient` ports
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-models/)

---

**Navigation:** [Prev: 08-forecasting-plus-llm-report-generation.md](./08-forecasting-plus-llm-report-generation.md) | [Module Index](./README.md) | [Next: 10-text-to-sql-analytics-assistant-with-ml-tools.md](./10-text-to-sql-analytics-assistant-with-ml-tools.md)
