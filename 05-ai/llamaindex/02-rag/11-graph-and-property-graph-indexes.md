# Graph & Property Graph Indexes (Dual-Language Framework Note)

> Extract typed entity-relation triplets with `SchemaLLMPathExtractor` into `PropertyGraphIndex` in Python, and bridge TypeScript applications cleanly via a `GraphQueryPort` `interface` over FastAPI.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Advanced |
| **Prerequisites** | [`01-python-vs-typescript-feature-parity-table.md`](../00-setup/01-python-vs-typescript-feature-parity-table.md), [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete (Neo4j adapter `unverified: requires external service`) |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python `3.12+` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `zod >= 4.x`, Node `22 LTS` / `24` (no native `PropertyGraphIndex`) |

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
- **What It Is:** `PropertyGraphIndex` (which supersedes the older `KnowledgeGraphIndex`) stores both **labeled graph nodes/edges** (entities and relations) and **vector embeddings** on text chunks and graph nodes, enabling hybrid graph-traversal + vector retrieval.
- **Why It Exists:** Standard vector search retrieves isolated top-k chunks and struggles with **multi-hop relational queries** (e.g., *"Which team owns the service that depends on Redis?"*). `SchemaLLMPathExtractor` constrains extraction to an allowed ontology (`Literal` entity/relation types + `kg_validation_schema`) so the graph stays clean instead of exploding with arbitrary synonyms.
- **Setup Reference:** Shared `Settings`, `MockLLM`, and `MockEmbedding` patterns live in [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) and [`06-settings-and-global-configuration.md`](../00-setup/06-settings-and-global-configuration.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    TS["TypeScript Edge / API"] -->|"GraphQueryPort (POST /graph/query)"| FastAPI["Python FastAPI Service"]
    Docs["Documents"] --> Extractor["SchemaLLMPathExtractor (Literal Ontology)"]
    Extractor -->|"Triplets + Text Chunks"| PG["PropertyGraphIndex"]
    PG --> Store["PropertyGraphStore (Simple in-mem / Neo4j)"]
    FastAPI --> Ret["PropertyGraphRetriever (Graph + Vector)"]
    Ret --> Store
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockLLM`, and `MockEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).
> **External Store Note:** Swap `SimplePropertyGraphStore` for `Neo4jPropertyGraphStore` (`llama-index-graph-stores-neo4j`) in production — `unverified (requires external service)`.

```python
from typing import Any, Literal
from llama_index.core import Document, PropertyGraphIndex, Settings
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.indices.property_graph import SchemaLLMPathExtractor
from llama_index.core.llms import MockLLM


class GraphMockLLM(MockLLM):
    """Offline MockLLM supporting structured_predict for SchemaLLMPathExtractor."""

    def structured_predict(self, output_cls: Any, prompt: Any, **kwargs: Any) -> Any:
        return output_cls(
            triplets=[
                {
                    "subject": {"name": "LlamaIndex", "type": "FRAMEWORK"},
                    "relation": {"type": "USES"},
                    "object": {"name": "Settings", "type": "CONFIG"},
                }
            ]
        )

    async def astructured_predict(self, output_cls: Any, prompt: Any, **kwargs: Any) -> Any:
        return self.structured_predict(output_cls, prompt, **kwargs)


Settings.llm = GraphMockLLM(max_tokens=128)
Settings.embed_model = MockEmbedding(embed_dim=8)

Entities = Literal["FRAMEWORK", "CONFIG"]
Relations = Literal["USES"]

extractor = SchemaLLMPathExtractor(
    llm=Settings.llm,
    possible_entities=Entities,
    possible_relations=Relations,
    kg_validation_schema=[("FRAMEWORK", "USES", "CONFIG")],
    strict=True,
)

docs = [Document(text="LlamaIndex uses Settings for global configuration.")]
index = PropertyGraphIndex.from_documents(
    docs,
    kg_extractors=[extractor],
    embed_model=Settings.embed_model,
    show_progress=False,
)

retriever = index.as_retriever(include_text=True, similarity_top_k=2)
nodes = retriever.retrieve("What does LlamaIndex use?")
print("pg_nodes:", len(nodes))
print(
    "triplets:",
    [(s.name, r.label, o.name) for s, r, o in index.property_graph_store.get_triplets(entity_names=["LlamaIndex"])],
)
```

**Observed Output (Python, scratch-verified):**
```text
pg_nodes: 1
triplets: [('LlamaIndex', 'USES', 'Settings')]
```

---

## 4. TypeScript Implementation
> **Honest Parity:** `PropertyGraphIndex` and `SchemaLLMPathExtractor` are **NOT supported** in `LlamaIndexTS` (`llamaindex@0.12.x`, archived upstream). The recommended production pattern is keeping TypeScript behind a `GraphQueryPort` `interface` validated with `zod` and delegating graph indexing/querying to a Python FastAPI service.

```typescript
import { z } from "zod";

export const GraphTripletSchema = z.object({
  subject: z.string(),
  relation: z.string(),
  object: z.string(),
});

export const GraphQueryResultSchema = z.object({
  answer: z.string(),
  triplets: z.array(GraphTripletSchema),
});

export type GraphQueryResult = z.infer<typeof GraphQueryResultSchema>;

/** Port boundary: LlamaIndexTS has no PropertyGraphIndex, so TS delegates via this interface. */
export interface GraphQueryPort {
  queryGraph(question: string): Promise<GraphQueryResult>;
}

/** Production adapter calling a Python FastAPI PropertyGraphIndex service. */
export class FastApiPropertyGraphAdapter implements GraphQueryPort {
  private readonly baseUrl: string;
  private readonly fetchFn: typeof fetch;

  constructor(baseUrl: string, fetchFn: typeof fetch = fetch) {
    this.baseUrl = baseUrl;
    this.fetchFn = fetchFn;
  }

  async queryGraph(question: string): Promise<GraphQueryResult> {
    const res = await this.fetchFn(`${this.baseUrl}/graph/query`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ question }),
    });
    if (!res.ok) throw new Error(`Graph service error: ${res.status}`);
    return GraphQueryResultSchema.parse(await res.json());
  }
}

// Offline verification using injected mock fetch
const mockFetch = async () =>
  new Response(
    JSON.stringify({
      answer: "LlamaIndex uses Settings for global configuration.",
      triplets: [{ subject: "LlamaIndex", relation: "USES", object: "Settings" }],
    }),
    { status: 200, headers: { "Content-Type": "application/json" } }
  );

const client: GraphQueryPort = new FastApiPropertyGraphAdapter(
  "http://localhost:8000",
  mockFetch as unknown as typeof fetch
);
const result = await client.queryGraph("What does LlamaIndex use?");
console.log("ts_graph_result:", result.answer, result.triplets.length);
```

**Observed Output (TypeScript, scratch-verified with mock `fetch`):**
```text
ts_graph_result: LlamaIndex uses Settings for global configuration. 1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **PropertyGraphIndex** | `llama_index.core.PropertyGraphIndex` | **Not supported** | TS only has a legacy `DEFAULT_GRAPH_STORE_PERSIST_FILENAME` constant. |
| **Schema Extraction** | `SchemaLLMPathExtractor` with `Literal` + Pydantic | **Not supported** | Run extraction in Python; expose results to TS via FastAPI + `zod` schema. |
| **Graph Stores** | `SimplePropertyGraphStore`, `Neo4jPropertyGraphStore` (`unverified: external service`) | **Not supported** | Neo4j / Kuzu / FalkorDB integrations live exclusively in Python packages. |
| **Feature Parity** | Full | **Bridge Only** (`GraphQueryPort`) | Keep TS at the API/UI edge; never attempt to port `SchemaLLMPathExtractor` into archived `LlamaIndexTS`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** TypeScript depends only on `GraphQueryPort` (`interface`), allowing unit tests to inject a mock `fetch` or in-memory stub while production calls FastAPI. In Python, swap `SimplePropertyGraphStore` for `Neo4jPropertyGraphStore` via `StorageContext` without changing query logic.
- **Caching & Async Extraction:**
  - Graph triplet extraction calls an LLM on every chunk (`astructured_predict`), which is expensive. Run `PropertyGraphIndex` ingestion asynchronously in a background worker (Redis queue) rather than inside user upload requests.
  - Cache frequent graph traversal answers in Redis keyed by normalized query + graph version tag.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| **Using `SimpleLLMPathExtractor` without schema constraints on large corpora** | Python | Graph fills with noisy, duplicate relations (`USES`, `UTILIZES`, `RELATES_TO`) | Prefer `SchemaLLMPathExtractor` with `Literal` entity/relation enums and `strict=True`. |
| **Calling `SimplePropertyGraphStore.get_triplets()` with no filters** | Python | Returns `[]` even after triplets are extracted | Pass `entity_names=[...]` or `relation_names=[...]` to `get_triplets()`. |
| **Using TS parameter properties (`private readonly`) with Node strip-types** | TypeScript | `ERR_UNSUPPORTED_TYPESCRIPT_SYNTAX` under `node --experimental-strip-types` | Declare fields explicitly and assign them inside `constructor`. |
| **Expecting `PropertyGraphIndex` in `LlamaIndexTS`** | TypeScript | Import errors / missing symbols | Use `GraphQueryPort` + Python FastAPI microservice for graph RAG. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Queries require multi-hop relationship traversal across entities (org charts, dependency graphs, compliance lineage, fraud rings).
  - You need strict ontology validation (`SchemaLLMPathExtractor`) combined with vector similarity.
- **Avoid / Simplify When:**
  - Single-hop document Q&A works well with `VectorStoreIndex` + metadata filters + reranking—building and maintaining a property graph adds significant ingestion cost and LLM calls.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does PropertyGraphIndex improve on the older KnowledgeGraphIndex?</summary>

- **Concise Answer:** `PropertyGraphIndex` supports labeled nodes/edges with properties, schema-constrained extractors (`SchemaLLMPathExtractor`), and unified vector + graph retrieval in one index.
- **Go Deeper:** Legacy `KnowledgeGraphIndex` stored plain `(subject, predicate, object)` string triples without typed schemas or rich node properties.
- **Common Trap:** Assuming graph RAG replaces vector search; `PropertyGraphIndex` actually combines both (`include_text=True`).
</details>

<details>
<summary>2. [Intermediate] Why use SchemaLLMPathExtractor with strict=True?</summary>

- **Concise Answer:** It constrains the LLM via Pydantic structured output (`Literal` types) and `kg_validation_schema` so only valid `(SubjectType, RelationType, ObjectType)` triplets enter the graph.
- **Go Deeper:** Without schema constraints, LLMs invent inconsistent relation labels across chunks, fragmenting graph traversals.
- **Common Trap:** Setting `kg_validation_schema` too narrowly and silently dropping valid domain relationships during ingestion.
</details>

<details>
<summary>3. [Advanced] How do you serve PropertyGraphIndex in a TypeScript/Next.js product?</summary>

- **Concise Answer:** Define a `GraphQueryPort` `interface` with `zod` response validation in TypeScript, backed by a Python FastAPI service running `PropertyGraphIndex` and `Neo4jPropertyGraphStore`.
- **Go Deeper:** Ingestion runs asynchronously via a Redis-backed worker queue so LLM triplet extraction never blocks API threads.
- **Common Trap:** Trying to reimplement entity-relation extraction in `LlamaIndexTS`, which is archived and lacks `PropertyGraphIndex`.
</details>

---

## 10. Further Reading
- [LlamaIndex Property Graph Index Guide (Python)](https://docs.llamaindex.ai/en/stable/module_guides/indexing/lpg_index_guide/)
- [FastAPI AI Serving Pattern](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)

---

**Navigation:** [Prev: Evaluation Modules](./10-evaluation-modules.md) | [Module Index](./README.md) | [Next: Multimodal Indexes Overview](./12-multimodal-indexes-overview.md)
