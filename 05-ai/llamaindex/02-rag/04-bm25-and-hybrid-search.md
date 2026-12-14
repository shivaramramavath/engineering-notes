# BM25 & Hybrid Search (Dual-Language Framework Note)

> Combine dense vector similarity with sparse lexical matching (`BM25Retriever` in Python, `LexicalRetriever` `interface` in TypeScript) using Reciprocal Rank Fusion (RRF) so exact part numbers, error codes, and acronyms are never missed.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./03-retrievers-and-postprocessors.md`](./03-retrievers-and-postprocessors.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`SimpleBM25Retriever` + RRF & TS `LexicalRetriever` + RRF verified offline; `llama-index-retrievers-bm25` unverified — extra package not installed) |
| **Python Baseline** | `llama-index-core >= 0.14.26` (`llama-index-retrievers-bm25` optional), Python 3.12+ |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node 22 LTS, TS 5.x |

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
- **What It Is:** **Hybrid search** runs two complementary retrievers in parallel—a **dense** vector retriever (semantic meaning) and a **sparse** lexical retriever (exact keyword/BM25 term frequency)—and merges their ranked lists using **Reciprocal Rank Fusion (RRF)**: $\text{score}(d) = \sum_{r} \frac{1}{k + \text{rank}_r(d)}$ (typically $k = 60$).
- **Why It Exists:** Dense embeddings excel at synonyms ("terminate pod" $\leftrightarrow$ "kill container") but struggle with exact identifiers (`ERR_SSL_0x42`, `SKU-9918A`, `DocstoreStrategy.UPSERTS`). BM25 excels at exact tokens. RRF fuses both without needing to calibrate incompatible cosine vs BM25 score scales.
- **Honest TS Parity Note:** `LlamaIndexTS` (`llamaindex@0.12.1`) **lacks a native `BM25Retriever`**. In TypeScript, implement a clean `LexicalRetriever` `interface` (backed by an in-memory BM25/token scorer for small corpora, or Postgres `tsvector` / Elasticsearch / Qdrant sparse vectors in production).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Query"] --> Dense["VectorIndexRetriever (Dense Cosine)"]
    Q --> Sparse["BM25Retriever (Py) / LexicalRetriever (TS)"]
    Dense -->|"Ranked List A"| RRF["Reciprocal Rank Fusion (k=60)"]
    Sparse -->|"Ranked List B"| RRF
    RRF -->|"Fused NodeWithScore[]"| Out["Top-K Hybrid Context"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.embed_model` (`MockEmbedding`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). In production, install `llama-index-retrievers-bm25` for `BM25Retriever.from_defaults(...)`; below is a zero-dependency `BaseRetriever` + RRF verified offline.

```python
from llama_index.core import Document, VectorStoreIndex
from llama_index.core.retrievers import BaseRetriever
from llama_index.core.schema import NodeWithScore, QueryBundle, TextNode


class SimpleBM25Retriever(BaseRetriever):
    def __init__(self, nodes: list[TextNode], top_k: int = 2) -> None:
        super().__init__()
        self._nodes = nodes
        self._top_k = top_k

    def _retrieve(self, query_bundle: QueryBundle) -> list[NodeWithScore]:
        q_terms = set(query_bundle.query_str.lower().split())
        scored: list[NodeWithScore] = []
        for n in self._nodes:
            overlap = sum(1 for t in n.text.lower().split() if t in q_terms)
            if overlap > 0:
                scored.append(NodeWithScore(node=n, score=float(overlap)))
        scored.sort(key=lambda x: x.score or 0.0, reverse=True)
        return scored[: self._top_k]


def rrf_fuse(lists: list[list[NodeWithScore]], k: int = 60) -> list[NodeWithScore]:
    scores: dict[str, float] = {}
    nodes_by_id: dict[str, NodeWithScore] = {}
    for lst in lists:
        for rank, item in enumerate(lst, start=1):
            nid = item.node.node_id
            scores[nid] = scores.get(nid, 0.0) + 1.0 / (k + rank)
            nodes_by_id[nid] = item
    ordered = sorted(scores.items(), key=lambda kv: kv[1], reverse=True)
    return [NodeWithScore(node=nodes_by_id[nid].node, score=sc) for nid, sc in ordered]


nodes = [
    TextNode(text="Ingestion pipelines transform documents into embedded nodes.", id_="n1"),
    TextNode(text="DocstoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_="n2"),
]
index = VectorStoreIndex(nodes)
vec_hits = index.as_retriever(similarity_top_k=2).retrieve("deduplicates unchanged")
lex_hits = SimpleBM25Retriever(nodes, top_k=2).retrieve("deduplicates unchanged")
fused = rrf_fuse([vec_hits, lex_hits])
print(f"Lexical hits={len(lex_hits)}, Vector hits={len(vec_hits)}, RRF fused={len(fused)} | top_text='{fused[0].node.text[:45]}...'")
```

