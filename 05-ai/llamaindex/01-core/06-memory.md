# Memory: Token-Bounded History, Session Stores, and Redis Backends (Dual-Language Framework Note)

> Managing multi-turn conversation state with `ChatMemoryBuffer` and `Memory`, keying sessions by `thread_id`, and backing history with Redis behind a clean store interface.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md), [`05-query-engines-vs-chat-engines.md`](./05-query-engines-vs-chat-engines.md) |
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
- **What It Is:** LlamaIndex memory separates **what is stored** (`BaseChatStore` keyed by `thread_id` / `chat_store_key`) from **what fits in the prompt** (`ChatMemoryBuffer` / `Memory` enforcing a `token_limit`).
- **Why It Exists:** Long conversations quickly exceed LLM context windows and inflate token costs. `ChatMemoryBuffer` keeps the full audit log in the store while `get()` / `getMessages()` returns only the newest turns that fit within `token_limit` (preserving system/user-assistant turn boundaries).
- **Modern `Memory` vs `ChatMemoryBuffer`:**
  - `ChatMemoryBuffer` is the classic token-bounded sliding window over a `BaseChatStore` (`SimpleChatStore`, `RedisChatStore`, etc.).
  - `Memory` (`Memory.from_defaults` in Python, `createMemory` in TS) adds composable long-term **memory blocks** (`StaticMemoryBlock`, `FactExtractionMemoryBlock`, `VectorMemoryBlock`) alongside the short-term token buffer.
- **Setup Reference:** Fake LLM/embedder and `Settings` live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as API Handler (thread_id)
    participant Mem as ChatMemoryBuffer / Memory
    participant Store as SessionStore Port (Simple / Redis)
    App->>Mem: put(ChatMessage)
    Mem->>Store: append(thread_id, message)
    App->>Mem: get() / getMessages()
    Store-->>Mem: Full message list for thread_id
    Mem-->>App: Token-bounded slice (<= token_limit)
```

---

## 3. Python Implementation
> **Setup:** Uses `SimpleChatStore`, `ChatMemoryBuffer`, and `Memory` from `llama_index.core`. No external LLM call is required for token-bounded buffering.

```python
from typing import Protocol
from llama_index.core.llms import ChatMessage, MessageRole
from llama_index.core.memory import ChatMemoryBuffer, Memory
from llama_index.core.storage.chat_store import SimpleChatStore

# 1. Token-bounded ChatMemoryBuffer backed by SimpleChatStore keyed by thread_id
store = SimpleChatStore()
buf = ChatMemoryBuffer.from_defaults(
    token_limit=40,
    chat_store=store,
    chat_store_key="thread-42",
)

for i in range(5):
    buf.put(ChatMessage(role=MessageRole.USER, content=f"User message number {i} with some extra words"))
    buf.put(ChatMessage(role=MessageRole.ASSISTANT, content=f"Assistant reply number {i} with details"))

bounded = buf.get()
all_stored = store.get_messages("thread-42")
print(f"ChatMemoryBuffer: total_stored={len(all_stored)} | token_bounded_returned={len(bounded)}")
print("Last bounded:", [f"{m.role.value}:{m.content[:18]}" for m in bounded])

# 2. Composable Memory API (0.12+/0.14+)
mem = Memory.from_defaults(session_id="thread-99", token_limit=40)
mem.put(ChatMessage(role=MessageRole.USER, content="Hello, my name is Alice and I use Python."))
mem.put(ChatMessage(role=MessageRole.ASSISTANT, content="Hi Alice! Noted."))
print("Memory.get():", len(mem.get()), "messages")


# 3. Clean Port for swapping SimpleChatStore -> Redis in production
class SessionStorePort(Protocol):
    def get_messages(self, thread_id: str) -> list[ChatMessage]: ...
    def append_message(self, thread_id: str, msg: ChatMessage) -> None: ...
```

**Observed Output (Python, scratch-verified):**
```text
ChatMemoryBuffer: total_stored=10 | token_bounded_returned=4
Last bounded: ['user:User message numbe', 'assistant:Assistant reply nu', 'user:User message numbe', 'assistant:Assistant reply nu']
Memory.get(): 2 messages
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the `BaseLLM` fake pattern from [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md). **Important:** `ChatMemoryBuffer` in `llamaindex@0.12.1` reads `Settings.llm` in its constructor to determine `contextWindow`/tokenizer, so `Settings.llm` must be initialized first.

