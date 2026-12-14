# Sub-Question & Multi-Document Agents (`SubQuestionQueryEngine`) (Dual-Language Framework Note)

> Decompose complex, multi-source questions into targeted sub-questions across specialized `QueryEngineTool`s (`SubQuestionQueryEngine` in Python; `SubQuestionPort` + FastAPI bridge in TypeScript).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`07-metadata-filtering-and-auto-retrieval.md`](./07-metadata-filtering-and-auto-retrieval.md), [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, Python `3.14` |
| **TypeScript Baseline** | `llamaindex 0.12.1` (archived; `SubQuestionPort` + FastAPI bridge), Node `24` LTS |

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
- **What It Is:** `SubQuestionQueryEngine` takes a composite user query, uses a question generator (`LLMQuestionGenerator` or `OpenAIQuestionGenerator`) to break it into independent `(sub_question, tool_name)` pairs, executes each sub-question against its assigned `QueryEngineTool`, and synthesizes a final comparative answer.
- **Why It Exists:** Single-shot retrieval and `RouterQueryEngine` fail on multi-hop or comparative queries ("Compare Platform SLA vs Billing SLA across two separate docsets") because no single chunk or single tool contains both halves.
- **Setup Reference:** Provider interfaces and deterministic offline mocks live in [`../00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application / TS Edge
    participant SQ as SubQuestionQueryEngine (Py)
    participant QG as LLMQuestionGenerator
    participant T1 as Tool: platform_docs
    participant T2 as Tool: billing_docs
    App->>SQ: "Compare platform and billing SLAs"
    SQ->>QG: Generate sub-questions + tool_name
    QG-->>SQ: [Q1->platform_docs, Q2->billing_docs]
    par Parallel Tool Execution
        SQ->>T1: Q1 ("What is platform SLA?")
        SQ->>T2: Q2 ("What is billing SLA?")
    end
    T1-->>SQ: A1
    T2-->>SQ: A2
    SQ-->>App: Synthesized comparative response
```

---

## 3. Python Implementation
> **Setup:** Uses `Settings`, `MockEmbedding`, and a deterministic `MockLLM` subclass. Always pass `question_gen=LLMQuestionGenerator.from_defaults()` when not installing `llama-index-question-gen-openai`.

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM
from llama_index.core.query_engine import SubQuestionQueryEngine
from llama_index.core.question_gen import LLMQuestionGenerator
from llama_index.core.tools import QueryEngineTool, ToolMetadata


class SubQuestionMockLLM(MockLLM):
    def complete(self, prompt: str, formatted: bool = False, **kwargs):
        p = prompt.lower()
        if "sub_question" in p or ("tools" in p and "question" in p):
            resp = (
                '```json\n'
                '{"items": ['
                '{"sub_question": "What is platform SLA?", "tool_name": "platform_docs"}, '
                '{"sub_question": "What is billing SLA?", "tool_name": "billing_docs"}'
                ']}\n```'
            )
        else:
            resp = "Synthesized answer from retrieved context."
        return type("Resp", (), {"text": resp, "raw": None, "delta": None})()


Settings.llm = SubQuestionMockLLM(max_tokens=128)
Settings.embed_model = MockEmbedding(embed_dim=8)

docs = [
    Document(text="Platform SLA is 99.95% uptime.", metadata={"team": "platform"}),
    Document(text="Billing SLA is 99.9% uptime.", metadata={"team": "billing"}),
]
index = VectorStoreIndex.from_documents(docs)

tools = [
    QueryEngineTool(
        query_engine=index.as_query_engine(),
        metadata=ToolMetadata(name="platform_docs", description="Platform SLAs"),
    ),
    QueryEngineTool(
        query_engine=index.as_query_engine(),
        metadata=ToolMetadata(name="billing_docs", description="Billing SLAs"),
    ),
]

sub_q_engine = SubQuestionQueryEngine.from_defaults(
    query_engine_tools=tools,
    question_gen=LLMQuestionGenerator.from_defaults(),
    use_async=False,
)
resp = sub_q_engine.query("Compare platform and billing SLAs.")
print("PY_SUBQ_OK:", str(resp))
```

**Observed Output (Python, scratch-verified):**
```text
Generated 2 sub questions.
[platform_docs] Q: What is platform SLA?
[platform_docs] A: Synthesized answer from retrieved context.
[billing_docs] Q: What is billing SLA?
[billing_docs] A: Synthesized answer from retrieved context.
PY_SUBQ_OK: Synthesized answer from retrieved context.
```

---

## 4. TypeScript Implementation
> **Setup:** Because `LlamaIndexTS` (`0.12.x`) is archived/deprecated upstream, production TS/Next.js services should define a `SubQuestionPort` interface and delegate complex multi-document orchestration to a Python FastAPI service ([`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)).

