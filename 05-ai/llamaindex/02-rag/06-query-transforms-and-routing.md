# Query Transforms & Routing (`HyDE` & `RouterQueryEngine`) (Dual-Language Framework Note)

> Transform underspecified queries into hypothetical answers (`HyDEQueryTransform`) and route incoming questions to the right specialized index or tool (`RouterQueryEngine` + `PydanticSingleSelector`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`05-query-fusion.md`](./05-query-fusion.md), [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1` (archived; `RouterQueryEngine` + Zod `interface` router), Node `24` LTS |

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
  - **`HyDEQueryTransform` (Hypothetical Document Embeddings):** Asks the LLM to draft a short hypothetical answer to the user's question, then embeds that *answer* (plus optionally the original query) to retrieve documents that look like answers rather than questions.
  - **`RouterQueryEngine` + `PydanticSingleSelector`:** Inspects `ToolMetadata` descriptions for multiple `QueryEngineTool`s and selects one (or multiple) downstream engine(s) via structured tool-calling (`SingleSelection`).
- **Why It Exists:**
  1. Short questions ("Redis eviction?") sit far from dense technical paragraphs in embedding space; a hypothetical paragraph bridges that gap.
  2. One monolithic vector index mixes unrelated domains (e.g., SQL billing vs RAG architecture docs); routing keeps retrieval focused and lets you mix vector, summary, and SQL engines.
- **Setup Reference:** Provider interfaces and deterministic offline mocks live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Q["User Query"] --> Sel["Selector (PydanticSingleSelector / Zod Router)"]
    Sel -->|"Choice 0: rag_cache_docs"| HyDE["HyDEQueryTransform (Generate Hypothetical Doc)"]
    Sel -->|"Choice 1: sql_orders"| SQL["SQL / Transactional Engine"]
    HyDE --> VIdx["VectorStoreIndex QueryEngine"]
    VIdx --> Resp["Synthesized Response + selector_result"]
    SQL --> Resp
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings` and a `MockLLM` subclass. Note that `PydanticSingleSelector` requires `is_function_calling_model=True` on `llm.metadata` (use `LLMSingleSelector` if your model lacks function calling).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.base.base_selector import SingleSelection
from llama_index.core.chat_engine.types import AgentChatResponse
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.indices.query.query_transform import HyDEQueryTransform
from llama_index.core.llms import LLMMetadata, MockLLM
from llama_index.core.query_engine import RouterQueryEngine, TransformQueryEngine
from llama_index.core.selectors import PydanticSingleSelector
from llama_index.core.tools import QueryEngineTool, ToolMetadata
from llama_index.core.tools.types import ToolOutput


class DeterministicRouteLLM(MockLLM):
    @property
    def metadata(self) -> LLMMetadata:
        return LLMMetadata(model_name="mock-fc", is_function_calling_model=True)

    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        resp = "Redis caches embeddings and query responses for low-latency RAG."
        return type("Resp", (), {"text": resp, "raw": None, "delta": None})()

    def predict_and_call(self, tools, user_msg=None, **kwargs):
        # Selectors use 1-based choice numbers; 1 maps to tool index 0.
        selection = SingleSelection(index=1, reason="Matches caching and Redis topic")
        tool_out = ToolOutput(
            content=selection.model_dump_json(),
            tool_name="SingleSelection",
            raw_input={},
            raw_output=selection,
        )
        return AgentChatResponse(response=selection.model_dump_json(), sources=[tool_out])


Settings.llm = DeterministicRouteLLM(max_tokens=64)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(text="Redis caches embeddings and LLM responses to cut latency."),
    Document(text="PostgreSQL stores transactional user orders and invoices."),
]
index = VectorStoreIndex.from_documents(docs)

hyde = HyDEQueryTransform(include_original=True)
hyde_engine = TransformQueryEngine(index.as_query_engine(), query_transform=hyde)

rag_tool = QueryEngineTool(
    query_engine=hyde_engine,
    metadata=ToolMetadata(name="rag_cache_docs", description="Questions about RAG caching and Redis."),
)
sql_tool = QueryEngineTool(
    query_engine=index.as_query_engine(),
    metadata=ToolMetadata(name="sql_orders", description="Questions about SQL orders and invoices."),
)

