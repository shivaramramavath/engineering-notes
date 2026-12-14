# Chat History Stores (Dual-Language Framework Note)

> Swappable `ChatHistoryStore` boundaries (`Protocol` in Python, `interface` in TypeScript) for persisting conversation turns in memory, Redis, or SQL—replacing deprecated `ConversationBufferMemory` (`langchain-classic`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (In-memory verified offline; Redis/SQL adapters unverified: require external Redis/DB service) |
| **Python Baseline** | `langchain-core 1.9.4`, `langchain 1.6.0`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/core ^1.5.4`, `langchain ^1.6.11`, Node `v24.11.1` |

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
- **What It Is:** A persistence port (`ChatHistoryStore`) that loads, appends, and clears ordered `BaseMessage` sequences (`HumanMessage`, `AIMessage`, `ToolMessage`) keyed by `session_id` / `thread_id`.
- **Why It Exists:** LLMs are stateless. Every multi-turn request must rehydrate prior messages—either via a LangGraph checkpointer (`InMemorySaver` / Postgres / Redis) for agents, or via a lightweight `ChatHistoryStore` for plain chat pipelines.
- **Legacy Deprecation Warning (`langchain-classic`):**
  - `ConversationBufferMemory` (and `ConversationBufferWindowMemory`) is **deprecated** in LangChain v1.x and moved to `langchain-classic` in Python (`@langchain/classic` / legacy `langchain/memory` in JS). Do **not** use it in new code.
  - Even `InMemoryChatMessageHistory` in Python emits a `LangChainDeprecationWarning` as of LangChain `1.6.4` (scheduled for removal in `2.0.0`), steering agentic workloads toward LangGraph checkpointers (`InMemorySaver` / `MemorySaver` / Postgres) and custom store interfaces.
- **Setup Reference:** Provider interfaces, fake models, and `.env` (`MODEL_NAME`) live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Chat Service / API
    participant Port as ChatHistoryStore (Protocol / interface)
    participant Mem as InMemory / Redis / SQL Adapter
    participant LLM as BaseChatModel (Fake or MODEL_NAME)

    App->>Port: get_history(session_id) / getHistory(sessionId)
    Port->>Mem: Load ordered messages
    Mem-->>App: BaseMessage[]
    App->>App: Append HumanMessage
    App->>LLM: invoke(messages)
    LLM-->>App: AIMessage
    App->>Mem: Persist HumanMessage + AIMessage
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### 3a. In-Memory `ChatHistoryStore` (Verified Offline)

```python
from __future__ import annotations

from typing import Protocol
from langchain_core.chat_history import BaseChatMessageHistory, InMemoryChatMessageHistory
from langchain_core.language_models.fake_chat_models import FakeListChatModel


class ChatHistoryStore(Protocol):
    def get_history(self, session_id: str) -> BaseChatMessageHistory: ...
    def clear(self, session_id: str) -> None: ...


class InMemoryHistoryStore:
    def __init__(self) -> None:
        self._sessions: dict[str, InMemoryChatMessageHistory] = {}

    def get_history(self, session_id: str) -> BaseChatMessageHistory:
        if session_id not in self._sessions:
            self._sessions[session_id] = InMemoryChatMessageHistory()
        return self._sessions[session_id]

    def clear(self, session_id: str) -> None:
        if session_id in self._sessions:
            self._sessions[session_id].clear()


store: ChatHistoryStore = InMemoryHistoryStore()
model = FakeListChatModel(responses=["Hi Alice!", "Your name is Alice."])

h = store.get_history("sess-101")
h.add_user_message("Hello, I am Alice.")
h.add_ai_message(model.invoke(h.messages))

h.add_user_message("What is my name?")
h.add_ai_message(model.invoke(h.messages))

print("Turn count:", len(store.get_history("sess-101").messages))
print("Last reply:", store.get_history("sess-101").messages[-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
LangChainDeprecationWarning: The class `InMemoryChatMessageHistory` was deprecated in LangChain 1.6.4 and will be removed in 2.0.0 See the short-term memory documentation for recommended alternatives: https://docs.langchain.com/oss/python/langchain/short-term-memory
[00] Turn count: 4
[00] Last reply: Your name is Alice.
```

### 3b. Redis & SQL Adapters Behind the Same `ChatHistoryStore` Interface
> **Status:** `unverified (needs external Redis / PostgreSQL service)`.

```python
from langchain_core.messages import BaseMessage, messages_from_dict, message_to_dict
import json


class RedisHistoryAdapter:
    """Drop-in ChatHistoryStore adapter backed by redis-py."""

    def __init__(self, redis_client, ttl_seconds: int = 86_400) -> None:
        self._redis = redis_client
        self._ttl = ttl_seconds

    def append_messages(self, session_id: str, messages: list[BaseMessage]) -> None:
        key = f"chat:history:{session_id}"
        payload = [json.dumps(message_to_dict(m)) for m in messages]
        self._redis.rpush(key, *payload)
        self._redis.expire(key, self._ttl)

    def load_messages(self, session_id: str) -> list[BaseMessage]:
        raw = self._redis.lrange(f"chat:history:{session_id}", 0, -1)
        return messages_from_dict([json.loads(item) for item in raw])
```

For SQL (PostgreSQL / SQLite), store `(session_id, seq_num, role, payload_jsonb, created_at)` with a composite index on `(session_id, seq_num)` so pagination (`ORDER BY seq_num DESC LIMIT N`) stays `O(log N)` instead of deserializing an entire JSON blob on every turn.

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### 4a. In-Memory `ChatHistoryStore` (Verified Offline)

```typescript
import {
  InMemoryChatMessageHistory,
  BaseListChatMessageHistory,
} from "@langchain/core/chat_history";
import { FakeListChatModel } from "@langchain/core/utils/testing";

interface ChatHistoryStore {
  getHistory(sessionId: string): Promise<BaseListChatMessageHistory>;
  clear(sessionId: string): Promise<void>;
}

class InMemoryHistoryStore implements ChatHistoryStore {
  private sessions = new Map<string, InMemoryChatMessageHistory>();

  async getHistory(sessionId: string): Promise<BaseListChatMessageHistory> {
    let history = this.sessions.get(sessionId);
    if (!history) {
      history = new InMemoryChatMessageHistory();
      this.sessions.set(sessionId, history);
    }
    return history;
  }

  async clear(sessionId: string): Promise<void> {
    const history = this.sessions.get(sessionId);
    if (history) {
      await history.clear();
    }
  }
}

const store: ChatHistoryStore = new InMemoryHistoryStore();
const model = new FakeListChatModel({
  responses: ["Hi Alice!", "Your name is Alice."],
});

const history = await store.getHistory("sess-101");
await history.addUserMessage("Hello, I am Alice.");
await history.addMessage(await model.invoke(await history.getMessages()));

await history.addUserMessage("What is my name?");
await history.addMessage(await model.invoke(await history.getMessages()));

const msgs = await history.getMessages();
console.log("Turn count:", msgs.length);
console.log("Last reply:", msgs[msgs.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
[00] Turn count: 4
[00] Last reply: Your name is Alice.
```

### 4b. Redis & SQL Adapters Behind `ChatHistoryStore`
> **Status:** `unverified (needs external Redis / PostgreSQL service)`.

```typescript
import {
  BaseMessage,
  mapChatMessagesToStoredMessages,
  mapStoredMessagesToChatMessages,
} from "@langchain/core/messages";

// Using ioredis (or node-redis) behind the same ChatHistoryStore boundary
export class RedisHistoryRepository {
  constructor(
    private readonly redis: {
      rpush(key: string, ...vals: string[]): Promise<number>;
      lrange(key: string, start: number, stop: number): Promise<string[]>;
      expire(key: string, seconds: number): Promise<number>;
    },
    private readonly ttlSeconds = 86_400
  ) {}

  async append(sessionId: string, messages: BaseMessage[]): Promise<void> {
    const key = `chat:history:${sessionId}`;
    const serialized = mapChatMessagesToStoredMessages(messages).map((m) =>
      JSON.stringify(m)
    );
    await this.redis.rpush(key, ...serialized);
    await this.redis.expire(key, this.ttlSeconds);
  }

  async load(sessionId: string): Promise<BaseMessage[]> {
    const raw = await this.redis.lrange(`chat:history:${sessionId}`, 0, -1);
    return mapStoredMessagesToChatMessages(raw.map((s) => JSON.parse(s)));
  }
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Core History Class** | `BaseChatMessageHistory` / `InMemoryChatMessageHistory` | `BaseListChatMessageHistory` / `InMemoryChatMessageHistory` | Python `1.6.4+` emits deprecation warning on `InMemoryChatMessageHistory` in favor of LangGraph `InMemorySaver` |
| **Serialization** | `message_to_dict` / `messages_from_dict` | `mapChatMessagesToStoredMessages` / `mapStoredMessagesToChatMessages` | Always serialize via core helpers; never `pickle` Python message objects |
| **Async Model** | Sync `get_history()` + `aget_messages()` / `aadd_messages()` | Async-first (`Promise<BaseMessage[]>`) | Always `await` `getMessages()` and `addMessage()` in TypeScript |
| **Legacy Package** | `ConversationBufferMemory` moved to `langchain-classic` | Deprecated in legacy `langchain/memory` (`@langchain/classic`) | Never import legacy memory wrappers in v1.x apps |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `ChatHistoryStore` (`Protocol` in Python, `interface` in TypeScript) as the only dependency of your API route or service layer. Swap `InMemoryHistoryStore` (unit tests) → `RedisHistoryAdapter` (hot active sessions) → `PostgresHistoryAdapter` (durable audit archive) with zero changes to prompt or model logic.
- **Caching & Queues:**
  - Use **Redis** (`RPUSH` + `EXPIRE`) as a hot write-through cache for the last `N` turns, and offload durable archival / embedding / analytics writes to a **Redis-backed queue** (BullMQ in Node.js, Celery/RQ/ARQ in Python) so the user-facing response path never blocks on cold SQL writes.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Using `ConversationBufferMemory` | Both | ImportError or deprecation warnings in v1.x (`langchain-classic`) | Use `ChatHistoryStore` + `BaseMessage[]` or LangGraph checkpointers (`InMemorySaver` / `MemorySaver`) |
| `pickle` serialization in Redis | Python | Deserialization breaks across `langchain-core` upgrades; RCE risk | Use `message_to_dict` / `messages_from_dict` with JSON |
| Unbounded `LRANGE 0 -1` | Both | Token limit overflow & high latency on long sessions | Combine with `trim_messages` / `SummarizationMiddleware` or store bounded window |
| Sharing one `InMemoryHistoryStore` across workers | Both | Multi-process Gunicorn/PM2 workers lose history between requests | Use Redis or Postgres in any multi-worker deployment |

---

## 8. When to Use (and When NOT to Use)
- **Use `ChatHistoryStore` When:** Building a stateless-model chat API or linear `Runnable` pipeline where you control the exact persistence schema (Redis/SQL) without needing full agent graph state.
- **Use LangGraph Checkpointers Instead When:** Building multi-step tool-calling agents (`create_agent` / `createAgent`) that need `thread_id` state snapshots, human-in-the-loop `interrupt`s, or `SummarizationMiddleware`.
- **Avoid Memory Altogether When:** Single-turn extraction, classification, or batch jobs where prior turns add noise and cost.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why was ConversationBufferMemory deprecated in LangChain v1.x?</summary>

- **Concise Answer:** `ConversationBufferMemory` coupled prompt formatting, string/message coercion, and in-memory state into a rigid legacy `Chain` abstraction (`LLMChain`). In LangChain v1.x it was moved to `langchain-classic`.
- **Go Deeper:** Modern LangChain separates **state persistence** (LangGraph checkpointers or `ChatHistoryStore` interfaces) from **message formatting** (`ChatPromptTemplate` / `MessagesPlaceholder`) and **context bounding** (`SummarizationMiddleware` / `trim_messages`).
- **Common Trap:** Mixing `ConversationBufferMemory` with `create_agent` or LCEL `Runnable`s—it causes schema mismatches and breaks streaming/checkpointer state.
</details>

<details>
<summary>2. [Intermediate] How would you design a hot/cold chat history architecture using Redis and PostgreSQL?</summary>

- **Concise Answer:** Keep the last `K` turns in Redis (`LIST` with TTL) for sub-millisecond reads, and asynchronously flush turns to PostgreSQL via a queue for durable audit history.
- **Go Deeper:** On cache miss (TTL expired), hydrate Redis from PostgreSQL (`SELECT ... ORDER BY seq_num DESC LIMIT K`) and reset the TTL.
- **Common Trap:** Storing the entire conversation as one giant JSON column in Postgres and rewriting it on every turn—this causes write amplification and lock contention.
</details>

<details>
<summary>3. [Advanced] Why shouldn't you use Python `pickle` to cache `AIMessage` objects in Redis?</summary>

- **Concise Answer:** `pickle` ties cached bytes to exact Python class/module paths (breaking during `langchain-core` upgrades) and introduces arbitrary code execution risks if Redis is compromised.
- **Go Deeper:** Use `message_to_dict` / `messages_from_dict` (JSON) so Python and TypeScript services can even read/write the same Redis history keys interchangeably.
- **Common Trap:** Forgetting that `AIMessage.content` can be a list of multimodal `content_blocks` rather than a plain string.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Migration & Short-Term Memory](https://docs.langchain.com/)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 Summarisation Memory](./01-summarisation-memory.md)
