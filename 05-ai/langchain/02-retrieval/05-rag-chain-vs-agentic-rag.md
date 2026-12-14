# RAG Chain vs Agentic RAG (Dual-Language Framework Note)

> Comparing deterministic two-step `Runnable` RAG chains against `create_agent` / `createAgent` retriever-tool loops—when to use each and how to implement both cleanly.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain` / `langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [`04-retrievers.md`](./04-retrievers.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **Two-Step RAG Chain:** Always runs `retrieve(question) -> format_prompt -> model.invoke()`. Predictable 1-retrieval, 1-LLM-call latency.
- **Agentic RAG (`create_agent` / `createAgent`):** Exposes the retriever as a `@tool` / `tool()`. The model decides *whether* to search, *what* query to formulate, and can retry or combine multiple searches before answering.
- **Legacy Note:** Older tutorials used `RetrievalQA` (now deprecated in `langchain-classic`). In LangChain v1.x, use `Runnable` composition for two-step RAG and `create_agent` / `createAgent` for agentic RAG.

---

## 2. Architecture & Flow

```mermaid
flowchart TB
    subgraph TwoStep["Two-Step RAG Chain"]
        Q1["Question"] --> R1["Retriever.invoke()"] --> P1["Prompt + Context"] --> M1["ChatModel"] --> A1["Answer"]
    end
    subgraph Agentic["Agentic RAG (create_agent / createAgent)"]
        Q2["Question"] --> M2["Agent Model"]
        M2 -->|"tool_call: search_kb(query)"| T2["Retriever Tool"]
        T2 -->|"ToolMessage(docs)"| M2
        M2 -->|"Final Answer (or retry)"| A2["Answer"]
    end
```

---

## 3. Python Implementation
> **Setup:** Uses `PureInMemoryVectorStore` from [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md) and fake chat models from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from __future__ import annotations

from typing import Any
from langchain.agents import create_agent
from langchain_core.language_models.fake_chat_models import (
    FakeListChatModel,
    GenericFakeChatModel,
)
from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.runnables import RunnableParallel, RunnablePassthrough
from langchain_core.tools import tool

retriever = store.as_retriever(search_kwargs={"k": 2})

# 1. Two-step RAG chain
prompt = ChatPromptTemplate.from_template("Context:\n{context}\n\nQuestion: {question}")
fake_llm = FakeListChatModel(responses=["Redis caches embeddings using SHA-256 keys [d1]."])
chain = (
    RunnableParallel(
        context=retriever | (lambda docs: "\n".join(f"[{d.metadata['doc_id']}] {d.page_content}" for d in docs)),
        question=RunnablePassthrough(),
    )
    | prompt
    | fake_llm
    | StrOutputParser()
)
print("[05] Two-Step RAG:", chain.invoke("How does Redis cache embeddings?"))

# 2. Agentic RAG with create_agent
@tool
def search_kb(query: str) -> str:
    """Search the engineering knowledge base."""
    docs = retriever.invoke(query)
    return "\n".join(f"[{d.metadata['doc_id']}] {d.page_content}" for d in docs)


class ToolCapableFakeChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, *, tool_choice: Any = None, **kwargs: Any) -> Any:
        return self


scripted_agent_model = ToolCapableFakeChatModel(
    messages=iter(
        [
            AIMessage(
                content="",
                tool_calls=[{"name": "search_kb", "args": {"query": "Hybrid search"}, "id": "tc_1"}],
            ),
            AIMessage(content="Agentic RAG: Hybrid search combines BM25 keywords with vectors [d4]."),
        ]
    )
)
agent = create_agent(model=scripted_agent_model, tools=[search_kb])
result = agent.invoke({"messages": [HumanMessage(content="Explain hybrid search.")]})
print("[05] Agentic RAG:", result["messages"][-1].content)
```

**Observed Output (Python, scratch-verified with `python`, `mypy`, and `ruff`):**
```text
[05] Two-Step RAG: Redis caches embeddings using SHA-256 keys [d1].
[05] Agentic RAG: Agentic RAG: Hybrid search combines BM25 keywords with vectors [d4].
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `InMemoryVectorStore` from [`03-vector-store-interface-and-adapters.md`](./03-vector-store-interface-and-adapters.md) and fake models from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { z } from "zod";
import { createAgent, tool } from "langchain";
import type { Document } from "@langchain/core/documents";
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage } from "@langchain/core/messages";
import { StringOutputParser } from "@langchain/core/output_parsers";
import { ChatPromptTemplate } from "@langchain/core/prompts";
import { RunnableParallel, RunnablePassthrough } from "@langchain/core/runnables";
import { FakeListChatModel } from "@langchain/core/utils/testing";

const retriever = store.asRetriever({ k: 2 });

// 1. Two-step RAG chain
const prompt = ChatPromptTemplate.fromTemplate("Context:\n{context}\n\nQuestion: {question}");
const fakeLlm = new FakeListChatModel({
  responses: ["Redis caches embeddings using SHA-256 keys [d1]."],
});

const chain = RunnableParallel.from({
  context: retriever.pipe((docs: Document[]) =>
    docs.map((d) => `[${d.metadata.doc_id}] ${d.pageContent}`).join("\n")
  ),
  question: new RunnablePassthrough(),
})
  .pipe(prompt)
  .pipe(fakeLlm)
  .pipe(new StringOutputParser());

console.log("[05] Two-Step RAG:", await chain.invoke("How does Redis cache embeddings?"));

