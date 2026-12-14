# Long-Term Memory with the Store (Dual-Language Framework Note)

> Cross-thread, multi-tenant long-term memory using LangGraph's `BaseStore` / `InMemoryStore` with hierarchical `(tenant_id, user_id, namespace)` keys in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/02-setup-python.md](../00-setup/02-setup-python.md), [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md), [00-checkpointers.md](./00-checkpointers.md), [01-threads-and-multi-tenancy.md](./01-threads-and-multi-tenancy.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** While a **checkpointer** (`InMemorySaver`, `SqliteSaver`, `PostgresSaver`) persists **short-term, thread-scoped** graph state keyed by `thread_id`, a **Store** (`BaseStore` / `InMemoryStore` / `PostgresStore`) persists **long-term, cross-thread** JSON documents keyed by a hierarchical **namespace tuple/array** (such as `(tenant_id, user_id, "preferences")`) and a `key`.
- **Why It Exists:** Users expect an assistant to remember preferences, facts, or domain context across *separate* conversations (`thread-1`, `thread-2`) while strictly isolating data between tenants and users. Stuffing all historical facts into thread state or duplicating them across threads breaks isolation and bloats checkpoints.
- **Setup Reference:** Workspace setup, shared `ChatProvider` interfaces, and deterministic fake models live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (acme, u-42)
    participant T2 as Thread 2 (acme, u-42)
    participant T3 as Thread 3 (globex, u-42)
    participant Graph as Compiled StateGraph
    participant Store as BaseStore (InMemoryStore / PostgresStore)

    T1->>Graph: invoke("I prefer concise bullet points", thread_id="thread-1")
    Graph->>Store: put(["acme", "u-42", "preferences"], "response_style", {style})
    Graph-->>T1: [style=concise bullet points | memory_count=1]

    T2->>Graph: invoke("Summarize Q4 metrics", thread_id="thread-2")
    Graph->>Store: get(["acme", "u-42", "preferences"], "response_style")
    Store-->>Graph: {style: "concise bullet points"}
    Graph-->>T2: [style=concise bullet points | memory_count=1]

    T3->>Graph: invoke("Summarize Q4 metrics", thread_id="thread-3")
    Graph->>Store: get(["globex", "u-42", "preferences"], "response_style")
    Store-->>Graph: null (tenant isolated)
    Graph-->>T3: [style=default | memory_count=0]
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [00-setup/02-setup-python.md](../00-setup/02-setup-python.md).

```python
from typing import Annotated, TypedDict
from langchain_core.messages import AIMessage, BaseMessage, HumanMessage
from langchain_core.runnables import RunnableConfig
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages
from langgraph.store.base import BaseStore
from langgraph.store.memory import InMemoryStore


class ChatState(TypedDict):
    messages: Annotated[list[BaseMessage], add_messages]


def chat_with_memory(
    state: ChatState,
    config: RunnableConfig,
    *,
    store: BaseStore,
) -> dict:
    cfg = config.get("configurable", {})
    tenant_id = cfg["tenant_id"]
    user_id = cfg["user_id"]
    namespace = (tenant_id, user_id, "preferences")

    last_msg = state["messages"][-1].content

    # Extract and persist preference if user states one
    if "prefer " in last_msg.lower():
        pref_value = last_msg.split("prefer ", 1)[1].strip().rstrip(".")
        store.put(namespace, "response_style", {"style": pref_value})

    # Retrieve long-term memory across threads
    item = store.get(namespace, "response_style")
    all_items = store.search((tenant_id, user_id))
    style = item.value["style"] if item else "default"

    reply = f"[style={style} | memory_count={len(all_items)}] Acknowledged: {last_msg}"
    return {"messages": [AIMessage(content=reply)]}


def main() -> None:
    checkpointer = InMemorySaver()
    store = InMemoryStore()

    builder = StateGraph(ChatState)
    builder.add_node("chat", chat_with_memory)
    builder.add_edge(START, "chat")
    builder.add_edge("chat", END)

    graph = builder.compile(checkpointer=checkpointer, store=store)

    # Thread 1: user sets a preference
    t1_config = {
        "configurable": {
            "thread_id": "thread-1",
            "tenant_id": "acme",
            "user_id": "u-42",
        }
    }
    r1 = graph.invoke(
        {"messages": [HumanMessage(content="I prefer concise bullet points.")]},
        t1_config,
    )
    print("Thread 1:", r1["messages"][-1].content)

    # Thread 2: brand new thread_id, same (tenant_id, user_id)
    t2_config = {
        "configurable": {
            "thread_id": "thread-2",
            "tenant_id": "acme",
            "user_id": "u-42",
        }
    }
    r2 = graph.invoke(
        {"messages": [HumanMessage(content="Summarize Q4 metrics.")]},
        t2_config,
    )
    print("Thread 2:", r2["messages"][-1].content)

    # Thread 3: different tenant -> isolated memory
    t3_config = {
        "configurable": {
            "thread_id": "thread-3",
            "tenant_id": "globex",
            "user_id": "u-42",
        }
    }
    r3 = graph.invoke(
        {"messages": [HumanMessage(content="Summarize Q4 metrics.")]},
        t3_config,
    )
    print("Thread 3:", r3["messages"][-1].content)


if __name__ == "__main__":
    main()
```

