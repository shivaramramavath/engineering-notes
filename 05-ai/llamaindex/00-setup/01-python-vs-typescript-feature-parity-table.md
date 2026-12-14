# Python vs TypeScript Feature Parity Table (Dual-Language Framework Note)

> LlamaIndex Python (`llama-index-core 0.14.x`) is the actively maintained reference implementation, while `LlamaIndexTS` (`llamaindex 0.12.x`) is archived/deprecated upstream—requiring an honest parity boundary and a FastAPI bridge for advanced features.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`00-llamaindex-overview-and-how-it-differs-from-langchain.md`](./00-llamaindex-overview-and-how-it-differs-from-langchain.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.26`, `llama-index-workflows >= 2.26.1` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, `@llamaindex/workflow >= 1.1.24` |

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
- **What It Is:** An honest capability matrix comparing `llama-index-core` (Python) against `run-llama/LlamaIndexTS` (`llamaindex@0.12.x`, `@llamaindex/core@0.6.x`), which is archived/deprecated upstream.
- **Why It Exists:** Teams with a TypeScript/Next.js frontend or BFF often assume `LlamaIndexTS` has 1:1 feature parity with Python. Discovering missing features (`PropertyGraphIndex`, `BM25Retriever`, evaluation suites) mid-project causes costly rewrites.
- **Setup Reference:** See [`03-setup-python.md`](./03-setup-python.md) and [`04-setup-typescript.md`](./04-setup-typescript.md).

---

## 2. Architecture & Flow

When your product stack is TypeScript at the edge but needs Python-only LlamaIndex features, keep a typed `interface` in TypeScript and delegate advanced indexing/retrieval to a Python FastAPI service:

```mermaid
flowchart LR
    TS["TypeScript App / BFF"] -->|"RagQueryClient interface"| Bridge["HTTP/JSON (FastAPI Bridge)"]
    TS -->|"Core Vector RAG"| LITS["@llamaindex/core (0.6.x)"]
    Bridge --> PyAPI["FastAPI Service (Python 3.14)"]
    PyAPI --> PyLI["llama-index-core (0.14.x): BM25 / PropertyGraph / Eval"]
```

---

## 3. Python Implementation
> **Setup:** Python runs the full `llama-index-core` surface; expose Python-only capabilities (e.g., hybrid retrieval, `PropertyGraphIndex`) behind a typed FastAPI endpoint. See [`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md).

```python
from pydantic import BaseModel

class RagQueryRequest(BaseModel):
    query: str
    top_k: int = 5

class RagQueryResponse(BaseModel):
    answer: str
    sources: list[str]

# In FastAPI route: delegate to llama-index-core Retriever / QueryEngine
def handle_query(req: RagQueryRequest) -> RagQueryResponse:
    return RagQueryResponse(answer=f"answered:{req.query}", sources=["doc-1"])
```

**Observed Output (Python, scratch-verified):**
```text
RagQueryResponse(answer='answered:hello', sources=['doc-1'])
```

---

## 4. TypeScript Implementation
> **Setup:** Keep TS domain code behind an `interface` so you can use `LlamaIndexTS` for basic vector RAG or swap in the FastAPI HTTP adapter for Python-only features.

```typescript
export interface RagQueryResult {
  answer: string;
  sources: string[];
}

export interface RagQueryClient {
  query(text: string, topK?: number): Promise<RagQueryResult>;
}

export class FastApiRagClient implements RagQueryClient {
  private readonly baseUrl: string;
  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
  }

  async query(text: string, topK = 5): Promise<RagQueryResult> {
    const res = await fetch(`${this.baseUrl}/rag/query`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ query: text, top_k: topK }),
    });
    if (!res.ok) throw new Error(`RAG service error: ${res.status}`);
    return (await res.json()) as RagQueryResult;
  }
}
```

**Observed Output (TypeScript, unverified — requires running FastAPI server):**
```text
unverified (requires live FastAPI backend at baseUrl)
```

---

## 5. Python vs TypeScript Differences & Parity

