# Retrievers (Dual-Language Framework Note)

> Mastering `BaseRetriever` and the seven core retrieval strategies: Similarity, MMR, Multi-Query, Parent-Document, Self-Query, Contextual Compression, and Hybrid (RRF).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A `BaseRetriever` is a `Runnable` (`string -> list[Document]`) that encapsulates *how* relevant context is fetched, ranked, and post-processed.
- **Why It Exists:** Naive top-`k` cosine similarity fails on duplicate chunks, ambiguous queries, exact keywords (SKUs/codes), and metadata constraints.

### The 7 Retriever Strategies Compared

| Strategy | Mechanism | Solves | Cost / Latency |
| :--- | :--- | :--- | :--- |
| **1. Similarity** | Top-`k` nearest vectors (`as_retriever`) | Baseline semantic lookup | Lowest (1 embed + 1 search) |
| **2. MMR** | Balances query relevance vs inter-chunk diversity (`lambda_mult`) | Redundant/duplicate chunks | Low (fetches `fetch_k`, reranks) |
| **3. Multi-Query** | LLM rewrites query into N phrasings; union & deduplicate | Vocabulary mismatch / vague queries | Medium (+1 LLM call, N searches) |
| **4. Parent-Document** | Search small child chunks, return full parent doc from docstore | Precision vs context tradeoff | Low (1 extra docstore lookup) |
| **5. Self-Query** | LLM extracts structured metadata filters from natural language | Queries like "2026 retrieval notes" | Medium (+1 structured LLM call) |
| **6. Contextual Compression** | Filters/extracts only relevant sentences from retrieved docs | Context bloat / "lost in the middle" | Medium-High (reranker or LLM) |
| **7. Hybrid (RRF)** | Fuses BM25/keyword rank + dense vector rank via `1 / (60 + rank)` | Exact terms + semantic meaning | Low-Medium (2 searches + fusion) |

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Query"] --> Prep["Optional Query Transform (Multi-Query / Self-Query)"]
    Prep --> Search["Dense Vector / Hybrid BM25 + Vector"]
    Search --> Post["Post-Process (MMR / Parent-Doc Lookup / Compression)"]
    Post --> Docs["Top-K Grounded Documents"]
```

---

## 3. Python Implementation
> **Setup:** Uses `PureInMemoryVectorStore` and `HashFakeEmbeddings` from [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md).

```python
from __future__ import annotations

import re
from langchain_core.callbacks import CallbackManagerForRetrieverRun
from langchain_core.documents import Document
from langchain_core.retrievers import BaseRetriever


class HybridRRFRetriever(BaseRetriever):
    """Reciprocal Rank Fusion over dense vector search + keyword overlap."""

    store: PureInMemoryVectorStore
    corpus: list[Document]
    k: int = 2

    def _get_relevant_documents(
        self, query: str, *, run_manager: CallbackManagerForRetrieverRun
    ) -> list[Document]:
        dense_docs = self.store.similarity_search(query, k=len(self.corpus))
        q_tokens = set(re.findall(r"\w+", query.lower()))
        kw_ranked = sorted(
            self.corpus,
            key=lambda d: len(q_tokens & set(re.findall(r"\w+", d.page_content.lower()))),
            reverse=True,
        )
        rrf_scores: dict[str, float] = {}
        by_id: dict[str, Document] = {}
        for rank, doc in enumerate(dense_docs, start=1):
            did = str(doc.metadata["doc_id"])
            by_id[did] = doc
            rrf_scores[did] = rrf_scores.get(did, 0.0) + 1.0 / (60 + rank)
        for rank, doc in enumerate(kw_ranked, start=1):
            did = str(doc.metadata["doc_id"])
            by_id[did] = doc
            rrf_scores[did] = rrf_scores.get(did, 0.0) + 1.0 / (60 + rank)
        ordered = sorted(rrf_scores.items(), key=lambda x: x[1], reverse=True)
        return [by_id[did] for did, _ in ordered[: self.k]]


