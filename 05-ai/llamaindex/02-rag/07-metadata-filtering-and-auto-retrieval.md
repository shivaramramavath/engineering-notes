# Metadata Filtering & Auto-Retrieval (Dual-Language Framework Note)

> Enforce hard tenant/environment boundaries with `MetadataFilters` (`ExactMatchFilter`, `FilterCondition.AND`) and let `VectorIndexAutoRetriever` infer structured filters from natural language.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`06-query-transforms-and-routing.md`](./06-query-transforms-and-routing.md), [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1` (archived; `MetadataFilters` + Zod auto-filter adapter), Node `24` LTS |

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
- **What It Is:**
  - **Explicit `MetadataFilters`:** Deterministic pre-filtering (`ExactMatchFilter`, `FilterCondition.AND` / `OR`) applied before or during vector similarity search.
  - **`VectorIndexAutoRetriever`:** Uses `VectorStoreInfo` + `MetadataInfo` schemas so an LLM extracts structured filters and a refined semantic query string from a natural-language question.
- **Why It Exists:** Vector similarity alone cannot enforce hard constraints like `tenant_id == "acme"` or `env == "prod"`. Even a `0.99` similarity match from the wrong tenant or `staging` environment is a correctness and security failure.
- **Setup Reference:** Provider interfaces and deterministic offline mocks live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Q["User Query: 'platform prod SLA?'"] --> Path{"Filter Source"}
    Path -->|"Security / Hard Boundary"| Manual["Explicit MetadataFilters (FilterCondition.AND)"]
    Path -->|"UX Convenience"| Auto["VectorIndexAutoRetriever (VectorStoreInfo -> LLM JSON)"]
    Manual --> VS["Vector Store Pre-Filter + Top-K"]
    Auto --> VS
    VS --> Out["Filtered NodeWithScore[]"]
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockEmbedding`, and a deterministic `MockLLM` subclass from [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.retrievers import VectorIndexAutoRetriever
from llama_index.core.vector_stores import (
    ExactMatchFilter,
    FilterCondition,
    MetadataFilters,
    MetadataInfo,
    VectorStoreInfo,
)


class AutoFilterMockLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        resp = (
            '{"query": "latency SLA", '
            '"filters": [{"key": "team", "value": "platform", "operator": "=="}], '
            '"top_k": 2}'
        )
        return type("Resp", (), {"text": resp, "raw": None, "delta": None})()


Settings.llm = AutoFilterMockLLM(max_tokens=64)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(text="Platform SLA is 99.95% uptime.", metadata={"team": "platform", "env": "prod"}),
    Document(text="Platform staging SLA is best-effort.", metadata={"team": "platform", "env": "staging"}),
    Document(text="Billing SLA is 99.9% uptime.", metadata={"team": "billing", "env": "prod"}),
]
index = VectorStoreIndex.from_documents(docs)

# 1. Explicit hard filter (never trust LLM for tenant/security filters)
manual_filters = MetadataFilters(
    filters=[
        ExactMatchFilter(key="team", value="platform"),
        ExactMatchFilter(key="env", value="prod"),
    ],
    condition=FilterCondition.AND,
)
filtered_nodes = index.as_retriever(filters=manual_filters, similarity_top_k=2).retrieve("SLA?")
print("PY_FILTER_COUNT:", len(filtered_nodes), "| TEAM:", filtered_nodes[0].node.metadata)

# 2. Auto-retrieval from natural language
vector_store_info = VectorStoreInfo(
    content_info="Internal service SLAs",
    metadata_info=[
        MetadataInfo(name="team", type="str", description="Owning team: platform or billing"),
        MetadataInfo(name="env", type="str", description="Environment: prod or staging"),
    ],
)
auto_retriever = VectorIndexAutoRetriever(index, vector_store_info=vector_store_info, similarity_top_k=2)
auto_nodes = auto_retriever.retrieve("What is the platform latency SLA?")
print("PY_AUTO_RETRIEVE_COUNT:", len(auto_nodes))
```

**Observed Output (Python, scratch-verified):**
```text
PY_FILTER_COUNT: 1 | TEAM: {'team': 'platform', 'env': 'prod'}
PY_AUTO_RETRIEVE_COUNT: 2
```

---

## 4. TypeScript Implementation
> **Setup:** `llamaindex@0.12.1` exports `FilterCondition`, `FilterOperator`, and `MetadataFilters` types, but lacks `VectorIndexAutoRetriever`. Below is a `MetadataRetrieverPort` paired with a `Zod` auto-filter parser.

```typescript
import { FilterCondition, FilterOperator, type MetadataFilter, type MetadataFilters } from "llamaindex";
import { z } from "zod";

interface IndexedChunk {
  id: string;
  text: string;
  metadata: Record<string, string>;
}

const AutoFilterSchema = z.object({
  query: z.string(),
  filters: z.array(z.object({ key: z.string(), value: z.string() })),
  topK: z.number().int().positive().default(2),
});

export interface MetadataRetrieverPort {
  retrieve(query: string, filters: MetadataFilters, topK: number): Promise<IndexedChunk[]>;
}

const chunks: IndexedChunk[] = [
  { id: "c1", text: "Platform SLA is 99.95% uptime.", metadata: { team: "platform", env: "prod" } },
  { id: "c2", text: "Platform staging SLA is best-effort.", metadata: { team: "platform", env: "staging" } },
  { id: "c3", text: "Billing SLA is 99.9% uptime.", metadata: { team: "billing", env: "prod" } },
];

const inMemoryFilteredRetriever: MetadataRetrieverPort = {
  async retrieve(_query, filters, topK) {
    const cond = filters.condition ?? FilterCondition.AND;
    return chunks
      .filter((c) => {
        const checks = filters.filters.map((f) => c.metadata[f.key] === String(f.value));
        return cond === FilterCondition.AND ? checks.every(Boolean) : checks.some(Boolean);
      })
      .slice(0, topK);
  },
};

const manualFilters: MetadataFilters = {
  condition: FilterCondition.AND,
  filters: [
    { key: "team", value: "platform", operator: FilterOperator.EQ } satisfies MetadataFilter,
    { key: "env", value: "prod", operator: FilterOperator.EQ } satisfies MetadataFilter,
  ],
};
const filtered = await inMemoryFilteredRetriever.retrieve("SLA?", manualFilters, 2);
console.log("TS_FILTER_COUNT:", filtered.length, "| ID:", filtered[0]?.id);

const autoSpec = AutoFilterSchema.parse(
  JSON.parse('{"query":"latency SLA","filters":[{"key":"team","value":"platform"}],"topK":2}'),
);
const autoFiltered = await inMemoryFilteredRetriever.retrieve(
  autoSpec.query,
  {
    condition: FilterCondition.AND,
    filters: autoSpec.filters.map((f) => ({ ...f, operator: FilterOperator.EQ })),
  },
  autoSpec.topK,
);
console.log("TS_AUTO_RETRIEVE_COUNT:", autoFiltered.length);
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_FILTER_COUNT: 1 | ID: c1
TS_AUTO_RETRIEVE_COUNT: 2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Filter Types** | `MetadataFilters`, `ExactMatchFilter`, `FilterCondition` | `MetadataFilters`, `FilterOperator`, `FilterCondition` | Same conceptual model (`AND`/`OR` + operator) |
| **Auto-Retrieval** | `VectorIndexAutoRetriever` (`VectorStoreInfo`) | Missing in `llamaindex@0.12.1` | Use `Zod` structured output + `MetadataRetrieverPort` in TS |
| **Nested Filters** | Supports nested `MetadataFilters` trees | Flat `MetadataFilter[]` in most TS vector adapters | Check target vector DB adapter capabilities |
| **Feature Parity** | Full | Partial (manual filters yes; auto-retriever missing) | Enforce auth/tenant filters server-side in both |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Always inject server-derived `tenant_id` / `role` filters inside your `MetadataRetrieverPort` implementation, *merging* them with any user/LLM-generated filters via `FilterCondition.AND`.
- **Caching & Queues:**
  - **Cache Key Isolation:** Include serialized `MetadataFilters` (especially `tenant_id` and `env`) in every Redis retrieval/response cache key—never key by `query` alone!
  - **Payload Indexes:** In production vector DBs (Qdrant, pgvector, Pinecone), create payload/metadata indexes on high-selectivity filter keys (`tenant_id`, `team`, `env`) to avoid full-scan post-filtering.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Letting `VectorIndexAutoRetriever` infer `tenant_id` or `acl` | Both | Prompt injection can rewrite filter to another tenant | Inject auth/tenant filters deterministically from JWT/session and `AND`-merge them |
| Post-filtering instead of pre-filtering | Both | `top_k=5` returns 0–1 results because top 5 vectors belonged to other metadata values | Use vector stores with native pre-filtering or over-fetch when post-filtering |
| Missing `MetadataInfo` value enums in `VectorStoreInfo` | Python | LLM guesses `"production"` when metadata stores `"prod"` | Document exact allowed values in `MetadataInfo.description` |
| Omitting filters from Redis cache keys | Both | Cross-tenant data leak via cached RAG response | Hash `normalized_query + sorted_filters + model_name` as cache key |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Multi-tenant RAG, RBAC/ACL enforcement, environment separation (`prod` vs `staging`), or date-bounded retrieval.
  - Users naturally specify attributes ("2025 Q4 billing docs") that map cleanly to `MetadataInfo`.
- **Avoid / Simplify When:**
  - Corpus has `< 50` documents and no tenant/permission boundaries—explicit `MetadataFilters` are unnecessary, and auto-retrieval adds an extra LLM call.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is pre-filtering preferred over post-filtering in vector search?</summary>

- **Concise Answer:** Post-filtering retrieves `top_k` vectors first and then discards non-matching metadata, which can leave zero results. Pre-filtering restricts the candidate set *before* `top_k` ranking.
- **Go Deeper:** In HNSW graphs, aggressive pre-filtering (< 1% selectivity) can hurt graph connectivity; modern vector DBs fall back to exact scan or filtered HNSW traversal.
- **Common Trap:** Assuming `similarity_top_k=5` guarantees 5 results when post-filtering is active.
</details>

<details>
<summary>2. [Intermediate] How do you safely combine `VectorIndexAutoRetriever` with multi-tenant security?</summary>

- **Concise Answer:** Never let the LLM generate `tenant_id` or `role` filters. Merge server-authenticated `tenant_id` filters with LLM-generated topic/date filters using `FilterCondition.AND`.
- **Go Deeper:** Validate LLM-emitted filter keys against an allowlist (`MetadataInfo`) so prompt injection cannot probe hidden internal fields.
- **Common Trap:** Relying on `VectorStoreInfo` prompt instructions like "only query the user's tenant"—prompts are not security boundaries.
</details>

<details>
<summary>3. [Advanced] What causes `VectorIndexAutoRetriever` to return 0 results even when matching documents exist?</summary>

- **Concise Answer:** Value mismatch between what the LLM emits (`"production"`, `"Q1 2026"`) and exact stored metadata (`"prod"`, `"2026-01-01"`), or overly strict `AND` filters.
- **Go Deeper:** Normalize metadata values during ingestion (lowercase, ISO dates) and list canonical enum values in `MetadataInfo.description`, with a fallback to unfiltered or relaxed retrieval if `len(nodes) == 0`.
- **Common Trap:** Indexing free-form strings in metadata and expecting `ExactMatchFilter` to match synonyms.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — VectorIndexAutoRetriever](https://docs.llamaindex.ai/en/stable/examples/retrievers/auto_vs_recursive_retriever/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Query Transforms & Routing](./06-query-transforms-and-routing.md) | [Module Index](./README.md) | [Next: Sub-Question & Multi-Document Agents](./08-sub-question-and-multi-document-agents.md)