| Capability / Module | Python (`0.14.x`) | TypeScript (`0.12.x` archived) | Production Recommendation |
| :--- | :--- | :--- | :--- |
| **Upstream Maintenance** | Active (`llama-index-core`) | Archived / deprecated (`LlamaIndexTS`) | Treat Python as primary for new AI services. |
| **`Document`, `TextNode`, `Settings`** | Full | Full (`Settings.embedModel`, etc.) | Safe in both languages. |
| **`VectorStoreIndex` & Basic RAG** | Full | Full | Safe in both languages. |
| **Event-Driven Workflows** | `llama-index-workflows` (`Workflow`, `@step`) | `@llamaindex/workflow` (`createWorkflow`) | Supported in both; APIs differ. |
| **`BM25Retriever` & Hybrid Fusion** | Full (`llama-index-retrievers-bm25`, `QueryFusionRetriever`) | Missing natively | Implement BM25 adapter or call Python FastAPI service. |
| **`PropertyGraphIndex`** | Full | Missing | Use Python FastAPI service. |
| **`SubQuestionQueryEngine`** | Full | Partial / lagging | Use Python FastAPI service or custom TS workflow. |
| **Evaluation (`FaithfulnessEvaluator`, etc.)** | Full | Missing / minimal | Run evals in Python CI/CD. |
| **`MockLLM` / `MockEmbedding`** | Built-in | Missing (subclass `BaseLLM` / `BaseEmbedding`) | See [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md). |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** TypeScript services should depend on `RagQueryClient` / `LlmProvider` `interface`s, never directly on `llamaindex` internals in business logic. That makes migrating a feature from `LlamaIndexTS` to a Python FastAPI microservice a one-file adapter swap.
- **Caching & Queues:** Put Redis in front of the FastAPI bridge for identical query/embedding payloads, and push long-running document ingestion jobs onto a Redis queue consumed by Python workers.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Building a greenfield enterprise RAG backend in `LlamaIndexTS` | TypeScript | Blocked on missing `BM25Retriever`, `PropertyGraphIndex`, or evals | Use Python `llama-index-core` behind FastAPI; keep TS at the API/UI edge. |
| Expecting `llamaindex` TS v0.12 to receive new provider updates | TypeScript | Stale model/SDK support | Pin versions and wrap provider calls behind your own `interface`. |
| Duplicating chunking logic in TS and Python | Both | Inconsistent node IDs and retrieval scores | Own ingestion and chunking in one service (Python) when hybrid-bridging. |
| Leaking `llamaindex` types into React/Next.js components | TypeScript | Bundle bloat & tight coupling | Return plain Zod-validated DTOs (`RagQueryResult`) across the boundary. |

---

## 8. When to Use (and When NOT to Use)
- **Use `LlamaIndexTS` directly when:** You already have a pure Node/TS service needing simple `VectorStoreIndex` RAG or `@llamaindex/workflow` orchestration.
- **Use Python + FastAPI bridge when:** You need `PropertyGraphIndex`, `BM25Retriever`, LlamaParse-heavy ingestion pipelines, or automated `FaithfulnessEvaluator` / `RelevancyEvaluator` suites.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the maintenance status of `LlamaIndexTS` compared to LlamaIndex Python?</summary>

- **Concise Answer:** LlamaIndex Python (`llama-index-core`) is actively maintained as the reference implementation, while `run-llama/LlamaIndexTS` (`llamaindex@0.12.x`) has been archived/deprecated upstream.
- **Go Deeper:** Core abstractions (`Document`, `VectorStoreIndex`, `Settings`, `@llamaindex/workflow`) still work in Node/TS, but newer indexes and evaluation suites land in Python only.
- **Common Trap:** Assuming npm `llamaindex` has 1:1 parity with PyPI `llama-index-core`.
</details>

<details>
<summary>2. [Intermediate] How should a TypeScript-first team architect a system that needs `PropertyGraphIndex` or `BM25Retriever`?</summary>

- **Concise Answer:** Keep TypeScript/Next.js at the API/UI edge behind a typed `interface` (`RagQueryClient`), and run LlamaIndex Python inside a FastAPI microservice for ingestion, indexing, and retrieval.
- **Go Deeper:** Validate request/response DTOs with Pydantic on the Python side and Zod on the TypeScript side so the boundary stays contract-tested.
- **Common Trap:** Attempting to port complex Python-only retrievers to TS ad hoc, creating two divergent chunking/indexing pipelines.
</details>

<details>
<summary>3. [Advanced] What breaks if you chunk documents in TypeScript and query them in Python?</summary>

- **Concise Answer:** Different tokenizers, splitter defaults, and node metadata schemas produce mismatched node IDs and inconsistent retrieval boundaries.
- **Go Deeper:** Ownership of the ingestion-to-index pipeline should live in a single runtime (typically Python), while the other runtime only reads via a versioned retrieval API or shared vector store contract.
- **Common Trap:** Sharing a vector DB collection between two languages with slightly different embedding normalization or metadata keys.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)
- [FastAPI AI & ML Serving](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)

---

**Navigation:** [Prev: Overview & Comparison](./00-llamaindex-overview-and-how-it-differs-from-langchain.md) | [Module Index](./README.md) | [Next: Versions & Migration Guide](./02-versions-and-migration-guide.md)
