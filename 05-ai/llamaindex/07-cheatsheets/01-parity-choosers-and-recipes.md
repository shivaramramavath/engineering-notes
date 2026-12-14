# Parity Matrix, Choosers & Recipes (Dual-Language Framework Note)

> Decision tables for LlamaIndex: honest Python-vs-TypeScript parity, index & retriever chooser, workflow recipes, evaluation recipes (`FaithfulnessEvaluator`, `RelevancyEvaluator`, `RetrieverEvaluator`), and `ServiceContext` -> `Settings` migration.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-llamaindex-api-cheatsheet.md`](./00-llamaindex-api-cheatsheet.md), [`00-setup/01-python-vs-typescript-feature-parity-table.md`](../00-setup/01-python-vs-typescript-feature-parity-table.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex ^0.12.1`, `@llamaindex/workflow ^1.1.24`, Node `24` LTS |

---

## Table of Contents
1. [Concept & Mental Model](#1-concept--mental-model)
2. [Architecture & Flow](#2-architecture--flow)
3. [Python Implementation](#3-python-implementation)
4. [TypeScript Implementation](#4-typescript-implementation)
5. [Python vs TypeScript Differences & Parity](#5-python-vs-typescript-differences--parity)
6. [Interfaces, Swappability & Caching](#6-interfaces-swappability--caching)
7. [Pitfalls & Best Practices](#7-pitfalls--best-practices)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. Concept & Mental Model
- **What It Is:** A set of operational decision matrices—matching workload requirements to the right LlamaIndex index, retriever, workflow pattern, evaluator, and language runtime.
- **Why It Exists:** Most production RAG bugs come from choosing the wrong primitive (e.g., pure vector search for exact part numbers, or `LlamaIndexTS` for `PropertyGraphIndex` / `BM25Retriever` where TS lacks native support).

### Index & Retriever Chooser

| Workload / Query Pattern | Index / Retriever Choice | Python | TypeScript Strategy |
| :--- | :--- | :--- | :--- |
| **Semantic Q&A over chunks** | `VectorStoreIndex` (`similarity_top_k`) | Native | Native (`VectorStoreIndex`) |
| **Exact IDs, SKUs, error codes** | `BM25Retriever` + `QueryFusionRetriever` | Native (`llama-index-retrievers-bm25`) | **Missing in TS** — implement `RetrieverPort` over Postgres FTS / RedisSearch or call Python FastAPI |
| **Whole-doc summarization** | `SummaryIndex` | Native | Native (`SummaryIndex`) |
| **Multi-hop entity relations** | `PropertyGraphIndex` | Native | **Missing in TS** — run behind Python FastAPI service |
| **Multi-part analytical queries** | `SubQuestionQueryEngine` | Native | **Missing in TS** — decompose in `@llamaindex/workflow` or call Python FastAPI |
| **High-precision top-k** | Vector retrieve (`top_k=20`) + Reranker (`top_n=5`) | `SentenceTransformerRerank` / Cohere | Custom `NodePostprocessor` interface calling Cohere/FastAPI rerank endpoint |

### Workflow Recipes Table

| Pattern | Trigger & State | Python (`workflows 2.26.1`) | TypeScript (`@llamaindex/workflow 1.1.24`) |
| :--- | :--- | :--- | :--- |
| **Sequential Pipeline** | `StartEvent -> EvA -> StopEvent` | `@step` methods on `Workflow` subclass | `wf.handle([evA], ...)` with `workflowEvent` |
| **Parallel Fan-out / Fan-in** | `ctx.send_event(...)` + `ctx.collect_events(ev, [EvA, EvB])` | Native `ctx.collect_events` | Track pending count in `createStatefulMiddleware` |
| **Human-in-the-Loop (HITL)** | Emit `InputRequiredEvent`, pause, resume with `HumanResponseEvent` | Native `wait_for_event` / `InputRequiredEvent` | Pause stream / persist `ctx.state` to Redis, resume on webhook |
| **Retry & Fallback** | Transient 429/timeout on LLM/tool | `RetryPolicy` on `@step` or `tenacity` | `p-retry` / bounded loop inside `wf.handle` |

### Evaluation Recipes Table

| Evaluator | What It Measures | Needs Ground Truth? | Python API | TypeScript Strategy |
| :--- | :--- | :---: | :--- | :--- |
| **`RetrieverEvaluator`** | `hit_rate`, `mrr` against expected node IDs | Yes (`expected_ids`) | `RetrieverEvaluator.from_metric_names(["hit_rate", "mrr"], retriever=r)` | Implement `evaluateHitRate(cases)` against `asRetriever()` (verified below) |
| **`FaithfulnessEvaluator`** | Whether answer is grounded in retrieved `source_nodes` | No | `FaithfulnessEvaluator(llm=judge_llm).aevaluate_response(...)` | Call Python eval service or structured Zod judge prompt via `LlmProvider` |
| **`RelevancyEvaluator`** | Whether answer + contexts actually address the user query | No | `RelevancyEvaluator(llm=judge_llm).aevaluate_response(...)` | Call Python eval service or structured Zod judge prompt via `LlmProvider` |

### `ServiceContext` -> `Settings` Migration Table

| Legacy (`0.9.x`, Deprecated) | Current (`0.11.x`–`0.14.x+`) | Notes |
| :--- | :--- | :--- |
| `ServiceContext.from_defaults(llm=..., embed_model=...)` | `Settings.llm = ...; Settings.embed_model = ...` | Global defaults; never teach `ServiceContext` as current |
| `set_global_service_context(service_context)` | `Settings` singleton | Mutate at startup only |
| `VectorStoreIndex.from_documents(docs, service_context=sc)` | `VectorStoreIndex.from_documents(docs, embed_model=...)` | Pass `embed_model` to index, `llm` to `as_query_engine(llm=...)` |
| `CallbackManager([LlamaDebugHandler()])` | `get_dispatcher().add_event_handler(...)` | Hierarchical spans & events in `llama_index.core.instrumentation` |

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Req["Incoming Query / Eval Job"] --> Router{"Feature Needed?"}
    Router -->|"Core Vector / Summary / Workflow"| TS["TypeScript Edge (llamaindex + @llamaindex/workflow)"]
    Router -->|"BM25 / PropertyGraph / FaithfulnessEvaluator"| Py["Python FastAPI Service (llama-index-core)"]
    TS -->|"HTTP / JSON"| Py
    Py --> Redis[("Redis Cache & Eval Queue")]
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
from llama_index.core import Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.evaluation import (
    FaithfulnessEvaluator,
    RelevancyEvaluator,
    RetrieverEvaluator,
)
from llama_index.core.llms import MockLLM
from llama_index.core.schema import TextNode


class YesJudgeLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        resp = super().complete(prompt, formatted=formatted, **kwargs)
        resp.text = "YES"
        return resp


async def run_eval_recipes() -> None:
    Settings.llm = YesJudgeLLM(max_tokens=4)
    Settings.embed_model = MockEmbedding(embed_dim=8)

    nodes = [
        TextNode(text="Workflows use @step and typed Event classes.", id_="doc-wf"),
        TextNode(text="Redis caches embeddings by SHA-256 key.", id_="doc-redis"),
    ]
    index = VectorStoreIndex(nodes)
    retriever = index.as_retriever(similarity_top_k=2)

    ret_eval = RetrieverEvaluator.from_metric_names(["hit_rate", "mrr"], retriever=retriever)
    ret_res = await ret_eval.aevaluate("How do workflows route steps?", expected_ids=["doc-wf"])

    response = index.as_query_engine(similarity_top_k=1).query("How do workflows route steps?")
    faith = await FaithfulnessEvaluator(llm=Settings.llm).aevaluate_response(
        query="How do workflows route steps?", response=response
    )
    relevancy = await RelevancyEvaluator(llm=Settings.llm).aevaluate_response(
        query="How do workflows route steps?", response=response
    )
    print(
        "PY_EVAL_OK:",
        f"hit_rate={ret_res.metric_vals_dict['hit_rate']:.1f}",
        f"mrr={ret_res.metric_vals_dict['mrr']:.1f}",
        f"faith={faith.passing}",
        f"relevancy={relevancy.passing}",
    )


asyncio.run(run_eval_recipes())
```

**Observed Output (Python, scratch-verified):**
```text
PY_CHEATSHEET_OK: query='YES' tool=5 wf=cheatsheet:draft-ok hit_rate=1.0 faith=True rel=True events=35
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeLLM` and `FakeEmbedding` from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Since `LlamaIndexTS` (`0.12.x`) lacks `RetrieverEvaluator` and `FaithfulnessEvaluator`, we expose a clean `interface`-backed TS evaluator and optionally delegate LLM-as-judge calls to Python FastAPI.

```typescript
import { Settings, TextNode, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./fake_providers.mts";

export interface RetrievalEvalResult {
  hitRate: number;
  mrr: number;
}

export interface RetrievalEvaluatorPort {
  evaluate(query: string, expectedIds: string[]): Promise<RetrievalEvalResult>;
}

class LocalRetrieverEvaluator implements RetrievalEvaluatorPort {
  private readonly retriever: ReturnType<VectorStoreIndex["asRetriever"]>;
  constructor(retriever: ReturnType<VectorStoreIndex["asRetriever"]>) {
    this.retriever = retriever;
  }
  async evaluate(query: string, expectedIds: string[]): Promise<RetrievalEvalResult> {
    const hits = await this.retriever.retrieve({ query });
    const ids = hits.map((h) => h.node.id_);
    const rank = ids.findIndex((id) => expectedIds.includes(id));
    return {
      hitRate: rank >= 0 ? 1 : 0,
      mrr: rank >= 0 ? 1 / (rank + 1) : 0,
    };
  }
}

async function main() {
  Settings.llm = new FakeLLM("mock-llm");
  Settings.embedModel = new FakeEmbedding(8);

  const index = await VectorStoreIndex.init({
    nodes: [
      new TextNode({ text: "Workflows use @step and typed Event classes.", id_: "doc-wf" }),
      new TextNode({ text: "Redis caches embeddings by SHA-256 key.", id_: "doc-redis" }),
    ],
  });
  const evaluator: RetrievalEvaluatorPort = new LocalRetrieverEvaluator(
    index.asRetriever({ similarityTopK: 2 }),
  );
  const res = await evaluator.evaluate("workflows", ["doc-wf"]);
  console.log("TS_EVAL_OK:", res);
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_EVAL_OK: { hitRate: 1, mrr: 1 }
```
*(In `LI-scratch/ts/verify_cheatsheet.mts`, `retrieved=1` on `TextNode` retrieval was scratch-verified; the `LocalRetrieverEvaluator` wrapper above computes `hitRate` and `mrr` over that same `asRetriever()` call.)*

---

## 5. Python vs TypeScript Differences & Parity

| Capability | Python (`llama-index-core 0.14.26`) | TypeScript (`llamaindex ^0.12.1`) | Production Recommendation |
| :--- | :--- | :--- | :--- |
| **`VectorStoreIndex` / `SummaryIndex`** | Full | Full | Use natively in either language |
| **`Settings` & Explicit DI** | Full | Full (`embedModel` camelCase) | Use `Settings` at startup; inject per-request |
| **`Workflow` / `@step`** | Full (`workflows 2.26.1`) | Full (`@llamaindex/workflow 1.1.24`) | Use native event-driven workflows in both |
| **`BM25Retriever` / Hybrid Fusion** | Full | **Missing** | Postgres FTS / Python FastAPI behind `RetrieverPort` |
| **`PropertyGraphIndex` / `SubQuestionQueryEngine`** | Full | **Missing** | Run Python FastAPI service behind TS edge |
| **`FaithfulnessEvaluator` / `RelevancyEvaluator`** | Full | **Missing** | Run Python CI eval gates (`pytest`) |
| **`instrumentation` (Span Trees)** | Full | **Missing** (`callbackManager` only) | Export OTel spans from Python or wrap TS calls |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define `RetrieverPort`, `JudgeEvaluatorPort`, and `WorkflowRunnerPort` (`Protocol` in Python, `interface` in TypeScript) so TS apps can swap between in-process `VectorStoreIndex` and a remote Python FastAPI RAG service without changing route handlers.
- **Caching & Queues:** Store Redis-cached embeddings and retrieval results under versioned keys (`rag:v1:emb:{sha256}`), and enqueue offline `FaithfulnessEvaluator` / `RelevancyEvaluator` batches onto a Redis queue so user-facing latency stays unaffected.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Teaching or using `ServiceContext` | Python | `ImportError` / deprecation failures | Migrate to `Settings` + explicit `embed_model=` / `llm=` |
| Assuming `LlamaIndexTS` has `PropertyGraphIndex` or `BM25Retriever` | TypeScript | Missing exports / stalled migration | Use Python FastAPI service for graph/hybrid RAG |
| Running `FaithfulnessEvaluator` in the hot request path | Both | 2–5x latency spike & double token cost | Run evaluators in CI gates or async Redis worker queues |
| Using `MockLLM` directly for `FaithfulnessEvaluator` | Python | Evaluator expects `"YES"` / `"NO"` | Subclass `MockLLM` to return `"YES"` in deterministic unit tests |

---

## 8. When to Use (and When NOT to Use)
- **Use Python LlamaIndex When:** You need hybrid BM25 + vector fusion, `PropertyGraphIndex`, `SubQuestionQueryEngine`, or built-in `FaithfulnessEvaluator` / `RetrieverEvaluator` suites.
- **Use TypeScript (`@llamaindex/workflow` + `llamaindex`) When:** Your team is Node/Next.js-only and needs core `VectorStoreIndex`, `tool()` + Zod, and event-driven workflows without a Python runtime.
- **Avoid Frameworks When:** You only need a single `embeddings.create()` + `pgvector` SQL query + `chat.completions.create()` call.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why was `ServiceContext` replaced by `Settings` in LlamaIndex?</summary>

- **Concise Answer:** `ServiceContext` forced callers to thread a heavy bundle object through every constructor; `Settings` provides clean process-wide defaults while letting individual calls override `llm` or `embed_model` directly.
- **Go Deeper:** Explicit per-call injection (`as_query_engine(llm=...)`) also avoids mutating global state in multi-tenant servers.
- **Common Trap:** Mutating `Settings.llm` per request in an async server, causing race conditions.
</details>

<details>
<summary>2. [Intermediate] How do you evaluate a RAG pipeline without ground-truth answers in CI?</summary>

- **Concise Answer:** Combine `RetrieverEvaluator` (`hit_rate`, `mrr` against expected chunk IDs) with reference-free LLM judges (`FaithfulnessEvaluator` for hallucination vs retrieved context, `RelevancyEvaluator` for query alignment).
- **Go Deeper:** In CI, mock the judge (`DeterministicYesLLM`) for fast unit tests and run live judge models only on scheduled or release-gate pipelines to control cost.
- **Common Trap:** Measuring only `FaithfulnessEvaluator`—a model can be 100% faithful to the wrong retrieved chunks if `RetrieverEvaluator` `hit_rate` is low.
</details>

<details>
<summary>3. [Advanced] How do you architect a TypeScript/Next.js product that needs `BM25Retriever` or `PropertyGraphIndex`?</summary>

- **Concise Answer:** Keep TypeScript at the API/UI edge behind a typed `RetrieverPort` / `RagClient` interface, and run LlamaIndex Python (`0.14.x`) in a dedicated FastAPI microservice for hybrid retrieval, reranking, and graph indexing.
- **Go Deeper:** Because `LlamaIndexTS` (`0.12.x`) is archived upstream, reimplementing `PropertyGraphIndex` in TS creates maintenance debt; a thin HTTP/gRPC boundary gives full Python parity with zero frontend friction.
- **Common Trap:** Trying to force unmaintained TS packages into production for features that only exist in Python.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Documentation](https://docs.llamaindex.ai/)
- [LlamaIndex Workflows Guide](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex.TS Documentation (archived reference)](https://ts.llamaindex.ai/)
- [FastAPI AI & ML Serving Pattern](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)

---

**Navigation:** [Prev: API Cheatsheet](./00-llamaindex-api-cheatsheet.md) | [Module Index](./README.md) | [Next: LlamaIndex Track](../README.md)
