# Vector Store Interface & Adapters (Dual-Language Framework Note)

> Keeping vector databases swappable behind a `VectorStorePort` (`Protocol` in Python, `interface` in TypeScript), with offline-verified `InMemoryVectorStore` and adapter patterns for `pgvector`, Qdrant, and Chroma.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`02-embeddings.md`](./02-embeddings.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`InMemory` verified offline; `pgvector`/Qdrant/Chroma adapters unverified without Docker/service) |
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
- **What It Is:** A vector store indexes `(id, document, vector, metadata)` tuples and executes approximate or exact nearest-neighbor search with optional metadata filters.
- **Why It Exists:** Every vector DB (`pgvector`, Qdrant, Chroma, Pinecone) has its own client SDK, filter syntax, and connection lifecycle. Defining a thin `VectorStorePort` boundary lets tests run against an in-memory store while production swaps in `pgvector` or Qdrant without touching application logic.

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    App["RAG / Retriever Service"] --> Port["VectorStorePort (Protocol / interface)"]
    Port --> Mem["InMemoryVectorStoreAdapter (Tests / Offline)"]
    Port --> PG["PgVectorAdapter (unverified: needs Postgres)"]
    Port --> QD["QdrantAdapter (unverified: needs Qdrant)"]
    Port --> CH["ChromaAdapter (unverified: needs Chroma)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `HashFakeEmbeddings` and `cosine_similarity` from [`02-embeddings.md`](./02-embeddings.md) / [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
> **Note:** Built-in `langchain_core.vectorstores.InMemoryVectorStore` requires `numpy` for its internal `_cosine_similarity`. The `PureInMemoryVectorStore(VectorStore)` below works with zero extra dependencies; swap it for `InMemoryVectorStore` if `numpy` is installed.

```python
from __future__ import annotations

from collections.abc import Iterable, Sequence
from dataclasses import dataclass
from typing import Any, Protocol

from langchain_core.documents import Document
from langchain_core.embeddings import Embeddings
from langchain_core.vectorstores import VectorStore


class VectorStorePort(Protocol):
    def add_documents(self, documents: Sequence[Document]) -> list[str]: ...
    def similarity_search_with_score(
        self, query: str, k: int = 3, filter_meta: dict[str, Any] | None = None
    ) -> list[tuple[Document, float]]: ...


class PureInMemoryVectorStore(VectorStore):
    """Zero-dependency VectorStore (avoids InMemoryVectorStore's numpy requirement)."""

    def __init__(self, embedding: Embeddings) -> None:
        self._embedding = embedding
        self._entries: list[tuple[str, Document, list[float]]] = []

    @property
    def embeddings(self) -> Embeddings:
        return self._embedding

    def add_texts(
        self,
        texts: Iterable[str],
        metadatas: list[dict[str, Any]] | None = None,
        *,
        ids: list[str] | None = None,
        **kwargs: Any,
    ) -> list[str]:
        text_list = list(texts)
        vectors = self._embedding.embed_documents(text_list)
        out_ids: list[str] = []
        for idx, (text, vec) in enumerate(zip(text_list, vectors, strict=True)):
            doc_id = ids[idx] if ids else f"mem_{len(self._entries) + 1}"
            meta = metadatas[idx] if metadatas else {}
            self._entries.append((doc_id, Document(page_content=text, metadata=meta), vec))
            out_ids.append(doc_id)
        return out_ids

    def similarity_search(self, query: str, k: int = 4, **kwargs: Any) -> list[Document]:
        return [doc for doc, _ in self.similarity_search_with_score(query, k=k, **kwargs)]

    def similarity_search_with_score(
        self, query: str, k: int = 4, **kwargs: Any
    ) -> list[tuple[Document, float]]:
        filter_fn = kwargs.get("filter")
        q_vec = self._embedding.embed_query(query)
        candidates = [
            (doc, cosine_similarity(q_vec, vec))
            for _, doc, vec in self._entries
            if filter_fn is None or filter_fn(doc)
        ]
        candidates.sort(key=lambda pair: pair[1], reverse=True)
        return candidates[:k]

    @classmethod
    def from_texts(
        cls,
        texts: list[str],
        embedding: Embeddings,
        metadatas: list[dict[str, Any]] | None = None,
        *,
        ids: list[str] | None = None,
        **kwargs: Any,
    ) -> PureInMemoryVectorStore:
        store = cls(embedding=embedding)
        store.add_texts(texts, metadatas=metadatas, ids=ids, **kwargs)
        return store


@dataclass
class InMemoryVectorStoreAdapter:
    store: VectorStore

    def add_documents(self, documents: Sequence[Document]) -> list[str]:
        return self.store.add_documents(list(documents))

    def similarity_search_with_score(
        self, query: str, k: int = 3, filter_meta: dict[str, Any] | None = None
    ) -> list[tuple[Document, float]]:
        def _predicate(doc: Document) -> bool:
            if not filter_meta:
                return True
            return all(doc.metadata.get(key) == val for key, val in filter_meta.items())

        return self.store.similarity_search_with_score(query, k=k, filter=_predicate)


adapter: VectorStorePort = InMemoryVectorStoreAdapter(
    PureInMemoryVectorStore(embedding=HashFakeEmbeddings(size=8))
)
ids = adapter.add_documents(docs)
results = adapter.similarity_search_with_score(
    "Redis caches embeddings", k=2, filter_meta={"tenant_id": "eng"}
)
print("[03] Added IDs count:", len(ids))
for doc, score in results:
    print(f"  - score={score:.4f} id={doc.metadata['doc_id']}: {doc.page_content}")
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[03] Added IDs count: 2
  - score=0.2488 id=d2: Redis caches embeddings by SHA-256 text hash.
  - score=-0.2917 id=d1: LangChain v1 uses create_agent for tool loops.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `SyntheticEmbeddings` and `cosineSimilarity` from [`02-embeddings.md`](./02-embeddings.md). Extends `VectorStore` from `@langchain/core/vectorstores` directly so zero external packages are needed.

```typescript
import { Document } from "@langchain/core/documents";
import { SyntheticEmbeddings } from "@langchain/core/utils/testing";
import { VectorStore } from "@langchain/core/vectorstores";

export interface VectorStorePort {
  addDocuments(documents: Document[]): Promise<string[]>;
  similaritySearchWithScore(
    query: string,
    k?: number,
    filterMeta?: Record<string, unknown>
  ): Promise<[Document, number][]>;
}

class InMemoryVectorStore extends VectorStore {
  private entries: { id: string; doc: Document; vector: number[] }[] = [];

  _vectorstoreType(): string {
    return "in_memory";
  }

  async addVectors(vectors: number[][], documents: Document[]): Promise<string[]> {
    const ids: string[] = [];
    for (let i = 0; i < documents.length; i++) {
      const id = `mem_${this.entries.length + 1}`;
      this.entries.push({ id, doc: documents[i], vector: vectors[i] });
      ids.push(id);
    }
    return ids;
  }

  async addDocuments(documents: Document[]): Promise<string[]> {
    const vectors = await this.embeddings.embedDocuments(
      documents.map((d) => d.pageContent)
    );
    return this.addVectors(vectors, documents);
  }

  async similaritySearchVectorWithScore(
    query: number[],
    k: number,
    filter?: (doc: Document) => boolean
  ): Promise<[Document, number][]> {
    const filtered = filter
      ? this.entries.filter((e) => filter(e.doc))
      : this.entries;
    return filtered
      .map((e): [Document, number] => [e.doc, cosineSimilarity(query, e.vector)])
      .sort((a, b) => b[1] - a[1])
      .slice(0, k);
  }
}

class InMemoryVectorStoreAdapter implements VectorStorePort {
  private readonly store: InMemoryVectorStore;

  constructor(store: InMemoryVectorStore) {
    this.store = store;
  }

  addDocuments(documents: Document[]): Promise<string[]> {
    return this.store.addDocuments(documents);
  }

  similaritySearchWithScore(
    query: string,
    k = 3,
    filterMeta?: Record<string, unknown>
  ): Promise<[Document, number][]> {
    const predicate = filterMeta
      ? (doc: Document) =>
          Object.entries(filterMeta).every(([key, val]) => doc.metadata[key] === val)
      : undefined;
    return this.store.similaritySearchWithScore(query, k, predicate);
  }
}

const store = new InMemoryVectorStore(new SyntheticEmbeddings({ vectorSize: 8 }), {});
const adapter: VectorStorePort = new InMemoryVectorStoreAdapter(store);
const ids = await adapter.addDocuments(docs);
const results = await adapter.similaritySearchWithScore("Redis caches embeddings", 2, {
  tenant_id: "eng",
});
console.log("[03] Added IDs count:", ids.length);
for (const [doc, score] of results) {
  console.log(`  - score=${score.toFixed(4)} id=${doc.metadata.doc_id}: ${doc.pageContent}`);
}
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[03] Added IDs count: 2
  - score=0.7485 id=d2: Redis caches embeddings by SHA-256 text hash.
  - score=0.6569 id=d1: LangChain v1 uses createAgent for tool loops.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Store** | `langchain_core.vectorstores.InMemoryVectorStore` (needs `numpy`) | Removed from `@langchain/core`; implement `VectorStore` or use `@langchain/community` | Subclassing `VectorStore` takes ~35 lines and removes extra deps |
| **Filter Semantics** | Callable `filter=lambda doc: ...` (in-memory) vs dict/DSL (DBs) | Callable `(doc) => boolean` vs DB filter object | Translate `filter_meta: dict` inside each adapter |
| **Score Direction** | Similarity (`1.0` = best) or distance (`0.0` = best) depending on backend | Same backend-dependent convention | Normalize score interpretation inside your `VectorStorePort` adapter |
| **Feature Parity** | Full | Full | `VectorStorePort` hides backend filter & score differences |

---

## 6. Interfaces, Swappability & Caching
- **Production Adapters (unverified: need Docker / external service):**
  - **pgvector** (`langchain-postgres` / `@langchain/community/vectorstores/pgvector`): Best when you already run Postgres and need ACID joins + `tenant_id` SQL indexes. Translate `filter_meta` into JSONB containment (`metadata @> $1`).
  - **Qdrant** (`langchain-qdrant` / `@langchain/qdrant`): Best for high-throughput HNSW + payload filtering + sparse/dense hybrid vectors. Translate `filter_meta` into `Filter(must=[FieldCondition(...)])`.
  - **Chroma** (`langchain-chroma` / `@langchain/community/vectorstores/chroma`): Fast local/embedded prototyping; keep behind `VectorStorePort` so migrating to `pgvector` or Qdrant is a one-file change.
- **Caching & Queues:** Cache frequent `(query_hash, filter_hash, k)` retrieval results in Redis with a short TTL (e.g., 60–300s) and invalidate on document upsert.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `InMemoryVectorStore` without `numpy` | Python | `ImportError: cosine_similarity requires numpy` | Install `numpy` or use `PureInMemoryVectorStore` |
| Passing raw Qdrant/pgvector filter dicts from domain code | Both | Vendor lock-in; tests break against in-memory store | Accept neutral `filter_meta` in `VectorStorePort` and translate per adapter |
| Filtering *after* top-`k` vector search | Both | Fewer than `k` results (or 0) when `tenant_id` is selective | Use pre-filtering inside the vector DB (`HNSW` payload index / `WHERE`) |
| Missing `tenant_id` enforcement on multi-tenant stores | Both | Cross-tenant data leak | Require `tenant_id` as a mandatory parameter on `VectorStorePort` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need semantic nearest-neighbor search over >1,000 chunks, or want test/prod parity between in-memory and `pgvector`/Qdrant.
- **Avoid / Simplify When:** Your corpus has <200 short documents—passing them directly or using simple keyword search avoids vector DB operational overhead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why wrap LangChain's VectorStore behind your own VectorStorePort interface?</summary>

- **Concise Answer:** Different vector DBs have incompatible metadata filter syntaxes, distance metrics (cosine similarity vs L2 distance), and upsert/delete APIs. `VectorStorePort` normalizes those differences at the adapter boundary.
- **Go Deeper:** It also lets you enforce mandatory `tenant_id` filtering in one place so no caller can accidentally query across tenants.
- **Common Trap:** Exposing `filter: Any` directly from Qdrant or Chroma into business services.
</details>

<details>
<summary>2. [Intermediate] What is the difference between pre-filtering and post-filtering in vector search?</summary>

- **Concise Answer:** Post-filtering fetches top-`k` globally and then drops non-matching metadata (risking 0 results). Pre-filtering restricts candidates *during* index traversal so you still get `k` matching results.
- **Go Deeper:** In `pgvector`, use partial/HNSW indexes or iterative scans; in Qdrant, create payload indexes on filter fields (`tenant_id`, `year`).
- **Common Trap:** Testing post-filtering on a tiny 10-doc dev dataset and hitting empty results in production with 100 tenants.
</details>

<details>
<summary>3. [Advanced] When would you pick pgvector over a dedicated vector DB like Qdrant?</summary>

- **Concise Answer:** Pick `pgvector` when you already operate Postgres, need transactional consistency between relational rows and vectors, or have <10M vectors. Pick Qdrant when you need distributed sharding, sub-10ms tail latency at tens of millions of vectors, or native sparse+dense hybrid scoring.
- **Go Deeper:** Keep both behind `VectorStorePort` so you can start on `pgvector` and migrate to Qdrant only when scale demands it.
- **Common Trap:** Adopting a separate vector DB on day one before your dataset outgrows Postgres.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Embeddings](./02-embeddings.md) | [Module Index](./README.md) | [Next: Retrievers](./04-retrievers.md)