router_engine = RouterQueryEngine(
    selector=PydanticSingleSelector.from_defaults(),
    query_engine_tools=[rag_tool, sql_tool],
)
routed = router_engine.query("How does Redis caching speed up RAG?")
print("PY_ROUTER_SELECTED:", routed.metadata.get("selector_result"))
print("PY_ROUTER_RESPONSE:", str(routed))
```

**Observed Output (Python, scratch-verified):**
```text
PY_ROUTER_SELECTED: selections=[SingleSelection(index=0, reason='Matches caching and Redis topic')]
PY_ROUTER_RESPONSE: Redis caches embeddings and query responses for low-latency RAG.
```

---

## 4. TypeScript Implementation
> **Setup:** `llamaindex@0.12.1` exports `RouterQueryEngine` and `LLMSingleSelector`, but lacks `HyDEQueryTransform` and `PydanticSingleSelector`. Below is an `interface`-backed `QueryTransformPort` + `QueryRouterPort` validated with `Zod`.

```typescript
import { z } from "zod";

export interface QueryTransformPort {
  transform(query: string): Promise<string>;
}

export interface RouteTool {
  name: string;
  description: string;
  run: (query: string) => Promise<string>;
}

const RouteDecisionSchema = z.object({
  toolName: z.string(),
  reason: z.string(),
});

export interface QueryRouterPort {
  route(query: string, tools: RouteTool[]): Promise<{ toolName: string; answer: string }>;
}

const hydeTransform: QueryTransformPort = {
  async transform(query) {
    return `${query}\nHypothetical passage: Redis caches embeddings and query responses for low-latency RAG.`;
  },
};

const zodRouter: QueryRouterPort = {
  async route(query, tools) {
    const rawDecision = JSON.stringify({
      toolName: query.toLowerCase().includes("sql") ? "sql_orders" : "rag_cache_docs",
      reason: "Matched domain keywords",
    });
    const parsed = RouteDecisionSchema.parse(JSON.parse(rawDecision));
    const chosen = tools.find((t) => t.name === parsed.toolName) ?? tools[0]!;
    const answer = await chosen.run(query);
    return { toolName: chosen.name, answer };
  },
};

const routed = await zodRouter.route("How does Redis caching speed up RAG?", [
  {
    name: "rag_cache_docs",
    description: "RAG caching and Redis",
    run: async (q) => `HyDE(${(await hydeTransform.transform(q)).slice(0, 40)}...) -> Redis cache hit`,
  },
  {
    name: "sql_orders",
    description: "SQL orders",
    run: async () => "SELECT count(*) FROM orders;",
  },
]);
console.log("TS_ROUTER_SELECTED:", routed.toolName);
console.log("TS_ROUTER_RESPONSE:", routed.answer);
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_ROUTER_SELECTED: rag_cache_docs
TS_ROUTER_RESPONSE: HyDE(How does Redis caching speed up RAG?
Hyp...) -> Redis cache hit
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Routing Engine** | `RouterQueryEngine` + `PydanticSingleSelector` / `LLMSingleSelector` | `RouterQueryEngine` + `LLMSingleSelector` in `llamaindex@0.12.1`, or `Zod` `QueryRouterPort` | `PydanticSingleSelector` is Python-only |
| **Query Transform** | `HyDEQueryTransform` + `TransformQueryEngine` | Custom `QueryTransformPort` | TS lacks built-in `HyDEQueryTransform` |
| **Schema Validation** | Pydantic `SingleSelection` | `zod` schema | Always validate LLM-emitted tool names against registered tools |
| **Feature Parity** | Full | Partial (`HyDE` & Pydantic selector missing) | Keep routing behind `QueryRouterPort` in TS |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Expose `QueryRouterPort` (`route(query)`) and `QueryTransformPort` (`transform(query)`) so you can swap an LLM router for a fast embedding-similarity router or regex/classifier without touching callers.
- **Caching & Queues:**
  - **Route Decision Cache:** Cache `(normalized_query -> tool_name)` in Redis when queries repeat frequently.
  - **HyDE Hallucination Guard:** Cache HyDE hypothetical passages only per query; never persist HyDE-generated text into your vector store (it is synthetic and unverified).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `MockLLM` or non-FC model to `PydanticSingleSelector` | Python | `ValueError: Model name unknown does not support function calling API.` | Set `is_function_calling_model=True` on `LLMMetadata` or use `LLMSingleSelector` |
