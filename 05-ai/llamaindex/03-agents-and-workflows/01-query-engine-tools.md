# Query Engine Tools (Dual-Language Framework Note)

> Wrapping any `BaseQueryEngine` as a `QueryEngineTool` with `ToolMetadata` so agents and routers can treat specialized RAG pipelines as callable tools.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`01-core/05-query-engines-vs-chat-engines.md`](../01-core/05-query-engines-vs-chat-engines.md), [`00-tools-and-function-tools.md`](./00-tools-and-function-tools.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core >= 0.14.0` (`0.14.26` verified), Python 3.12+ |
| **TypeScript Baseline** | `llamaindex >= 0.12.1` (`@llamaindex/core >= 0.6.22`), Node 22+ LTS, TS 5.x |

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
- **What It Is:** `QueryEngineTool` wraps any LlamaIndex `QueryEngine` (vector index, SQL query engine, sub-question engine, or hybrid retriever engine) behind the same `BaseTool` interface as `FunctionTool`, exposing a `ToolMetadata(name, description)` contract.
- **Why It Exists:** In real systems, knowledge is partitioned across multiple corpora (e.g., *HR policies*, *API reference*, *incident runbooks*). Instead of cramming all documents into one flat index, you wrap each specialized `QueryEngine` as a `QueryEngineTool` so an agent or router can pick the right knowledge base per sub-question.
- **Setup Reference:** `Settings`, `MockLLM` / `FakeLLM`, and fake embeddings live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Agent["Agent / Router"] -->|Selects tool via ToolMetadata| QET1["QueryEngineTool: architecture_docs"]
    Agent -->|Selects tool via ToolMetadata| QET2["QueryEngineTool: billing_faq"]
    QET1 --> QE1["VectorStoreIndex QueryEngine"]
    QET2 --> QE2["Hybrid / SQL QueryEngine"]
    QE1 -->|Synthesized answer + sources| Agent
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` conventions from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.tools import QueryEngineTool, ToolMetadata

Settings.llm = MockLLM(max_tokens=32)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(text="LlamaIndex workflows use typed Event subclasses and @step handlers."),
    Document(text="QueryEngineTool wraps any BaseQueryEngine with ToolMetadata."),
]
index = VectorStoreIndex.from_documents(docs)
qe = index.as_query_engine(similarity_top_k=1)

qe_tool = QueryEngineTool(
    query_engine=qe,
    metadata=ToolMetadata(
        name="architecture_docs",
        description="Searches internal architecture docs about LlamaIndex workflows and tools.",
    ),
)

res = qe_tool.call("What do LlamaIndex workflows use?")
print("01_QE_TOOL:", qe_tool.metadata.name, "| len>0:", len(str(res.content)) > 0)
```

**Observed Output (Python, scratch-verified):**
```text
01_QE_TOOL: architecture_docs | len>0: True
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeLLM` and `FakeEmbedding` conventions from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```typescript
import { Document, QueryEngineTool, Settings, VectorStoreIndex } from "llamaindex";
// FakeLLM & FakeEmbedding imported from shared 00-setup/05 test harness

Settings.llm = new FakeLLM();
Settings.embedModel = new FakeEmbedding(8);

const index = await VectorStoreIndex.fromDocuments([
  new Document({
    text: "LlamaIndex workflows use typed events and step handlers.",
  }),
  new Document({
    text: "QueryEngineTool wraps a QueryEngine with name and description metadata.",
  }),
]);
const qe = index.asQueryEngine({ similarityTopK: 1 });

const qeTool = new QueryEngineTool({
  queryEngine: qe,
  metadata: {
    name: "architecture_docs",
    description:
      "Searches internal architecture docs about LlamaIndex workflows and tools.",
  },
});