**Observed Output (Python, scratch-verified):**
```text
Thread 1: [style=concise bullet points | memory_count=1] Acknowledged: I prefer concise bullet points.
Thread 2: [style=concise bullet points | memory_count=1] Acknowledged: Summarize Q4 metrics.
Thread 3: [style=default | memory_count=0] Acknowledged: Summarize Q4 metrics.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md).

```typescript
import { AIMessage, BaseMessage, HumanMessage } from "@langchain/core/messages";
import {
  Annotation,
  END,
  InMemoryStore,
  MemorySaver,
  START,
  StateGraph,
  messagesStateReducer,
  type LangGraphRunnableConfig,
} from "@langchain/langgraph";

const ChatState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: messagesStateReducer,
    default: () => [],
  }),
});

async function chatWithMemory(
  state: typeof ChatState.State,
  config: LangGraphRunnableConfig,
) {
  const store = config.store;
  if (!store) {
    throw new Error("Store must be provided when compiling the graph.");
  }

  const cfg = config.configurable ?? {};
  const tenantId = String(cfg.tenant_id);
  const userId = String(cfg.user_id);
  const namespace = [tenantId, userId, "preferences"];

  const lastMsg = String(state.messages[state.messages.length - 1].content);

  if (lastMsg.toLowerCase().includes("prefer ")) {
    const prefValue = lastMsg.split(/prefer /i)[1].trim().replace(/\.$/, "");
    await store.put(namespace, "response_style", { style: prefValue });
  }

  const item = await store.get(namespace, "response_style");
  const allItems = await store.search([tenantId, userId]);
  const style = (item?.value?.style as string | undefined) ?? "default";

  const reply = `[style=${style} | memory_count=${allItems.length}] Acknowledged: ${lastMsg}`;
  return { messages: [new AIMessage(reply)] };
}

