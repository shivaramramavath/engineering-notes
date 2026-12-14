# LlamaIndex Overview & How It Differs from LangChain (Dual-Language Framework Note)

> LlamaIndex is a data-to-LLM orchestration framework centered on indexing, structured retrieval, and event-driven `Workflow` execution—contrasting with LangChain's runnable-chain primitives and LangGraph's stateful cycle graphs.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [Module Index](./README.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex >= 0.12.1`, `@llamaindex/core >= 0.6.22`, Node `24` LTS |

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
- **What It Is:** LlamaIndex models LLM applications around **data structures** (`Document` -> `TextNode` -> `Index` -> `Retriever` -> `ResponseSynthesizer` -> `QueryEngine` / `ChatEngine`) and **event-driven `Workflow`s**.
- **How It Differs from LangChain & LangGraph:**
  - [**LangChain**](../../langchain/README.md): General-purpose LLM composition around `Runnable`s, prompt templates, tool-calling wrappers, and LCEL pipes (`|`). Retrieval is one capability among many.
  - [**LangGraph**](../../langgraph/README.md): Explicit state-machine graph (`StateGraph`, nodes, conditional edges, durable checkpointers) for cyclic multi-agent control flow.
  - **LlamaIndex**: Retrieval- and knowledge-first. It provides first-class abstractions for chunking (`NodeParser`), metadata/hybrid/graph indexes (`VectorStoreIndex`, `SummaryIndex`, `PropertyGraphIndex`), node postprocessors (reranking, filtering), and response synthesis modes (`compact`, `refine`, `tree_summarize`) alongside `Workflow` for custom event-driven orchestration.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`03-setup-python.md`](./03-setup-python.md), [`04-setup-typescript.md`](./04-setup-typescript.md), and [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Docs["Documents"] --> Nodes["Nodes (Chunking + Metadata)"]
    Nodes --> Index["Index (Vector / Summary / Graph)"]
    Query["User Query"] --> Ret["Retriever"]
    Index --> Ret
    Ret --> Post["NodePostprocessor (Rerank / Filter)"]
    Post --> Synth["ResponseSynthesizer + LLM"]
    Synth --> Out["Response + Source Nodes"]
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM

Settings.llm = MockLLM(max_tokens=10)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [Document(text="LlamaIndex indexes documents into retrievable nodes.")]
index = VectorStoreIndex.from_documents(docs)
response = index.as_query_engine().query("What does LlamaIndex do?")
print(str(response))
```

**Observed Output (Python, scratch-verified):**
```text
text text text text text text text text text text
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeLLM` and `FakeEmbedding` from [`05-provider-interface-and-fake-llm-and-embedder.md`](./05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Document, Settings, VectorStoreIndex } from "llamaindex";
import { FakeEmbedding, FakeLLM } from "./05-provider-helper.mjs";

Settings.llm = new FakeLLM("settings-mock");
Settings.embedModel = new FakeEmbedding(8);

const index = await VectorStoreIndex.fromDocuments([
  new Document({ text: "LlamaIndex Settings configures global defaults." }),
]);
const response = await index.asQueryEngine().query({
  query: "What does Settings do?",
});
console.log(response.toString());
```

**Observed Output (TypeScript, scratch-verified):**
```text
[settings-mock] Context information is below.
--------------
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama-index-core` | `llamaindex`, `@llamaindex/core` | TS `LlamaIndexTS` is archived at `0.12.x`; Python is actively developed. |
| **Index & Query Engine** | `VectorStoreIndex.from_documents`, `as_query_engine()` | `VectorStoreIndex.fromDocuments`, `asQueryEngine()` | Core vector RAG works identically in both. |
| **Mock Models** | Built-in `MockLLM`, `MockEmbedding` | Subclass `BaseLLM` / `BaseEmbedding` | No built-in `MockLLM` exported in TS `@llamaindex/core`. |
| **Feature Parity** | Full (reference implementation) | Partial (core RAG + `@llamaindex/workflow`) | Advanced indexes (`PropertyGraphIndex`, `BM25Retriever`) are Python-only. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep LLM and embedding calls behind `LlmProvider` (`Protocol` in Python) and `interface` (TypeScript) so your domain code never locks into a single framework or vendor SDK.
- **Caching & Queues:** Use Redis to cache deterministic embeddings (`embed(text)`) and query responses by `(index_version, query_hash)`, and use Redis-backed queues (BullMQ / Celery / ARQ) for async document ingestion.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Choosing LlamaIndex for simple 1-prompt extraction | Both | Unnecessary index/node overhead | Use plain provider SDK or a minimal `LlmProvider` call. |
| Assuming TS has 100% Python parity | TypeScript | Missing `PropertyGraphIndex` / `BM25Retriever` | Check [`01-python-vs-typescript-feature-parity-table.md`](./01-python-vs-typescript-feature-parity-table.md) before committing to TS-only. |
| Teaching or importing `ServiceContext` | Python | Deprecation/removal errors on `0.14.x` | Use `Settings` or explicit `embed_model=` / `llm=` injection. |
| Coupling ingestion and online query paths | Both | Slow request timeouts on uploads | Run `IngestionPipeline` in a background worker; serve queries from the persisted index. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Your core problem is **document ingestion, chunking, hybrid/structured retrieval, citation-backed synthesis, or RAG evaluation**.
- **Avoid / Simplify When:** You only need a thin wrapper around chat completions (use the vendor SDK), or you need a complex cyclic state machine with human-in-the-loop time-travel checkpointing (compare [`langgraph/`](../../langgraph/README.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does LlamaIndex's mental model differ from LangChain's?</summary>

- **Concise Answer:** LlamaIndex is data- and retrieval-centric (`Document` -> `Node` -> `Index` -> `Retriever` -> `ResponseSynthesizer`), whereas LangChain is composition-centric around generic `Runnable` chains and tool-calling wrappers.
- **Go Deeper:** LlamaIndex separates *how data is structured* (index types, node relationships) from *how it is retrieved* (`BaseRetriever`) and *how retrieved chunks are synthesized* (`compact`, `refine`, `tree_summarize`).
- **Common Trap:** Claiming LlamaIndex cannot do agents or workflows—modern LlamaIndex includes event-driven `Workflow` and `AgentWorkflow`.
</details>

<details>
<summary>2. [Intermediate] When would you pair LlamaIndex with LangGraph or choose one over the other?</summary>

- **Concise Answer:** Choose LlamaIndex when retrieval quality, multi-index routing, and document parsing dominate; choose LangGraph when durable cyclic state machines and complex multi-agent branching dominate.
- **Go Deeper:** You can also expose a LlamaIndex `QueryEngine` or `Retriever` as a tool inside a LangGraph node, or use LlamaIndex's own `Workflow` when staying within one ecosystem.
- **Common Trap:** Rebuilding LlamaIndex's node-postprocessing and response-synthesis pipelines from scratch inside raw graph nodes.
</details>

<details>
<summary>3. [Advanced] Why does LlamaIndex separate `Retriever` from `ResponseSynthesizer` inside `QueryEngine`?</summary>

- **Concise Answer:** Decoupling retrieval from synthesis lets you swap or combine retrievers (vector + BM25 + graph), insert `NodePostprocessor`s (rerankers, metadata filters), and benchmark retrieval recall independently of LLM generation.
- **Go Deeper:** In production, most RAG failures are retrieval failures (wrong chunks, bad chunk size, missing metadata filters), not LLM failures; isolating `Retriever` makes `RetrieverEvaluator` metrics measurable without paying LLM synthesis costs.
- **Common Trap:** Treating `QueryEngine.query()` as an opaque black box and tuning prompts when the retriever never fetched the relevant node.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LangChain Track](../../langchain/README.md)
- [LangGraph Track](../../langgraph/README.md)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Python vs TypeScript Parity](./01-python-vs-typescript-feature-parity-table.md)
