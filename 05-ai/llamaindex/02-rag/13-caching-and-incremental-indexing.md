# Caching & Incremental Indexing (Dual-Language Framework Note)

> Avoid re-chunking and re-embedding unchanged documents using `IngestionPipeline`, `IngestionCache`, `DocstoreStrategy.UPSERTS`, and a swappable `CachePort` backed by Redis in production.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete (live Redis adapter `unverified: requires external service`) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node `22 LTS` / `24` |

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
- **What It Is:** Two complementary layers that make RAG ingestion idempotent and incremental:
  1. **`IngestionCache` (Transformation Hash Cache):** Hashes `(input_nodes + transformation_config)` so identical chunks skip expensive embedding/extraction steps on re-runs.
  2. **`DocstoreStrategy.UPSERTS` (`doc_id` + Content Hash Deduplication):** Tracks `doc_id` and document content hashes in a `docstore` (`SimpleDocumentStore` or Redis/Mongo). Unchanged `doc_id`s are skipped; modified `doc_id`s delete stale vectors from the `vector_store` and upsert new ones.
- **Why It Exists:** Re-embedding an entire corpus whenever one file changes wastes money, hits rate limits, and leaves stale/duplicate chunks in the vector store.
- **Setup Reference:** Shared `MockEmbedding` / `FakeEmbedding` and `Settings` patterns live in [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Docs["Documents (stable doc_id)"] --> Pipe["IngestionPipeline"]
    Pipe -->|"Check doc_id + hash"| DS["DocumentStore (UPSERTS)"]
    DS -->|"Unchanged"| Skip["Skip Processing"]
    DS -->|"New / Modified"| Cache["IngestionCache (In-Memory / Redis)"]
    Cache -->|"Cache Miss"| Trans["SentenceSplitter + Embedder"]
    Trans --> VS["VectorStore (Delete stale + Upsert)"]
    Cache -->|"Cache Hit"| VS
```

---

## 3. Python Implementation
> **Setup:** Uses `MockEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
> **Redis Note:** For distributed persistence, pass `RedisCache.from_host_and_port(...)` (`llama-index-storage-kvstore-redis`) to `IngestionCache(cache=...)` — `unverified (requires external service)`.

```python
from llama_index.core import Document
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.ingestion import DocstoreStrategy, IngestionCache, IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.core.vector_stores import SimpleVectorStore

cache = IngestionCache()
docstore = SimpleDocumentStore()
vector_store = SimpleVectorStore()

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=128, chunk_overlap=0),
        MockEmbedding(embed_dim=8),
    ],
    docstore=docstore,
    vector_store=vector_store,
    cache=cache,
    docstore_strategy=DocstoreStrategy.UPSERTS,
)

docs_v1 = [
    Document(doc_id="doc-1", text="LlamaIndex caches node transformation hashes."),
    Document(doc_id="doc-2", text="DocstoreStrategy.UPSERTS deduplicates by doc_id and hash."),
]
nodes_run1 = pipeline.run(documents=docs_v1)

# Re-run with 1 unchanged doc (doc-1) and 1 updated doc (doc-2)
docs_v2 = [
    Document(doc_id="doc-1", text="LlamaIndex caches node transformation hashes."),
    Document(doc_id="doc-2", text="DocstoreStrategy.UPSERTS updates changed doc_id hashes."),
]
nodes_run2 = pipeline.run(documents=docs_v2)

print("run1_nodes:", len(nodes_run1), "run2_processed_nodes:", len(nodes_run2))
print("docstore_count:", len(docstore.docs))
```

**Observed Output (Python, scratch-verified):**
```text
run1_nodes: 2 run2_processed_nodes: 1
docstore_count: 2
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). `CachePort` isolates application-level caching so Redis can be swapped in without changing ingestion logic (`Redis` adapter `unverified: requires external service`).

```typescript
import {
  DocStoreStrategy,
  Document,
  IngestionCache,
  IngestionPipeline,
  SentenceSplitter,
  Settings,
  SimpleDocumentStore,
  SimpleVectorStore,
} from "llamaindex";
import { BaseEmbedding } from "@llamaindex/core/embeddings";

class FakeEmbedding extends BaseEmbedding {
  async getTextEmbedding(text: string): Promise<number[]> {
    return Array.from({ length: 8 }, (_, i) => ((text.length + i) % 10) / 10);
  }
}
Settings.embedModel = new FakeEmbedding();

export interface CachePort {
  get(key: string): Promise<string | null>;
  set(key: string, value: string, ttlSeconds?: number): Promise<void>;
}

/** Adapter for Redis in production (marked unverified without live Redis). */
export class InMemoryCacheAdapter implements CachePort {
  private readonly store = new Map<string, string>();
  async get(key: string): Promise<string | null> {
    return this.store.get(key) ?? null;
  }
  async set(key: string, value: string): Promise<void> {
    this.store.set(key, value);
  }
}

const docStore = new SimpleDocumentStore();
const vectorStore = new SimpleVectorStore();
const cache = new IngestionCache();

const pipeline = new IngestionPipeline({
  transformations: [new SentenceSplitter({ chunkSize: 128, chunkOverlap: 0 })],
  docStore,
  vectorStore,
  cache,
  docStoreStrategy: DocStoreStrategy.UPSERTS,
});

const docsV1 = [
  new Document({ id_: "doc-1", text: "LlamaIndex caches node transformation hashes." }),
  new Document({ id_: "doc-2", text: "DocStoreStrategy.UPSERTS deduplicates by doc_id." }),
];
const run1 = await pipeline.run({ documents: docsV1 });

const docsV2 = [
  new Document({ id_: "doc-1", text: "LlamaIndex caches node transformation hashes." }),
  new Document({ id_: "doc-2", text: "DocStoreStrategy.UPSERTS updates changed doc_id hashes." }),
];
const run2 = await pipeline.run({ documents: docsV2 });

const appCache: CachePort = new InMemoryCacheAdapter();
await appCache.set("rag:doc-2:hash", "updated");
console.log(
  "ts_run1:",
  run1.length,
  "ts_run2_processed:",
  run2.length,
  "cache_hit:",
  await appCache.get("rag:doc-2:hash")
);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ts_run1: 2 ts_run2_processed: 1 cache_hit: updated
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Pipeline & Cache** | `IngestionPipeline`, `IngestionCache` (`llama_index.core.ingestion`) | `IngestionPipeline`, `IngestionCache` (`llamaindex`) | Core hash-based caching works in both languages. |
| **Deduplication Enum** | `DocstoreStrategy.UPSERTS` | `DocStoreStrategy.UPSERTS` | Note camelCase casing difference (`Docstore` vs `DocStore`, `docstore` vs `docStore`). |
| **Document ID Field** | `Document(doc_id="...")` | `new Document({ id_: "..." })` | Stable deterministic IDs are required in both for `UPSERTS` to detect updates. |
| **Redis Backend** | `RedisCache` / `RedisDocumentStore` (`llama-index-storage-kvstore-redis`) | Custom `CachePort` adapter (`ioredis` / `redis`) | Python ships official Redis KVStore adapters; TS uses a thin `CachePort` wrapper (`unverified: external service`). |
| **Feature Parity** | Full | **High** (core pipeline & `UPSERTS` supported) | Both require `vector_store` / `vectorStore` to be set when using `UPSERTS`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep external cache access behind `CachePort` (`Protocol` in Python, `interface` in TypeScript) so unit tests run with `InMemoryCacheAdapter` / `SimpleCache` while production injects a Redis adapter.
- **Caching & Queues:**
  - Persist both `IngestionCache` and `DocumentStore` in Redis (or Postgres/Mongo) when running horizontally scaled ingestion workers; an in-memory `SimpleDocumentStore` loses deduplication state on container restart.
  - Trigger `IngestionPipeline.run()` from a Redis queue / worker on webhook events (e.g., S3 upload, Notion/Confluence update) rather than inside web requests.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| **Using `DocstoreStrategy.UPSERTS` without a `vector_store`** | Both | Warning emitted and strategy silently falls back to `duplicates_only` | Always pass `vector_store=` (Py) / `vectorStore` (TS) alongside `docstore` when using `UPSERTS`. |
| **Omitting explicit `doc_id` / `id_`** | Both | LlamaIndex generates a random UUID per run, defeating deduplication | Set deterministic `doc_id` (Py) or `id_` (TS) from source URI, file path, or primary key. |
| **Forgetting to persist `docstore` across restarts** | Both | Every container restart re-embeds the entire corpus | Back `docstore` and `cache` with Redis (`unverified: external service`) or call `.persist()` to durable storage. |
| **Confusing `IngestionCache` with query-response caching** | Both | Expecting `IngestionCache` to speed up `query_engine.query()` | `IngestionCache` caches **ingestion transformations**; use a separate Redis `CachePort` for query-response caching. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Ingesting recurring syncs (Confluence, S3, Git repos, DB rows) where <10% of documents change per run.
  - Running multi-step `transformations` (splitting + metadata extraction + embedding) where re-running unchanged chunks wastes API budget.
- **Avoid / Simplify When:**
  - Running a one-off static prototype on 5 small files—`VectorStoreIndex.from_documents()` is simpler until incremental updates are needed.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between IngestionCache and DocstoreStrategy.UPSERTS?</summary>

- **Concise Answer:** `IngestionCache` caches individual transformation outputs (like embeddings) by node+transform hash, whereas `DocstoreStrategy.UPSERTS` tracks document IDs and content hashes to skip unchanged documents and replace stale vectors when a document changes.
- **Go Deeper:** Using both together ensures unchanged docs are skipped immediately and modified docs only re-run transformations on changed chunks.
- **Common Trap:** Thinking `DocstoreStrategy.UPSERTS` works without a `vector_store`—without one, it falls back to `duplicates_only` and cannot delete stale vectors.
</details>

<details>
<summary>2. [Intermediate] Why must doc_id (Python) or id_ (TypeScript) be deterministic?</summary>

- **Concise Answer:** If `doc_id` is omitted, LlamaIndex generates a random UUID on every load, so `UPSERTS` treats every re-ingested file as a brand-new document and creates duplicates.
- **Go Deeper:** Good `doc_id` candidates are canonical S3 keys, database primary keys, or repo-relative file paths.
- **Common Trap:** Hashing only the file name without `doc_id` or vice versa—`UPSERTS` needs a stable `doc_id` to know *which* old vectors to delete when content changes.
</details>

<details>
<summary>3. [Advanced] How do you scale IngestionPipeline across multiple stateless worker pods?</summary>

- **Concise Answer:** Replace `SimpleDocumentStore` and in-memory `IngestionCache` with Redis-backed implementations (behind `CachePort` / `RedisKVStore`) and point all workers to the same external vector database.
- **Go Deeper:** Partition ingestion jobs by `doc_id` in the Redis queue so two workers do not concurrently upsert and delete the same document.
- **Common Trap:** Persisting `SimpleDocumentStore` to local container disk, which causes split-brain state across replicas.
</details>

---

## 10. Further Reading
- [LlamaIndex Ingestion Pipeline Guide (Python)](https://docs.llamaindex.ai/en/stable/module_guides/loading/ingestion_pipeline/)
- [LlamaIndex.TS Archived Reference](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Multimodal Indexes Overview](./12-multimodal-indexes-overview.md) | [Module Index](./README.md) | [Next: Agents & Workflows](../03-agents-and-workflows/README.md)
