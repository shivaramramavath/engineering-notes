# Vector Stores Quick Table (Dual-Language Framework Note)

> Side-by-side Python and TypeScript package matrix for In-Memory, pgvector, Qdrant, Chroma, and Pinecone, covering hybrid search, metadata filtering, and swappable `VectorStore` adapters.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`../02-retrieval/03-vector-store-interface-and-adapters.md`](../02-retrieval/03-vector-store-interface-and-adapters.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **What It Is:** A unified `VectorStore` abstraction that standardizes document ingestion (`add_documents` / `addDocuments`), dense similarity search, and metadata filtering across local and distributed vector engines.
- **Why It Exists:** Retrieval pipelines often start in-memory during prototyping, move to `pgvector` for transactional SQL + vector joins, and scale to dedicated engines like Qdrant or Pinecone without rewriting RAG chains.

### Vector Store Quick-Reference Table

| Vector Store | Python Package & Class | TypeScript Package & Class | Hybrid Search (Dense + Sparse/BM25) | Metadata Filtering Notes | Best Fit |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **In-Memory** | `langchain_core.vectorstores` (`InMemoryVectorStore`) | `@langchain/core/vectorstores` (`VectorStore` base) / `@langchain/classic` (`MemoryVectorStore`) | Manual RRF / ensemble | Python/TS callable predicate `filter(doc)` | Unit tests, CI, small `<10k` chunk demos |
| **pgvector** | `langchain-postgres` (`PGVector`) | `@langchain/community` (`PGVectorStore`) | Pair with Postgres `tsvector` + RRF | Full SQL `WHERE` / JSONB `$eq`, `$in` filters; transactional with app tables | Teams already running PostgreSQL; strict multi-tenant joins |
| **Qdrant** | `langchain-qdrant` (`QdrantVectorStore`) | `@langchain/qdrant` (`QdrantVectorStore`) | Native sparse + dense (SPLADE / BM25 + RRF) | Rich payload indexes (`must`, `should`, `must_not`) with fast pre-filtering | High-throughput production RAG, self-hosted or Qdrant Cloud |
| **Chroma** | `langchain-chroma` (`Chroma`) | `@langchain/community` (`Chroma`) | Dense-first (external BM25 for hybrid) | Dict-based `where` (`$eq`, `$ne`, `$in`) | Local persistence on disk, fast developer prototyping |
| **Pinecone** | `langchain-pinecone` (`PineconeVectorStore`) | `@langchain/pinecone` (`PineconeStore`) | Native sparse-dense (`PineconeHybridSearchRetriever` / namespaces) | JSON metadata filter operators (`$eq`, `$gte`, `$in`) + namespace isolation | Zero-ops managed serverless vector infrastructure |

> **Filter Portability Rule:** Filter syntax varies across vendors (`callable` in memory, JSONB dict in pgvector, `Filter` struct in Qdrant). Keep filter translation inside your `VectorStorePort` adapter (see [`../02-retrieval/03-vector-store-interface-and-adapters.md`](../02-retrieval/03-vector-store-interface-and-adapters.md)).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Query["User Query + Tenant Filter"] --> Port["VectorStorePort (Protocol / interface)"]
    Port --> Mem["LocalVectorStore (Tests / CI)"]
    Port --> PG["PGVector (SQL + Metadata)"]
    Port --> Qd["Qdrant / Pinecone (Scale + Hybrid)"]
    Mem --> Docs["Filtered Top-K Documents"]
    PG --> Docs
    Qd --> Docs
```

---

## 3. Python Implementation
> **Setup:** Uses `Embeddings` and `VectorStore` from `langchain_core` without external services; `InMemoryVectorStore` in `langchain-core` requires `numpy`, so this verified snippet implements a zero-dependency `VectorStore` subclass.

```python
import hashlib
import math
from collections.abc import Iterable
from typing import Any

from langchain_core.documents import Document
from langchain_core.embeddings import Embeddings
from langchain_core.vectorstores import VectorStore


class HashEmbeddings(Embeddings):
    def _vec(self, text: str) -> list[float]:
        digest = hashlib.sha256(text.encode("utf-8")).digest()
        return [b / 255.0 for b in digest[:8]]

    def embed_documents(self, texts: list[str]) -> list[list[float]]:
        return [self._vec(t) for t in texts]

    def embed_query(self, text: str) -> list[float]:
        return self._vec(text)


def _cos(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b, strict=True))
    na = math.sqrt(sum(x * x for x in a))
    nb = math.sqrt(sum(y * y for y in b))
    return dot / (na * nb) if na and nb else 0.0