corpus = [
    Document(page_content="Redis caches embeddings by SHA-256 key.", metadata={"doc_id": "d1", "topic": "cache", "year": 2026}),
    Document(page_content="LangGraph checkpointers save thread state.", metadata={"doc_id": "d2", "topic": "memory", "year": 2026}),
    Document(page_content="MMR balances relevance and diversity.", metadata={"doc_id": "d3", "topic": "retrieval", "year": 2025}),
    Document(page_content="Hybrid search fuses BM25 keywords with vectors.", metadata={"doc_id": "d4", "topic": "retrieval", "year": 2026}),
]
store = PureInMemoryVectorStore(HashFakeEmbeddings(size=8))
store.add_documents(corpus)

# 1. Similarity
sim_ret = store.as_retriever(search_kwargs={"k": 2})
print("[04] Similarity:", [d.metadata["doc_id"] for d in sim_ret.invoke("Redis cache")])

# 2. MMR
mmr_docs = store.max_marginal_relevance_search("retrieval diversity", k=2, fetch_k=4)
print("[04] MMR:", [d.metadata["doc_id"] for d in mmr_docs])

# 3. Multi-Query (deduplicated)
seen: dict[str, Document] = {}
for q in ["Redis caching", "embedding cache key"]:
    for d in sim_ret.invoke(q):
        seen[str(d.metadata["doc_id"])] = d
print("[04] Multi-Query:", list(seen.keys()))

# 4. Parent-Document (child hit -> parent doc lookup)
parent_store = {"p1": Document(page_content="Full parent section on Redis & Caching.", metadata={"doc_id": "p1"})}
child_hit = Document(page_content="Redis caches embeddings", metadata={"parent_id": "p1"})
print("[04] Parent-Doc:", parent_store[child_hit.metadata["parent_id"]].page_content)

# 5. Self-Query (structured metadata filter)
sq_docs = store.similarity_search("retrieval", k=2, filter=lambda d: d.metadata.get("year") == 2026)
print("[04] Self-Query (year=2026):", [d.metadata["doc_id"] for d in sq_docs])

# 6. Contextual Compression (sentence-level filter)
compressed = ". ".join(s for s in corpus[0].page_content.split(". ") if "Redis" in s)
print("[04] Compressed:", compressed)

# 7. Hybrid RRF
hybrid = HybridRRFRetriever(store=store, corpus=corpus, k=2)
print("[04] Hybrid RRF:", [d.metadata["doc_id"] for d in hybrid.invoke("BM25 hybrid vectors")])
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[04] Similarity: ['d1', 'd4']
[04] MMR: ['d4', 'd3']
[04] Multi-Query: ['d4', 'd1', 'd2']
[04] Parent-Doc: Full parent section on Redis & Caching.
[04] Self-Query (year=2026): ['d2', 'd4']
[04] Compressed: Redis caches embeddings by SHA-256 key.
[04] Hybrid RRF: ['d1', 'd4']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `InMemoryVectorStore` and `SyntheticEmbeddings` from [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md).

