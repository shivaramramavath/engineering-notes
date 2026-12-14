# Vector Store Integrations Behind an Interface (Dual-Language Framework Note)

> Decouple your RAG application from specific vector databases by wrapping `SimpleVectorStore` (offline/dev) and external stores (pgvector, Qdrant, Chroma) behind a typed `VectorStorePort` (`Protocol` in Python, `interface` in TypeScript).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`../01-core/03-storage-contexts-and-persistence.md`](../01-core/03-storage-contexts-and-persistence.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`SimpleVectorStore` verified offline; pgvector / Qdrant / Chroma adapters unverified — require Docker / external service) |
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
- **What It Is:** A vector store persists node embeddings and executes approximate nearest-neighbor (ANN) similarity queries. LlamaIndex provides `BasePydanticVectorStore` / `VectorStore` adapters for `SimpleVectorStore` (in-memory/JSON) and production databases (`PGVectorStore`, `QdrantVectorStore`, `ChromaVectorStore`).
- **Why It Exists:** Vector DBs evolve fast—teams frequently start with `SimpleVectorStore` in unit tests, move to `pgvector` for transactional SQL joins, or adopt `Qdrant` for high-throughput HNSW filtering. Wrapping the store behind a domain `VectorStorePort` keeps business logic independent of vendor SDKs.
- **Setup Reference:** `Settings.embed_model` and fake embedders live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    App["Application / RAG Service"] --> Port["VectorStorePort (Protocol / interface)"]
    Port -->|"Unit Tests / Local"| Simple["SimpleVectorStore (Verified Offline)"]
    Port -->|"Prod SQL + Vectors"| PG["PGVectorStore (Docker/RDS)"]
    Port -->|"Prod Dedicated ANN"| Qd["QdrantVectorStore (Docker/Cloud)"]
    Port -->|"Local Dev Server"| Ch["ChromaVectorStore (Docker/Local)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.embed_model` (`MockEmbedding`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from typing import Protocol
from llama_index.core import StorageContext, VectorStoreIndex
from llama_index.core.schema import NodeWithScore, TextNode
from llama_index.core.vector_stores import SimpleVectorStore


class VectorStorePort(Protocol):
    def upsert_nodes(self, nodes: list[TextNode]) -> None: ...
    def query_top_k(self, query: str, k: int) -> list[NodeWithScore]: ...


class SimpleVectorStoreAdapter:
    def __init__(self) -> None:
        self._vs = SimpleVectorStore()
        self._storage = StorageContext.from_defaults(vector_store=self._vs)
        self._index: VectorStoreIndex | None = None

    def upsert_nodes(self, nodes: list[TextNode]) -> None:
        self._index = VectorStoreIndex(nodes, storage_context=self._storage)

    def query_top_k(self, query: str, k: int) -> list[NodeWithScore]:
        assert self._index is not None
        return self._index.as_retriever(similarity_top_k=k).retrieve(query)


adapter: VectorStorePort = SimpleVectorStoreAdapter()
sample_nodes = [
    TextNode(text="Ingestion pipelines transform documents into embedded nodes.", id_="n1"),
    TextNode(text="Vector stores persist embeddings for fast ANN lookup.", id_="n2"),
]
adapter.upsert_nodes(sample_nodes)
vs_hits = adapter.query_top_k("embedded nodes", k=2)
print(f"VectorStorePort hits={len(vs_hits)} | top_id={vs_hits[0].node.node_id}")
```

**Observed Output (Python, scratch-verified):**
```text
VectorStorePort hits=2 | top_id=n1
```

**External Vector Store Adapters (pgvector / Qdrant / Chroma — `unverified (requires Docker / external service)`):**
```python
# Swap SimpleVectorStore() above with any installed integration:
# from llama_index.vector_stores.postgres import PGVectorStore
# from llama_index.vector_stores.qdrant import QdrantVectorStore
# from llama_index.vector_stores.chroma import ChromaVectorStore
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.embedModel` (`FakeEmbedModel`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import {
  SimpleVectorStore,
  TextNode,
  VectorStoreIndex,
  storageContextFromDefaults,
  type NodeWithScore,
} from "llamaindex";

interface VectorStorePort {
  upsertNodes(nodes: TextNode[]): Promise<void>;
  queryTopK(query: string, k: number): Promise<NodeWithScore[]>;
}

class SimpleVectorStoreAdapter implements VectorStorePort {
  private index: VectorStoreIndex | null = null;

  async upsertNodes(nodes: TextNode[]): Promise<void> {
    const vs = new SimpleVectorStore();
    const storageContext = await storageContextFromDefaults({ vectorStore: vs });
    this.index = await VectorStoreIndex.init({ nodes, storageContext });
  }

  async queryTopK(query: string, k: number): Promise<NodeWithScore[]> {
    if (!this.index) throw new Error("Index not initialized");
    return this.index.asRetriever({ similarityTopK: k }).retrieve({ query });
  }
}

const adapter: VectorStorePort = new SimpleVectorStoreAdapter();
const sampleNodes = [
  new TextNode({ text: "Ingestion pipelines transform documents into embedded nodes.", id_: "n1" }),
  new TextNode({ text: "Vector stores persist embeddings for fast ANN lookup.", id_: "n2" }),
];
await adapter.upsertNodes(sampleNodes);
const vsHits = await adapter.queryTopK("embedded nodes", 2);
console.log(`VectorStorePort hits=${vsHits.length} | top_id=${vsHits[0].node.id_}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
VectorStorePort hits=2 | top_id=n1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Store** | `SimpleVectorStore` (`llama_index.core.vector_stores`) | `SimpleVectorStore` (`llamaindex`) | Both work offline; TS requires `await storageContextFromDefaults(...)` and `await VectorStoreIndex.init(...)`. |
| **External Integrations** | `llama-index-vector-stores-postgres`, `-qdrant`, `-chroma`, etc. | Separate `@llamaindex/*` packages (many archived/lagging) | Keep vendor calls behind `VectorStorePort`; in TS, consider calling Qdrant/pgvector SDK directly inside your adapter if needed. |
| **Filter Support** | `MetadataFilters` + `FilterOperator` translated per store | Partial filter translation across stores | Always test metadata filters against your target DB (not just `SimpleVectorStore`). |
| **Feature Parity** | Full (40+ maintained integrations) | Partial (archived upstream) | For advanced hybrid/sparse vector DB features (e.g., Qdrant sparse+dense), Python is the reference. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary (`VectorStorePort`):** Expose only the operations your domain needs (`upsertNodes`, `queryTopK`, `deleteByDocId`) on a `Protocol` / `interface`. Your tests inject `SimpleVectorStoreAdapter`, while staging/prod injects `PGVectorStoreAdapter` or `QdrantVectorStoreAdapter`.
- **Caching Query Vectors & Results:** Store `query -> embedding` in Redis with a TTL so repeated user queries skip the embedding API call, and cache `(query_hash, filter_hash, top_k) -> node_ids` when corpus updates are infrequent.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Embedding dimension mismatch | Both | DB throws `dimension 1536 != 384` on upsert or query | Record `embed_dim` and `embed_model` name in collection metadata; recreate collection on model change. |
| Relying on `SimpleVectorStore` in production | Both | O(N) brute-force scan in RAM; data lost on container restart | Use `SimpleVectorStore` only for unit tests and small (<10k nodes) local demos; use pgvector/Qdrant in prod. |
| Forgetting `persist_dir` / `storageContext` wiring | Python / TS | Vectors stay in memory and aren't reloaded | Pass `StorageContext.from_defaults(vector_store=...)` and call `.persist()` (Python) or `persistDir` (TS). |
| Leaking vendor-specific filter dicts into business logic | Both | Changing from Chroma to Qdrant breaks all service methods | Translate domain filter objects inside the `VectorStorePort` adapter. |

---

## 8. When to Use (and When NOT to Use)
- **Use `SimpleVectorStore` When:** Writing fast, deterministic offline unit tests or indexing small datasets (<5,000 chunks).
- **Use `PGVectorStore` / `QdrantVectorStore` When:** You need persistence, horizontal scaling, HNSW indexing, or strict multi-tenant metadata filtering.
- **Avoid / Simplify When:** Your entire corpus fits in a single LLM prompt (<20k tokens)—skip vector stores entirely and pass the text directly.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you wrap LlamaIndex's `VectorStore` behind your own `VectorStorePort` interface?</summary>

- **Concise Answer:** It isolates vendor-specific connection, collection-creation, and filter quirks from your RAG business logic, enabling zero-change swaps between `SimpleVectorStore` (tests) and pgvector/Qdrant (production).
- **Go Deeper:** It also protects TypeScript services from upstream `LlamaIndexTS` archival—if an adapter lags, you can swap it for the official `@qdrant/js-client-rest` or `pg` driver behind the same `VectorStorePort`.
- **Common Trap:** Importing `PGVectorStore` directly inside API route handlers, making offline unit testing impossible without Docker.
</details>

<details>
<summary>2. [Intermediate] When would you choose `pgvector` over a dedicated vector database like `Qdrant`?</summary>

- **Concise Answer:** Choose `pgvector` when you already run PostgreSQL and need ACID transactions, relational joins (e.g., ACL permissions, user tables), and moderate vector scale (<10M vectors); choose `Qdrant` for high-QPS, low-latency HNSW filtering, or native sparse+dense hybrid search.
- **Go Deeper:** With `pgvector`, deleting a user or revoking document permissions happens in the same SQL transaction as updating metadata, eliminating eventual-consistency leaks.
- **Common Trap:** Assuming `pgvector` without an HNSW/IVFFlat index is fast—unindexed `pgvector` performs a sequential scan.
</details>

<details>
<summary>3. [Advanced] What happens if you change your embedding model in production without migrating your vector store?</summary>

- **Concise Answer:** Similarity scores become meaningless (or fail immediately if dimensions differ) because the new query vector lives in a completely different latent space than the stored document vectors.
- **Go Deeper:** Safe migration requires blue/green indexing: create a new collection/table versioned by `(model_name, embed_dim)`, backfill via `IngestionPipeline`, flip the `VectorStorePort` pointer atomically, and then drop the old collection.
- **Common Trap:** Mixing embeddings from two different models (or two different `MockEmbedding` dimensions) in the same collection.
</details>

---

## 10. Further Reading
- [LlamaIndex Vector Stores Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/storing/vector_stores/)
- [LlamaIndex.TS Storage & Vector Stores (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 01 - Ingestion Pipelines](./01-ingestion-pipelines.md) | [Module Index](./README.md) | [Next: 03 - Retrievers & Postprocessors](./03-retrievers-and-postprocessors.md)
