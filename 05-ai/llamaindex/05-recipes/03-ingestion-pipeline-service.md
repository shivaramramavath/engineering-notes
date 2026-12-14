# Ingestion Pipeline Service (Production Pattern Recipe)

> Build an idempotent, incremental ingestion service using `IngestionPipeline`, `DocstoreStrategy.UPSERTS` (`DocStoreStrategy.UPSERTS` in TypeScript), `CachePort`, and `IngestionQueuePort` so unchanged documents are skipped and modified documents update cleanly.

| Metadata | Value |
| :--- | :--- |
| **Track** | llamaindex |
| **Level** | Intermediate |
| **Prerequisites** | [`../02-rag/01-ingestion-pipelines.md`](../02-rag/01-ingestion-pipelines.md), [`../04-production/06-ingestion-workers-with-redis-queues.md`](../04-production/06-ingestion-workers-with-redis-queues.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** Re-embedding an entire corpus on every upload wastes embedding API budget and creates duplicate vectors. Your ingestion worker needs to enqueue raw documents, track content hashes in `CachePort`, and use `UPSERTS` so only changed documents are re-embedded.
- **Success Criteria:**
  - Batch 1 (`doc-1`, `doc-2`) embeds 2 nodes; Batch 2 (`doc-1` unchanged, `doc-2` updated) embeds only 1 node.
  - Both `docstore` and `vector_store` are attached so `DocstoreStrategy.UPSERTS` applies true upsert/delete semantics without falling back to `duplicates_only`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    API["Upload API"] --> Queue["IngestionQueuePort (Redis Streams)"]
    Queue --> Worker["Ingestion Worker"]
    Worker --> Cache["CachePort (SHA-256 content hash)"]
    Worker --> Pipeline["IngestionPipeline (Splitter + Embedder)"]
    Pipeline --> Docstore[(SimpleDocumentStore / Redis)]
    Pipeline --> VDB[(VectorStore)]
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
- **Ports:** `CachePort` (see [`../04-production/03-cost-latency-and-caching-with-redis.md`](../04-production/03-cost-latency-and-caching-with-redis.md)) and `IngestionQueuePort` (see [`../04-production/06-ingestion-workers-with-redis-queues.md`](../04-production/06-ingestion-workers-with-redis-queues.md)).
- **TS Parity Note:** Python uses `DocstoreStrategy.UPSERTS` (lowercase `s`); TypeScript `llamaindex` exports `DocStoreStrategy.UPSERTS` (capital `S`) and `docStore` / `vectorStore` camelCase options.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation
```python
import hashlib
from typing import Protocol

from llama_index.core import Document, Settings
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.ingestion import DocstoreStrategy, IngestionPipeline
from llama_index.core.node_parser import SentenceSplitter
from llama_index.core.storage.docstore import SimpleDocumentStore
from llama_index.core.vector_stores import SimpleVectorStore

Settings.embed_model = MockEmbedding(embed_dim=8)


class CachePort(Protocol):
    def get(self, key: str) -> str | None: ...
    def set(self, key: str, value: str, ttl_seconds: int) -> None: ...


class IngestionQueuePort(Protocol):
    def enqueue(self, doc_id: str, text: str) -> None: ...
    def drain(self) -> list[tuple[str, str]]: ...


class InMemoryCache:
    def __init__(self) -> None:
        self._data: dict[str, str] = {}

    def get(self, key: str) -> str | None:
        return self._data.get(key)

    def set(self, key: str, value: str, ttl_seconds: int) -> None:
        self._data[key] = value


class InMemoryIngestionQueue:
    def __init__(self) -> None:
        self._items: list[tuple[str, str]] = []

    def enqueue(self, doc_id: str, text: str) -> None:
        self._items.append((doc_id, text))

    def drain(self) -> list[tuple[str, str]]:
        batch = list(self._items)
        self._items.clear()
        return batch


cache: CachePort = InMemoryCache()
queue: IngestionQueuePort = InMemoryIngestionQueue()
docstore = SimpleDocumentStore()
vector_store = SimpleVectorStore()
pipeline = IngestionPipeline(
    transformations=[SentenceSplitter(chunk_size=128, chunk_overlap=0), Settings.embed_model],
    docstore=docstore,
    vector_store=vector_store,
    docstore_strategy=DocstoreStrategy.UPSERTS,
)

queue.enqueue("doc-1", "LlamaIndex IngestionPipeline deduplicates unchanged docs.")
queue.enqueue("doc-2", "Redis queues decouple upload APIs from embedding workers.")

docs_v1 = [Document(text=t, doc_id=d) for d, t in queue.drain()]
for doc in docs_v1:
    cache.set(f"ingest:{doc.doc_id}", hashlib.sha256(doc.text.encode()).hexdigest(), 3600)
nodes_v1 = pipeline.run(documents=docs_v1)

docs_v2 = [
    Document(text="LlamaIndex IngestionPipeline deduplicates unchanged docs.", doc_id="doc-1"),
    Document(text="Redis queues decouple upload APIs from embedding workers (v2).", doc_id="doc-2"),
]
nodes_v2 = pipeline.run(documents=docs_v2)
print("R03_PY_OK:", "v1_nodes=", len(nodes_v1), "v2_nodes=", len(nodes_v2), "docstore_docs=", len(docstore.docs))
```

### Step 2: TypeScript Implementation
```typescript
import { createHash } from "node:crypto";
import {
  DocStoreStrategy,
  Document,
  IngestionPipeline,
  SentenceSplitter,
  Settings,
  SimpleDocumentStore,
  SimpleVectorStore,
} from "llamaindex";
import { FakeEmbedding } from "./fake_providers.mts";

Settings.embedModel = new FakeEmbedding(8);

interface CachePort {
  get(key: string): string | undefined;
  set(key: string, value: string, ttlSeconds: number): void;
}

interface IngestionQueuePort {
  enqueue(docId: string, text: string): void;
  drain(): Array<{ docId: string; text: string }>;
}

class InMemoryCache implements CachePort {
  private readonly store = new Map<string, string>();
  get(key: string) { return this.store.get(key); }
  set(key: string, value: string, _ttlSeconds: number) { this.store.set(key, value); }
}

class InMemoryIngestionQueue implements IngestionQueuePort {
  private readonly items: Array<{ docId: string; text: string }> = [];
  enqueue(docId: string, text: string) { this.items.push({ docId, text }); }
  drain() { return this.items.splice(0, this.items.length); }
}

const cache: CachePort = new InMemoryCache();
const queue: IngestionQueuePort = new InMemoryIngestionQueue();
const pipeline = new IngestionPipeline({
  transformations: [new SentenceSplitter({ chunkSize: 128, chunkOverlap: 0 }), Settings.embedModel],
  docStore: new SimpleDocumentStore(),
  vectorStore: new SimpleVectorStore(),
  docStoreStrategy: DocStoreStrategy.UPSERTS,
});

queue.enqueue("doc-1", "LlamaIndex IngestionPipeline deduplicates unchanged docs.");
queue.enqueue("doc-2", "Redis queues decouple upload APIs from embedding workers.");

const docsV1 = queue.drain().map((item) => {
  cache.set(`ingest:${item.docId}`, createHash("sha256").update(item.text).digest("hex"), 3600);
  return new Document({ text: item.text, id_: item.docId });
});
const nodesV1 = await pipeline.run({ documents: docsV1 });

const docsV2 = [
  new Document({ text: "LlamaIndex IngestionPipeline deduplicates unchanged docs.", id_: "doc-1" }),
  new Document({ text: "Redis queues decouple upload APIs from embedding workers (v2).", id_: "doc-2" }),
];
const nodesV2 = await pipeline.run({ documents: docsV2 });
console.log("R03_TS_OK:", "v1_nodes=", nodesV1.length, "v2_nodes=", nodesV2.length);
```

---

## 5. Verification & Expected Output
Verified offline in `E:\Learning\LI-scratch\`:

```text
R03_PY_OK: v1_nodes= 2 v2_nodes= 1 docstore_docs= 2
R03_TS_OK: v1_nodes= 2 v2_nodes= 1
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Omitting `vector_store` with `UPSERTS` | Pipeline silently falls back to `duplicates_only` | Always pass both `docstore` and `vector_store` to `IngestionPipeline` |
| Random UUIDs instead of stable `doc_id` | Every run inserts duplicates | Derive `doc_id` deterministically from `(tenant_id, source_uri)` |
| Worker crash mid-batch | Lost or half-processed docs | Use Redis Streams `XREADGROUP` + `XACK` only after `pipeline.run()` succeeds |

---

## 7. Performance, Cost & Caching
- **Caching:** Attach `IngestionCache` (Redis-backed) to `IngestionPipeline(cache=...)` so even transformation outputs (chunking + embeddings) are cached across workers.
- **Queues:** `IngestionQueuePort` absorbs bursty uploads and lets autoscaled workers process batches with bounded concurrency.

---

## 8. Related Recipes & Further Reading
- [Next Recipe: Workflow-Based Support Agent](./04-workflow-based-support-agent.md)
- [Ingestion Pipelines Note](../02-rag/01-ingestion-pipelines.md)

---

**Navigation:** [Prev: 02 - SQL & Docs Hybrid Assistant](./02-sql-and-docs-hybrid-assistant.md) | [Module Index](./README.md) | [Next: 04 - Workflow-Based Support Agent](./04-workflow-based-support-agent.md)
