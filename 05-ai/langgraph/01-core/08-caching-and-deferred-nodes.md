# Caching & Deferred Nodes (Dual-Language Framework Note)

> Cache expensive deterministic node outputs with `CachePolicy(ttl=...)` + `InMemoryCache` (or Redis `BaseCache`), and synchronize uneven parallel branches at fan-in using `defer=True` / `{ defer: true }`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`./07-node-retries-and-error-handling.md`](./07-node-retries-and-error-handling.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`InMemoryCache` & `defer` scratch-verified; Redis cache backend unverified: requires external Redis service) |
| **Python Baseline** | `langgraph >= 1.3.3`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `@langchain/langgraph-checkpoint >= 1.2.3`, Node 22+ (verified on Node 24.11.1) |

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
- **Node Caching (`CachePolicy` + `BaseCache`):** LangGraph can memoize a node's output based on its input payload (or a custom `key_func` / `keyFunc`) for a configurable `ttl` (seconds). Pass `cache_policy=CachePolicy(ttl=60)` (Python) or `cachePolicy: { ttl: 60 }` (TypeScript) to `add_node` / `addNode`, and attach a cache store (`InMemoryCache()` for dev/tests, or a Redis-backed `BaseCache` for shared multi-worker production) at `compile(cache=...)` / `.compile({ cache })`.
- **Deferred Nodes (`defer=True`):** In Pregel superstep execution, if Branch A takes 1 hop (`START -> fast_branch -> aggregate`) and Branch B takes 2 hops (`START -> slow_step_1 -> slow_step_2 -> aggregate`), a normal `aggregate` node would fire **twice**—once after `fast_branch` completes and again after `slow_step_2` completes. Setting `defer=True` (Python) / `{ defer: true }` (TypeScript) postpones `aggregate` until **all pending upstream tasks** have finished, so fan-in aggregation runs exactly **once**.
- **Setup Reference:** Environment setup and shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> F["fast_branch (1 hop)"]
    S --> S1["slow_step_1 (hop 1)"]
    S1 --> S2["slow_step_2 (hop 2, CachePolicy ttl=60s)"]
    F --> A["aggregate (defer=True)"]
    S2 --> A
    A --> E(["END"])
```

---

## 3. Python Implementation
> **Setup:** Uses `langgraph.types.CachePolicy` and `langgraph.cache.memory.InMemoryCache` in `langgraph 1.3.3`.

```python
from typing import Annotated
from typing_extensions import TypedDict
from operator import add

from langgraph.graph import StateGraph, START, END
from langgraph.types import CachePolicy
from langgraph.cache.memory import InMemoryCache


class FanState(TypedDict):
    query: str
    results: Annotated[list[str], add]
    agg_calls: Annotated[int, add]
    expensive_calls: int


expensive_counter = 0


def fast_branch(state: FanState) -> dict:
    return {"results": [f"fast:{state['query']}"]}


def slow_step_1(state: FanState) -> dict:
    return {"results": [f"slow1:{state['query']}"]}


def slow_step_2(state: FanState) -> dict:
    global expensive_counter
    expensive_counter += 1
    return {"results": [f"slow2:{state['query']}"], "expensive_calls": expensive_counter}


def aggregate(state: FanState) -> dict:
    return {"agg_calls": 1, "results": [f"AGG({len(state['results'])})"]}


builder = StateGraph(FanState)
builder.add_node("fast_branch", fast_branch)
builder.add_node("slow_step_1", slow_step_1)
builder.add_node(
    "slow_step_2",
    slow_step_2,
    cache_policy=CachePolicy(ttl=60),
)
# defer=True waits for BOTH fast_branch (1 hop) and slow_step_1->slow_step_2 (2 hops)
builder.add_node("aggregate", aggregate, defer=True)

builder.add_edge(START, "fast_branch")
builder.add_edge(START, "slow_step_1")
builder.add_edge("slow_step_1", "slow_step_2")
builder.add_edge("fast_branch", "aggregate")
builder.add_edge("slow_step_2", "aggregate")
builder.add_edge("aggregate", END)

graph = builder.compile(cache=InMemoryCache())

r1 = graph.invoke({"query": "langgraph", "results": [], "agg_calls": 0, "expensive_calls": 0})
print("Run 1:", r1)

