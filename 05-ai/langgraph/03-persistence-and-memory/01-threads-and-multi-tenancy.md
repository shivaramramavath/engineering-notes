# Threads and Multi-Tenancy (Dual-Language Framework Note)

> Isolate persisted graph state across organizations, users, and conversations using structured `tenant:user:thread_id` keys and inspect thread snapshots safely with `get_state` / `getState` in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Beginner |
| **Prerequisites** | [`./00-checkpointers.md`](./00-checkpointers.md), [`../01-core/09-config-and-runtime-context.md`](../01-core/09-config-and-runtime-context.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** A **thread** in LangGraph is a logical sequence of checkpoints identified by `config["configurable"]["thread_id"]`. Every checkpointer partitions state by `(thread_id, checkpoint_ns)`.
- **Why It Exists:** LangGraph's `BaseCheckpointSaver` does not enforce tenant authentication on its own—if two tenants pass `thread_id: "chat-1"`, they will read and overwrite each other's state. Composite keys (`"{tenant_id}:{user_id}:{chat_id}"`) constructed by a server-side config builder guarantee strict isolation.
- **Inspecting State (`get_state` / `getState`):** Returns a `StateSnapshot` containing `.values` (current state dict/object), `.next` (tuple/array of next nodes to run, empty if finished), `.config` (including `checkpoint_id`), and `.tasks` (pending interrupts/errors).
- **Setup Reference:** Package installation and environment configuration live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Req["API Request (Auth JWT: tenant_id, user_id, chat_id)"] --> Guard["make_tenant_config() — Validates & builds composite thread_id"]
    Guard -->|"thread_id = acme:u-101:chat-1"| Graph["Compiled StateGraph"]
    Guard -->|"thread_id = globex:u-101:chat-1"| Graph
    Graph --> CP["Checkpointer Partitioned by thread_id"]
    CP --> S1["acme:u-101:chat-1 StateSnapshot"]
    CP --> S2["globex:u-101:chat-1 StateSnapshot"]
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
from typing import Annotated, TypedDict
import operator
from langgraph.graph import StateGraph, START, END
from langgraph.checkpoint.memory import InMemorySaver


class ChatState(TypedDict):
    messages: Annotated[list[str], operator.add]


def echo_bot(state: ChatState) -> dict:
    last = state["messages"][-1]
    return {"messages": [f"bot:ack({last})"]}


builder = StateGraph(ChatState)
builder.add_node("echo_bot", echo_bot)
builder.add_edge(START, "echo_bot")
builder.add_edge("echo_bot", END)

app = builder.compile(checkpointer=InMemorySaver())


def make_tenant_config(tenant_id: str, user_id: str, chat_id: str) -> dict:
    # Enforce composite key so tenants can never collide or spoof another tenant's thread
    if ":" in tenant_id or ":" in user_id or ":" in chat_id:
        raise ValueError("IDs must not contain ':'")
    return {"configurable": {"thread_id": f"{tenant_id}:{user_id}:{chat_id}"}}


acme_cfg = make_tenant_config("acme", "u-101", "chat-1")
globex_cfg = make_tenant_config("globex", "u-101", "chat-1")

app.invoke({"messages": ["hello from acme"]}, acme_cfg)
app.invoke({"messages": ["hello from globex"]}, globex_cfg)
app.invoke({"messages": ["second acme msg"]}, acme_cfg)

print("acme state:", app.get_state(acme_cfg).values)
print("globex state:", app.get_state(globex_cfg).values)
```

**Observed Output (Python, scratch-verified):**
```text
acme state: {'messages': ['hello from acme', 'bot:ack(hello from acme)', 'second acme msg', 'bot:ack(second acme msg)']}
globex state: {'messages': ['hello from globex', 'bot:ack(hello from globex)']}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, StateGraph, START, END, MemorySaver } from "@langchain/langgraph";

