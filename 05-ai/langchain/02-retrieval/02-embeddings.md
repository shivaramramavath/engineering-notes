# Embeddings (Dual-Language Framework Note)

> Turning text into dense vectors via `Embeddings` (Python) and `EmbeddingsInterface` (TypeScript), measuring cosine similarity, and caching vectors in Redis.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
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
- **What It Is:** An embedding model maps text into a fixed-length `float[]` vector where semantically similar texts lie closer together in vector space (measured by cosine similarity or dot product).
- **Why It Exists:** Keyword search misses synonyms ("refund" vs "money back"). Dense embeddings capture meaning, and LangChain's `Embeddings` / `EmbeddingsInterface` standardizes two operations: `embed_documents` (batch indexing) and `embed_query` (single search query).
- **Setup Reference:** `EmbeddingProvider` and offline fake embeddings (`HashFakeEmbeddings` / `SyntheticEmbeddings`) live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Indexer / Retriever
    participant Port as EmbeddingProvider
    participant Cache as Redis Cache (text_hash -> vec)
    participant Model as Embeddings Adapter (MODEL_NAME)

    App->>Port: get_embeddings()
    App->>Cache: MGET(sha256(texts))
    alt Cache Hit
        Cache-->>App: Cached float[][]
    else Cache Miss
        App->>Model: embed_documents(misses)
        Model-->>App: float[][]
        App->>Cache: SETEX(sha256, vec)
    end
```

---

## 3. Python Implementation
> **Setup:** Imports `HashFakeEmbeddings` / `EmbeddingProvider` pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from __future__ import annotations

import math
from collections.abc import Sequence

# Reuses HashFakeEmbeddings from 00-setup/04-provider-interface-and-fake-model.md
def cosine_similarity(a: Sequence[float], b: Sequence[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b, strict=True))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    return round(dot / (norm_a * norm_b), 4) if norm_a and norm_b else 0.0


embedder = HashFakeEmbeddings(size=8)
texts = [
    "LangGraph checkpointers persist state",
    "LangGraph checkpointers persist state",
    "Bananas are yellow",
]
vecs = embedder.embed_documents(texts)
q_vec = embedder.embed_query("LangGraph checkpointers persist state")
print("[02] Vector dim:", len(q_vec))
print("[02] Cosine(q, doc0):", cosine_similarity(q_vec, vecs[0]))
print("[02] Cosine(q, doc2):", cosine_similarity(q_vec, vecs[2]))
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[02] Vector dim: 8
[02] Cosine(q, doc0): 1.0
[02] Cosine(q, doc2): 0.2146
```

---

## 4. TypeScript Implementation
> **Setup:** Imports `SyntheticEmbeddings` / `EmbeddingProvider` pattern from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import type { EmbeddingsInterface } from "@langchain/core/embeddings";
import { SyntheticEmbeddings } from "@langchain/core/utils/testing";

function cosineSimilarity(a: number[], b: number[]): number {
  let dot = 0;
  let normA = 0;
  let normB = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    normA += a[i] * a[i];
    normB += b[i] * b[i];
  }
  const denom = Math.sqrt(normA) * Math.sqrt(normB);
  return denom ? Number((dot / denom).toFixed(4)) : 0;
}

