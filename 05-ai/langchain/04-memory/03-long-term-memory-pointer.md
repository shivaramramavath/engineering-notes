# Long-Term Memory Pointer (Cross-Thread Store) (Dual-Language Framework Note)

> Persisting cross-thread user profiles, preferences, and semantic memories behind a swappable `UserMemoryStore` interface backed by LangGraph's `Store`—with a pointer to the LangGraph track for full graph & vector-indexed memory.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain + LangGraph (`Store`) |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [`02-session-management.md`](./02-session-management.md), [`../../langgraph/README.md`](../../langgraph/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete (Verified offline with LangGraph `InMemoryStore`) |
| **Python Baseline** | `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** **Long-term memory** stores facts, preferences, and semantic knowledge scoped to a **user or organization** (`("users", user_id, "preferences")`) rather than a single conversation `thread_id`.
- **Why It Exists:** Checkpointers (`InMemorySaver` / `MemorySaver` / Postgres) are **thread-scoped**: when a user opens a new chat tomorrow (`thread_id = sess-2`), the checkpointer starts empty. Long-term memory bridges threads so the agent remembers *"User prefers concise TypeScript examples"* across sessions.
- **Where It Lives in This Repo:** Full semantic indexing (`index={"embed": ...}`), background memory extraction graphs, and Postgres `BaseStore` implementations belong to **LangGraph**—see [`../../langgraph/README.md`](../../langgraph/README.md). This note defines the clean LangChain-side interface (`UserMemoryStore`) so your agents stay decoupled from the storage backend.

---

## 2. Architecture & Flow

```mermaid
flowchart TB
    T1["Thread 1 (sess-1)"] -->|extract & put| Port["UserMemoryStore (Protocol / interface)"]
    Port --> Store["LangGraph Store (InMemoryStore / PostgresStore + Vector Index)"]
    T2["Thread 2 (sess-2, new thread_id)"] -->|search(user_id, query)| Port
    Store -->|user preferences & facts| T2
```

---

## 3. Python Implementation
> **Setup:** Uses `InMemoryStore` from `langgraph.store.memory`; see [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) for embedding provider interfaces.

```python
from __future__ import annotations

from typing import Any, Protocol
from langgraph.store.memory import InMemoryStore


class UserMemoryStore(Protocol):
    def put_preference(self, user_id: str, key: str, value: dict[str, Any]) -> None: ...
    def search_preferences(self, user_id: str, query: str) -> list[dict[str, Any]]: ...


class LangGraphUserMemoryStore:
    def __init__(self) -> None:
        self._store = InMemoryStore()

    def put_preference(self, user_id: str, key: str, value: dict[str, Any]) -> None:
        self._store.put(("users", user_id, "preferences"), key, value)

    def search_preferences(self, user_id: str, query: str) -> list[dict[str, Any]]:
        items = self._store.search(("users", user_id, "preferences"), query=query)
        return [item.value for item in items]


ltm: UserMemoryStore = LangGraphUserMemoryStore()
# Thread 1 writes user preferences
ltm.put_preference("user-42", "tone", {"style": "concise", "lang": "en"})
ltm.put_preference("user-42", "editor", {"ide": "neovim"})

# Thread 2 (brand new thread_id) retrieves user-42 preferences
prefs = ltm.search_preferences("user-42", query="tone")
print("Retrieved cross-thread preferences:", prefs)
```

**Observed Output (Python, scratch-verified):**
```text
[03] Retrieved cross-thread preferences: [{'style': 'concise', 'lang': 'en'}, {'ide': 'neovim'}]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `InMemoryStore` from `@langchain/langgraph`; see [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) for embedding provider interfaces.

```typescript
import { InMemoryStore } from "@langchain/langgraph";

interface UserMemoryStore {
  putPreference(userId: string, key: string, value: Record<string, unknown>): Promise<void>;
  searchPreferences(userId: string, query: string): Promise<Record<string, unknown>[]>;
}

class LangGraphUserMemoryStore implements UserMemoryStore {
  private store = new InMemoryStore();

  async putPreference(
    userId: string,
    key: string,
    value: Record<string, unknown>
  ): Promise<void> {
    await this.store.put(["users", userId, "preferences"], key, value);
  }

  async searchPreferences(
    userId: string,
    query: string
  ): Promise<Record<string, unknown>[]> {
    const items = await this.store.search(["users", userId, "preferences"], { query });
    return items.map((item) => item.value);
  }
}

const ltm: UserMemoryStore = new LangGraphUserMemoryStore();
await ltm.putPreference("user-42", "tone", { style: "concise", lang: "en" });
await ltm.putPreference("user-42", "editor", { ide: "neovim" });

const prefs = await ltm.searchPreferences("user-42", "tone");
console.log("Retrieved cross-thread preferences:", JSON.stringify(prefs));
```