async function main() {
  const checkpointer = new MemorySaver();
  const store = new InMemoryStore();

  const graph = new StateGraph(ChatState)
    .addNode("chat", chatWithMemory)
    .addEdge(START, "chat")
    .addEdge("chat", END)
    .compile({ checkpointer, store });

  const r1 = await graph.invoke(
    { messages: [new HumanMessage("I prefer concise bullet points.")] },
    {
      configurable: {
        thread_id: "thread-1",
        tenant_id: "acme",
        user_id: "u-42",
      },
    },
  );
  console.log("Thread 1:", r1.messages[r1.messages.length - 1].content);

  const r2 = await graph.invoke(
    { messages: [new HumanMessage("Summarize Q4 metrics.")] },
    {
      configurable: {
        thread_id: "thread-2",
        tenant_id: "acme",
        user_id: "u-42",
      },
    },
  );
  console.log("Thread 2:", r2.messages[r2.messages.length - 1].content);

  const r3 = await graph.invoke(
    { messages: [new HumanMessage("Summarize Q4 metrics.")] },
    {
      configurable: {
        thread_id: "thread-3",
        tenant_id: "globex",
        user_id: "u-42",
      },
    },
  );
  console.log("Thread 3:", r3.messages[r3.messages.length - 1].content);
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
Thread 1: [style=concise bullet points | memory_count=1] Acknowledged: I prefer concise bullet points.
Thread 2: [style=concise bullet points | memory_count=1] Acknowledged: Summarize Q4 metrics.
Thread 3: [style=default | memory_count=0] Acknowledged: Summarize Q4 metrics.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Store Import** | `from langgraph.store.memory import InMemoryStore` | `import { InMemoryStore } from "@langchain/langgraph"` | Both expose `BaseStore` interface with `put`, `get`, `search`, `delete`. |
| **Node Injection** | Keyword-only `*, store: BaseStore` in node signature | Accessed via `config.store` on `LangGraphRunnableConfig` | In TS, `config.store` is optional in the type; guard if store is required. |
| **Namespace Type** | `tuple[str, ...]` e.g. `(tenant_id, user_id, "preferences")` | `string[]` e.g. `[tenantId, userId, "preferences"]` | Always place `tenant_id` first to make prefix `search` tenant-safe. |
| **Sync vs Async** | `store.put` / `store.get` (sync) or `aput` / `aget` (async) | `await store.put(...)` / `await store.get(...)` (always async) | TS store methods return Promises even for `InMemoryStore`. |
| **Feature Parity** | Full | Full | Identical namespace prefix search and item structure (`value`, `key`, `namespace`, `createdAt`/`updatedAt`). |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Nodes depend on `BaseStore` (`langgraph.store.base.BaseStore` in Python; `BaseStore` in `@langchain/langgraph`), not on `InMemoryStore` directly. Swapping `InMemoryStore` for `PostgresStore` (unverified here—requires external Postgres service) happens solely at `compile({ checkpointer, store })` without changing node code.
- **Serialization & Security:** Store values must be plain JSON-serializable objects (no class instances, secrets, or DB handles). When pairing with checkpointers, set `LANGGRAPH_STRICT_MSGPACK=true` in production.
- **Caching & Async Writes:** For high-throughput reads, cache hot user profiles in Redis by `(tenant_id, user_id)` with short TTLs; for heavy memory extraction (e.g., LLM-based fact extraction), offload extraction to a background worker/queue rather than blocking the user-facing response turn.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `tenant_id` from namespace | Both | Cross-tenant data leakage when `user_id` collides (e.g., `"admin"` or `"u-1"`). | Always prefix namespaces with `(tenant_id, user_id, category)`. |
| Storing `InMemoryStore` in production | Both | All long-term memories vanish on process restart or diverge across replicas. | Use `PostgresStore` (or another durable `BaseStore` backend) in production. |
| Reading `config.store` without `compile(..., store=store)` | Both | `ValueError` in Python or `undefined` in TS at runtime. | Always pass `store` to `.compile()` and assert `if (!config.store)` in TS. |
| Importing `LangGraphRunnableConfig` as value in Node ESM TS | TypeScript | `SyntaxError: does not provide an export named 'LangGraphRunnableConfig'` under `--experimental-strip-types`. | Use `import type { LangGraphRunnableConfig }` (or inline `type` modifier). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You need user preferences, learned facts, or episodic summaries to persist **across** independent `thread_id` sessions and be queried by `(tenant_id, user_id, namespace)`.
- **Avoid / Simplify When:** Data only matters for the current conversation turn or single thread—keep it in `State` via the checkpointer instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a Checkpointer and a Store in LangGraph?</summary>

- **Concise Answer:** A **Checkpointer** persists per-thread graph state (`thread_id`, `checkpoint_id`) for resumption, human-in-the-loop, and time travel. A **Store** persists cross-thread documents organized by hierarchical namespaces like `(tenant_id, user_id, "preferences")`.
- **Go Deeper:** Checkpointer state is tightly coupled to the `StateGraph` schema and step history; Store items are schemaless/flexible JSON documents accessible from any thread or node.
- **Common Trap:** Trying to share data across threads by reusing `thread_id`—that merges conversation histories instead of sharing structured user memory.
</details>

<details>
<summary>2. [Intermediate] How do you prevent cross-tenant data leakage when using `store.search()`?</summary>

- **Concise Answer:** Make `tenant_id` the **first** element of every namespace tuple/array (`(tenant_id, user_id, ...)`) and derive `tenant_id` from authenticated server-side `configurable` context rather than LLM output or user prompt text.
- **Go Deeper:** `store.search((tenant_id, user_id))` matches namespace prefixes; if `tenant_id` is missing or second, a broad prefix search could span tenants.
- **Common Trap:** Letting a tool-calling LLM supply `user_id` or `tenant_id` arguments directly instead of injecting them from `RunnableConfig["configurable"]`.
</details>

<details>
<summary>3. [Advanced] How does semantic search work on `BaseStore` vs exact `get()`?</summary>

- **Concise Answer:** `store.get(namespace, key)` is an O(1) key lookup, whereas `store.search(namespace_prefix, query=...)` performs semantic vector similarity when the store is configured with an embedding index (`index={"embed": ..., "dims": ...}`).
- **Go Deeper:** Hybrid patterns store structured preferences under deterministic keys (`"response_style"`) for `get()` and unstructured episodic notes under UUID keys for `search(..., query=...)`.
- **Common Trap:** Running vector search on every turn for small, fixed-key preferences where a direct `get()` is faster, cheaper, and deterministic.
</details>

---

## 10. Further Reading
- [LangGraph Python Persistence & Memory Docs](https://langchain-ai.github.io/langgraph/concepts/memory/)
- [LangGraph JS/TS Memory Docs](https://langchain-ai.github.io/langgraphjs/concepts/memory/)
- [LangChain / LangGraph Official Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Approval & Edit Workflows](./04-approval-and-edit-workflows.md) | [Module Index](./README.md) | [Next: Summarising & Trimming State](./06-summarising-and-trimming-state.md)
