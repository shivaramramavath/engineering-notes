# Document Loaders (Dual-Language Framework Note)

> Standardizing raw files, APIs, and streams into typed `Document` objects (`page_content` / `pageContent` + `metadata`) via `BaseLoader` (Python) and `BaseDocumentLoader` (TypeScript).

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
- **What It Is:** A `Document` is the universal retrieval record: a text payload (`page_content` in Python, `pageContent` in TypeScript) paired with a `metadata` dictionary (`source`, `doc_id`, `tenant_id`, timestamps, page numbers). A loader (`BaseLoader` / `BaseDocumentLoader`) converts an external source into a stream or list of `Document` instances.
- **Why It Exists:** Downstream splitters, embedders, vector stores, and citation verifiers all consume `Document`—decoupling *how* data is fetched (PDF, S3, Notion, JSONL, SQL) from *how* it is indexed.
- **Setup Reference:** Shared workspace setup and fake providers live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Src["Raw Source (JSONL / PDF / S3 / API)"] --> Loader["BaseLoader / BaseDocumentLoader"]
    Loader -->|"lazy_load() / stream"| Doc["Document(page_content, metadata)"]
    Doc --> Splitter["Text Splitter"]
    Splitter --> Store["VectorStorePort"]
```

---

## 3. Python Implementation
> **Setup:** Uses the shared workspace from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from __future__ import annotations

import json
from collections.abc import Iterator, Sequence

from langchain_core.document_loaders import BaseLoader
from langchain_core.documents import Document


class JsonLinesLoader(BaseLoader):
    """Minimal custom BaseLoader supporting lazy_load() streaming."""

    def __init__(self, lines: Sequence[str], source: str) -> None:
        self._lines = lines
        self._source = source

    def lazy_load(self) -> Iterator[Document]:
        for idx, raw in enumerate(self._lines):
            record = json.loads(raw)
            yield Document(
                page_content=record["text"],
                metadata={
                    "source": self._source,
                    "doc_id": record["id"],
                    "line": idx,
                    "tenant_id": record.get("tenant_id", "public"),
                },
            )


raw_lines = [
    '{"id": "d1", "text": "LangChain v1 uses create_agent for tool loops.", "tenant_id": "eng"}',
    '{"id": "d2", "text": "Redis caches embeddings by SHA-256 text hash.", "tenant_id": "eng"}',
]
loader = JsonLinesLoader(raw_lines, source="kb/notes.jsonl")
docs = loader.load()
print("[00] Loaded docs:", len(docs))
print("[00] Doc[0]:", docs[0].page_content, "| meta:", docs[0].metadata)
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[00] Loaded docs: 2
[00] Doc[0]: LangChain v1 uses create_agent for tool loops. | meta: {'source': 'kb/notes.jsonl', 'doc_id': 'd1', 'line': 0, 'tenant_id': 'eng'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared workspace from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { BaseDocumentLoader } from "@langchain/core/document_loaders/base";
import { Document } from "@langchain/core/documents";

class JsonLinesLoader extends BaseDocumentLoader {
  private readonly lines: string[];
  private readonly source: string;

  constructor(lines: string[], source: string) {
    super();
    this.lines = lines;
    this.source = source;
  }

  async load(): Promise<Document[]> {
    return this.lines.map((raw, idx) => {
      const record = JSON.parse(raw) as {
        id: string;
        text: string;
        tenant_id?: string;
      };
      return new Document({
        pageContent: record.text,
        metadata: {
          source: this.source,
          doc_id: record.id,
          line: idx,
          tenant_id: record.tenant_id ?? "public",
        },
      });
    });
  }
}

const rawLines = [
  '{"id": "d1", "text": "LangChain v1 uses createAgent for tool loops.", "tenant_id": "eng"}',
  '{"id": "d2", "text": "Redis caches embeddings by SHA-256 text hash.", "tenant_id": "eng"}',
];
const loader = new JsonLinesLoader(rawLines, "kb/notes.jsonl");
const docs = await loader.load();
console.log("[00] Loaded docs:", docs.length);
console.log("[00] Doc[0]:", docs[0].pageContent, "| meta:", JSON.stringify(docs[0].metadata));
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[00] Loaded docs: 2
[00] Doc[0]: LangChain v1 uses createAgent for tool loops. | meta: {"source":"kb/notes.jsonl","doc_id":"d1","line":0,"tenant_id":"eng"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Base Class** | `BaseLoader` (`langchain_core.document_loaders`) | `BaseDocumentLoader` (`@langchain/core/document_loaders/base`) | Different class names, same `Document` contract |
| **Content Field** | `doc.page_content` (snake_case) | `doc.pageContent` (camelCase) | Watch out when sharing JSON fixtures across repos |
| **Lazy Streaming** | `lazy_load() -> Iterator[Document]` (`load()` materializes it) | `load(): Promise<Document[]>` (async by default) | In TS, use `AsyncGenerator` / streams for multi-GB files |
| **Feature Parity** | Full | Full | Custom loaders take ~15 lines in either language |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep ingestion behind a `DocumentSource` `Protocol` (Python) or `interface` (TypeScript) returning `Iterable[Document]` / `AsyncIterable<Document>` so you can swap local fixtures for S3, Confluence, or database loaders without touching splitters or vector stores.
- **Caching & Queues:** Compute a content hash (`sha256(page_content)`) per `doc_id` and store it in Redis to skip re-splitting and re-embedding unchanged documents. Enqueue heavy PDF/OCR parsing jobs onto a Redis-backed worker queue rather than blocking request handlers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `load()` on huge corpora | Python | Out-of-memory (OOM) crash before splitting starts | Implement `lazy_load()` and stream batches into the vector store |
| Omitting `source` and `tenant_id` in `metadata` | Both | Citations break and multi-tenant queries leak data | Always attach `source`, `doc_id`, and `tenant_id` at load time |
| Storing non-JSON-serializable objects in `metadata` | Both | Adapter errors in pgvector / Qdrant / Chroma | Keep `metadata` values to primitives (`str`, `int`, `float`, `bool`) |
| Coupling business logic to `langchain_community` loaders | Both | Fragile upgrades when third-party parser APIs change | Wrap third-party loaders behind your own `DocumentSource` port |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Ingesting heterogeneous sources (files, APIs, databases) into a unified `Document` pipeline for RAG or indexing.
- **Avoid / Simplify When:** You already have clean rows in Postgres/JSON and only need a 5-line mapper into `Document`—don't pull in heavy community loader packages for simple JSON/CSV.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does LangChain separate page_content from metadata on a Document?</summary>

- **Concise Answer:** `page_content` is what gets embedded into vectors, while `metadata` carries structured attributes (`source`, `tenant_id`, `year`, `doc_id`) used for pre-filtering, access control, and source citations.
- **Go Deeper:** Embedding raw metadata JSON into `page_content` pollutes semantic similarity; keeping it in `metadata` enables exact SQL/payload filters.
- **Common Trap:** Forgetting to propagate parent `metadata` onto child chunks during splitting.
</details>

<details>
<summary>2. [Intermediate] What is the difference between load() and lazy_load() in Python BaseLoader?</summary>

- **Concise Answer:** `lazy_load()` yields `Document` objects one at a time via a generator, keeping memory constant; `load()` simply calls `list(self.lazy_load())`.
- **Go Deeper:** In `BaseLoader`, you only need to override `lazy_load()`—`load()` and `alazy_load()` are provided automatically.
- **Common Trap:** Overriding `load()` instead of `lazy_load()`, which breaks streaming callers.
</details>

<details>
<summary>3. [Advanced] How do you make document ingestion idempotent in production?</summary>

- **Concise Answer:** Assign deterministic `doc_id`s (e.g., `sha256(source + external_id)`) and track `content_hash` in Redis or a metadata table so re-runs only upsert changed documents and delete stale chunks.
- **Go Deeper:** Use LangChain's `RecordManager` / indexing API pattern or deterministic chunk IDs (`{doc_id}#chunk_{i}`) so upserts never create duplicate vectors.
- **Common Trap:** Using random UUIDs on every ingestion run, causing duplicate search results.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Text Splitters Compared](./01-text-splitters-compared.md)
