# Index Types Compared (Dual-Language Framework Note)

> Compare `VectorStoreIndex`, `SummaryIndex`, `KeywordTableIndex` (`SimpleKeywordTableIndex`), and `TreeIndex`—understanding their data structures, cost profiles, and when each is practical versus conceptual.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`./01-node-parsers-and-chunking.md`](./01-node-parsers-and-chunking.md), [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (Python & TypeScript verified) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python 3.12+ |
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
- **What It Is:** In LlamaIndex, an **Index** is a data structure over `TextNode[]` that determines how nodes are organized at build time and retrieved at query time:
  - `VectorStoreIndex`: Embeds each node into a vector and retrieves top-$k$ by cosine/dot similarity. **Practical default for 90% of RAG.**
  - `SummaryIndex` (formerly `ListIndex`): Stores nodes as an ordered list and scans **all** nodes at query time (or embeds if using `SummaryIndexEmbeddingRetriever`). Practical for small corpora (<20 chunks) or whole-document summarization.
  - `KeywordTableIndex` / `SimpleKeywordTableIndex`: Builds an inverted `keyword -> Set[node_id]` table (using an LLM or regex/RAKE extractor). Useful for exact-term/code/acronym lookup, though BM25/hybrid search often supersedes it in production.
  - `TreeIndex`: Builds a hierarchical tree of LLM-generated summaries bottom-up. **Mostly conceptual today**—high build-time LLM cost and latency make `VectorStoreIndex` + `tree_summarize` response synthesis more practical.
- **Why It Exists:** Different query intents (needle-in-a-haystack semantic lookup vs. whole-corpus summarization vs. exact keyword matching) require different retrieval complexity ($O(\log N)$ ANN vs. $O(N)$ full scan vs. $O(1)$ inverted-index lookup).
- **Setup Reference:** `Settings.llm` and `Settings.embed_model` (using `MockLLM` / fake embedder) are configured once per [`../00-setup/06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Nodes["TextNode[]"] --> V["VectorStoreIndex (Embeddings -> Top-K ANN)"]
    Nodes --> S["SummaryIndex (Sequential List -> Full Scan)"]
    Nodes --> K["KeywordTableIndex (Inverted Map -> Keyword Lookup)"]
    Nodes --> T["TreeIndex (Bottom-Up LLM Tree -> Conceptual)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.llm` (`MockLLM`) and `Settings.embed_model` (`MockEmbedding`) per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import (
    Document,
    Settings,
    SimpleKeywordTableIndex,
    SummaryIndex,
    TreeIndex,
    VectorStoreIndex,
)
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM

Settings.llm = MockLLM(max_tokens=32)
Settings.embed_model = MockEmbedding(embed_dim=16)

docs = [
    Document(text="VectorStoreIndex embeds chunks for semantic similarity search.", id_="d1"),
    Document(text="SummaryIndex stores nodes sequentially and scans all nodes.", id_="d2"),
    Document(text="KeywordTableIndex maps extracted keywords to node IDs.", id_="d3"),
]

vec_idx = VectorStoreIndex.from_documents(docs)
sum_idx = SummaryIndex.from_documents(docs)
kw_idx = SimpleKeywordTableIndex.from_documents(docs)
tree_idx = TreeIndex.from_documents(docs)

print("VectorStoreIndex nodes:", len(vec_idx.docstore.docs))
print("SummaryIndex nodes:", len(sum_idx.docstore.docs))
print("SimpleKeywordTableIndex keywords sample:", list(kw_idx.index_struct.table.keys())[:5])
print("TreeIndex root nodes:", len(tree_idx.index_struct.root_nodes))

vec_resp = vec_idx.as_query_engine(similarity_top_k=2).query("semantic search")
sum_resp = sum_idx.as_query_engine().query("summarize")
kw_resp = kw_idx.as_query_engine().query("keywords")
print("Vector query source_nodes:", len(vec_resp.source_nodes))
print("Summary query source_nodes:", len(sum_resp.source_nodes))
print("Keyword query source_nodes:", len(kw_resp.source_nodes))
```

**Observed Output (Python, scratch-verified):**
```text
VectorStoreIndex nodes: 3
SummaryIndex nodes: 3
SimpleKeywordTableIndex keywords sample: ['embeds', 'search', 'chunks', 'similarity', 'vectorstoreindex']
TreeIndex root nodes: 3
Vector query source_nodes: 2
Summary query source_nodes: 3
Keyword query source_nodes: 1
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.llm` and `Settings.embedModel` configured with the shared offline `FakeMockLLM` and `FakeEmbedModel` from [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import {
  Document,
  KeywordTableIndex,
  SummaryIndex,
  VectorStoreIndex,
} from "llamaindex";
// Assumes Settings.llm & Settings.embedModel are initialized from 00-setup

const docs = [
  new Document({ text: "VectorStoreIndex embeds chunks for semantic similarity search.", id_: "d1" }),
  new Document({ text: "SummaryIndex stores nodes sequentially and scans all nodes.", id_: "d2" }),
  new Document({ text: "KeywordTableIndex maps extracted keywords to node IDs.", id_: "d3" }),
];

const vecIdx = await VectorStoreIndex.fromDocuments(docs);
const sumIdx = await SummaryIndex.fromDocuments(docs);
const kwIdx = await KeywordTableIndex.fromDocuments(docs);

const vecResp = await vecIdx.asQueryEngine({ similarityTopK: 2 }).query({ query: "semantic search" });
const sumResp = await sumIdx.asQueryEngine().query({ query: "summarize" });
const kwResp = await kwIdx.asQueryEngine().query({ query: "keywords" });

console.log("VectorStoreIndex query sourceNodes:", vecResp.sourceNodes?.length ?? 0);
console.log("SummaryIndex query sourceNodes:", sumResp.sourceNodes?.length ?? 0);
console.log("KeywordTableIndex query sourceNodes:", kwResp.sourceNodes?.length ?? 0);
```

**Observed Output (TypeScript, scratch-verified):**
```text
VectorStoreIndex query sourceNodes: 2
SummaryIndex query sourceNodes: 3
KeywordTableIndex query sourceNodes: 3
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Vector & Summary** | `VectorStoreIndex`, `SummaryIndex` | `VectorStoreIndex`, `SummaryIndex` | Full parity for core build & query flows. |
| **Keyword Index** | `KeywordTableIndex` (LLM) & `SimpleKeywordTableIndex` (regex) | `KeywordTableIndex` (uses `KeywordTableSimpleRetriever` / `RAKE` / `LLM` modes) | Python separates `SimpleKeywordTableIndex` as its own class; TS configures mode on `KeywordTableIndex` retrievers. |
| **TreeIndex** | `TreeIndex` (built-in) | **Missing** in `LlamaIndexTS` (`0.12.x`) | Rare in production; if needed, use `VectorStoreIndex` + `tree_summarize` or a Python FastAPI service. |
| **Sync vs Async** | `from_documents()` is sync | `await fromDocuments()` is async | TS index construction is always asynchronous. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose `BaseRetriever` / `Retriever` (`Protocol` in Python, `interface` in TS) to the rest of your application instead of coupling routes to `VectorStoreIndex` or `SummaryIndex` directly—you can even route between them with a `RouterQueryEngine`.
- **Caching & Queues:** Cache query responses and retrieval results in **Redis** (keyed by `(index_version, query_hash, top_k)`). For `KeywordTableIndex` or `TreeIndex` builds that invoke an LLM per node, dispatch index builds to a **Redis-backed worker queue** to avoid HTTP timeouts.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `SummaryIndex` on thousands of chunks | Both | Huge token bills and slow sequential LLM refine loops. | Use `VectorStoreIndex` for large corpora; reserve `SummaryIndex` for small sets or map-reduce summaries. |
| Using `TreeIndex` / `KeywordTableIndex` (LLM) without cost checks | Python | Unexpected LLM calls during `from_documents()` build time. | Prefer `SimpleKeywordTableIndex` (zero LLM calls at build) or `VectorStoreIndex` + BM25 hybrid retrieval. |
| Expecting `TreeIndex` in `LlamaIndexTS` | TypeScript | Import error (`TreeIndex` does not exist). | Use `VectorStoreIndex` with `TreeSummarize` response synthesizer, or call a Python FastAPI service. |
| Relying on `KeywordTableIndex` for synonyms | Both | `"car"` misses `"automobile"` because it's exact-token matching. | Combine with `VectorStoreIndex` via hybrid retrieval. |

---

## 8. When to Use (and When NOT to Use)
- **Use `VectorStoreIndex`:** Default for semantic search, Q&A, and large document collections.
- **Use `SummaryIndex`:** Small document sets where you want **every** chunk included (e.g., summarizing a single 10-page contract).
- **Use `SimpleKeywordTableIndex` / `KeywordTableIndex`:** Exact identifier/error-code lookup when you don't have a BM25/hybrid vector store.
- **Avoid `TreeIndex`:** In almost all modern stacks, `VectorStoreIndex` + `tree_summarize` gives better quality at a fraction of the build cost.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When would you choose SummaryIndex over VectorStoreIndex?</summary>

- **Concise Answer:** Choose `SummaryIndex` when you need to synthesize across **all** nodes (such as summarizing an entire document), whereas `VectorStoreIndex` only retrieves the top-$k$ most similar chunks.
- **Go Deeper:** `VectorStoreIndex` with `similarity_top_k=5` will miss relevant facts spread across 50 chunks if asked for a global summary; `SummaryIndex` iterates through every node sequentially.
- **Common Trap:** Using `SummaryIndex` for Q&A over a 10,000-document knowledge base—every query will scan all 10,000 documents.
</details>

<details>
<summary>2. [Intermediate] What is the difference between KeywordTableIndex and SimpleKeywordTableIndex in Python?</summary>

- **Concise Answer:** `KeywordTableIndex` calls an LLM to extract keywords from each node at index build time, while `SimpleKeywordTableIndex` uses a fast local regex/NLP extractor with zero LLM calls.
- **Go Deeper:** Both store an inverted map `{keyword: set(node_ids)}` in `index_struct.table`, making lookup $O(1)$ per keyword, but `KeywordTableIndex` incurs build-time LLM latency and cost.
- **Common Trap:** Confusing `KeywordTableIndex` with BM25—`KeywordTableIndex` does not compute TF-IDF/BM25 relevance scores by default; it matches extracted keywords.
</details>

<details>
<summary>3. [Advanced] Why is TreeIndex mostly conceptual in modern production RAG?</summary>

- **Concise Answer:** `TreeIndex` requires recursive bottom-up LLM summarization at index build time, which is expensive, slow to update when a single document changes, and less flexible than vector retrieval + query-time `tree_summarize`.
- **Go Deeper:** Updating one leaf in a `TreeIndex` invalidates ancestor summary nodes up to the root, whereas `VectorStoreIndex` supports $O(1)$ single-node upserts and deletes.
- **Common Trap:** Assuming `TreeIndex` is required to use `response_mode="tree_summarize"`—`tree_summarize` is a **response synthesizer** mode that works on top of any retriever, including `VectorStoreIndex`.
</details>

---

## 10. Further Reading
- [Official LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [Official LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 01 - Node Parsers & Chunking](./01-node-parsers-and-chunking.md) | [Module Index](./README.md) | [Next: 03 - Storage Contexts & Persistence](./03-storage-contexts-and-persistence.md)
