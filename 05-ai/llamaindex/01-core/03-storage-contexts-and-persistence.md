# Storage Contexts & Persistence (Dual-Language Framework Note)

> Decouple where raw `TextNode`s, vector embeddings, and index metadata live using `StorageContext`, `SimpleDocumentStore`, and `SimpleVectorStore`—and persist/reload indexes cleanly across restarts.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`./02-index-types-compared.md`](./02-index-types-compared.md) |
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
- **What It Is:** `StorageContext` is LlamaIndex's container for the four persistence layers behind every index:
  1. `docstore` (`SimpleDocumentStore` / Redis / Mongo): Stores full `TextNode` text, metadata, and `NodeRelationship` links.
  2. `vector_store` (`SimpleVectorStore` / Qdrant / pgvector / Chroma): Stores dense embeddings and `node_id` references.
  3. `index_store` (`SimpleIndexStore` / KV): Stores index metadata (which `node_id`s belong to which `IndexStruct`).
  4. `graph_store` (optional): Stores property/knowledge graph triples.
- **Why It Exists:** Separating `docstore` from `vector_store` lets multiple indexes share the same underlying `TextNode`s without duplicating text, and lets you swap in-memory JSON stores (`Simple*`) for production databases (`Qdrant`, `pgvector`, `RedisDocstore`) without changing your query code.
- **Setup Reference:** `Settings.llm` and `Settings.embed_model` (using `MockLLM` / fake embedder) are configured once per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    SC["StorageContext"] --> DS["docstore (SimpleDocumentStore -> docstore.json)"]
    SC --> VS["vector_store (SimpleVectorStore -> default__vector_store.json)"]
    SC --> IS["index_store (SimpleIndexStore -> index_store.json)"]
    Idx["VectorStoreIndex.from_documents(..., storage_context=SC)"] --> SC
    SC -->|"persist(persist_dir)"| Disk["Local Disk / S3"]
    Disk -->|"StorageContext.from_defaults(persist_dir) + load_index_from_storage()"| Reloaded["Reloaded Index"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings.llm` (`MockLLM`) and `Settings.embed_model` (`MockEmbedding`) per [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import os
import tempfile
from llama_index.core import (
    Document,
    Settings,
    StorageContext,
    VectorStoreIndex,
    load_index_from_storage,
)
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.core.vector_stores import SimpleVectorStore

Settings.llm = MockLLM(max_tokens=32)
Settings.embed_model = MockEmbedding(embed_dim=16)

docs = [
    Document(text="VectorStoreIndex embeds chunks for semantic similarity search.", id_="d1"),
    Document(text="SummaryIndex stores nodes sequentially and scans all nodes.", id_="d2"),
    Document(text="KeywordTableIndex maps extracted keywords to node IDs.", id_="d3"),
]

with tempfile.TemporaryDirectory() as persist_dir:
    storage_ctx = StorageContext.from_defaults(
        docstore=SimpleDocumentStore(),
        vector_store=SimpleVectorStore(),
    )
    persisted_idx = VectorStoreIndex.from_documents(docs, storage_context=storage_ctx)
    persisted_idx.storage_context.persist(persist_dir=persist_dir)
    print("Persisted files:", sorted(os.listdir(persist_dir)))

    reloaded_ctx = StorageContext.from_defaults(persist_dir=persist_dir)
    reloaded_idx = load_index_from_storage(reloaded_ctx)
    reloaded_resp = reloaded_idx.as_query_engine(similarity_top_k=1).query("semantic")
    print("Reloaded docstore count:", len(reloaded_idx.docstore.docs))
    print("Reloaded query source_nodes:", len(reloaded_resp.source_nodes))
```

**Observed Output (Python, scratch-verified):**
```text
Persisted files: ['default__vector_store.json', 'docstore.json', 'graph_store.json', 'image__vector_store.json', 'index_store.json']
Reloaded docstore count: 3
Reloaded query source_nodes: 1
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `Settings.llm` and `Settings.embedModel` initialized from [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import fs from "node:fs";
import os from "node:os";
import path from "node:path";
import {
  Document,
  VectorStoreIndex,
  storageContextFromDefaults,
} from "llamaindex";

const docs = [
  new Document({ text: "VectorStoreIndex embeds chunks for semantic similarity search.", id_: "d1" }),
  new Document({ text: "SummaryIndex stores nodes sequentially and scans all nodes.", id_: "d2" }),
  new Document({ text: "KeywordTableIndex maps extracted keywords to node IDs.", id_: "d3" }),
];

const persistDir = fs.mkdtempSync(path.join(os.tmpdir(), "li-ts-"));
try {
  // Pass persistDir alone so TS creates disk-backed SimpleDocumentStore & SimpleVectorStore
  const storageContext = await storageContextFromDefaults({ persistDir });
  await VectorStoreIndex.fromDocuments(docs, { storageContext });
  console.log("Persisted files:", fs.readdirSync(persistDir).sort());

  const reloadedCtx = await storageContextFromDefaults({ persistDir });
  const reloadedIdx = await VectorStoreIndex.init({ storageContext: reloadedCtx });
  const reloadedResp = await reloadedIdx.asQueryEngine({ similarityTopK: 1 }).query({ query: "semantic" });
  console.log("Reloaded query sourceNodes:", reloadedResp.sourceNodes?.length ?? 0);
} finally {
  fs.rmSync(persistDir, { recursive: true, force: true });
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Persisted files: [ 'doc_store.json', 'index_store.json', 'vector_store.json' ]
Reloaded query sourceNodes: 1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Factory Function** | `StorageContext.from_defaults(...)` | `await storageContextFromDefaults(...)` | Async in TS because it reads/initializes JSON files immediately. |
| **Persist Trigger** | Explicit `storage_context.persist(persist_dir=...)` | Auto-persisted when `persistDir` is passed to `storageContextFromDefaults` | TS has no `.persist()` method; mutations flush to `persistDir` automatically. |
| **Reload API** | `load_index_from_storage(reloaded_ctx)` | `await VectorStoreIndex.init({ storageContext: reloadedCtx })` | TS initializes the specific index class rather than a generic loader function. |
| **Persisted Filenames** | `docstore.json`, `default__vector_store.json`, `index_store.json` | `doc_store.json`, `vector_store.json`, `index_store.json` | **Not cross-compatible** on disk between Python and TS. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep storage behind a repository `Protocol` (Python) or `interface` (TypeScript) such as `IndexStoreProvider { getStorageContext(): Promise<StorageContext> }` so local `SimpleVectorStore` in dev/tests swaps cleanly to `QdrantVectorStore` or `PGVectorStore` in production.
- **Caching & Queues:** Use **Redis** (`RedisDocumentStore` / `RedisIndexStore` in Python or a custom Redis KV adapter in TS) for shared multi-worker docstore state, and enqueue incremental index updates via a **Redis-backed queue** so concurrent writes don't corrupt local JSON files.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `docStore: new SimpleDocumentStore()` alongside `persistDir` | TypeScript | `doc_store.json` and `vector_store.json` are never written; reload returns `0` nodes. | Omit `docStore`/`vectorStore` when using `persistDir` so TS creates disk-backed stores automatically. |
| Forgetting `storage_context.persist()` before process exit | Python | Index works in memory, then vanishes on restart. | Always call `index.storage_context.persist(persist_dir=...)` after ingestion. |
| Using `SimpleVectorStore` JSON files in multi-replica production | Both | Concurrent writes overwrite `vector_store.json`; slow $O(N)$ linear scan on load. | Use `Simple*` only for local dev/tests; use `Qdrant`, `pgvector`, or `Pinecone` in production. |
| Sharing a `persist_dir` between Python and TypeScript | Both | Reload fails because filenames and JSON schemas differ (`docstore.json` vs `doc_store.json`). | Pick one language as the index owner (or use a shared external vector DB + FastAPI). |

---

## 8. When to Use (and When NOT to Use)
- **Use `SimpleDocumentStore` + `SimpleVectorStore` (`persist_dir`):** Local prototypes, unit/integration tests, and small static datasets (<5,000 chunks) on a single node.
- **Avoid / Upgrade When:** You have >10,000 chunks, need metadata filtering at scale, or run multiple API replicas—swap `vector_store` inside `StorageContext` to a dedicated vector database (`pgvector`, `Qdrant`, `Chroma`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What are the main stores inside a LlamaIndex StorageContext?</summary>

- **Concise Answer:** `docstore` (raw `TextNode`s and relationships), `vector_store` (embeddings), `index_store` (index metadata/node IDs), and optionally `graph_store` (knowledge graph triples).
- **Go Deeper:** External vector databases like Qdrant or Pinecone only replace `vector_store`; you still need `docstore` and `index_store` if you use multi-index sharing, `AutoMergingRetriever`, or `SummaryIndex`.
- **Common Trap:** Assuming `VectorStoreIndex` only uses `vector_store`—with `SimpleVectorStore`, `docstore.json` and `index_store.json` are also required to reload the index.
</details>

<details>
<summary>2. [Intermediate] How do you avoid re-embedding all documents when persisting to an external vector store?</summary>

- **Concise Answer:** Use a persistent `docstore` (like `RedisDocumentStore` or `SimpleDocumentStore`) combined with `docstore_strategy="upserts"` in an `IngestionPipeline` so LlamaIndex compares document hashes and only embeds new or modified nodes.
- **Go Deeper:** Without a persistent `docstore` tracking `doc_id -> hash`, every ingestion run treats all documents as brand new and pays full embedding API costs.
- **Common Trap:** Calling `VectorStoreIndex.from_documents()` on every startup instead of `load_index_from_storage()` (or `VectorStoreIndex.from_vector_store()` for external DBs).
</details>

<details>
<summary>3. [Advanced] Why does LlamaIndex decouple StorageContext from IndexStruct?</summary>

- **Concise Answer:** Multiple indexes (e.g., a `VectorStoreIndex` and a `KeywordTableIndex`) can share a single `StorageContext` and reference the exact same `TextNode`s in `docstore` without duplicating text or breaking `NodeRelationship` traversal.
- **Go Deeper:** Each `IndexStruct` only stores lightweight structural pointers (like a vector mapping or keyword table) in `index_store`, while the heavy node payloads live once in `docstore`.
- **Common Trap:** Loading an index from a `persist_dir` that contains multiple indexes without specifying `index_id` in `load_index_from_storage(ctx, index_id=...)` (or using `load_indices_from_storage`).
</details>

---

## 10. Further Reading
- [Official LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [Official LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: 02 - Index Types Compared](./02-index-types-compared.md) | [Module Index](./README.md) | [Next: 04 - Response Synthesizers & Modes](./04-response-synthesizers-and-modes.md)
