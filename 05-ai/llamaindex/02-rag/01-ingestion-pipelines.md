# Ingestion Pipelines (Dual-Language Framework Note)

> Build composable, incremental document-to-vector pipelines with `IngestionPipeline`, `DocstoreStrategy.UPSERTS`, and `IngestionCache` so unchanged documents are skipped and repeated transformations are cached.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/README.md`](../00-setup/README.md), [`./00-readers-and-parsing.md`](./00-readers-and-parsing.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (Python & TypeScript `IngestionPipeline` + `SimpleDocumentStore` + `IngestionCache` verified offline; Redis cache adapter unverified — requires Redis) |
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
- **What It Is:** `IngestionPipeline` chains ordered `transformations` (node parsers, metadata extractors, and embedding models) into a single repeatable execution unit backed by an optional `docstore`, `vector_store`, and `cache`.
- **Why It Exists:** Calling `VectorStoreIndex.from_documents()` on every sync re-chunks and re-embeds your entire corpus, burning embedding tokens and creating duplicate chunks. `IngestionPipeline` tracks document hashes in a `docstore` (`DocstoreStrategy.UPSERTS` / `DUPLICATES_ONLY`) and caches transformation outputs in `IngestionCache` (in-memory, local JSON, or Redis).
- **Setup Reference:** `Settings.embed_model` and deterministic fake embedders live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Docs["Document[] (id_ + text hash)"] --> Strat{"DocstoreStrategy.UPSERTS"}
    Strat -->|"Unchanged hash"| Skip["Skip (0 nodes processed)"]
    Strat -->|"New or changed hash"| Cache{"IngestionCache Hit?"}
    Cache -->|"Hit (Redis / Local)"| Nodes["Cached Embedded Nodes"]
    Cache -->|"Miss"| Tx["Transformations: SentenceSplitter -> EmbedModel"]
    Tx --> Nodes
    Nodes --> VS["VectorStore + Docstore"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.embed_model` (`MockEmbedding`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings
from llama_index.core.ingestion import DocstoreStrategy, IngestionCache, IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.core.vector_stores import SimpleVectorStore

docstore = SimpleDocumentStore()
vec_store = SimpleVectorStore()
cache = IngestionCache()

pipeline = IngestionPipeline(
    transformations=[
        SentenceSplitter(chunk_size=64, chunk_overlap=8),
        Settings.embed_model,
    ],
    docstore=docstore,
    vector_store=vec_store,
    docstore_strategy=DocstoreStrategy.UPSERTS,
    cache=cache,
)

raw_docs = [
    Document(text="Ingestion pipelines transform documents into embedded nodes.", id_="doc-1"),
    Document(text="DocstoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_="doc-2"),
]

nodes_run1 = pipeline.run(documents=raw_docs)
nodes_run2 = pipeline.run(documents=raw_docs)  # unchanged -> skipped
nodes_run3 = pipeline.run(
    documents=[
        raw_docs[0],
        Document(text="DocstoreStrategy.UPSERTS updates changed documents only.", id_="doc-2"),
    ]
)
print(f"Run1 nodes={len(nodes_run1)}, Run2 (unchanged) nodes={len(nodes_run2)}, Run3 (1 updated) nodes={len(nodes_run3)}")
print(f"Docstore count={len(docstore.docs)}")
```

**Observed Output (Python, scratch-verified):**
```text
Run1 nodes=2, Run2 (unchanged) nodes=0, Run3 (1 updated) nodes=1
Docstore count=2
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.embedModel` (`FakeEmbedModel`) configured per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Note the TypeScript enum spelling: `DocStoreStrategy` (capital `S`) and property `docStoreStrategy`.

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

const docstore = new SimpleDocumentStore();
const vectorStore = new SimpleVectorStore();
const cache = new IngestionCache();

const pipeline = new IngestionPipeline({
  transformations: [
    new SentenceSplitter({ chunkSize: 64, chunkOverlap: 8 }),
    Settings.embedModel,
  ],
  docstore,
  vectorStore,
  docStoreStrategy: DocStoreStrategy.UPSERTS,
  cache,
});

const rawDocs = [
  new Document({ text: "Ingestion pipelines transform documents into embedded nodes.", id_: "doc-1" }),
  new Document({ text: "DocStoreStrategy.UPSERTS deduplicates unchanged documents by hash.", id_: "doc-2" }),
];

const run1 = await pipeline.run({ documents: rawDocs });
const run2 = await pipeline.run({ documents: rawDocs });
const run3 = await pipeline.run({
  documents: [
    rawDocs[0],
    new Document({ text: "DocStoreStrategy.UPSERTS updates changed documents only.", id_: "doc-2" }),
  ],
});
console.log(`Run1 nodes=${run1.length}, Run2 (unchanged)=${run2.length}, Run3 (1 updated)=${run3.length}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Run1 nodes=2, Run2 (unchanged)=2, Run3 (1 updated)=2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Strategy Enum** | `DocstoreStrategy.UPSERTS` (lowercase `s`) | `DocStoreStrategy.UPSERTS` (capital `S`) | Exact casing differs between Python and TS imports. |
| **`run()` Return on Unchanged Docs** | Returns `[]` (`0` nodes) when all docs match existing hashes | Returns `2` nodes (cached/processed list) in `llamaindex@0.12.1` | Do not assume `run().length === 0` in TS means "nothing changed"; inspect cache/docstore metrics instead. |
| **Vector Store Requirement** | `UPSERTS` warns and falls back to `duplicates_only` if `vector_store` is omitted | Requires `vectorStore` for full upsert/delete semantics | Always pass both `docstore` and `vector_store` when using `UPSERTS`. |
| **Redis Cache** | `IngestionCache(cache=RedisCache.from_host_and_port(...))` (`llama-index-storage-kvstore-redis`) | Custom `IngestionCache` / KV adapter | Unverified without Redis; keep cache behind a KV/cache interface. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Cache & Docstore:** `IngestionPipeline` accepts any `BaseDocumentStore` (`SimpleDocumentStore`, Redis, Postgres, Mongo) and any `IngestionCache` backend (`SimpleKVStore` locally, `RedisCache` in production).
- **Redis-Backed Ingestion Cache & Queues:** In multi-worker production systems, back `IngestionCache` with Redis so worker B reuses embeddings computed by worker A, and enqueue document ingestion jobs via Redis (BullMQ / Celery / RQ) rather than blocking HTTP request handlers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `id_` on `Document` | Both | Random UUIDs generated on every run; `UPSERTS` cannot match prior documents | Set deterministic `id_` (e.g., `file_path` or canonical DB primary key). |
| Using `DocstoreStrategy.UPSERTS` without `vector_store` | Python | `UserWarning`: falls back to `duplicates_only`, leaving stale vectors on update | Pass `vector_store=...` alongside `docstore=...` in `IngestionPipeline`. |
| Placing `Settings.embed_model` *before* `SentenceSplitter` | Both | Embeds whole unsplit documents or fails token limits before chunking | Always order transformations: `[NodeParser, MetadataExtractor, EmbedModel]`. |
| Expecting `run()` to return `0` nodes on cache hit in TS | TypeScript | Downstream logic skips or miscounts `run2.length` | Treat `pipeline.run()` return value in TS as the resulting node set, not a delta count. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You sync documents repeatedly (cron jobs, webhooks, S3/Notion syncs) and need incremental upserts, deduplication, and cached embeddings.
- **Avoid / Simplify When:** Building a one-off prototype over 5 static local files—`VectorStoreIndex.from_documents()` is fewer lines.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `DocstoreStrategy.DUPLICATES_ONLY` and `DocstoreStrategy.UPSERTS`?</summary>

- **Concise Answer:** `DUPLICATES_ONLY` skips documents whose hash already exists in the docstore, whereas `UPSERTS` also deletes stale nodes from the `vector_store` and re-inserts updated ones when a document with the same `id_` changes its content hash.
- **Go Deeper:** `UPSERTS` requires both a `docstore` (to track `doc_id -> hash`) and a `vector_store` (to delete old `ref_doc_id` vectors). Without a `vector_store`, Python emits a warning and falls back to `duplicates_only`.
- **Common Trap:** Forgetting to assign stable `id_` values to `Document` objects—without a stable `id_`, `UPSERTS` treats an edited file as a brand-new document and leaves orphaned chunks in the vector store.
</details>

<details>
<summary>2. [Intermediate] Why does transformation order matter in `IngestionPipeline`?</summary>

- **Concise Answer:** Transformations execute sequentially on the node list; chunking (`SentenceSplitter`) must run before embedding (`Settings.embed_model`) so each chunk gets its own vector.
- **Go Deeper:** If you add metadata extractors (e.g., `TitleExtractor`), place them *after* splitting if you want per-chunk metadata, or before/with caching so LLM extraction isn't re-run on unchanged chunks.
- **Common Trap:** Putting the embedder first, which embeds the entire document and then discards or invalidates embeddings during splitting.
</details>

<details>
<summary>3. [Advanced] How does `IngestionCache` interact with `DocstoreStrategy.UPSERTS` in a distributed worker fleet?</summary>

- **Concise Answer:** `DocstoreStrategy` decides *which* documents need processing based on `ref_doc_id` and content hash, while `IngestionCache` caches individual transformation outputs keyed by `(node_hash, transformation_hash)`.
- **Go Deeper:** If you change `chunk_overlap` or swap the embedding model, the transformation hash changes, automatically invalidating that stage's cache entries in Redis without needing a manual flush.
- **Common Trap:** Using an in-memory `IngestionCache()` inside ephemeral serverless functions or pods—cache hits vanish on every restart unless backed by Redis or persistent storage.
</details>

---

## 10. Further Reading
- [LlamaIndex Ingestion Pipeline Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/loading/ingestion_pipeline/)
- [LlamaIndex.TS Ingestion Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 00 - Readers & Parsing](./00-readers-and-parsing.md) | [Module Index](./README.md) | [Next: 02 - Vector Store Integrations Behind an Interface](./02-vector-store-integrations-behind-an-interface.md)
