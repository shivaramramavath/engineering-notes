# Settings & Global Configuration (Dual-Language Framework Note)

> `Settings` (`Settings.llm`, `Settings.embed_model` / `Settings.embedModel`, `Settings.chunk_size` / `Settings.chunkSize`) replaces legacy `ServiceContext` for global defaults, while explicit per-index/per-query injection prevents cross-tenant leakage.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1`, Node `24` LTS |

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
- **What It Is:** `Settings` is a singleton configuration object holding default `llm`, `embed_model` (`embedModel` in TS), `chunk_size` (`chunkSize` in TS), `chunk_overlap`, and `node_parser`.
- **Global Defaults vs Explicit Injection:**
  - **Global `Settings`:** Ideal for scripts, notebooks, and single-tenant workers where every index shares one LLM and embedder configured via `MODEL_NAME`.
  - **Explicit Injection:** Pass `embed_model=...` to `VectorStoreIndex.from_documents(...)` and `llm=...` to `index.as_query_engine(...)` when different tenants, endpoints, or tests need isolated models without mutating process-wide state.

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Env["MODEL_NAME env var"] --> Factory["Model Factory"]
    Factory -->|"Default path"| Global["Settings.llm / Settings.embed_model"]
    Factory -->|"Per-request override"| Explicit["from_documents(embed_model=...) / as_query_engine(llm=...)"]
    Global --> Index["VectorStoreIndex / QueryEngine"]
    Explicit -->|"Takes precedence"| Index
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md).

```python
import os
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM

model_name = os.getenv("MODEL_NAME", "mock-llm")

# 1. Global defaults via Settings
Settings.llm = MockLLM(max_tokens=10)
Settings.embed_model = MockEmbedding(embed_dim=8)
Settings.chunk_size = 256

docs = [Document(text="LlamaIndex Settings configures global defaults.")]
index_global = VectorStoreIndex.from_documents(docs)
resp_global = index_global.as_query_engine().query("What does Settings do?")

# 2. Explicit per-index / per-query override without mutating Settings
override_llm = MockLLM(max_tokens=4)
override_embed = MockEmbedding(embed_dim=16)
index_explicit = VectorStoreIndex.from_documents(docs, embed_model=override_embed)
resp_explicit = index_explicit.as_query_engine(llm=override_llm).query("Override?")

print("PY_SETTINGS_OK:", str(resp_global), "|", str(resp_explicit))
```

**Observed Output (Python, scratch-verified):**
```text
PY_SETTINGS_OK: text text text text text text text text text text | text text text text
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeLLM` and `FakeEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./05-provider-helper.mjs";

Settings.llm = new FakeLLM("settings-mock");
Settings.embedModel = new FakeEmbedding(8);
Settings.chunkSize = 256;

const index = await VectorStoreIndex.fromDocuments([
  new Document({ text: "LlamaIndex Settings configures global defaults." }),
]);
const res = await index.asQueryEngine().query({
  query: "What does Settings do?",
});
console.log("TS_SETTINGS_OK:", res.toString());
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_SETTINGS_OK: [settings-mock] Context information is below.
--------------
```

---

## 5. Python vs TypeScript Differences & Parity

| Setting / Pattern | Python (`llama-index-core`) | TypeScript (`llamaindex`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **LLM** | `Settings.llm` | `Settings.llm` | Same concept; read from `MODEL_NAME` factory. |
| **Embedder** | `Settings.embed_model` | `Settings.embedModel` | `snake_case` vs `camelCase`. |
| **Chunk Size** | `Settings.chunk_size` | `Settings.chunkSize` | Default is `1024`; tune per domain. |
| **Explicit Override** | `from_documents(..., embed_model=...)`, `as_query_engine(llm=...)` | `serviceContextFromDefaults` legacy or `Settings` / `embedModel` options | TS relies more heavily on `Settings`; wrap multi-tenant calls in Python FastAPI if strict per-request isolation is needed. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Configure `Settings` once at application startup in a `bootstrap.py` / `bootstrap.ts` module driven by `MODEL_NAME`, or pass explicit model instances via dependency injection in FastAPI (`Depends(...)`).
- **Caching & Queues:** Include `chunk_size` and `embed_model` identifier in your Redis cache key prefix so changing `Settings.chunk_size` or `MODEL_NAME` automatically invalidates stale cached embeddings and answers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Mutating `Settings.llm` per HTTP request in an async server | Both | Race conditions and cross-tenant model leakage | Set `Settings` once at boot; pass `llm=` / `embed_model=` explicitly per request. |
| Leaving `Settings.llm` unset in Python | Python | LlamaIndex falls back to `OpenAI` and crashes without `OPENAI_API_KEY` | Always set `Settings.llm = MockLLM(...)` in `conftest.py` / test setup. |
| Changing `Settings.chunk_size` after indexing without re-ingesting | Both | Query-time expectations mismatch stored node sizes | Version your index/collection whenever `chunk_size` or `embed_model` changes. |
| Using `ServiceContext.from_defaults(...)` | Both | Removed/deprecated API | Use `Settings` or explicit kwargs. |

---

## 8. When to Use (and When NOT to Use)
- **Use `Settings` When:** Running single-tenant CLI tools, ingestion workers, or test suites with one global model configuration.
- **Avoid Global `Settings` Mutation When:** Serving multiple tenants or A/B-testing different `MODEL_NAME`s concurrently in the same process—inject `llm=` and `embed_model=` explicitly.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What happens if you build a `VectorStoreIndex` in Python without setting `Settings.llm` or `Settings.embed_model`?</summary>

- **Concise Answer:** LlamaIndex attempts to lazily instantiate default OpenAI models, which fails if `OPENAI_API_KEY` is not set or triggers unexpected network calls.
- **Go Deeper:** Explicitly configuring `Settings.llm = MockLLM()` and `Settings.embed_model = MockEmbedding(...)` in `pytest` `conftest.py` guarantees offline isolation.
- **Common Trap:** Assuming `VectorStoreIndex.from_documents()` runs purely locally without an embedding model configured.
</details>

<details>
<summary>2. [Intermediate] Why is mutating `Settings` inside a FastAPI request handler an anti-pattern?</summary>

- **Concise Answer:** `Settings` is a process-wide singleton; mutating it concurrently across async requests creates race conditions where Tenant A's request uses Tenant B's `llm`.
- **Go Deeper:** Either keep `Settings` immutable after startup or pass explicit `embed_model=` and `llm=` arguments via FastAPI dependency injection.
- **Common Trap:** Treating `Settings` like request-scoped `contextvars`.
</details>

<details>
<summary>3. [Advanced] What must happen when you change `Settings.embed_model` or `Settings.chunk_size` in production?</summary>

- **Concise Answer:** You must re-ingest and re-index into a new versioned collection/namespace, because embeddings from different models are incompatible in the same vector space.
- **Go Deeper:** Store `embed_model_name`, `embed_dim`, and `chunk_size` in index metadata and Redis cache keys to enable zero-downtime blue/green index cutovers.
- **Common Trap:** Appending new-model embeddings into an existing vector table indexed by an older model.
</details>

---

## 10. Further Reading
- [LlamaIndex Settings Docs](https://docs.llamaindex.ai/en/stable/module_guides/supporting_modules/settings/)
- [LlamaIndex.TS Settings Reference (archived)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Provider Interface & Fake LLM/Embedder](./05-provider-interface-and-fake-llm-and-embedder.md) | [Module Index](./README.md) | [Next: Core Module (01-core/)](../01-core/README.md)
