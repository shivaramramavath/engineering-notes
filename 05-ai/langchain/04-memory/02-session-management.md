# Session Management, Isolation & Concurrency (Dual-Language Framework Note)

> Isolating multi-tenant conversations with `thread_id` / `session_id`, bounding Redis storage with TTLs, and preventing race conditions with distributed per-thread locks.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain + LangGraph Checkpointers |
| **Level** | Intermediate / Production |
| **Prerequisites** | [`00-chat-history-stores.md`](./00-chat-history-stores.md), [`01-summarisation-memory.md`](./01-summarisation-memory.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`thread_id` isolation verified offline; Redis TTL & lock snippets unverified: require external Redis) |
| **Python Baseline** | `langchain 1.6.0`, `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** Session management binds every incoming request to an authenticated `(tenant_id, user_id, thread_id)` key, enforces sliding or absolute **TTL** (Time-To-Live) in Redis, and serializes concurrent turns on the same `thread_id` using a **distributed lock**.
- **Why It Exists:**
  1. **Cross-Tenant Leakage Prevention:** A predictable or client-trusted `thread_id` like `"default"` or `"123"` lets User B read or overwrite User A's conversation checkpoint.
  2. **Memory Exhaustion:** Unbounded session keys in Redis eventually trigger OOM eviction.
  3. **Race Conditions:** Double-clicks or parallel webhooks on the same `thread_id` cause two workers to read the same checkpoint, run two LLM calls, and overwrite each other's state.
- **Cross-Reference:** For deep Node.js/Redis patterns (`ioredis` service wrapper, key builders, Lua scripts), see [`../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md`](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md) and [`../../../03-backend/nodejs/24-cheatsheets/08-redis-with-ioredis.md`](../../../03-backend/nodejs/24-cheatsheets/08-redis-with-ioredis.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Client (JWT + session_id)
    participant API as API Gateway (derives tenant:user:session)
    participant Lock as SessionLock (Redis SET NX PX)
    participant Agent as create_agent + Checkpointer
    participant Redis as Redis State / TTL

    Client->>API: POST /chat (session_id)
    API->>API: Build server-scoped thread_id = tenant:user:session
    API->>Lock: acquire(thread_id, ttl=30s)
    alt Lock held by another request
        Lock-->>Client: 409 Conflict / Retry-After
    else Lock acquired
        API->>Agent: invoke(input, configurable={thread_id})
        Agent->>Redis: Load + Save checkpoint, EXPIRE ttl
        Agent-->>API: AIMessage
        API->>Lock: release(thread_id, owner_token)
        API-->>Client: 200 OK
    end
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### 3a. `thread_id` Isolation with `InMemorySaver` (Verified Offline)

```python
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

model = FakeListChatModel(
    responses=["Hello User A!", "Hello User B!", "Still with User A."]
)
agent = create_agent(model=model, tools=[], checkpointer=InMemorySaver())

# Always derive thread_id server-side from authenticated tenant + user + session
cfg_a = {"configurable": {"thread_id": "tenant1:userA:sess1"}}
cfg_b = {"configurable": {"thread_id": "tenant1:userB:sess1"}}

agent.invoke({"messages": [HumanMessage("Hi, I am User A")]}, cfg_a)
r_b1 = agent.invoke({"messages": [HumanMessage("Hi, I am User B")]}, cfg_b)
r_a2 = agent.invoke({"messages": [HumanMessage("Follow-up from A")]}, cfg_a)