class LocalVectorStore(VectorStore):
    def __init__(self, embedding: Embeddings) -> None:
        self._embedding = embedding
        self._rows: list[tuple[Document, list[float]]] = []

    def add_texts(self, texts: Iterable[str], metadatas: list[dict[str, Any]] | None = None, **kwargs: Any) -> list[str]:
        items = list(texts)
        vecs = self._embedding.embed_documents(items)
        for i, (t, v) in enumerate(zip(items, vecs, strict=True)):
            self._rows.append((Document(page_content=t, metadata=(metadatas or [{}])[i]), v))
        return [str(i) for i in range(len(items))]

    def similarity_search(self, query: str, k: int = 4, **kwargs: Any) -> list[Document]:
        fn = kwargs.get("filter")
        qv = self._embedding.embed_query(query)
        scored = [(d, _cos(qv, v)) for d, v in self._rows if fn is None or fn(d)]
        scored.sort(key=lambda x: x[1], reverse=True)
        return [d for d, _ in scored[:k]]

    @classmethod
    def from_texts(cls, texts: list[str], embedding: Embeddings, metadatas: list[dict[str, Any]] | None = None, **kwargs: Any) -> "LocalVectorStore":
        s = cls(embedding)
        s.add_texts(texts, metadatas=metadatas)
        return s


store = LocalVectorStore(embedding=HashEmbeddings())
store.add_documents(
    [
        Document(page_content="pgvector runs inside PostgreSQL", metadata={"tenant": "acme", "kind": "sql"}),
        Document(page_content="Qdrant supports HNSW and payload filters", metadata={"tenant": "beta", "kind": "vector"}),
    ]
)
hits = store.similarity_search("PostgreSQL vector search", k=2, filter=lambda d: d.metadata.get("tenant") == "acme")
print("01:", [(d.page_content, d.metadata["tenant"]) for d in hits])
```

**Observed Output (Python, scratch-verified):**
```text
01: [('pgvector runs inside PostgreSQL', 'acme')]
```

---

## 4. TypeScript Implementation
> **Setup:** Extends `VectorStore` from `@langchain/core/vectorstores` with deterministic hash embeddings for offline verification.

```typescript
import { createHash } from "node:crypto";
import { Document } from "@langchain/core/documents";
import { Embeddings } from "@langchain/core/embeddings";
import { VectorStore } from "@langchain/core/vectorstores";

class HashEmbeddings extends Embeddings {
  constructor() {
    super({});
  }
  private vec(text: string): number[] {
    const digest = createHash("sha256").update(text).digest();
    return Array.from(digest.subarray(0, 8)).map((b: number) => b / 255);
  }
  async embedDocuments(texts: string[]): Promise<number[][]> {
    return texts.map((t) => this.vec(t));
  }
  async embedQuery(text: string): Promise<number[]> {
    return this.vec(text);
  }
}

function cos(a: number[], b: number[]): number {
  let dot = 0, na = 0, nb = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    na += a[i] * a[i];
    nb += b[i] * b[i];
  }
  return na && nb ? dot / (Math.sqrt(na) * Math.sqrt(nb)) : 0;
}

class LocalVectorStore extends VectorStore {
  private rows: { doc: Document; vec: number[] }[] = [];
  _vectorstoreType(): string { return "local_memory"; }
  async addVectors(vectors: number[][], documents: Document[]): Promise<string[]> {
    documents.forEach((doc, i) => this.rows.push({ doc, vec: vectors[i] }));
    return documents.map((_, i) => String(i));
  }
  async addDocuments(documents: Document[]): Promise<string[]> {
    const vecs = await this.embeddings.embedDocuments(documents.map((d) => d.pageContent));
    return this.addVectors(vecs, documents);
  }
  async similaritySearchVectorWithScore(
    query: number[],
    k: number,
    filter?: (doc: Document) => boolean
  ): Promise<[Document, number][]> {
    return this.rows
      .filter((r) => !filter || filter(r.doc))
      .map((r): [Document, number] => [r.doc, cos(query, r.vec)])
      .sort((a, b) => b[1] - a[1])
      .slice(0, k);
  }
}