```typescript
export interface SubQuestionItem {
  subQuestion: string;
  toolName: string;
  answer: string;
}

export interface SubQuestionPort {
  ask(query: string): Promise<{ finalAnswer: string; subQuestions: SubQuestionItem[] }>;
}

export class FastApiSubQuestionBridge implements SubQuestionPort {
  private readonly baseUrl: string;
  private readonly fetcher: typeof fetch;

  constructor(baseUrl: string, fetcher: typeof fetch = fetch) {
    this.baseUrl = baseUrl;
    this.fetcher = fetcher;
  }

  async ask(query: string) {
    const res = await this.fetcher(`${this.baseUrl}/rag/sub-questions`, {
      method: "POST",
      headers: { "content-type": "application/json" },
      body: JSON.stringify({ query }),
    });
    if (!res.ok) throw new Error(`SubQuestion bridge error: ${res.status}`);
    return (await res.json()) as { finalAnswer: string; subQuestions: SubQuestionItem[] };
  }
}

// Offline mock transport for deterministic unit tests
const mockFetch: typeof fetch = async () =>
  new Response(
    JSON.stringify({
      finalAnswer: "Platform SLA is 99.95% (prod); Billing SLA is 99.9%.",
      subQuestions: [
        { subQuestion: "What is platform SLA?", toolName: "platform_docs", answer: "99.95%" },
        { subQuestion: "What is billing SLA?", toolName: "billing_docs", answer: "99.9%" },
      ],
    }),
    { status: 200, headers: { "content-type": "application/json" } },
  );

const subQPort: SubQuestionPort = new FastApiSubQuestionBridge("http://localhost:8000", mockFetch);
const subQRes = await subQPort.ask("Compare platform and billing SLAs.");
console.log("TS_SUBQ_OK:", subQRes.subQuestions.length, "|", subQRes.finalAnswer);
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_SUBQ_OK: 2 | Platform SLA is 99.95% (prod); Billing SLA is 99.9%.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `llama_index.core.query_engine.SubQuestionQueryEngine` | Archived `llamaindex@0.12.1` export; no active maintenance | Use `SubQuestionPort` + FastAPI Python service in production TS |
| **Question Generator** | `LLMQuestionGenerator` (`core`) or `OpenAIQuestionGenerator` (extra pkg) | `SubQuestionOutputParser` (archived) | Explicitly pass `LLMQuestionGenerator.from_defaults()` if `llama-index-question-gen-openai` is not installed |
| **Execution** | `use_async=True` fans out sub-queries with `asyncio` | `fetch` to FastAPI `/rag/sub-questions` | Set HTTP timeouts (`>= 15s`) on the TS bridge for multi-hop queries |
| **Feature Parity** | Full | Bridge recommended | Keeps AI orchestration in Python while TS handles auth/UI |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep TS callers bound to `SubQuestionPort` so local tests can inject an in-memory/mock `fetch` and production can point to FastAPI or an internal gRPC/REST gateway.
- **Caching & Queues:**
  - **Sub-Question Memoization:** Cache individual `(tool_name, sub_question)` answers in Redis (`TTL 15m`), because different composite queries often generate identical sub-questions (e.g., `"What is platform SLA?"`).
  - **Async Job Queue:** For 5+ sub-questions over large reports, enqueue execution via Redis/ARQ/BullMQ and stream progress events rather than holding an HTTP connection open.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `SubQuestionQueryEngine.from_defaults()` without `llama-index-question-gen-openai` | Python | `ImportError: llama-index-question-gen-openai package cannot be found` | Pass `question_gen=LLMQuestionGenerator.from_defaults()` from `llama_index.core.question_gen` |
| Unbounded sub-question fan-out | Python | 1 user query spawns 10+ sub-questions, spiking cost & latency | Cap max sub-questions in prompt/generator and enforce `use_async=True` in async servers |
| Dependent multi-hop queries ("Find X's CEO, then look up their bio") | Both | `SubQuestionQueryEngine` plans all sub-questions upfront in parallel, so step 2 lacks step 1's output | Use a stateful `AgentWorkflow` / `FunctionAgent` for sequential dependent hops |
| Missing timeouts on TS -> FastAPI bridge | TypeScript | Hanging Next.js API routes when upstream LLM stalls | Pass `AbortSignal.timeout(15_000)` to `fetch` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - A query naturally decomposes into **independent** sub-questions across 2+ distinct indexes or tools (e.g., comparing 2024 vs 2025 PDFs, or combining SQL metrics with policy docs).
- **Avoid / Simplify When:**
  - Single-index lookup suffices (`index.as_query_engine()`), or only one tool is needed (`RouterQueryEngine`).
  - Sub-questions are **sequentially dependent** (use an agent workflow instead).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does `SubQuestionQueryEngine` differ from `RouterQueryEngine`?</summary>

- **Concise Answer:** `RouterQueryEngine` routes the *entire* original query to one (or a few) tool(s). `SubQuestionQueryEngine` rewrites the query into multiple targeted sub-questions, dispatches each to its best tool, and synthesizes all sub-answers.
- **Go Deeper:** `SubQuestionQueryEngine` is essentially a static plan-and-execute pattern: 1 planning call, parallel tool calls, and 1 synthesis call.
- **Common Trap:** Using `RouterQueryEngine` for comparative questions across two separate documents.
</details>

<details>
<summary>2. [Intermediate] Why can't `SubQuestionQueryEngine` handle sequential multi-hop reasoning like "Find the author of Doc A, then search Doc B for their other books"?</summary>

- **Concise Answer:** It generates all sub-questions upfront in a single planning step before any tool executes, so sub-question #2 cannot depend on the answer to sub-question #1.
- **Go Deeper:** For dependent multi-hop reasoning, use an iterative `FunctionAgent` / `AgentWorkflow` that observes tool output before deciding the next tool call.
- **Common Trap:** Expecting `SubQuestionQueryEngine` to loop like a ReAct agent.
</details>

<details>
<summary>3. [Advanced] Why do production TypeScript stacks often bridge `SubQuestionQueryEngine` to Python FastAPI?</summary>

- **Concise Answer:** `LlamaIndexTS` (`0.12.x`) is archived upstream and lacks parity with Python's actively maintained `llama-index-core` and `llama-index-workflows`.
- **Go Deeper:** Placing `SubQuestionPort` in TS lets the Node/Next.js edge own auth, rate limiting, and streaming UI while FastAPI runs Python LlamaIndex orchestration and instrumentation.
- **Common Trap:** Coupling Next.js route handlers directly to archived TS internals instead of an `interface` boundary.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — SubQuestionQueryEngine](https://docs.llamaindex.ai/en/stable/examples/query_engine/sub_question_query_engine/)
- [FastAPI AI & ML Serving Pattern](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)

---

**Navigation:** [Prev: Metadata Filtering & Auto-Retrieval](./07-metadata-filtering-and-auto-retrieval.md) | [Module Index](./README.md) | [Next: Structured Retrieval & Text-to-SQL](./09-structured-retrieval-and-text-to-sql.md)