print("Thread A messages:", len(r_a2["messages"]))
print("Thread B messages:", len(r_b1["messages"]))
print("Thread A last:", r_a2["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
[02] Thread A messages: 4
[02] Thread B messages: 2
[02] Thread A last: Still with User A.
```

### 3b. `SessionLock` Interface & Redis TTL + Lock Pattern
> **Status:** `unverified (needs external Redis service)`.

```python
from typing import Protocol
import uuid


class SessionLock(Protocol):
    def acquire(self, thread_id: str, ttl_ms: int = 30_000) -> str | None: ...
    def release(self, thread_id: str, token: str) -> None: ...


class RedisSessionLock:
    _RELEASE_LUA = """
    if redis.call("get", KEYS[1]) == ARGV[1] then
        return redis.call("del", KEYS[1])
    end
    return 0
    """

    def __init__(self, redis_client) -> None:
        self._redis = redis_client

    def acquire(self, thread_id: str, ttl_ms: int = 30_000) -> str | None:
        token = str(uuid.uuid4())
        ok = self._redis.set(f"lock:thread:{thread_id}", token, nx=True, px=ttl_ms)
        return token if ok else None

    def release(self, thread_id: str, token: str) -> None:
        self._redis.eval(self._RELEASE_LUA, 1, f"lock:thread:{thread_id}", token)
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

### 4a. `thread_id` Isolation with `MemorySaver` (Verified Offline)

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { HumanMessage } from "@langchain/core/messages";
import { createAgent } from "langchain";
import { MemorySaver } from "@langchain/langgraph";

const model = new FakeListChatModel({
  responses: ["Hello User A!", "Hello User B!", "Still with User A."],
});
const agent = createAgent({
  model,
  tools: [],
  checkpointer: new MemorySaver(),
});

const cfgA = { configurable: { thread_id: "tenant1:userA:sess1" } };
const cfgB = { configurable: { thread_id: "tenant1:userB:sess1" } };

await agent.invoke({ messages: [new HumanMessage("Hi, I am User A")] }, cfgA);
const rB1 = await agent.invoke({ messages: [new HumanMessage("Hi, I am User B")] }, cfgB);
const rA2 = await agent.invoke({ messages: [new HumanMessage("Follow-up from A")] }, cfgA);

console.log("Thread A messages:", rA2.messages.length);
console.log("Thread B messages:", rB1.messages.length);
console.log("Thread A last:", rA2.messages[rA2.messages.length - 1].content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
[02] Thread A messages: 4
[02] Thread B messages: 2
[02] Thread A last: Hello User A!
```

### 4b. `SessionLock` Interface & Redis TTL + Lock Pattern
> **Status:** `unverified (needs external Redis service)`.

```typescript
import { randomUUID } from "node:crypto";

export interface SessionLock {
  acquire(threadId: string, ttlMs?: number): Promise<string | null>;
  release(threadId: string, token: string): Promise<void>;
}

const RELEASE_LUA = `
  if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
  end
  return 0
`;

export class RedisSessionLock implements SessionLock {
  constructor(
    private readonly redis: {
      set(key: string, val: string, pxMode: "PX", ttl: number, nx: "NX"): Promise<"OK" | null>;
      eval(script: string, numKeys: number, key: string, arg: string): Promise<unknown>;
    }
  ) {}

  async acquire(threadId: string, ttlMs = 30_000): Promise<string | null> {
    const token = randomUUID();
    const ok = await this.redis.set(`lock:thread:${threadId}`, token, "PX", ttlMs, "NX");
    return ok === "OK" ? token : null;
  }

  async release(threadId: string, token: string): Promise<void> {
    await this.redis.eval(RELEASE_LUA, 1, `lock:thread:${threadId}`, token);
  }
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Checkpointer** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Same `configurable: { thread_id }` contract; different class names |
| **Redis Client** | `redis.asyncio` / `redis-py` | `ioredis` / `node-redis` | Ensure Lua `EVAL` argument order matches client signature |
| **Lock Ownership** | `uuid.uuid4()` | `node:crypto` `randomUUID()` | Never `DEL` a lock key without comparing the owner token |
| **Feature Parity** | Full | Full | Both require server-derived `thread_id` for multi-tenancy |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `SessionLock` (`Protocol` / `interface`) and your checkpointer (`InMemorySaver` / `RedisSaver` / `PostgresSaver`) behind dependency injection so unit tests run with an in-memory lock/checkpointer and zero Redis dependency.
- **Caching & Queues:**
  - Refresh Redis session TTL (`EXPIRE`) on every successful turn (sliding expiration, e.g., 24 hours).
  - For long-running agent turns (>30s), either renew the lock heartbeat or enqueue the turn onto a **per-`thread_id` Redis queue / worker** (BullMQ / ARQ) and stream results back via Redis Pub/Sub or SSE.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Trusting raw client `thread_id` | Both | Tenant B reads Tenant A's history by guessing IDs | Construct `thread_id = f"{tenant_id}:{user_id}:{session_id}"` from verified JWT claims |
| `DEL lock_key` without token check | Both | Slow Worker A wakes up and deletes Worker B's valid lock | Use atomic Lua `GET` + `DEL` comparing owner `token` |
| Missing `EXPIRE` on Redis session keys | Both | Redis RAM grows indefinitely until `maxmemory` eviction | Set sliding TTL on every write (`SETEX` / `EXPIRE`) |
| Using `InMemorySaver` in production | Both | State lost on deploy; split-brain across horizontal pods | Use Redis or Postgres checkpointer in production |

---

## 8. When to Use (and When NOT to Use)
- **Use Distributed Locks + TTL When:** Multi-user web/mobile chat apps, Slack/Teams bots (which often retry webhooks), or horizontal worker pools sharing Redis/Postgres.
- **Avoid / Simplify When:** Local CLI scripts or single-user batch pipelines where one process owns one `thread_id` at a time.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why must thread_id include tenant_id and user_id derived from auth claims?</summary>

- **Concise Answer:** If `thread_id` comes solely from an unvalidated client header or URL parameter, an attacker can pass another user's `thread_id` (IDOR) and resume their conversation state.
- **Go Deeper:** Even with UUIDv4 `session_id`s, server-side prefixing (`tenant:user:session`) enforces defense-in-depth and enables per-tenant bulk deletion / GDPR erasure.
- **Common Trap:** Relying on client-generated `thread_id`s in demo code and shipping that pattern to production.
</details>

<details>
<summary>2. [Intermediate] Why does releasing a Redis lock require a Lua script instead of a plain DEL?</summary>

- **Concise Answer:** If Worker A's lock expires during a GC pause or slow LLM call, Worker B acquires the lock. A plain `DEL` from Worker A would delete Worker B's active lock.
- **Go Deeper:** Storing a random `token` and executing an atomic Lua `if GET == token then DEL` guarantees a worker only releases its own lock.
- **Common Trap:** Using `GET` followed by `DEL` in two separate network calls—a race window still exists between `GET` and `DEL`.
</details>

<details>
<summary>3. [Advanced] How do you handle a lock TTL when an agent turn takes longer than expected?</summary>

- **Concise Answer:** Either use a watchdog heartbeat that extends `PEXPIRE` while the worker is alive, or return `202 Accepted` and process turns sequentially through a per-`thread_id` queue.
- **Go Deeper:** For streaming SSE endpoints, a per-thread queue + Redis Pub/Sub decouples HTTP connection lifetime from lock ownership.
- **Common Trap:** Setting a 10-minute lock TTL without a watchdog—if the pod crashes, the user is locked out of their session for 10 minutes.
</details>

---

## 10. Further Reading
- [Node.js Redis Service Pattern](../../../03-backend/nodejs/07-databases/redis/08_nodejs-integration/02_redis-service.md)
- [Node.js ioredis Cheatsheet](../../../03-backend/nodejs/24-cheatsheets/08-redis-with-ioredis.md)
- [LangChain Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: 01 Summarisation Memory](./01-summarisation-memory.md) | [Module Index](./README.md) | [Next: 03 Long-Term Memory Pointer](./03-long-term-memory-pointer.md)
