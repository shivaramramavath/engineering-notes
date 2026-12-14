# Config & Runtime Context (Dual-Language Framework Note)

> Separate **graph state** (evolving workflow data), **`RunnableConfig["configurable"]`** (thread IDs and execution metadata), and **`Runtime` / `context_schema`** (typed, read-only per-run dependencies like tenant ID, DB clients, or user permissions).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`./08-caching-and-deferred-nodes.md`](./08-caching-and-deferred-nodes.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain-core >= 1.9.4`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `zod >= 4.2.0`, Node 22+ (verified on Node 24.11.1) |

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
- **Three Distinct Channels of Data in LangGraph:**
  1. **Graph State (`StateGraph(State)`):** Mutable, checkpointed, JSON/msgpack-serializable data that nodes read and update across supersteps.
  2. **`RunnableConfig` (`config["configurable"]`):** Execution metadata passed at `invoke` / `stream` time—such as `thread_id`, `checkpoint_id`, `checkpoint_ns`, `recursion_limit`, tags, and callbacks.
  3. **Runtime Context (`context_schema` + `Runtime`):** Typed, immutable per-invocation context (e.g., `tenant_id`, `user_id`, API clients, feature flags) passed via `context=...` and injected into nodes as `runtime: Runtime[AppContext]` (`runtime.context`). Unlike state, `context` is **not** persisted in checkpoints, so non-serializable objects (like a DB pool or logger) can live safely in `context` without breaking `LANGGRAPH_STRICT_MSGPACK=true`.
- **Setup Reference:** Environment setup and shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Caller["App Caller"] -->|"input: State"| G["Compiled Graph"]
    Caller -->|"config: configurable.thread_id"| G
    Caller -->|"context: AppContext"| G
    G --> N["Node(state, config / runtime)"]
    N -->|"reads runtime.context (immutable)"| N
    N -->|"reads thread_id via config / getConfig()"| N
    N -->|"returns partial State update"| CP["Checkpointer (persists State only)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `langgraph.runtime.Runtime` and `context_schema` in `langgraph 1.3.3`.

```python
from dataclasses import dataclass
from typing_extensions import TypedDict

from langchain_core.runnables import RunnableConfig
from langgraph.graph import StateGraph, START, END
from langgraph.runtime import Runtime


@dataclass
class AppContext:
    tenant_id: str
    max_tokens: int = 256


class ChatState(TypedDict):
    prompt: str
    reply: str


def call_model(state: ChatState, config: RunnableConfig, runtime: Runtime[AppContext]) -> dict:
    # 1. Runtime context (typed via context_schema, passed via context=...)
    tenant = runtime.context.tenant_id
    max_tokens = runtime.context.max_tokens
    # 2. RunnableConfig configurable (e.g. thread_id, model_variant)
    thread_id = config.get("configurable", {}).get("thread_id", "none")
    return {
        "reply": f"[tenant={tenant}, max_tokens={max_tokens}, thread={thread_id}] {state['prompt']}"
    }


builder = StateGraph(ChatState, context_schema=AppContext)
builder.add_node("call_model", call_model)
builder.add_edge(START, "call_model")
builder.add_edge("call_model", END)
graph = builder.compile()

out = graph.invoke(
    {"prompt": "Hello", "reply": ""},
    config={"configurable": {"thread_id": "t-42"}},
    context=AppContext(tenant_id="acme-corp", max_tokens=512),
)
print("Output:", out)
```

**Observed Output (Python, scratch-verified):**
```text
Output: {'prompt': 'Hello', 'reply': '[tenant=acme-corp, max_tokens=512, thread=t-42] Hello'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `StateGraph(State, ContextSchema)`, `Runtime<AppContext>`, and `getConfig()` in `@langchain/langgraph 1.8.0`.

```typescript
import { StateGraph, Annotation, START, END, getConfig, type Runtime } from "@langchain/langgraph";
import { z } from "zod";

const ContextSchema = z.object({
  tenantId: z.string(),
  maxTokens: z.number().default(256),
});
type AppContext = z.infer<typeof ContextSchema>;

const ChatState = Annotation.Root({
  prompt: Annotation<string>(),
  reply: Annotation<string>({ reducer: (_a, b) => b, default: () => "" }),
});

const graph = new StateGraph(ChatState, ContextSchema)
  .addNode("call_model", (state, runtime: Runtime<AppContext>) => {
    // 1. Typed runtime context (passed via context: { ... })
    const tenant = runtime.context?.tenantId ?? "unknown";
    const maxTokens = runtime.context?.maxTokens ?? 256;
    // 2. RunnableConfig configurable via getConfig() (e.g., thread_id)
    const cfg = getConfig();
    const threadId = cfg?.configurable?.thread_id ?? "none";
    return {
      reply: `[tenant=${tenant}, maxTokens=${maxTokens}, thread=${threadId}] ${state.prompt}`,
    };
  })
  .addEdge(START, "call_model")
  .addEdge("call_model", END)
  .compile();

const out = await graph.invoke(
  { prompt: "Hello" },
  {
    configurable: { thread_id: "t-42" },
    context: { tenantId: "acme-corp", maxTokens: 512 },
  }
);
console.log("Output:", JSON.stringify(out));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Output: {"prompt":"Hello","reply":"[tenant=acme-corp, maxTokens=512, thread=t-42] Hello"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Schema Definition** | `StateGraph(State, context_schema=AppContext)` (`dataclass` / `TypedDict` / Pydantic) | `new StateGraph(State, ContextSchema)` (Zod / `Annotation.Root`) | TS passes `ContextSchema` as 2nd positional arg (or `{ state, context }`) |
| **Invocation Argument** | `graph.invoke(input, config={...}, context=AppContext(...))` | `graph.invoke(input, { configurable: {...}, context: {...} })` | Python has separate `config=` and `context=` kwargs; TS nests both in the options object |
| **Node Signature** | `(state, config: RunnableConfig, runtime: Runtime[T])` (any subset, or `get_runtime()`) | `(state, runtime: Runtime<T>)` + `getConfig()` | In TS, `runtime.configurable` is typed as `ContextType` (legacy alias), so use `getConfig()` for `configurable.thread_id` |
| **Feature Parity** | Full | Full | Identical separation of state, `configurable`, and `context` |

---

## 6. Interfaces, Swappability & Caching
- **Dependency Injection via `context`:** Pass interface-typed adapters (e.g., `llm_client`, `user_repo`, `feature_flags`) inside `AppContext` (`context_schema`). Tests inject fake/in-memory adapters; production injects real clients—zero global singletons required.
- **Checkpointer & `LANGGRAPH_STRICT_MSGPACK=true`:** Because `context` and `configurable` are **not** serialized into checkpoint state snapshots, keeping secrets, auth tokens, and DB connections in `context` (never in `State`) keeps checkpoints clean, small, and compliant with `LANGGRAPH_STRICT_MSGPACK=true`.
- **Caching Interaction:** If a node uses `CachePolicy` and reads `runtime.context.tenant_id`, include `tenant_id` in your `key_func` / `keyFunc`—default cache keys only hash node state inputs, not `runtime.context`!

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Storing DB clients, API keys, or `tenant_id` secrets in Graph State | Both | Checkpointer fails to serialize or leaks secrets into Postgres/SQLite | Put dependencies & secrets in `context` (`context_schema`), not in `State` |
| Accessing `runtime.configurable.thread_id` in TS with typed `Runtime<AppContext>` | TypeScript | `tsc` error `TS2339: Property 'thread_id' does not exist on type 'AppContext'` | Use `getConfig()?.configurable?.thread_id` in TypeScript |
| Mutating `runtime.context` inside a node | Both | Non-deterministic behavior across parallel branches or resumes | Treat `runtime.context` as strictly read-only per invocation |
| Caching a context-dependent node without custom `key_func` | Both | Tenant B receives Tenant A's cached output | Include `runtime.context` fields in `CachePolicy(key_func=...)` or avoid caching tenant-scoped nodes |

---

## 8. When to Use (and When NOT to Use)
- **Use `configurable` When:** Passing LangGraph/LangChain execution metadata (`thread_id`, `checkpoint_id`, `tags`, `callbacks`, `recursion_limit`).
- **Use `context_schema` + `Runtime` When:** Passing typed, per-request application dependencies (`tenant_id`, `user_role`, DB/LLM clients, feature flags) that nodes need to read without persisting in checkpoints.
- **Avoid `context` When:** A value needs to evolve across nodes or survive `interrupt()` / `Command(resume=...)` across different HTTP requests—put evolving workflow data in **Graph State** instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Graph State, `configurable`, and `context` (`Runtime`) in LangGraph?</summary>

- **Concise Answer:** **State** is mutable workflow data persisted by checkpointers; **`configurable`** holds execution metadata like `thread_id` and `checkpoint_id`; **`context`** (`context_schema` + `Runtime`) holds typed, read-only per-invocation dependencies (like `tenant_id` or DB clients) that are not checkpointed.
- **Go Deeper:** Separating `context` from `State` keeps checkpoints small, serializable (`LANGGRAPH_STRICT_MSGPACK=true`), and free of credentials.
- **Common Trap:** Putting an `AsyncClient` or API key in `State`, causing `TypeError: Object is not msgpack serializable` when a checkpointer is enabled.
</details>

<details>
<summary>2. [Intermediate] How do you access `context` and `configurable` inside a helper function that doesn't receive `runtime` as a parameter?</summary>

- **Concise Answer:** Use `get_runtime(AppContext)` / `get_config()` in Python (`langgraph.runtime`) or `getConfig()` in TypeScript (`@langchain/langgraph`), which read from async/context-local storage.
- **Go Deeper:** Passing `runtime` explicitly in the node signature is still preferred for unit testability, while `get_runtime()` / `getConfig()` is handy inside `@task` / `task` helpers or tools.
- **Common Trap:** Calling `get_runtime()` outside an active LangGraph execution context (e.g. in a standalone unit test without mocking), which returns default/empty runtime or raises.
</details>

<details>
<summary>3. [Advanced] When resuming an interrupted graph with `Command(resume=...)`, are `context` values automatically restored from the checkpoint?</summary>

- **Concise Answer:** No. `context` is **not** stored in the checkpoint; you must pass `context=...` again on the resume `invoke` / `stream` call (which is a security feature, e.g. re-authenticating fresh per-request credentials on resume).
- **Go Deeper:** Remember also that on `Command(resume=...)`, the interrupted node **re-executes from its start**, so it will read the newly supplied `runtime.context` for that resume request.
- **Common Trap:** Assuming `runtime.context.user_token` from the first request is still present during `Command(resume=...)` hours later without passing `context` again.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Caching & Deferred Nodes](./08-caching-and-deferred-nodes.md) | [Module Index](./README.md) | [Next: Visualising & Debugging Graphs](./10-visualising-and-debugging-graphs.md)