const embedder: EmbeddingsInterface = new SyntheticEmbeddings({ vectorSize: 8 });
const texts = [
  "LangGraph checkpointers persist state",
  "LangGraph checkpointers persist state",
  "Bananas are yellow",
];
const vecs = await embedder.embedDocuments(texts);
const qVec = await embedder.embedQuery("LangGraph checkpointers persist state");
console.log("[02] Vector dim:", qVec.length);
console.log("[02] Cosine(q, doc0):", cosineSimilarity(qVec, vecs[0]));
console.log("[02] Cosine(q, doc2):", cosineSimilarity(qVec, vecs[2]));
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[02] Vector dim: 8
[02] Cosine(q, doc0): 1
[02] Cosine(q, doc2): 0.7259
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Interface Type** | `Embeddings` ABC (`langchain_core.embeddings`) | `EmbeddingsInterface` (`@langchain/core/embeddings`) | Both expose `embed_documents`/`embedDocuments` + `embed_query`/`embedQuery` |
| **Sync vs Async** | Sync (`embed_documents`) + Async (`aembed_documents`) | Async-only (`Promise<number[][]>`) | Always `await` in TS; use `aembed_*` in Python async services |
| **Offline Fake** | `HashFakeEmbeddings` (zero deps) or `DeterministicFakeEmbedding` (needs `numpy`) | `SyntheticEmbeddings({ vectorSize })` | TS built-in needs no extra deps; Python built-in requires `numpy` |
| **Feature Parity** | Full | Full | Wrap both behind `EmbeddingProvider` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `EmbeddingProvider` (`Protocol` in Python, `interface` in TypeScript) into vector stores and indexers. Never instantiate `OpenAIEmbeddings` directly inside ingestion functions.
- **Caching & Queues:** Wrap `embed_documents` / `embedDocuments` with a Redis cache keyed by `f"{embedding_model_id}:{sha256(text)}"`. For large backfills, push document batches onto a Redis queue so workers respect provider TPM/RPM limits.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Mixing embedding models between index and query | Both | Garbage search scores or dimension mismatch errors | Version vector collections by `{model_name}_{dim}` |
| Calling `embed_query` in a loop instead of `embed_documents` | Both | 10x–50x slower ingestion and rate-limit spikes | Batch chunks into `embed_documents` (e.g., 64–256 texts/call) |
| Calling `DeterministicFakeEmbedding` without `numpy` | Python | `NameError: name 'np' is not defined` | Use `HashFakeEmbeddings` or install `numpy` |
| Caching embeddings without model name in Redis key | Both | Stale vectors served after upgrading embedding model | Include `MODEL_NAME` and dimension in the Redis cache key |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building semantic search, clustering, deduplication, or hybrid dense+keyword retrieval.
- **Avoid / Simplify When:** Queries are exact IDs, SKUs, error codes, or regex patterns—BM25/SQL `ILIKE` is faster, cheaper, and more accurate than dense embeddings.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why do Embeddings interfaces have both embed_documents and embed_query?</summary>

- **Concise Answer:** `embed_documents` batches multiple texts for throughput during indexing, and asymmetric models (like E5, BGE, or Cohere) apply different instruction prefixes/modes for queries vs passages.
- **Go Deeper:** Using `embed_documents` for a query on an asymmetric model degrades recall.
- **Common Trap:** Assuming `embed_query(x)` and `embed_documents([x])[0]` always produce identical vectors across all providers.
</details>

<details>
<summary>2. [Intermediate] Why is cosine similarity preferred over Euclidean distance for text embeddings?</summary>

- **Concise Answer:** Cosine similarity measures the angle between vectors, ignoring magnitude differences caused by text length or normalization. For unit-normalized vectors, cosine similarity equals dot product.
- **Go Deeper:** Many vector databases (`pgvector`, Qdrant) optimize inner product (`<#>`) when vectors are pre-normalized to unit length.
- **Common Trap:** Comparing raw cosine scores across two different embedding models—score distributions are model-specific.
</details>

<details>
<summary>3. [Advanced] How do you migrate an existing vector index to a new embedding model with zero downtime?</summary>

- **Concise Answer:** Dual-write or backfill into a new collection/column keyed by the new model version, shadow-evaluate recall/precision, and atomically flip the read alias in your `VectorStorePort` config.
- **Go Deeper:** Caching raw chunk text + `doc_id` lets you re-embed in background Redis workers without re-parsing source PDFs.
- **Common Trap:** Overwriting vectors in-place during migration, which mixes old and new vector spaces mid-backfill.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Text Splitters Compared](./01-text-splitters-compared.md) | [Module Index](./README.md) | [Next: Vector Store Interface & Adapters](./03-vector-store-interface-and-adapters.md)