# Second run with same input hits CachePolicy on slow_step_2 (expensive_counter stays 1)
r2 = graph.invoke({"query": "langgraph", "results": [], "agg_calls": 0, "expensive_calls": 0})
print("Run 2 (cached slow_step_2):", r2)
print("Total actual slow_step_2 executions:", expensive_counter)
```

**Observed Output (Python, scratch-verified):**
```text
Run 1: {'query': 'langgraph', 'results': ['fast:langgraph', 'slow1:langgraph', 'slow2:langgraph', 'AGG(3)'], 'agg_calls': 1, 'expensive_calls': 1}
Run 2 (cached slow_step_2): {'query': 'langgraph', 'results': ['fast:langgraph', 'slow1:langgraph', 'slow2:langgraph', 'AGG(3)'], 'agg_calls': 1, 'expensive_calls': 1}
Total actual slow_step_2 executions: 1
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `InMemoryCache` from `@langchain/langgraph-checkpoint` with `@langchain/langgraph 1.8.0`.

```typescript
import { StateGraph, Annotation, START, END } from "@langchain/langgraph";
import { InMemoryCache } from "@langchain/langgraph-checkpoint";

const FanState = Annotation.Root({
  query: Annotation<string>(),
  results: Annotation<string[]>({
    reducer: (a, b) => [...a, ...b],
    default: () => [],
  }),
  aggCalls: Annotation<number>({
    reducer: (a, b) => a + b,
    default: () => 0,
  }),
  expensiveCalls: Annotation<number>({
    reducer: (_a, b) => b,
    default: () => 0,
  }),
});

let expensiveCounter = 0;

const graph = new StateGraph(FanState)
  .addNode("fast_branch", (state) => ({
    results: [`fast:${state.query}`],
  }))
  .addNode("slow_step_1", (state) => ({
    results: [`slow1:${state.query}`],
  }))
  .addNode(
    "slow_step_2",
    (state) => {
      expensiveCounter += 1;
      return {
        results: [`slow2:${state.query}`],
        expensiveCalls: expensiveCounter,
      };
    },
    { cachePolicy: { ttl: 60 } }
  )
  .addNode(
    "aggregate",
    (state) => ({
      aggCalls: 1,
      results: [`AGG(${state.results.length})`],
    }),
    { defer: true }
  )
  .addEdge(START, "fast_branch")
  .addEdge(START, "slow_step_1")
  .addEdge("slow_step_1", "slow_step_2")
  .addEdge("fast_branch", "aggregate")
  .addEdge("slow_step_2", "aggregate")
  .addEdge("aggregate", END)
  .compile({ cache: new InMemoryCache() });

const r1 = await graph.invoke({ query: "langgraph" });
console.log("Run 1:", JSON.stringify(r1));

const r2 = await graph.invoke({ query: "langgraph" });
console.log("Run 2 (cached slow_step_2):", JSON.stringify(r2));
console.log("Total actual slow_step_2 executions:", expensiveCounter);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Run 1: {"query":"langgraph","results":["fast:langgraph","slow1:langgraph","slow2:langgraph","AGG(3)"],"aggCalls":1,"expensiveCalls":1}
Run 2 (cached slow_step_2): {"query":"langgraph","results":["fast:langgraph","slow1:langgraph","slow2:langgraph","AGG(3)"],"aggCalls":1,"expensiveCalls":1}
Total actual slow_step_2 executions: 1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`InMemoryCache` Import** | `from langgraph.cache.memory import InMemoryCache` | `import { InMemoryCache } from "@langchain/langgraph-checkpoint"` | Different package subpath in TS |
| **Cache Policy Arg** | `cache_policy=CachePolicy(ttl=60)` | `{ cachePolicy: { ttl: 60 } }` | TS also supports `{ cachePolicy: true }` shorthand |
| **Deferred Node Arg** | `defer=True` in `add_node` | `{ defer: true }` in `addNode` | Full parity on fan-in synchronization |
| **Feature Parity** | Full | Full | Both `CachePolicy` and `defer` work identically in `langgraph 1.3.3` / `@langchain/langgraph 1.8.0` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable `BaseCache` Boundary:** Both Python (`langgraph.cache.base.BaseCache`) and TypeScript (`@langchain/langgraph-checkpoint` `BaseCache`) program against an abstract cache interface. You can swap `InMemoryCache` (single-process dev/test) for a Redis-backed `BaseCache` (e.g., `RedisCache` from `langgraph-checkpoint-redis` in Python, *unverified: requires external Redis service*) without changing any node code.
- **Custom Cache Keys:** If a node receives a large `messages` list where only `query` matters for caching, pass `key_func` (Python) / `keyFunc` (TS) in `CachePolicy` to hash only the deterministic subset of inputs.
- **TTL Units:** `ttl` is in **seconds** in both Python and TypeScript (`ttl=60` / `ttl: 60` = 1 minute).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Setting `cache_policy` without passing `cache=` to `compile()` | Both | Node runs every time; caching silently does nothing | Always pass `cache=InMemoryCache()` (or Redis `BaseCache`) to `compile()` |
| Caching a node with side effects (e.g. sending an email or incrementing external DB) | Both | Side effect is skipped on cache hit | Only cache pure, deterministic, or idempotent read/compute nodes |
| Omitting `defer=True` on uneven fan-in | Both | Aggregator node runs multiple times (once per arriving branch) | Mark the fan-in node `defer=True` / `{ defer: true }` |
| Using `InMemoryCache` in multi-worker production | Both | Low cache hit rate across workers and unbounded process memory growth | Swap to a shared Redis `BaseCache` with explicit `ttl` in production |

---

## 8. When to Use (and When NOT to Use)
- **Use `CachePolicy` When:** A node performs expensive deterministic work (embedding generation, document parsing, static classification, slow read-only API lookups) with repeated inputs.
- **Use `defer=True` When:** Parallel branches have unequal hop counts (or `Send` map-reduce fans out dynamically) and a downstream aggregator must wait for all branches before running.
- **Avoid `CachePolicy` When:** Node outputs depend on real-time mutable state (current time, live stock prices) or perform non-idempotent writes.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does a fan-in node sometimes execute twice in LangGraph if branches have different lengths?</summary>

- **Concise Answer:** LangGraph executes in Pregel supersteps; a normal node triggers as soon as *any* incoming edge delivers a value in the previous superstep. If Branch A finishes in 1 step and Branch B takes 2 steps, the fan-in node runs at step 2 and again at step 3 unless `defer=True` is set.
- **Go Deeper:** With `defer=True` / `{ defer: true }`, the Pregel scheduler holds the deferred node until no other active tasks remain in the current wave.
- **Common Trap:** Assuming `add_edge(["a", "b"], "agg")` automatically waits for both `"a"` and `"b"` when `"a"` and `"b"` are at different graph depths.
</details>

<details>
<summary>2. [Intermediate] What happens if you configure `CachePolicy(ttl=60)` on a node but forget `compile(cache=...)`?</summary>

- **Concise Answer:** Nothing is cached—the node executes normally on every invocation because `CachePolicy` only declares *how* to cache, while `compile(cache=...)` provides the storage backend.
- **Go Deeper:** Keeping the policy on the node and the backend on `compile()` lets you use `InMemoryCache()` in unit tests and a shared Redis `BaseCache` in production without touching graph topology.
- **Common Trap:** Expecting `CachePolicy` to default to an implicit global in-memory cache.
</details>

<details>
<summary>3. [Advanced] How does `CachePolicy` interact with `key_func` / `keyFunc` when state contains timestamps or request IDs?</summary>

- **Concise Answer:** By default, LangGraph hashes the entire node input, so a changing `request_id` or `timestamp` causes 0% cache hits. Supplying a custom `key_func` / `keyFunc` lets you hash only the semantically relevant fields (e.g., `state["query"]` and `tenant_id`).
- **Go Deeper:** Make sure `key_func` includes tenant/user isolation keys when multi-tenant data is involved, otherwise one tenant could receive another tenant's cached result.
- **Common Trap:** Writing a `key_func` that omits tenant ID or model parameters, leading to cross-tenant cache poisoning.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Node Retries & Error Handling](./07-node-retries-and-error-handling.md) | [Module Index](./README.md) | [Next: Config & Runtime Context](./09-config-and-runtime-context.md)