const out = await qeTool.call({ query: "What do LlamaIndex workflows use?" });
console.log("01_QE_TOOL_TS:", qeTool.metadata.name, "| len>0:", String(out).length > 0);
```

**Observed Output (TypeScript, scratch-verified):**
```text
01_QE_TOOL_TS: architecture_docs | len>0: true
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from llama_index.core.tools import QueryEngineTool, ToolMetadata` | `import { QueryEngineTool } from "llamaindex"` | Python uses `ToolMetadata(...)` class; TS uses a plain `{ name, description }` object. |
| **Call Signature** | `qe_tool.call("...")` or `await qe_tool.acall("...")` | `await qeTool.call({ query: "..." })` | TS expects an object `{ query: string }`, whereas Python accepts a positional string or `input=`. |
| **Convenience Factory** | `QueryEngineTool.from_defaults(query_engine=..., name=..., description=...)` | `new QueryEngineTool({ queryEngine, metadata })` | Python's `from_defaults` avoids constructing `ToolMetadata` separately. |
| **Feature Parity** | Full (`resolve_input_errors`, `return_direct`, async `acall`) | High (`QueryEngineTool` supported in `llamaindex@0.12.1`, though upstream is archived) | Works natively in TS for standard `VectorStoreIndex` query engines. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose retrieval capabilities behind a domain `Protocol` (Python) or `interface` (TypeScript) such as `KnowledgeSearchPort { search(query: string): Promise<string> }`. You can back it with a `QueryEngineTool` today or swap in an external search microservice later without touching your agent prompts.
- **Caching & Queues:**
  - **Query Result Caching:** Each `QueryEngineTool` invocation runs embedding + vector search + LLM synthesis. Cache `(tool_name, normalized_query)` in **Redis** (with index-version or document-hash invalidation) to cut latency and token spend on repeated sub-questions.
  - **Async Ingestion / Re-indexing:** Keep document ingestion and index updates in a **Redis-backed worker queue** so `QueryEngineTool` queries always read from a warm, stable index.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Overlapping `ToolMetadata.description` across two tools | Both | Agent calls the wrong index or calls all tools redundantly | Make each description mutually exclusive (explicitly state scope, e.g., *"Use ONLY for billing & invoices, NOT technical docs"*). |
| Passing `qe_tool.call("...")` in TS | TypeScript | Type error or `undefined` query | Pass `{ query: "..." }` to `qeTool.call(...)` in TypeScript. |
| Calling `QueryEngineTool` when a single index suffices | Both | Extra LLM routing call adds 500–1500 ms latency | Use a single `QueryEngine` (or metadata-filtered retriever) if there is only one knowledge domain. |
| Returning huge raw chunks to the parent agent | Both | Parent agent context window overflows on multi-tool turns | Configure `similarity_top_k` and a concise `response_mode="compact"` on the wrapped `QueryEngine`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You have 2+ distinct knowledge sources (e.g., Docs + SQL + Runbooks) and want an agent or router to choose dynamically.
  - You want to combine RAG retrieval with action tools (`FunctionTool`) inside the same agent.
- **Avoid / Simplify When:**
  - You only have one document collection and no external action tools—call `index.as_query_engine()` directly (`01-core/05-query-engines-vs-chat-engines.md`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a `QueryEngine` and a `QueryEngineTool`?</summary>

- **Concise Answer:** A `QueryEngine` answers queries directly; a `QueryEngineTool` wraps a `QueryEngine` with `ToolMetadata` (`name`, `description`) and a `BaseTool` interface so an agent or router can decide *when* and *how* to call it.
- **Go Deeper:** `QueryEngineTool` exposes a single `input`/`query` parameter to the LLM, letting the agent rewrite or decompose the user's question before invoking the underlying RAG pipeline.
- **Common Trap:** Wrapping a single `QueryEngine` in an agent with only one `QueryEngineTool`—that adds an extra tool-selection LLM call with zero routing benefit.
</details>

<details>
<summary>2. [Intermediate] How do you prevent an agent from picking the wrong `QueryEngineTool` when you have 5+ domain indexes?</summary>

- **Concise Answer:** Write sharp, mutually exclusive `ToolMetadata.description` strings with negative examples (*"Do NOT use for..."*), or use a `ToolRetriever` / `ObjectIndex` to retrieve only the top-k relevant tools per query.
- **Go Deeper:** In Python, `ObjectIndex` embeds tool descriptions so the agent only sees the most relevant tools in its prompt, reducing token usage and selection confusion.
- **Common Trap:** Using generic descriptions like *"Searches company documents"* on multiple tools—the LLM will guess randomly or invoke every tool.
</details>

<details>
<summary>3. [Advanced] Why can `QueryEngineTool` cause double-synthesis latency, and how do you optimize it?</summary>

- **Concise Answer:** First the wrapped `QueryEngine` runs an LLM call to synthesize retrieved chunks into an answer, and then the parent agent runs *another* LLM call to incorporate that tool output into its final response.
- **Go Deeper:** You can optimize by setting `return_direct=True` when the `QueryEngineTool` output is final, using a smaller/faster model for the inner `QueryEngine` synthesizer, or caching frequent sub-queries in Redis.
- **Common Trap:** Using a slow reasoning model for both the outer agent and every inner `QueryEngineTool`, multiplying end-to-end latency.
</details>

---

## 10. Further Reading
- [LlamaIndex Python QueryEngineTool Docs](https://docs.llamaindex.ai/en/stable/module_guides/deploying/agents/tools/)
- [LlamaIndex.TS Tools Docs (archived reference)](https://ts.llamaindex.ai/docs/llamaindex/modules/agents/tools)

---

**Navigation:** [Prev: 00 - Tools & Function Tools](./00-tools-and-function-tools.md) | [Module Index](./README.md) | [Next: 02 - Workflows: Events & Steps](./02-workflows-events-and-steps.md)
