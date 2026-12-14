# Query Fusion & Reciprocal Rank Fusion (Dual-Language Framework Note)

> Generate multiple query variations and merge ranked results from heterogeneous retrievers (dense + sparse) using Reciprocal Rank Fusion (`RRF`) without fragile score normalization.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`../00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1` (archived; custom `interface` adapter), Node `24` LTS |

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
- **What It Is:**
  - **Multi-Query Expansion:** Uses an LLM to rewrite a single user question into $N$ complementary search queries (synonyms, acronyms, sub-aspects).
  - **Reciprocal Rank Fusion (`RRF`):** Combines $M$ ranked lists into one unified ranking using rank positions rather than raw similarity scores:
    $$\text{RRF}(d) = \sum_{i=1}^{M} \frac{1}{k + \text{rank}_i(d) + 1} \quad (k = 60 \text{ default})$$
- **Why It Exists:** Dense cosine scores (`0.72`) and BM25 scores (`14.8`) live on incompatible scales. Naive min-max normalization breaks when a retriever returns 1–2 hits; `RRF` rewards documents that appear near the top across multiple retrievers or query paraphrases.
- **Setup Reference:** Provider interfaces, `Settings`, and deterministic offline fakes live once in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) and [`../00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Query"] --> Exp["Query Expander (num_queries=N)"]
    Exp -->|"Q1..QN"| R1["Retriever A (Vector)"]
    Exp -->|"Q1..QN"| R2["Retriever B (BM25 / Keyword)"]
    R1 -->|"Ranked List A"| RRF["Reciprocal Rank Fusion (k=60)"]
    R2 -->|"Ranked List B"| RRF
    RRF -->|"Deduplicated Top-K"| Out["Fused NodeWithScore[]"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockEmbedding`, and a deterministic `MockLLM` subclass from [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.retrievers import QueryFusionRetriever
from llama_index.core.retrievers.fusion_retriever import FUSION_MODES


class DeterministicFusionLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        if "search queries" in prompt.lower():
            resp = "1. llamaIndex caching architecture\n2. redis semantic cache"
        else:
            resp = "Redis caches embeddings and query responses for low-latency RAG."
        return type("Resp", (), {"text": resp, "raw": None, "delta": None})()


Settings.llm = DeterministicFusionLLM(max_tokens=64)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(text="Redis caches embeddings and LLM responses to cut latency.", metadata={"topic": "cache"}),
    Document(text="LlamaIndex QueryFusionRetriever merges ranked lists using RRF.", metadata={"topic": "rag"}),
    Document(text="PostgreSQL stores transactional user orders and invoices.", metadata={"topic": "sql"}),
]
index = VectorStoreIndex.from_documents(docs)

fusion_retriever = QueryFusionRetriever(
    retrievers=[index.as_retriever(similarity_top_k=2)],
    similarity_top_k=2,
    num_queries=2,  # 1 original + 1 generated query
    mode=FUSION_MODES.RECIPROCAL_RANK,
    use_async=False,
)
fused_nodes = fusion_retriever.retrieve("How does caching work?")
print("PY_FUSION_COUNT:", len(fused_nodes))
print("PY_FUSION_TOP:", fused_nodes[0].node.get_content()[:55])
```

**Observed Output (Python, scratch-verified):**
```text
PY_FUSION_COUNT: 2
PY_FUSION_TOP: PostgreSQL stores transactional user orders and invoice
```
*(Note: With `MockEmbedding`, vector order is hash-deterministic rather than semantic; swap in a real embedding model via `MODEL_NAME` for semantic ranking.)*

---

## 4. TypeScript Implementation
> **Setup:** `llamaindex@0.12.1` (archived) does not ship `QueryFusionRetriever`. Below is a clean, `interface`-backed `RetrieverPort` + `QueryExpanderPort` + pure `reciprocalRankFuse` adapter.

```typescript
export interface ScoredChunk {
  id: string;
  text: string;
  score: number;
}

export interface RetrieverPort {
  retrieve(query: string, topK: number): Promise<ScoredChunk[]>;
}

export interface QueryExpanderPort {
  expand(query: string, numQueries: number): Promise<string[]>;
}

export function reciprocalRankFuse(
  rankedLists: ScoredChunk[][],
  k = 60,
  topK = 2,
): ScoredChunk[] {
  const scores = new Map<string, { chunk: ScoredChunk; rrf: number }>();
  for (const list of rankedLists) {
    list.forEach((item, rank) => {
      const prev = scores.get(item.id);
      const delta = 1 / (k + rank + 1);
      if (prev) {
        prev.rrf += delta;
      } else {
        scores.set(item.id, { chunk: item, rrf: delta });
      }
    });
  }
  return [...scores.values()]
    .sort((a, b) => b.rrf - a.rrf)
    .slice(0, topK)
    .map(({ chunk, rrf }) => ({ ...chunk, score: Number(rrf.toFixed(6)) }));
}

const docs: ScoredChunk[] = [
  { id: "d1", text: "Redis caches embeddings and LLM responses to cut latency.", score: 0 },
  { id: "d2", text: "QueryFusionRetriever merges ranked lists using RRF.", score: 0 },
  { id: "d3", text: "PostgreSQL stores transactional user orders and invoices.", score: 0 },
];

const keywordRetriever: RetrieverPort = {
  async retrieve(query, topK) {
    const terms = query.toLowerCase().split(/\W+/).filter(Boolean);
    return docs
      .map((d) => ({
        ...d,
        score: terms.filter((t) => d.text.toLowerCase().includes(t)).length,
      }))
      .sort((a, b) => b.score - a.score)
      .slice(0, topK);
  },
};

const expander: QueryExpanderPort = {
  async expand(query, numQueries) {
    return [query, "redis semantic cache"].slice(0, numQueries);
  },
};

const expanded = await expander.expand("How does caching work?", 2);
const lists = await Promise.all(expanded.map((q) => keywordRetriever.retrieve(q, 2)));
const fused = reciprocalRankFuse(lists, 60, 2);
console.log("TS_FUSION_COUNT:", fused.length);
console.log("TS_FUSION_TOP:", fused[0]?.id, fused[0]?.score);
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_FUSION_COUNT: 2
TS_FUSION_TOP: d1 0.032787
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core.retrievers.QueryFusionRetriever` | No native equivalent in `llamaindex@0.12.1` | Implement `reciprocalRankFuse` behind `RetrieverPort` in TS |
| **Fusion Modes** | `RECIPROCAL_RANK`, `RELATIVE_SCORE`, `DIST_BASED_SCORE` | Custom RRF function (`1 / (k + rank + 1)`) | RRF is ~15 lines and avoids score-scale bugs |
| **Async Fan-Out** | `use_async=True` runs `aretrieve` concurrently | `Promise.all(queries.map(...))` | Set `use_async=False` in sync scripts or nested event loops |
| **Feature Parity** | Full (built-in multi-query + 3 fusion modes) | Partial (custom adapter or FastAPI Python bridge) | Keep TS `RetrieverPort` swappable |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `QueryFusionRetriever` (Python) and `reciprocalRankFuse` (TS) behind a `RetrieverPort` (`retrieve(query, top_k)`), so callers never know whether results came from single-vector search, RRF fusion, or a FastAPI service.
- **Caching & Queues:**
  - **Redis Query-Expansion Cache:** Cache generated sub-queries keyed by `sha256(normalized_query + num_queries)` in Redis (`TTL 1h–24h`) to eliminate the extra LLM call on repeated queries.
  - **Embedding Cache:** Cache query-variant embeddings in Redis so multi-query fan-out does not re-pay embedding latency.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Setting `num_queries` too high (`> 4`) | Both | Latency and embedding cost multiply by `num_queries * len(retrievers)` | Start with `num_queries=2` or `3`; set `num_queries=1` when fusing multiple retrievers without LLM expansion |
| Using `use_async=True` inside an already-running event loop (Jupyter / FastAPI sync handler) | Python | `RuntimeError: asyncio.run() cannot be called from a running event loop` | Call `await fusion_retriever.aretrieve(...)` in async endpoints or pass `use_async=False` in sync scripts |
| Missing `id` deduplication across chunks | TypeScript | Duplicate chunks inflate top-K slots | Key the RRF `Map` by stable `node_id` / `chunk.id` |
| Expecting `RRF` to fix bad chunking | Both | Irrelevant chunks still rank high if chunk boundaries split key facts | Fix chunk size/overlap first before adding fusion |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Combining dense vector search with sparse BM25/keyword search (hybrid retrieval).
  - User queries are ambiguous or use different terminology than your corpus (acronyms, jargon).
- **Avoid / Simplify When:**
  - Latency budget is `< 150ms` and single-pass vector search already achieves high recall (`@k`).
  - Queries are exact-key lookups (use metadata filtering instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does Reciprocal Rank Fusion (RRF) use ranks instead of raw similarity scores?</summary>

- **Concise Answer:** Different retrievers produce incompatible score distributions (e.g., cosine `0..1` vs BM25 unbounded positive floats). Ranks (`0, 1, 2...`) are scale-invariant.
- **Go Deeper:** The smoothing constant `k=60` dampens the advantage of rank `#0` over rank `#1` (`1/61` vs `1/62`), ensuring a document ranked `#2` in two retrievers beats a document ranked `#0` in only one.
- **Common Trap:** Trying to average raw cosine and BM25 scores without normalization—BM25 completely dominates.
</details>

<details>
<summary>2. [Intermediate] How do you avoid paying an extra LLM round-trip for every query in `QueryFusionRetriever`?</summary>

- **Concise Answer:** Either set `num_queries=1` (disables LLM query generation while keeping multi-retriever RRF) or cache expanded queries in Redis.
- **Go Deeper:** For high-frequency FAQ traffic, pre-computing or caching query expansions cuts P95 latency by 300–600ms.
- **Common Trap:** Leaving `num_queries=4` (the LlamaIndex default) enabled in latency-sensitive endpoints without realizing it triggers an LLM call before retrieval even starts.
</details>

<details>
<summary>3. [Advanced] When would `RELATIVE_SCORE` fusion outperform `RECIPROCAL_RANK`?</summary>

- **Concise Answer:** When you know both retrievers have calibrated scores and a wide gap between `#1` and `#2` is meaningful (e.g., an exact match `0.99` vs weak hits `0.31`), `RRF` discards score magnitude.
- **Go Deeper:** `RELATIVE_SCORE` uses min-max normalization per list and weighted summation (`retriever_weights`), which works well when tuning dense vs BM25 weights on an evaluation dataset.
- **Common Trap:** Using `RELATIVE_SCORE` on tiny result lists (`top_k=2`), where min-max maps the worst of two bad hits to `0.0` and the slightly less bad hit to `1.0`.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — QueryFusionRetriever](https://docs.llamaindex.ai/en/stable/examples/retrievers/reciprocal_rerank_fusion/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: BM25 & Hybrid Search](./04-bm25-and-hybrid-search.md) | [Module Index](./README.md) | [Next: Query Transforms & Routing](./06-query-transforms-and-routing.md)
