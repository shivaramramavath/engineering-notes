# Retrievers & Postprocessors (Dual-Language Framework Note)

> Separate coarse candidate fetching (`VectorIndexRetriever`) from precision filtering and reranking (`SimilarityPostprocessor`, `RerankerPort`) to boost answer quality without bloating LLM context windows.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./02-vector-store-integrations-behind-an-interface.md`](./02-vector-store-integrations-behind-an-interface.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`VectorIndexRetriever` & `SimilarityPostprocessor` verified offline; cross-encoder / Cohere rerankers unverified — require API key or local model weights) |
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
- **What It Is:** A **Retriever** (`VectorIndexRetriever`) maps a query string to candidate `NodeWithScore` results using fast vector similarity (`similarity_top_k`). A **Node Postprocessor** (`SimilarityPostprocessor`, cross-encoder reranker) transforms, filters, or re-orders those candidate nodes *before* response synthesis.
- **Why It Exists:** Bi-encoder embeddings are fast (ANN search over millions of chunks) but trade off fine-grained query-document interaction. Fetching `top_k=20` with a retriever, dropping low-similarity noise with `SimilarityPostprocessor`, and reranking down to `top_n=4` yields higher precision at lower LLM token cost.
- **Setup Reference:** `Settings.embed_model` and fake models live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Query"] --> Ret["VectorIndexRetriever (top_k=20)"]
    Ret -->|"Candidate NodeWithScore[]"| Sim["SimilarityPostprocessor (cutoff)"]
    Sim -->|"Filtered Candidates"| Rerank["RerankerPort (Cross-Encoder / Cohere)"]
    Rerank -->|"Top-N High Precision Nodes"| Synth["Response Synthesizer / LLM"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.embed_model` (`MockEmbedding`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from typing import Protocol
from llama_index.core import Document, VectorStoreIndex
from llama_index.core.postprocessor import SimilarityPostprocessor
from llama_index.core.retrievers import VectorIndexRetriever
from llama_index.core.schema import NodeWithScore


class RerankerPort(Protocol):
    def rerank(self, query: str, nodes: list[NodeWithScore], top_n: int) -> list[NodeWithScore]: ...


docs = [
    Document(text="Ingestion pipelines transform documents into embedded nodes.", id_="doc-1"),
    Document(text="DocstoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_="doc-2"),
]

index = VectorStoreIndex.from_documents(docs)
retriever = VectorIndexRetriever(index=index, similarity_top_k=3)
raw_hits = retriever.retrieve("deduplicates unchanged documents")

postprocessor = SimilarityPostprocessor(similarity_cutoff=0.0)
filtered_hits = postprocessor.postprocess_nodes(raw_hits)
print(f"Retrieved={len(raw_hits)}, After SimilarityPostprocessor(cutoff=0.0)={len(filtered_hits)}")
```

**Observed Output (Python, scratch-verified):**
```text
Retrieved=2, After SimilarityPostprocessor(cutoff=0.0)=2
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.embedModel` (`FakeEmbedModel`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import {
  Document,
  SimilarityPostprocessor,
  VectorIndexRetriever,
  VectorStoreIndex,
  type NodeWithScore,
} from "llamaindex";

interface RerankerPort {
  rerank(query: string, nodes: NodeWithScore[], topN: number): Promise<NodeWithScore[]>;
}

const rawDocs = [
  new Document({ text: "Ingestion pipelines transform documents into embedded nodes.", id_: "doc-1" }),
  new Document({ text: "DocStoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_: "doc-2" }),
];

const index = await VectorStoreIndex.fromDocuments(rawDocs);
const retriever = new VectorIndexRetriever({ index, similarityTopK: 3 });
const rawHits = await retriever.retrieve({ query: "deduplicates unchanged documents" });

const postprocessor = new SimilarityPostprocessor({ similarityCutoff: 0.0 });
const filteredHits = await postprocessor.postprocessNodes(rawHits);
console.log(`Retrieved=${rawHits.length}, After SimilarityPostprocessor(cutoff=0.0)=${filteredHits.length}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Retrieved=2, After SimilarityPostprocessor(cutoff=0.0)=2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Retriever Call** | `retriever.retrieve("query")` (sync) / `aretrieve(...)` (async) | `await retriever.retrieve({ query })` | TS takes an object `{ query }` and is always async. |
| **Postprocessor Call** | `postprocessor.postprocess_nodes(nodes, query_bundle=...)` | `await postprocessor.postprocessNodes(nodes)` | TS method is camelCase and returns a `Promise<NodeWithScore[]>`. |
| **Rerankers** | `SentenceTransformerRerank`, `CohereRerank`, `LLMRerank` | `CohereRerank` / limited built-ins | Wrap external rerankers behind `RerankerPort` so you can call Cohere/BGE/Jina via HTTP in TS. |
| **Feature Parity** | Full (rich postprocessor ecosystem) | Partial (core `SimilarityPostprocessor` supported) | Complex postprocessors (`MetadataReplacementPostProcessor`, `LongContextReorder`) are Python-first. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary (`RerankerPort`):** Keep cross-encoder or API rerankers (Cohere, Jina, local BGE) behind `RerankerPort` (`Protocol` / `interface`). In tests, inject a no-op or deterministic keyword-overlap reranker; in production, swap in your GPU/API reranker.
- **Caching Rerank Scores:** Cross-encoder inference is O(N) per query-node pair. Cache `(query_hash, node_id, reranker_model) -> score` in Redis for repeated queries or shared evaluation runs.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Setting `similarity_cutoff` too high (e.g. `0.85`) | Both | `SimilarityPostprocessor` drops *all* nodes, returning empty context to the LLM | Calibrate `similarity_cutoff` empirically per embedding model (often `0.3–0.65` for cosine). |
| Using `similarity_top_k=2` before reranking | Both | Reranker only sees 2 candidates and cannot rescue relevant chunks ranked #5 | Retrieve wide (`top_k=15–25`), then rerank down to `top_n=3–5`. |
| Ignoring `score is None` in custom postprocessors | Python | `TypeError` when comparing `node.score < cutoff` on lexical/summary nodes | Always guard `if node.score is not None` or normalize scores before filtering. |
| Calling `postprocessNodes` synchronously in TS | TypeScript | Returns an unresolved `Promise` instead of `NodeWithScore[]` | Always `await postprocessor.postprocessNodes(...)`. |

---

## 8. When to Use (and When NOT to Use)
- **Use `VectorIndexRetriever` + `SimilarityPostprocessor` When:** You want a fast baseline that drops irrelevant tail chunks when a user asks an out-of-domain question.
- **Add a `RerankerPort` Cross-Encoder When:** Top-10 retrieval recall is high, but the best chunk sits at rank 4–8 and gets buried in the middle of the prompt.
- **Avoid / Simplify When:** Latency budget is <100ms total and `top_k=3` bi-encoder retrieval already meets your accuracy target.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is a two-stage retrieve-then-rerank pipeline better than just increasing `similarity_top_k`?</summary>

- **Concise Answer:** Stuffing 20 chunks into the LLM prompt increases token cost, latency, and "lost-in-the-middle" degradation; reranking scores all 20 candidates with a cross-encoder and passes only the top 3–5 to the LLM.
- **Go Deeper:** Bi-encoders embed query and document independently, whereas cross-encoders attend across query and document tokens jointly—far more accurate, but too slow to run over the full corpus.
- **Common Trap:** Running a cross-encoder over 10,000 chunks without a fast first-stage retriever.
</details>

<details>
<summary>2. [Intermediate] What happens if `SimilarityPostprocessor` filters out every retrieved node?</summary>

- **Concise Answer:** The response synthesizer receives an empty node list and either returns `"Empty Response"` or falls back to ungrounded LLM generation depending on the synthesizer mode.
- **Go Deeper:** In production, check `if not filtered_hits:` after postprocessing and return an explicit "I don't have enough information in the knowledge base" refusal rather than letting the LLM hallucinate.
- **Common Trap:** Hard-coding a `similarity_cutoff=0.8` from one embedding model and keeping it after switching to a model with a different cosine score distribution.
</details>

<details>
<summary>3. [Advanced] How do you test a retriever + postprocessor pipeline deterministically without calling live OpenAI/Cohere APIs?</summary>

- **Concise Answer:** Inject `MockEmbedding` / `FakeEmbedModel` and a deterministic `RerankerPort` stub behind `Protocol`/`interface`, and assert on retrieved node IDs, cutoff filtering, and ordering.
- **Go Deeper:** For real-world quality regression, pair offline unit tests with `RetrieverEvaluator` (Hit Rate / MRR) over a golden `(query, expected_node_id)` dataset in CI.
- **Common Trap:** Testing only end-to-end LLM string output, which masks whether a regression came from retrieval or generation.
</details>

---

## 10. Further Reading
- [LlamaIndex Retrievers Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/querying/retriever/)
- [LlamaIndex Node Postprocessors Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/querying/node_postprocessors/)
- [LlamaIndex.TS Retrievers (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 02 - Vector Store Integrations Behind an Interface](./02-vector-store-integrations-behind-an-interface.md) | [Module Index](./README.md) | [Next: 04 - BM25 & Hybrid Search](./04-bm25-and-hybrid-search.md)