// 2. Agentic RAG with createAgent
class ScriptedToolChatModel extends BaseChatModel {
  private turn = 0;
  _llmType(): string {
    return "scripted_tool_fake";
  }
  bindTools() {
    return this;
  }
  async _generate() {
    this.turn += 1;
    const msg =
      this.turn === 1
        ? new AIMessage({
            content: "",
            tool_calls: [{ name: "search_kb", args: { query: "Hybrid search" }, id: "tc_1" }],
          })
        : new AIMessage("Agentic RAG: Hybrid search combines BM25 keywords with vectors [d4].");
    return { generations: [{ text: String(msg.content), message: msg }] };
  }
}

const searchKb = tool(
  async ({ query }) => {
    const docs = await retriever.invoke(query);
    return docs.map((d) => `[${d.metadata.doc_id}] ${d.pageContent}`).join("\n");
  },
  {
    name: "search_kb",
    description: "Search the engineering knowledge base.",
    schema: z.object({ query: z.string() }),
  }
);

const agent = createAgent({
  model: new ScriptedToolChatModel({}),
  tools: [searchKb],
});
const result = await agent.invoke({
  messages: [new HumanMessage("Explain hybrid search.")],
});
const lastMsg = result.messages[result.messages.length - 1];
console.log("[05] Agentic RAG:", lastMsg.content);
```

**Observed Output (TypeScript, scratch-verified on Node `v24.11.1` and `tsc`):**
```text
[05] Two-Step RAG: Redis caches embeddings using SHA-256 keys [d1].
[05] Agentic RAG: Agentic RAG: Hybrid search combines BM25 keywords with vectors [d4].
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Agent Constructor** | `create_agent(model=..., tools=[...])` (`langchain.agents`) | `createAgent({ model, tools })` (`langchain`) | Both replace legacy `AgentExecutor` |
| **Tool Definition** | `@tool` decorator (`langchain_core.tools`) | `tool(fn, { name, description, schema })` (`langchain`) | TS uses Zod schema; Python uses type hints/Pydantic |
| **Fake Tool-Call Model** | Subclass `GenericFakeChatModel` with `bind_tools` | Subclass `BaseChatModel` with `bindTools` | Required offline because `create_agent` calls `bind_tools` |
| **Feature Parity** | Full | Full | Identical graph semantics under LangGraph |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `ChatProvider` and `BaseRetriever` into both architectures. Your retriever tool is just a thin wrapper around `BaseRetriever.invoke()`.
- **Caching & Queues:** In two-step RAG, cache `(normalized_question_hash)` or `(retrieved_doc_ids_hash + question)` in Redis. In agentic RAG, cap `recursion_limit` and cache individual `search_kb(query)` tool calls in Redis.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `RetrievalQA` or `AgentExecutor` | Both | Deprecated legacy APIs (`langchain-classic`) | Use `Runnable` chains for two-step RAG and `create_agent` / `createAgent` for agentic RAG |
| Unbounded tool-call loops in Agentic RAG | Both | Runaway token bill when retriever returns 0 docs | Set `recursion_limit` and instruct the tool to return `"No results found"` clearly |
| Weak `@tool` docstring / description | Both | Agent never calls `search_kb` or passes bad queries | Write crisp docstrings explaining *when* to call and what arguments to pass |
| Using Agentic RAG for simple single-turn FAQ | Both | 2x latency & cost for zero quality gain | Default to Two-Step RAG; upgrade to Agentic only when multi-hop or query reformulation is needed |

---

## 8. When to Use (and When NOT to Use)
- **Two-Step RAG:** Low-latency Q&A, single-corpus lookup, predictable cost/SLA.
- **Agentic RAG:** Multi-hop questions ("Compare Q1 and Q2 metrics across two docs"), optional retrieval (skip search for greetings), or iterative query reformulation.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the main latency and cost difference between Two-Step RAG and Agentic RAG?</summary>

- **Concise Answer:** Two-Step RAG always executes 1 retrieval + 1 LLM call. Agentic RAG requires at least 2 LLM calls (1 to emit the tool call, 1 to synthesize the answer) plus N tool/retrieval rounds.
- **Go Deeper:** Agentic RAG can *save* retrieval calls on non-KB queries (e.g., "hi"), but adds a planning LLM round-trip on every KB query.
- **Common Trap:** Defaulting to an agent loop when a 2-step `Runnable` chain already answers 95% of queries.
</details>

<details>
<summary>2. [Intermediate] Why is RetrievalQA discouraged in LangChain v1.x?</summary>

- **Concise Answer:** `RetrievalQA` hid the prompt, context formatting, and source-document wiring inside a monolithic class (now moved to `langchain-classic`). `RunnableParallel` + `ChatPromptTemplate` makes every step explicit, typed, and streamable.
- **Go Deeper:** Explicit `Runnable` composition also integrates cleanly with `.with_structured_output()` for citations.
- **Common Trap:** Copying pre-v1 `RetrievalQA.from_chain_type(...)` snippets from old blog posts.
</details>

<details>
<summary>3. [Advanced] How do you handle multi-turn follow-up questions in Two-Step RAG without a full agent?</summary>

- **Concise Answer:** Add a lightweight query-condensation step (`(chat_history, question) -> standalone_question`) before the retriever, so pronouns like "it" or "that service" are resolved before vector search.
- **Go Deeper:** Pair this with LangGraph checkpointers (`thread_id`) to persist `chat_history` cleanly.
- **Common Trap:** Embedding the raw follow-up `"How do I configure it?"` directly without history condensation.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Retrievers](./04-retrievers.md) | [Module Index](./README.md) | [Next: Citations and Sources](./06-citations-and-sources.md)