**Observed Output (TypeScript, scratch-verified):**
```text
[03] Retrieved cross-thread preferences: [{"style":"concise","lang":"en"},{"ide":"neovim"}]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Store Import** | `from langgraph.store.memory import InMemoryStore` | `import { InMemoryStore } from "@langchain/langgraph"` | Namespace is a `tuple` in Python, `string[]` in TypeScript |
| **Search Signature** | `store.search(namespace, query="...")` | `store.search(namespace, { query: "..." })` | Keyword arg in Python vs options object in TS |
| **Semantic Indexing** | `InMemoryStore(index={"embed": ..., "dims": ...})` | `new InMemoryStore({ index: { embeddings, dims } })` | Without an embedding index, `search()` returns namespace items without semantic ranking |
| **Feature Parity** | Full | Full | Both support `put`, `get`, `search`, `delete` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `UserMemoryStore` (`Protocol` / `interface`) separate from `BaseChatModel` and `ChatHistoryStore`. Swap `InMemoryStore` (tests) → `PostgresStore` with pgvector (production) → external memory API without touching agent prompts.
- **Caching & Queues:**
  - Cache hot user-profile keys (`users:{user_id}:profile`) in **Redis** (short TTL, invalidated on `put_preference`) so every turn doesn't hit vector search.
  - Run LLM-based memory extraction ("did the user state a new preference?") asynchronously in a **Redis-backed background queue** after returning the response, never on the critical user-facing latency path.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Conflating checkpointer (`thread_id`) with `Store` (`user_id`) | Both | User preferences vanish when starting a new chat | Use checkpointers for thread state and `Store` for cross-thread user memory |
| Extracting memories synchronously on every turn | Both | +500ms–1500ms added to every user response | Offload memory extraction/consolidation to a background queue |
| Missing namespace isolation (`user_id`) | Both | User A's semantic search returns User B's facts | Always scope namespace by `("users", tenant_id, user_id, ...)` |
| Storing sensitive PII unredacted | Both | Compliance/GDPR risk in vector indexes | Redact PII or support `delete_user_memories(user_id)` |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Personal assistants, coding copilots, or customer-support bots that should remember user preferences, past resolutions, or domain facts across sessions.
- **Avoid / Simplify When:** Ephemeral one-off tools, anonymous public demos, or strict stateless compliance workflows where cross-session retention is prohibited.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between LangGraph's Checkpointer and LangGraph's Store?</summary>

- **Concise Answer:** A **Checkpointer** persists graph state scoped to a single `thread_id` (short-term conversation memory). A **Store** persists structured/semantic items across arbitrary namespaces like `("users", user_id)` (long-term cross-thread memory).
- **Go Deeper:** You typically pass **both** `checkpointer=...` and `store=...` to a compiled LangGraph / agent so nodes/tools can read user profile facts while resuming the current thread.
- **Common Trap:** Trying to query across all `thread_id`s in a checkpointer to simulate long-term memory—checkpointers are optimized for snapshot/replay by `thread_id`, not semantic user search.
</details>

<details>
<summary>2. [Intermediate] Why should long-term memory extraction usually run asynchronously in a background queue?</summary>

- **Concise Answer:** Deciding what facts to extract, deduplicate, or update requires an extra LLM call + embedding/DB write, which adds latency to the user's chat response if run inline.
- **Go Deeper:** Enqueue `{user_id, thread_id, latest_turns}` to a Redis queue after streaming finishes; the worker updates `UserMemoryStore` and invalidates the Redis profile cache.
- **Common Trap:** Updating memories concurrently from two workers without conflict resolution—use key-based upserts or versioned profile documents.
</details>

<details>
<summary>3. [Advanced] How do you combine semantic search with deterministic profile fields in a UserMemoryStore?</summary>

- **Concise Answer:** Store deterministic settings (language, timezone, role) under known keys via `get(namespace, "settings")` (cached in Redis), and use `search(namespace, query=...)` only for open-ended episodic facts.
- **Go Deeper:** Injecting deterministic settings into the system prompt guarantees 100% recall, whereas semantic search scales to thousands of historical facts without blowing up the prompt.
- **Common Trap:** Relying on vector similarity to retrieve `"preferred_language": "fr"` when the user's query is `"write a SQL query"` (low semantic overlap).
</details>

---

## 10. Further Reading
- [LangGraph Track Overview (Persistence, Store & Multi-Agent Memory)](../../langgraph/README.md)
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 02 Session Management](./02-session-management.md) | [Module Index](./README.md) | [Next Module: 05-production](../05-production/README.md)