const store = new LocalVectorStore(new HashEmbeddings(), {});
await store.addDocuments([
  new Document({ pageContent: "pgvector runs inside PostgreSQL", metadata: { tenant: "acme", kind: "sql" } }),
  new Document({ pageContent: "Qdrant supports HNSW and payload filters", metadata: { tenant: "beta", kind: "vector" } }),
]);
const hits = await store.similaritySearch(
  "PostgreSQL vector search",
  2,
  (doc: Document) => doc.metadata.tenant === "acme"
);
console.log("01:", hits.map((d: Document) => [d.pageContent, d.metadata.tenant]));
```

**Observed Output (TypeScript, scratch-verified):**
```text
01: [ [ 'pgvector runs inside PostgreSQL', 'acme' ] ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Store** | `InMemoryVectorStore` in `langchain_core` (requires `numpy`) | `VectorStore` base in `@langchain/core`; `MemoryVectorStore` in `@langchain/classic` | Python raises `ImportError` if `numpy` is absent; subclass `VectorStore` for zero-dep tests |
| **pgvector Package** | `langchain-postgres` (`PGVector`) | `@langchain/community` (`PGVectorStore`) | Python migrated from `langchain_community.vectorstores.PGVector` to `langchain-postgres` |
| **Async / Sync** | Sync `similarity_search` + async `asimilarity_search` | Async-only `await store.similaritySearch()` | TypeScript vector operations always return `Promise` |
| **Feature Parity** | Mature hybrid sparse-dense in Qdrant/Pinecone | Full dense + filter parity; sparse hybrid often uses native client | Keep hybrid RRF fusion in a small adapter if cross-language parity is required |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `VectorStore` behind `VectorStorePort` (`Protocol` in Python, `interface` in TypeScript) accepting a portable `filter_meta: dict[str, Any]` / `Record<string, unknown>` so callers never pass vendor-specific filter DSLs.
- **Caching & Queues:** Cache query embeddings and frequent top-k retrieval results in Redis (`TTL` + tenant namespace in key), and offload document chunking + embedding ingestion to Redis-backed background workers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Post-filtering instead of pre-filtering | Both | Empty or `< k` results for selective tenant filters | Ensure the vector store applies metadata filters *before* or *during* ANN index traversal (e.g., Qdrant payload index, pgvector `WHERE` + HNSW) |
| Mixing embedding models in one collection | Both | Nonsensical cosine scores | Store `embedding_model` in collection name or metadata; re-index when changing `EMBEDDING_MODEL_NAME` |
| Using `InMemoryVectorStore` in Python without `numpy` | Python | `ImportError: cosine_similarity requires numpy` | Install `numpy` or use a pure-Python `VectorStore` in lightweight CI |
| Missing metadata indexes on filter keys | Both | Full-collection scans as corpus grows | Create payload/JSONB indexes on `tenant_id` and `doc_id` at provisioning time |

---

## 8. When to Use (and When NOT to Use)
- **Use In-Memory:** Unit tests, CI pipelines, and ephemeral `<10k` chunk prototypes.
- **Use `pgvector`:** You already run PostgreSQL and need ACID transactions with relational tables.
- **Use `Qdrant` / `Pinecone`:** Large-scale (`10M+` vectors), native sparse+dense hybrid search, or dedicated SLA isolation.
- **Avoid Vector Stores When:** Exact keyword/SQL lookup or small static context (`<8k` tokens) fits directly in the prompt.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is metadata pre-filtering critical in multi-tenant RAG?</summary>

- **Concise Answer:** Pre-filtering restricts ANN search to documents belonging to the caller's `tenant_id` before returning top-k results, preventing both cross-tenant data leaks and empty result sets.
- **Go Deeper:** Post-filtering fetches top-k globally and discards unauthorized rows afterward, which can yield zero results if another tenant dominates the semantic neighborhood.
- **Common Trap:** Filtering documents in Python/TypeScript *after* `similarity_search(k=5)` returns.
</details>

<details>
<summary>2. [Intermediate] When would you choose pgvector over Qdrant or Pinecone?</summary>

- **Concise Answer:** Choose `pgvector` when your application already runs PostgreSQL and needs transactional consistency between relational records (permissions, billing, doc status) and vector embeddings.
- **Go Deeper:** Dedicated vector databases like Qdrant or Pinecone pull ahead at tens of millions of vectors, high QPS, or when native SPLADE/BM25 sparse+dense hybrid search is required.
- **Common Trap:** Spinning up a separate vector database for a 50k-row app that already has Postgres, adding unnecessary operational complexity.
</details>

<details>
<summary>3. [Advanced] Why shouldn't LangChain callers pass vendor-specific filter dicts directly into retrievers?</summary>

- **Concise Answer:** Vendor filter DSLs differ (`lambda doc` in memory, `$eq` in Chroma/Pinecone, `FieldCondition` in Qdrant, SQL in pgvector), so leaking them into business logic breaks swappability.
- **Go Deeper:** Translating a neutral `filter_meta: dict[str, Any]` inside a `VectorStorePort` adapter lets you run tests against `LocalVectorStore` and production against Qdrant/pgvector with zero caller changes.
- **Common Trap:** Hard-coding Qdrant `models.Filter` objects inside agent tools.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Middleware](https://docs.langchain.com/)

---

**Navigation:** [Prev: 00 Providers Quick Table](./00-providers-quick-table.md) | [Module Index](./README.md) | [Next: 02 Tools and Toolkits Quick Table](./02-tools-and-toolkits-quick-table.md)