const ChatState = Annotation.Root({
  messages: Annotation<string[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

const echoBot = (state: typeof ChatState.State) => {
  const last = state.messages[state.messages.length - 1];
  return { messages: [`bot:ack(${last})`] };
};

const app = new StateGraph(ChatState)
  .addNode("echoBot", echoBot)
  .addEdge(START, "echoBot")
  .addEdge("echoBot", END)
  .compile({ checkpointer: new MemorySaver() });

function makeTenantConfig(tenantId: string, userId: string, chatId: string) {
  if ([tenantId, userId, chatId].some((id) => id.includes(":"))) {
    throw new Error("IDs must not contain ':'");
  }
  return { configurable: { thread_id: `${tenantId}:${userId}:${chatId}` } };
}

const acmeCfg = makeTenantConfig("acme", "u-101", "chat-1");
const globexCfg = makeTenantConfig("globex", "u-101", "chat-1");

await app.invoke({ messages: ["hello from acme"] }, acmeCfg);
await app.invoke({ messages: ["hello from globex"] }, globexCfg);
await app.invoke({ messages: ["second acme msg"] }, acmeCfg);

console.log("acme state:", (await app.getState(acmeCfg)).values);
console.log("globex state:", (await app.getState(globexCfg)).values);
```

**Observed Output (TypeScript, scratch-verified):**
```text
acme state: {
  messages: [
    'hello from acme',
    'bot:ack(hello from acme)',
    'second acme msg',
    'bot:ack(second acme msg)'
  ]
}
globex state: { messages: [ 'hello from globex', 'bot:ack(hello from globex)' ] }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Inspect State** | `app.get_state(config)` / `await app.aget_state(config)` | `await app.getState(config)` | Python splits sync/async; TS is always async. |
| **List History** | `app.get_state_history(config)` | `app.getStateHistory(config)` (async iterator) | Both yield newest-first `StateSnapshot` objects. |
| **Config Shape** | `{"configurable": {"thread_id": "..."}}` | `{ configurable: { thread_id: "..." } }` | Key name is `thread_id` (snake_case) in **both** Python and TS. |
| **Feature Parity** | Full | Full | Identical thread isolation semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap `thread_id` construction in a `ThreadKeyBuilder` / `TenantContext` interface driven by verified auth claims (JWT `org_id` + `sub`), never trusting raw `thread_id` strings from the client.
- **Caching & Queues:** For high-traffic multi-tenant apps, pair `PostgresSaver` with Redis-backed rate limiting per `tenant_id` and Redis queues for async post-turn evaluation/logging.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Accepting raw `thread_id` from client JSON body | Both | Cross-tenant IDOR (Tenant A reads Tenant B's chat) | Derive `tenant_id` and `user_id` from server-verified auth token; prefix `thread_id` server-side. |
| Allowing delimiter `:` inside IDs without validation | Both | Ambiguous/colliding keys (`a:b:c` vs `a:b` + `c`) | Reject `:` in component IDs or use UUIDs / structured URL-safe encoding. |
| Using `threadId` (camelCase) in TS `configurable` | TypeScript | `Checkpointer requires thread_id` error | Always use snake_case `thread_id` inside `configurable`. |
| Confusing `thread_id` (short-term) with `Store` (cross-thread) | Both | Expecting a new chat thread to remember user preferences | Use `thread_id` for per-conversation checkpoints and `BaseStore` (`05-long-term-memory-with-the-store.md`) for cross-thread memory. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Serving multiple organizations or users from a shared database/checkpointer, or maintaining separate concurrent conversations per user.
- **Avoid / Simplify When:**
  - Single-user local CLI scripts—a simple static `thread_id` like `"local-session"` is sufficient.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does LangGraph isolate state between two users or conversations?</summary>

- **Concise Answer:** By scoping every checkpoint read/write to `configurable.thread_id` (and optionally `checkpoint_ns`).
- **Go Deeper:** `get_state(config)` / `getState(config)` only queries checkpoints matching that exact `thread_id`.
- **Common Trap:** Thinking LangGraph automatically namespaces by user—it only knows `thread_id`, so the application must compose `tenant:user:chat_id`.
</details>

<details>
<summary>2. [Intermediate] How do you prevent Insecure Direct Object Reference (IDOR) attacks on LangGraph threads?</summary>

- **Concise Answer:** Never pass client-supplied `thread_id` directly to `invoke` or `get_state`. Construct `f"{auth.tenant_id}:{auth.user_id}:{client_chat_id}"` on the server from verified JWT/session claims.
- **Go Deeper:** Also validate that component IDs cannot contain the delimiter (`:`), or store a mapping table `(chat_uuid -> tenant_id, user_id)` in Postgres.
- **Common Trap:** Relying on random UUID `thread_id`s without ownership checks if UUIDs can be leaked in logs or URLs.
</details>

<details>
<summary>3. [Advanced] What is `checkpoint_ns` and how does it differ from `thread_id`?</summary>

- **Concise Answer:** `thread_id` identifies the top-level conversation/workflow run, while `checkpoint_ns` isolates nested subgraphs within that same thread.
- **Go Deeper:** When a parent graph invokes a compiled subgraph with its own checkpointing, LangGraph assigns a `checkpoint_ns` path (e.g., `subgraph_node:task_id`) so subgraph checkpoints don't overwrite parent state.
- **Common Trap:** Passing custom `checkpoint_ns` manually when you actually meant to create a new `thread_id`.
</details>

---

## 10. Further Reading
- [Official Python Threads & Persistence Docs](https://langchain-ai.github.io/langgraph/concepts/persistence/#threads)
- [Official TypeScript/JS Persistence Docs](https://langchain-ai.github.io/langgraphjs/concepts/persistence/)

---

**Navigation:** [Prev: Checkpointers](./00-checkpointers.md) | [Module Index](./README.md) | [Next: Durable Execution and Resuming](./02-durable-execution-and-resuming.md)