```typescript
import { Document } from "@langchain/core/documents";
import { BaseRetriever } from "@langchain/core/retrievers";
import { SyntheticEmbeddings } from "@langchain/core/utils/testing";

class HybridRRFRetriever extends BaseRetriever {
  lc_namespace = ["custom", "retrievers"];
  private readonly store: InMemoryVectorStore;
  private readonly corpus: Document[];
  private readonly k: number;

  constructor(store: InMemoryVectorStore, corpus: Document[], k = 2) {
    super();
    this.store = store;
    this.corpus = corpus;
    this.k = k;
  }

  async _getRelevantDocuments(query: string): Promise<Document[]> {
    const denseDocs = await this.store.similaritySearch(query, this.corpus.length);
    const qTokens = new Set(query.toLowerCase().match(/\w+/g) ?? []);
    const kwRanked = [...this.corpus].sort((a, b) => {
      const aHits = (a.pageContent.toLowerCase().match(/\w+/g) ?? []).filter((t) => qTokens.has(t)).length;
      const bHits = (b.pageContent.toLowerCase().match(/\w+/g) ?? []).filter((t) => qTokens.has(t)).length;
      return bHits - aHits;
    });

    const scores = new Map<string, number>();
    const byId = new Map<string, Document>();
    denseDocs.forEach((doc, idx) => {
      const id = String(doc.metadata.doc_id);
      byId.set(id, doc);
      scores.set(id, (scores.get(id) ?? 0) + 1 / (60 + idx + 1));
    });
    kwRanked.forEach((doc, idx) => {
      const id = String(doc.metadata.doc_id);
      byId.set(id, doc);
      scores.set(id, (scores.get(id) ?? 0) + 1 / (60 + idx + 1));
    });

    return [...scores.entries()]
      .sort((a, b) => b[1] - a[1])
      .slice(0, this.k)
      .map(([id]) => byId.get(id)!);
  }
}

const corpus = [
  new Document({ pageContent: "Redis caches embeddings by SHA-256 key.", metadata: { doc_id: "d1", topic: "cache", year: 2026 } }),
  new Document({ pageContent: "LangGraph checkpointers save thread state.", metadata: { doc_id: "d2", topic: "memory", year: 2026 } }),
  new Document({ pageContent: "MMR balances relevance and diversity.", metadata: { doc_id: "d3", topic: "retrieval", year: 2025 } }),
  new Document({ pageContent: "Hybrid search fuses BM25 keywords with vectors.", metadata: { doc_id: "d4", topic: "retrieval", year: 2026 } }),
];
const store = new InMemoryVectorStore(new SyntheticEmbeddings({ vectorSize: 8 }), {});
await store.addDocuments(corpus);

const simRet = store.asRetriever({ k: 2 });
console.log("[04] Similarity:", (await simRet.invoke("Redis cache")).map((d) => d.metadata.doc_id));
console.log("[04] MMR:", (await store.maxMarginalRelevanceSearch("retrieval diversity", { k: 2, fetchK: 4 })).map((d) => d.metadata.doc_id));

const seen = new Map<string, Document>();
for (const q of ["Redis caching", "embedding cache key"]) {
  for (const d of await simRet.invoke(q)) seen.set(String(d.metadata.doc_id), d);
}
console.log("[04] Multi-Query:", [...seen.keys()]);

const parentStore = new Map([["p1", new Document({ pageContent: "Full parent section on Redis & Caching.", metadata: { doc_id: "p1" } })]]);
const childHit = new Document({ pageContent: "Redis caches embeddings", metadata: { parent_id: "p1" } });
console.log("[04] Parent-Doc:", parentStore.get(String(childHit.metadata.parent_id))?.pageContent);

const sqDocs = await store.similaritySearch("retrieval", 2, (d: Document) => d.metadata.year === 2026);
console.log("[04] Self-Query (year=2026):", sqDocs.map((d) => d.metadata.doc_id));

const compressed = corpus[0].pageContent.split(". ").filter((s) => s.includes("Redis")).join(". ");
console.log("[04] Compressed:", compressed);

const hybrid = new HybridRRFRetriever(store, corpus, 2);
console.log("[04] Hybrid RRF:", (await hybrid.invoke("BM25 hybrid vectors")).map((d) => d.metadata.doc_id));
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[04] Similarity: [ 'd1', 'd3' ]
[04] MMR: [ 'd3', 'd4' ]
[04] Multi-Query: [ 'd3', 'd1', 'd4' ]
[04] Parent-Doc: Full parent section on Redis & Caching.
[04] Self-Query (year=2026): [ 'd4', 'd1' ]
[04] Compressed: Redis caches embeddings by SHA-256 key.
[04] Hybrid RRF: [ 'd4', 'd2' ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`BaseRetriever` Hook** | `_get_relevant_documents(query, *, run_manager)` | `_getRelevantDocuments(query)` (requires `lc_namespace`) | Both become `Runnable`s with `.invoke()`, `.batch()`, `.stream()` |
| **`as_retriever` Args** | `store.as_retriever(search_type="mmr", search_kwargs={"k": 2})` | `store.asRetriever({ k: 2, searchType: "mmr" })` | Snake_case dict vs camelCase options object |
| **Docstore (Parent-Doc)** | `InMemoryStore` / Redis byte store | `InMemoryStore` (`langchain/storage/in_memory`) | Both support key-value parent lookup |
| **Feature Parity** | Full | Full | Custom `BaseRetriever` subclasses work identically |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Every retriever implements `Runnable[str, list[Document]]` (`BaseRetriever`), so RAG chains and agent tools accept *any* retriever without knowing whether it uses MMR, Hybrid RRF, or Parent-Document lookup.
- **Caching & Queues:** Cache Multi-Query / Self-Query LLM rewrites in Redis by `sha256(query + schema_version)` to shave 300–600ms off repeated queries.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Running Multi-Query + LLM Compression on every simple lookup | Both | 3x–5x latency and token cost | Start with Hybrid RRF or MMR; add LLM transforms only when evals show recall gaps |
| Forgetting `lc_namespace` on custom `BaseRetriever` | TypeScript | Serialization / LangSmith trace warnings | Always set `lc_namespace = ["custom", "retrievers"]` |
| Averaging raw BM25 and cosine scores directly | Both | Unbounded BM25 dominates `[0, 1]` cosine | Use rank-based **Reciprocal Rank Fusion (RRF)** (`1 / (60 + rank)`) |
| Returning child chunks without deduplicating parent IDs | Both | Same parent document injected 3 times into prompt | Deduplicate `parent_id`s while preserving first-seen rank |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Tuning retrieval quality—start with **Hybrid RRF** or **MMR**, add **Parent-Document** for long manuals, and **Self-Query** when users filter by dates/categories in natural language.
- **Avoid / Simplify When:** Basic top-`k` similarity already hits >90% Context Recall on your eval dataset.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does MMR (Maximal Marginal Relevance) differ from standard similarity search?</summary>

- **Concise Answer:** Standard similarity returns the top-`k` closest vectors even if they are near-duplicates. MMR iteratively picks documents that maximize `lambda * sim(query, doc) - (1 - lambda) * max_sim(doc, already_selected)`.
- **Go Deeper:** `fetch_k` controls the initial candidate pool; `lambda_mult` (`0` = max diversity, `1` = pure similarity) tunes the tradeoff.
- **Common Trap:** Setting `fetch_k == k`, which leaves MMR no extra candidates to diversify from.
</details>

<details>
<summary>2. [Intermediate] Why use Reciprocal Rank Fusion (RRF) for Hybrid Search instead of summing scores?</summary>

- **Concise Answer:** BM25 scores are unbounded positive floats while cosine similarity lies in `[-1, 1]`. RRF ignores raw scores and fuses *ranks* (`sum(1 / (k + rank))` with `k=60`), making it scale-invariant.
- **Go Deeper:** RRF rewards documents that appear near the top of *both* lexical and dense rankings.
- **Common Trap:** Adding unnormalized BM25 + cosine scores, which silently degenerates into pure keyword search.
</details>

<details>
<summary>3. [Advanced] How does Parent-Document retrieval solve the chunk-size dilemma?</summary>

- **Concise Answer:** Small chunks (e.g., 150 tokens) yield crisp embeddings for matching, while large parent chunks (e.g., 1,000 tokens) give the LLM full surrounding context. Parent-Document retrieval indexes the small child chunks with a `parent_id` metadata pointer and fetches the parent from a docstore at query time.
- **Go Deeper:** Deduplicate `parent_id`s before returning so multiple matching child chunks don't duplicate the same parent text in the prompt.
- **Common Trap:** Storing the entire parent text in vector metadata instead of a separate docstore, bloating vector DB memory.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Vector Store Interface & Adapters](./03-vector-store-interface-and-adapters.md) | [Module Index](./README.md) | [Next: RAG Chain vs Agentic RAG](./05-rag-chain-vs-agentic-rag.md)