| 1-based vs 0-based selection index mismatch | Python | Selector outputs `0` -> converted to `-1` (picks wrong tool) | Selectors expect 1-based indices (`1..N`) from the LLM and subtract `1` internally |
| Using `HyDE` on exact-identifier queries (`INV-2048`, `ERR_502`) | Both | LLM hallucinates wrong IDs/numbers, poisoning vector search | Skip `HyDE` or set `include_original=True` when queries contain IDs, dates, or SKUs |
| Overlapping `ToolMetadata` descriptions | Both | Router picks the wrong tool inconsistently | Write mutually exclusive descriptions with concrete negative/positive examples |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You have 2–6 distinct data sources (vector docs, summary index, SQL database) and want single-hop dispatch.
  - Users ask short, underspecified conceptual questions where `HyDE` bridges vocabulary mismatch.
- **Avoid / Simplify When:**
  - A single query needs *multiple* data sources combined (use `SubQuestionQueryEngine` in [`08-sub-question-and-multi-document-agents.md`](./08-sub-question-and-multi-document-agents.md) instead of single-choice routing).
  - Queries require exact IDs/codes where `HyDE` hallucinations hurt recall.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What problem does `HyDEQueryTransform` solve, and when can it hurt?</summary>

- **Concise Answer:** `HyDE` bridges the asymmetry between short user questions and long document answers by embedding a hypothetical answer. It hurts when the query contains exact IDs, error codes, or dates that the LLM hallucinates incorrectly.
- **Go Deeper:** Setting `include_original=True` keeps the raw query embedding alongside the hypothetical document embedding, hedging against hallucination.
- **Common Trap:** Storing `HyDE` outputs in the knowledge base—they are synthetic retrieval aids, not ground truth.
</details>

<details>
<summary>2. [Intermediate] When should you choose `PydanticSingleSelector` vs `LLMSingleSelector`?</summary>

- **Concise Answer:** Use `PydanticSingleSelector` with models that support native tool/function calling for stricter schema adherence; use `LLMSingleSelector` for open-weights or text-completion models without function calling.
- **Go Deeper:** `PydanticSingleSelector` relies on `FunctionCallingProgram` and validates `llm.metadata.is_function_calling_model` at initialization time.
- **Common Trap:** Instantiating `PydanticSingleSelector.from_defaults()` with a `MockLLM` or local completion-only model and hitting `ValueError`.
</details>

<details>
<summary>3. [Advanced] How does `RouterQueryEngine` differ from `SubQuestionQueryEngine`?</summary>

- **Concise Answer:** `RouterQueryEngine` picks one (or a few) existing tool(s) and forwards the *original* query; `SubQuestionQueryEngine` decomposes a complex query into *new sub-questions* targeted at different tools and synthesizes their answers.
- **Go Deeper:** Routing adds 1 selector LLM call; sub-question decomposition adds 1 planner call + $N$ parallel tool executions + 1 final synthesis call.
- **Common Trap:** Using `RouterQueryEngine` for comparative queries like "Compare Q1 revenue in SQL with Q1 strategy in PDFs"—a single router pick cannot answer both halves.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — RouterQueryEngine](https://docs.llamaindex.ai/en/stable/module_guides/querying/router/)
- [LlamaIndex Python Docs — Query Transformations (HyDE)](https://docs.llamaindex.ai/en/stable/optimizing/advanced_retrieval/query_transformations/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Query Fusion](./05-query-fusion.md) | [Module Index](./README.md) | [Next: Metadata Filtering & Auto-Retrieval](./07-metadata-filtering-and-auto-retrieval.md)