```typescript
import {
  BaseLLM,
  ChatMemoryBuffer,
  Settings,
  SimpleChatStore,
  createMemory,
  type ChatMessage,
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
  get metadata(): LLMMetadata {
    return { model: "mock-llm", temperature: 0, topP: 1, contextWindow: 4096, tokenizer: undefined };
  }
  chat(params: LLMChatParamsStreaming): Promise<AsyncIterable<ChatResponseChunk>>;
  chat(params: LLMChatParamsNonStreaming): Promise<ChatResponse>;
  async chat(_p: LLMChatParamsNonStreaming | LLMChatParamsStreaming): Promise<ChatResponse | AsyncIterable<ChatResponseChunk>> {
    return { message: { role: "assistant", content: "ok" }, raw: {} };
  }
  complete(params: LLMCompletionParamsStreaming): Promise<AsyncIterable<CompletionResponse>>;
  complete(params: LLMCompletionParamsNonStreaming): Promise<CompletionResponse>;
  async complete(_p: LLMCompletionParamsNonStreaming | LLMCompletionParamsStreaming): Promise<CompletionResponse | AsyncIterable<CompletionResponse>> {
    return { text: "ok", raw: {} };
  }
}

Settings.llm = new FakeLLM();

// 1. ChatMemoryBuffer with tokenLimit + SimpleChatStore keyed by threadId
const chatStore = new SimpleChatStore();
const buffer = new ChatMemoryBuffer({
  tokenLimit: 40,
  chatStore,
  chatStoreKey: "thread-42",
});

for (let i = 0; i < 5; i++) {
  await buffer.put({ role: "user", content: `User message number ${i} with some extra words` });
  await buffer.put({ role: "assistant", content: `Assistant reply number ${i} with details` });
}

const bounded: ChatMessage[] = await buffer.getMessages();
const allStored = chatStore.getMessages("thread-42");
console.log(`ChatMemoryBuffer: total_stored=${allStored.length} | token_bounded_returned=${bounded.length}`);

// 2. Composable Memory API (createMemory)
const memory = createMemory({ tokenLimit: 40 });
await memory.add({ role: "user", content: "Hello, my name is Alice and I use TypeScript." });
await memory.add({ role: "assistant", content: "Hi Alice! Noted." });
const msgs = await memory.get();
console.log(`Memory.get(): ${msgs.length} messages`);

// 3. Clean interface for Redis-backed session storage
export interface SessionStorePort {
  getMessages(threadId: string): Promise<ChatMessage[]>;
  appendMessage(threadId: string, message: ChatMessage): Promise<void>;
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
ChatMemoryBuffer: total_stored=10 | token_bounded_returned=4
Memory.get(): 2 messages
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-core`) | TypeScript (`llamaindex@0.12.x`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`ChatMemoryBuffer` Read** | `buf.get()` (sync) / `await buf.aget()` | `await buffer.getMessages()` (async) | Calling `buffer.get()` in TS throws `TypeError: buffer.get is not a function` |
| **Constructor Dependency** | `ChatMemoryBuffer.from_defaults(...)` works without `Settings.llm` | `new ChatMemoryBuffer(...)` reads `Settings.llm` immediately | In TS, throws `Cannot find LLM` if `Settings.llm` is unset |
| **Composable `Memory`** | `Memory.from_defaults(session_id=..., token_limit=...)` | `createMemory({ tokenLimit })` (`add`, `get`, `snapshot`) | Both support memory blocks (`Static`, `FactExtraction`, `Vector`) |
| **Feature Parity** | Full (reference, incl. `llama-index-storage-chat-store-redis`) | Partial (archived upstream; Redis store via custom `BaseChatStore` / `SessionStorePort`) | Implement `SessionStorePort` over `ioredis` / `redis` in TS |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep session persistence behind `SessionStorePort` (`Protocol` in Python, `interface` in TS) or LlamaIndex's `BaseChatStore` (`RedisChatStore` in Python via `llama-index-storage-chat-store-redis`, custom `BaseChatStore` adapter over `ioredis` in TS).
- **Redis Backend & TTLs:**
  - Store each `thread_id` as a Redis list (`RPUSH chat:{thread_id} <json>`, `LRANGE 0 -1`) or JSON blob with a sliding `EXPIRE` TTL (e.g., `7–30 days`) so inactive threads expire automatically.
  - Offload expensive `FactExtractionMemoryBlock` / summary-memory updates to a **Redis-backed queue** after the user receives their response, keeping turn latency low.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Constructing `ChatMemoryBuffer` before `Settings.llm` | TypeScript | Runtime error: `Cannot find LLM, please set Settings.llm` | Initialize `Settings.llm` at startup before creating memory buffers |
| Calling `buffer.get()` on `ChatMemoryBuffer` | TypeScript | `TypeError: buffer.get is not a function` | Use `await buffer.getMessages()` on `ChatMemoryBuffer`; `get()` is on `Memory` |
| Using `SimpleChatStore` in multi-worker production | Both | Conversation disappears when requests hit another worker/pod | Back `ChatMemoryBuffer` with Redis (`RedisChatStore` / `SessionStorePort`) keyed by `thread_id` |
| Setting `token_limit` equal to full `context_window` | Both | Prompt overflow once retrieved RAG chunks + system prompt are added | Cap `token_limit` to `20–30%` of `context_window` (leaving room for RAG nodes + output tokens) |

---

## 8. When to Use (and When NOT to Use)
- **Use `ChatMemoryBuffer` When:** You need predictable, zero-extra-LLM-call sliding-window history bounded by tokens.
- **Use `Memory` (`Memory.from_defaults` / `createMemory`) When:** You want long-term fact extraction or vector-recalled past turns across long sessions.
- **Avoid Both When:** Building a stateless single-turn search API (`QueryEngine`), or when an external workflow state machine (e.g., `Workflow` context) already owns structured state.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does `ChatMemoryBuffer` prevent context-window overflow without losing audit history?</summary>

- **Concise Answer:** It separates storage from retrieval: `put()` appends every message to the underlying `BaseChatStore` (e.g., `SimpleChatStore` or `RedisChatStore`), while `get()` / `getMessages()` slices from the newest messages backward until `token_limit` is reached.
- **Go Deeper:** The full conversation remains persisted in the store for analytics, compliance, or debugging.
- **Common Trap:** Confusing `token_limit` with message count—a single huge pasted document in a user turn can exhaust `token_limit` and evict all prior turns.
</details>

<details>
<summary>2. [Intermediate] Why shouldn't `token_limit` be set to the model's full `context_window`?</summary>

- **Concise Answer:** Chat history shares the context window with the system prompt, retrieved RAG `NodeWithScore` chunks, tool schemas, and `max_tokens` for the completion. Reserving the full window for history guarantees `ContextWindowExceeded` errors during RAG.
- **Go Deeper:** A common rule of thumb is `token_limit <= 0.25 * context_window` when `top_k >= 5`.
- **Common Trap:** Forgetting that tool definitions and JSON schemas also consume input tokens.
</details>

<details>
<summary>3. [Advanced] How do you design a Redis-backed `ChatStore` for horizontal scaling across Python and TypeScript?</summary>

- **Concise Answer:** Key Redis records by `chat:{tenant_id}:{thread_id}`, store serialized `ChatMessage` JSON entries in a Redis List (`RPUSH`/`LRANGE`), attach a sliding `EXPIRE` TTL, and wrap access behind `BaseChatStore` / `SessionStorePort`.
- **Go Deeper:** For `ChatSummaryMemoryBuffer` or `FactExtractionMemoryBlock`, enqueue summarization/extraction jobs onto a Redis queue (ARQ/BullMQ) asynchronously after returning the chat response so turn latency stays unaffected.
- **Common Trap:** Reading the full Redis list, appending in app memory, and overwriting the key (`SET`)—concurrent requests on the same `thread_id` will drop messages due to lost updates.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Docs — Memory](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Query Engines vs Chat Engines](./05-query-engines-vs-chat-engines.md) | [Module Index](./README.md) | [Next: Callbacks and Instrumentation](./07-callbacks-and-instrumentation.md)
