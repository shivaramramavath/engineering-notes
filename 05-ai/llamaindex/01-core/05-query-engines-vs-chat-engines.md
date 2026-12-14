# Query Engines vs Chat Engines (Dual-Language Framework Note)

> Choosing between stateless `as_query_engine()` and stateful `as_chat_engine()` (`condense_question`, `context`, and `condense_plus_context`) in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner–Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`04-response-synthesizers-and-modes.md`](./04-response-synthesizers-and-modes.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:**
  - **Query Engine (`as_query_engine` / `asQueryEngine`):** A **stateless** single-turn pipeline (`query -> retrieve -> synthesize -> response`). Each call is independent; no conversation history is stored.
  - **Chat Engine (`as_chat_engine` / `asChatEngine`):** A **stateful** multi-turn pipeline (`message + memory -> retrieve -> chat response`) that tracks `chat_history` across turns and resolves follow-up pronouns (e.g., *"How does it differ?"*).
- **Chat Modes Compared:**
  - `condense_question`: Rewrites the follow-up message + chat history into a standalone question via an LLM call, then delegates that standalone question to a `QueryEngine` (2 LLM calls on follow-up turns).
  - `context`: Retrieves context for the latest user message directly (no question-rewriting LLM call) and injects retrieved chunks into the system prompt alongside chat history (1 LLM call per turn).
  - `condense_plus_context` *(Python)*: Rewrites the follow-up into a standalone search query for better retrieval **and** passes both retrieved context and chat history into the final chat call.
- **Setup Reference:** Fake LLM/embedder and `Settings` live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    U["User Turn"] --> Choice{"Stateless or Multi-turn?"}
    Choice -->|Stateless| QE["QueryEngine: Retrieve -> Synthesize"]
    Choice -->|condense_question| CQ["LLM: Condense History + Turn -> Standalone Query -> QueryEngine"]
    Choice -->|context| CX["Retrieve on Turn -> System Context + History -> LLM Chat"]
    Choice -->|condense_plus_context| CPC["LLM: Condense for Retrieval -> Retrieve -> Context + History -> LLM Chat"]
```

---

## 3. Python Implementation
> **Setup:** Uses `MockLLM` and `MockEmbedding` conventions from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
from llama_index.core import Document, Settings, VectorStoreIndex
from llama_index.core.embeddings import MockEmbedding
from llama_index.core.llms import MockLLM


class CountingMockLLM(MockLLM):
    calls: int = 0

    def predict(self, prompt, **prompt_args):
        self.calls += 1
        return f"[llm #{self.calls}] answer"

    def chat(self, messages, **kwargs):
        self.calls += 1
        return super().chat(messages, **kwargs)


llm = CountingMockLLM(max_tokens=16)
Settings.llm = llm
Settings.embed_model = MockEmbedding(embed_dim=8)

index = VectorStoreIndex.from_documents([
    Document(text="QueryEngine is stateless and answers single-turn questions."),
    Document(text="ChatEngine keeps conversation history across turns."),
])

# 1. Stateless QueryEngine
llm.calls = 0
qe = index.as_query_engine(similarity_top_k=1)
q_res = qe.query("What is QueryEngine?")
print(f"QueryEngine: calls={llm.calls} | sources={len(q_res.source_nodes)}")

# 2. Stateful ChatEngine modes
for mode in ["condense_question", "context", "condense_plus_context"]:
    llm.calls = 0
    ce = index.as_chat_engine(chat_mode=mode, similarity_top_k=1)
    ce.chat("What is ChatEngine?")
    r2 = ce.chat("How does it differ?")
    print(
        f"ChatEngine({mode}): total_calls_2_turns={llm.calls} "
        f"| history_len={len(ce.chat_history)} | sources_t2={len(r2.source_nodes)}"
    )
```

**Observed Output (Python, scratch-verified):**
```text
QueryEngine: calls=1 | sources=1
ChatEngine(condense_question): total_calls_2_turns=3 | history_len=4 | sources_t2=1
ChatEngine(context): total_calls_2_turns=2 | history_len=4 | sources_t2=1
ChatEngine(condense_plus_context): total_calls_2_turns=2 | history_len=4 | sources_t2=1
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the `BaseLLM` / `BaseEmbedding` fake pattern from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). Note that `llamaindex@0.12.1` provides `ContextChatEngine` (default for `index.asChatEngine()`) and `CondenseQuestionChatEngine`, but does **not** ship `CondensePlusContextChatEngine`.

```typescript
import {
  BaseEmbedding,
  BaseLLM,
  CondenseQuestionChatEngine,
  Document,
  Settings,
  VectorStoreIndex,
  type ChatResponse,
  type ChatResponseChunk,
  type CompletionResponse,
  type LLMChatParamsNonStreaming,
  type LLMChatParamsStreaming,
  type LLMCompletionParamsNonStreaming,
  type LLMCompletionParamsStreaming,
  type LLMMetadata,
} from "llamaindex";

class FakeLLM extends BaseLLM {
  calls = 0;
  get metadata(): LLMMetadata {
    return { model: "mock-llm", temperature: 0, topP: 1, contextWindow: 4096, tokenizer: undefined };
  }
  chat(params: LLMChatParamsStreaming): Promise<AsyncIterable<ChatResponseChunk>>;
  chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse>;
  async chat(_p: LLMChatParamsNonStreaming | LLMChatParamsStreaming): Promise<ChatResponse | AsyncIterable<ChatResponseChunk>> {
    this.calls += 1;
    return { message: { role: "assistant", content: `[llm #${this.calls}] answer` }, raw: {} };
  }
  complete(params: LLMCompletionParamsStreaming): Promise<AsyncIterable<CompletionResponse>>;
  complete(params: LLMCompletionParamsNonStreaming): Promise<CompletionResponse>;
  async complete(_p: LLMCompletionParamsNonStreaming | LLMCompletionParamsStreaming): Promise<CompletionResponse | AsyncIterable<CompletionResponse>> {
    this.calls += 1;
    return { text: `[llm #${this.calls}] answer`, raw: {} };
  }
}

class FakeEmbed extends BaseEmbedding {
  async getTextEmbedding(text: string): Promise<number[]> {
    const v = [0, 0, 0, 0, 0, 0, 0, 0];
    for (let i = 0; i < text.length; i++) v[i % 8] += text.charCodeAt(i) / 1000;
    return v;
  }
}

const llm = new FakeLLM();
Settings.llm = llm;
Settings.embedModel = new FakeEmbed();

const index = await VectorStoreIndex.fromDocuments([
  new Document({ text: "QueryEngine is stateless and answers single-turn questions." }),
  new Document({ text: "ChatEngine keeps conversation history across turns." }),
]);

// 1. Stateless QueryEngine
llm.calls = 0;
const qe = index.asQueryEngine({ similarityTopK: 1 });
const qRes = await qe.query({ query: "What is QueryEngine?" });
console.log(`QueryEngine: calls=${llm.calls} | sources=${qRes.sourceNodes?.length ?? 0} | text=${qRes.message.content}`);

// 2. ContextChatEngine (via asChatEngine)
llm.calls = 0;
const ceContext = index.asChatEngine({ similarityTopK: 1 });
await ceContext.chat({ message: "What is ChatEngine?" });
const c2 = await ceContext.chat({ message: "How does it differ?" });
console.log(`ContextChatEngine (2 turns): total_calls=${llm.calls} | sources_t2=${c2.sourceNodes?.length ?? 0} | text=${c2.message.content}`);

// 3. CondenseQuestionChatEngine
llm.calls = 0;
const ceCondense = new CondenseQuestionChatEngine({ queryEngine: qe, llm });
await ceCondense.chat({ message: "What is ChatEngine?" });
const c3 = await ceCondense.chat({ message: "How does it differ?" });
console.log(`CondenseQuestionChatEngine (2 turns): total_calls=${llm.calls} | sources_t2=${c3.sourceNodes?.length ?? 0} | text=${c3.message.content}`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
QueryEngine: calls=1 | sources=1 | text=[llm #1] answer
ContextChatEngine (2 turns): total_calls=2 | sources_t2=1 | text=[llm #2] answer
CondenseQuestionChatEngine (2 turns): total_calls=4 | sources_t2=1 | text=[llm #4] answer
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-core`) | TypeScript (`llamaindex@0.12.x`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Query Engine** | `index.as_query_engine(...)`, `.query("...")` | `index.asQueryEngine(...)`, `.query({ query: "..." })` | TS takes an object `{ query }`, Python takes a string or `QueryBundle` |
| **Chat Modes** | `condense_question`, `context`, `condense_plus_context`, `simple`, `best`, `openai`, `react` | `ContextChatEngine` (via `asChatEngine`), `CondenseQuestionChatEngine`, `SimpleChatEngine` | `condense_plus_context` is missing in archived `LlamaIndexTS` |
| **Memory Attachment** | `memory=ChatMemoryBuffer(...)` passed to `as_chat_engine` | `chatHistory` / `memory` passed to `ContextChatEngine` or `asChatEngine` | In-memory history is per-instance unless backed by a `ChatStore` |
| **Feature Parity** | Full (reference) | Partial (archived upstream) | Use Python FastAPI service if you need `condense_plus_context` or `best` mode |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `QueryEngine` and `ChatEngine` behind an application-level `AskPort` / `ChatPort` (`Protocol` in Python, `interface` in TS) that accepts `(session_id, message)` and returns `(answer, citations)`.
- **Caching & Queues:**
  - **Query Engine caching:** Safe to cache in **Redis** by `sha256(query + index_version)` because `QueryEngine` is stateless.
  - **Chat Engine caching:** Do **not** cache raw turns by message text alone—responses depend on `chat_history`. Instead, store session history in Redis (covered in [`06-memory.md`](./06-memory.md)) and cache only the underlying retrieval step if needed.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Sharing one `ChatEngine` instance across users | Both | User B sees User A's `chat_history` | Instantiate per-request with a session-scoped `ChatMemoryBuffer` (`thread_id`) |
| Using `QueryEngine` for multi-turn chat | Both | Follow-ups like *"What about its pricing?"* retrieve irrelevant chunks | Use `as_chat_engine(chat_mode="condense_plus_context")` (Python) or `CondenseQuestionChatEngine` (TS) |
| Using `condense_question` when latency is tight | Both | Extra LLM round-trip before retrieval on every follow-up | Switch to `context` mode (`1` LLM call/turn) if retrieval works well on raw turns |
| Expecting `condense_plus_context` in TS | TypeScript | Mode unavailable on `asChatEngine` | Use `CondenseQuestionChatEngine` + `ContextChatEngine`, or call Python FastAPI |

---

## 8. When to Use (and When NOT to Use)
- **Use `as_query_engine()` When:** Handling single-turn search, API endpoints, batch evaluation, or tool calls where history is irrelevant.
- **Use `as_chat_engine(chat_mode="context")` When:** You want low-latency multi-turn chat (`1` LLM call/turn) and user messages are already self-contained enough for vector retrieval.
- **Use `as_chat_engine(chat_mode="condense_plus_context")` (Python) / `CondenseQuestionChatEngine` (TS) When:** Users frequently ask ambiguous follow-ups (*"Compare it with v2"*), so retrieval needs a standalone rewritten query.
- **Avoid Both When:** You need multi-step tool routing, branching, or human-in-the-loop approvals—use `Workflow` or `AgentWorkflow` instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does a follow-up question like "How much does it cost?" fail in a `QueryEngine`?</summary>

- **Concise Answer:** `QueryEngine` is stateless and embeds the literal string `"How much does it cost?"` without knowing what `"it"` referred to in the previous turn, causing poor vector retrieval.
- **Go Deeper:** `condense_question` or `condense_plus_context` solves this by rewriting the follow-up into `"How much does LlamaParse cost?"` before embedding and retrieving.
- **Common Trap:** Stuffing chat history into `QueryEngine` via string concatenation—this pollutes the embedding vector with conversational filler.
</details>

<details>
<summary>2. [Intermediate] Compare `condense_question`, `context`, and `condense_plus_context` chat modes.</summary>

- **Concise Answer:** `condense_question` rewrites the query and delegates to a `QueryEngine` (loses raw chat history during final synthesis). `context` skips rewriting and retrieves on the raw message, then chats with history + chunks. `condense_plus_context` combines both: it rewrites the query for retrieval **and** includes chat history + retrieved chunks in the final chat call.
- **Go Deeper:** `context` uses `1` LLM call per turn; `condense_question` and `condense_plus_context` trade an extra condense LLM call for much higher retrieval recall on follow-ups.
- **Common Trap:** Assuming `condense_question` passes full chat history to the final answer synthesizer—it only passes the condensed standalone question.
</details>

<details>
<summary>3. [Advanced] How do you scale a stateful `ChatEngine` behind a stateless load-balanced API?</summary>

- **Concise Answer:** Never rely on in-memory `SimpleChatStore` or long-lived `ChatEngine` singletons. Persist `chat_history` in Redis keyed by `thread_id` (via `BaseChatStore`), and reconstruct the `ChatEngine` per request with that session's `ChatMemoryBuffer`.
- **Go Deeper:** Add a distributed lock or optimistic version check per `thread_id` if a client can send concurrent messages on the same thread.
- **Common Trap:** Storing `ChatEngine` objects in a Python dict or Node `Map`—sticky sessions break on autoscaling or pod restarts.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Querying & Chat Engines](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Response Synthesizers and Modes](./04-response-synthesizers-and-modes.md) | [Module Index](./README.md) | [Next: Memory](./06-memory.md)