**Observed Output (Python, scratch-verified):**
```text
Lexical hits=1, Vector hits=2, RRF fused=2 | top_text='DocstoreStrategy.UPSERTS deduplicates unchang...'
```

*(Note: `from llama_index.retrievers.bm25 import BM25Retriever` is `unverified (extra package llama-index-retrievers-bm25 not installed)` in the offline scratch venv.)*

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.embedModel` (`FakeEmbedModel`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Because `LlamaIndexTS` lacks native `BM25Retriever`, we define a clean `LexicalRetriever` `interface` and fuse it with `VectorIndexRetriever` via RRF.

```typescript
import { Document, TextNode, VectorStoreIndex, type NodeWithScore } from "llamaindex";

interface LexicalRetriever {
  retrieve(query: string, topK: number): Promise<NodeWithScore[]>;
}

class InMemoryBM25Retriever implements LexicalRetriever {
  private nodes: TextNode[];
  constructor(nodes: TextNode[]) {
    this.nodes = nodes;
  }
  async retrieve(query: string, topK: number): Promise<NodeWithScore[]> {
    const terms = new Set(query.toLowerCase().split(/\s+/).filter(Boolean));
    const scored: NodeWithScore[] = [];
    for (const node of this.nodes) {
      const tokens = node.text.toLowerCase().split(/\W+/);
      const overlap = tokens.filter((t) => terms.has(t)).length;
      if (overlap > 0) scored.push({ node, score: overlap });
    }
    scored.sort((a, b) => (b.score ?? 0) - (a.score ?? 0));
    return scored.slice(0, topK);
  }
}

function rrfFuse(lists: NodeWithScore[][], k = 60): NodeWithScore[] {
  const scores = new Map<string, number>();
  const byId = new Map<string, NodeWithScore>();
  for (const list of lists) {
    list.forEach((item, idx) => {
      const id = item.node.id_;
      scores.set(id, (scores.get(id) ?? 0) + 1 / (k + idx + 1));
      byId.set(id, item);
    });
  }
  return [...scores.entries()]
    .sort((a, b) => b[1] - a[1])
    .map(([id, score]) => ({ node: byId.get(id)!.node, score }));
}

const rawDocs = [
  new Document({ text: "Ingestion pipelines transform documents into embedded nodes.", id_: "doc-1" }),
  new Document({ text: "DocStoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_: "doc-2" }),
];
const index = await VectorStoreIndex.fromDocuments(rawDocs);
const vecHits = await index.asRetriever({ similarityTopK: 2 }).retrieve({ query: "deduplicates unchanged" });

const nodes = rawDocs.map((d) => new TextNode({ text: d.text, id_: d.id_ }));
const lexHits = await new InMemoryBM25Retriever(nodes).retrieve("deduplicates unchanged", 2);
const fused = rrfFuse([vecHits, lexHits]);
console.log(`Lexical hits=${lexHits.length}, Vector hits=${vecHits.length}, RRF fused=${fused.length}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Lexical hits=1, Vector hits=2, RRF fused=2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Native BM25** | `BM25Retriever` (`llama-index-retrievers-bm25` using `bm25s`) | **Missing** in `llamaindex@0.12.1` | Implement `LexicalRetriever` `interface` in TS (in-memory, Postgres `tsvector`, or FastAPI Python service). |
| **Hybrid Fusion** | `QueryFusionRetriever` (`mode="reciprocal_rerank"`) or custom `rrf_fuse` | Custom `rrfFuse` (or DB-native hybrid like Qdrant/Weaviate) | RRF is ~15 lines of pure code and works identically in both languages. |
| **Tokenization** | `bm25s` stemmer/stopwords in Python | Custom regex/tokenizer in TS adapter | Ensure error codes (`ERR_0x42`) aren't stripped by aggressive stemmers. |
| **Feature Parity** | Full (plus `QueryFusionRetriever`) | Missing native BM25 & fusion | For large-scale BM25 + dense fusion, use DB-native hybrid search or a Python FastAPI RAG service. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary (`LexicalRetriever`):** Keep lexical retrieval behind `BaseRetriever` (Python) or `interface LexicalRetriever` (TypeScript). Locally, inject `InMemoryBM25Retriever`; in production, swap in a Postgres `tsvector`/`pg_trgm` adapter or OpenSearch adapter without changing RRF fusion.
- **Caching Hybrid Results:** Cache fused `(query_hash, top_k)` node IDs in Redis, and keep your BM25 inverted index persisted on disk or in Redis/Postgres rather than rebuilding it on every API cold start.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Averaging raw cosine (`0..1`) and BM25 (`0..25+`) scores | Both | BM25 dominates every query because its raw scale is larger | Use **Reciprocal Rank Fusion (RRF)** which depends only on rank positions, not raw score magnitudes. |
| Rebuilding BM25 index from scratch on every request | Python / TS | O(N) tokenization latency spike on every query | Build the BM25 index once at startup / ingestion time, or delegate to Postgres `tsvector` / Qdrant. |
| Node ID mismatch between vector store and lexical store | Both | RRF fails to merge identical chunks, producing duplicates | Use identical deterministic `node.id_` values across both stores. |
| Stripping punctuation/underscores in lexical tokenizer | Both | Exact code symbols like `doc_store` or `ERR_404` fail to match | Preserve alphanumeric + underscore tokens in technical/codebases (`[\w.-]+`). |

---

## 8. When to Use (and When NOT to Use)
- **Use Hybrid Search When:** Users search with a mix of natural language questions and exact identifiers (SKUs, legal clauses, function names, error codes).
- **Avoid / Simplify When:** Queries are purely conceptual/conversational and your corpus has no specialized jargon or exact-match identifiers—dense vector retrieval + reranking is simpler.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does Reciprocal Rank Fusion (RRF) work better than adding raw cosine similarity and BM25 scores?</summary>

- **Concise Answer:** Cosine similarity is bounded (`[-1, 1]`), while BM25 scores are unbounded (`0` to `30+`); adding them directly lets BM25 dominate. RRF uses `1 / (k + rank)`, which is scale-invariant.
- **Go Deeper:** The constant `k` (typically `60`) dampens the advantage of rank #1 over rank #2/#3, rewarding documents that appear consistently high across *both* retrievers.
- **Common Trap:** Forgetting to deduplicate by `node_id` before returning fused results—if the two stores use different IDs for the same chunk, RRF won't boost overlapping hits.
</details>

<details>
<summary>2. [Intermediate] How do you handle `LlamaIndexTS` lacking a native `BM25Retriever` in a production TypeScript stack?</summary>

- **Concise Answer:** Define a `LexicalRetriever` TypeScript `interface` and back it with either Postgres full-text search (`tsvector` + `ts_rank_cd`), Qdrant/Elasticsearch hybrid search, or a Python FastAPI RAG microservice running `BM25Retriever`.
- **Go Deeper:** For small static corpora (<10k chunks), an in-memory BM25 scorer behind `LexicalRetriever` is fast (<5ms) and requires zero external infrastructure.
- **Common Trap:** Forking or monkey-patching archived `LlamaIndexTS` packages instead of isolating lexical retrieval behind an `interface`.
</details>

<details>
<summary>3. [Advanced] What happens to RRF if one retriever returns 0 results for a query?</summary>

- **Concise Answer:** RRF degrades gracefully: the remaining retriever's ranked list still contributes `1 / (k + rank)` scores and produces valid results without crashing or zeroing out scores.
- **Go Deeper:** You can also assign per-retriever weights ($w_{\text{dense}} \cdot \frac{1}{k + r_d} + w_{\text{lex}} \cdot \frac{1}{k + r_l}$) when evaluation shows semantic or exact-match queries dominate your traffic.
- **Common Trap:** Multiplying retriever scores instead of summing RRF terms—multiplication turns any missing hit into `0`.
</details>

---

## 10. Further Reading
- [LlamaIndex BM25 Retriever Docs (Python)](https://docs.llamaindex.ai/en/stable/examples/retrievers/bm25_retriever/)
- [LlamaIndex Hybrid Fusion Retriever Docs (Python)](https://docs.llamaindex.ai/en/stable/examples/retrievers/reciprocal_rerank_fusion/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 03 - Retrievers & Postprocessors](./03-retrievers-and-postprocessors.md) | [Module Index](./README.md) | [Next: 05 - Query Fusion & Multi-Query Retrieval](./05-query-fusion.md)
