# Cost Control (Dual-Language Framework Note)

> Bound runaway agent loops and redundant LLM/tool calls in LangGraph using `recursion_limit` / `recursionLimit`, explicit token/step budgets in graph state, and node-level `CachePolicy` backed by `InMemoryCache` or Redis.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./README.md`](./README.md), [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (`CachePolicy` + `InMemoryCache`, state budget routing, and `GraphRecursionError` scratch-verified; Redis cache backend unverified — requires external service) |
| **Python Baseline** | `langgraph >= 1.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `@langchain/langgraph-checkpoint >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** Three complementary guardrails keep LangGraph costs predictable in production:
  1. **Hard Superstep Cap (`recursion_limit` / `recursionLimit`):** A per-invocation Pregel config limit (default `25`) that raises `GraphRecursionError` if a cyclic graph exceeds the allowed number of supersteps.
  2. **Soft State Budget (`budget_remaining` / `steps_taken`):** Tracked inside `State` and checked by a conditional edge so the graph can **gracefully degrade** (e.g., return a partial summary) *before* crashing with `GraphRecursionError`.
  3. **Node-Level Caching (`CachePolicy` + `BaseCache`):** Caches deterministic or expensive node outputs (retrieval, embedding, tool lookups) by `(node_input, key_func)` with a `ttl` so repeated calls skip execution entirely.
- **Why It Exists:** Without hard and soft limits, a confused tool-calling loop can burn thousands of tokens in seconds; without node caching, identical sub-queries repeat expensive LLM or API calls.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start([START]) --> CacheCheck{"CachePolicy Hit?"}
    CacheCheck -->|"Yes (Redis / Memory)"| ReturnCached["Return Cached Output (0 LLM cost)"]
    CacheCheck -->|"No"| Step["Execute Node & Deduct Budget"]
    Step --> BudgetCheck{"budget_remaining > 0 AND supersteps < recursion_limit?"}
    BudgetCheck -->|"Yes"| Step
    BudgetCheck -->|"budget_remaining <= 0"| GracefulEnd([Graceful END / Summary])
    BudgetCheck -->|"supersteps >= recursion_limit"| HardErr["Raise GraphRecursionError"]
```

---

## 3. Python Implementation
> **Setup:** Demonstrates `CachePolicy(ttl=60)` + `InMemoryCache`, soft budget routing in `BudgetState`, and catching `GraphRecursionError` when `recursion_limit` is exceeded.

```python
from typing import TypedDict

from langgraph.cache.memory import InMemoryCache
from langgraph.errors import GraphRecursionError
from langgraph.graph import END, START, StateGraph
from langgraph.types import CachePolicy


class BudgetState(TypedDict):
    query: str
    steps_taken: int
    budget_remaining: int
    answer: str


expensive_calls = 0


def cached_lookup(state: BudgetState) -> dict:
    global expensive_calls
    expensive_calls += 1
    return {"answer": f"cached-result({state['query']})"}


def agent_step(state: BudgetState) -> dict:
    return {
        "steps_taken": state["steps_taken"] + 1,
        "budget_remaining": state["budget_remaining"] - 100,
    }


def route_budget(state: BudgetState) -> str:
    if state["budget_remaining"] <= 0:
        return END
    return "agent_step"


# 1. Node-level CachePolicy (swap InMemoryCache for RedisCache in production)
cache_graph = (
    StateGraph(BudgetState)
    .add_node("lookup", cached_lookup, cache_policy=CachePolicy(ttl=60))
    .add_edge(START, "lookup")
    .add_edge("lookup", END)
    .compile(cache=InMemoryCache())
)

r1 = cache_graph.invoke({"query": "langgraph", "steps_taken": 0, "budget_remaining": 200, "answer": ""})
r2 = cache_graph.invoke({"query": "langgraph", "steps_taken": 0, "budget_remaining": 200, "answer": ""})
print("Cache test:", r1["answer"], "calls:", expensive_calls)

# 2. Soft budget routing vs hard recursion_limit
loop_graph = (
    StateGraph(BudgetState)
    .add_node("agent_step", agent_step)
    .add_edge(START, "agent_step")
    .add_conditional_edges("agent_step", route_budget, {"agent_step": "agent_step", END: END})
    .compile()
)

budget_out = loop_graph.invoke(
    {"query": "q", "steps_taken": 0, "budget_remaining": 250, "answer": ""},
    config={"recursion_limit": 10},
)
print("Budget stop:", budget_out["steps_taken"], "remaining:", budget_out["budget_remaining"])

try:
    loop_graph.invoke(
        {"query": "q", "steps_taken": 0, "budget_remaining": 5000, "answer": ""},
        config={"recursion_limit": 3},
    )
except GraphRecursionError as exc:
    print("Caught recursion limit:", type(exc).__name__)
```

**Observed Output (Python, scratch-verified):**
```text
Cache test: cached-result(langgraph) calls: 1
Budget stop: 3 remaining: -50
Caught recursion limit: GraphRecursionError
```

---

## 4. TypeScript Implementation
> **Setup:** Equivalent `cachePolicy` + `InMemoryCache` (from `@langchain/langgraph-checkpoint`), soft budget routing, and `GraphRecursionError` handling with `recursionLimit`.

```typescript
import { Annotation, END, GraphRecursionError, START, StateGraph } from '@langchain/langgraph';
import { InMemoryCache } from '@langchain/langgraph-checkpoint';

const BudgetState = Annotation.Root({
  query: Annotation<string>(),
  stepsTaken: Annotation<number>(),
  budgetRemaining: Annotation<number>(),
  answer: Annotation<string>(),
});

let expensiveCalls = 0;

const cachedLookup = (state: typeof BudgetState.State) => {
  expensiveCalls += 1;
  return { answer: `cached-result(${state.query})` };
};

const agentStep = (state: typeof BudgetState.State) => ({
  stepsTaken: state.stepsTaken + 1,
  budgetRemaining: state.budgetRemaining - 100,
});

const routeBudget = (state: typeof BudgetState.State) =>
  state.budgetRemaining <= 0 ? END : 'agent_step';

// 1. Node-level cachePolicy
const cacheGraph = new StateGraph(BudgetState)
  .addNode('lookup', cachedLookup, { cachePolicy: { ttl: 60 } })
  .addEdge(START, 'lookup')
  .addEdge('lookup', END)
  .compile({ cache: new InMemoryCache() });

const r1 = await cacheGraph.invoke({ query: 'langgraph', stepsTaken: 0, budgetRemaining: 200, answer: '' });
const r2 = await cacheGraph.invoke({ query: 'langgraph', stepsTaken: 0, budgetRemaining: 200, answer: '' });
console.log('Cache test:', r1.answer, 'calls:', expensiveCalls);

// 2. Soft budget routing vs hard recursionLimit
const loopGraph = new StateGraph(BudgetState)
  .addNode('agent_step', agentStep)
  .addEdge(START, 'agent_step')
  .addConditionalEdges('agent_step', routeBudget, { agent_step: 'agent_step', [END]: END })
  .compile();

const budgetOut = await loopGraph.invoke(
  { query: 'q', stepsTaken: 0, budgetRemaining: 250, answer: '' },
  { recursionLimit: 10 },
);
console.log('Budget stop:', budgetOut.stepsTaken, 'remaining:', budgetOut.budgetRemaining);

try {
  await loopGraph.invoke(
    { query: 'q', stepsTaken: 0, budgetRemaining: 5000, answer: '' },
    { recursionLimit: 3 },
  );
} catch (err) {
  if (err instanceof GraphRecursionError) {
    console.log('Caught recursion limit:', err.name);
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Cache test: cached-result(langgraph) calls: 1
Budget stop: 3 remaining: -50
Caught recursion limit: GraphRecursionError
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Recursion Config Key** | `config={"recursion_limit": 10}` | `{ recursionLimit: 10 }` | Different casing; default is `25` in both. |
| **Cache Import** | `InMemoryCache` from `langgraph.cache.memory`; `CachePolicy` from `langgraph.types` | `InMemoryCache` from `@langchain/langgraph-checkpoint`; `{ cachePolicy: { ttl } }` on `addNode` | TS exports `InMemoryCache` from `@langchain/langgraph-checkpoint`, not `@langchain/langgraph`. |
| **Redis Cache Backend** | `RedisCache` (`langgraph-checkpoint-redis`, unverified — requires external Redis) | Custom `BaseCache` implementation backed by Redis client (unverified) | Use `key_func` / `keyFunc` to normalize inputs (e.g., ignore `steps_taken` when caching by `query`). |
| **Feature Parity** | Full | Full | Identical `GraphRecursionError` and `CachePolicy` semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Cache Interface (`BaseCache`):** `compile(cache=...)` / `compile({ cache })` accepts any `BaseCache` implementation—use `InMemoryCache` in unit tests and a Redis-backed `BaseCache` in multi-worker production so all pods share cached node results.
- **Custom `key_func` / `keyFunc`:** By default, `CachePolicy` hashes the full node input dict. For `BudgetState` where `steps_taken` changes per request, provide a `key_func` that hashes only `state["query"]` to maximize cache hit rates.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Relying only on `recursion_limit` without soft budgets | Both | Users receive HTTP `500` (`GraphRecursionError`) instead of a partial answer | Track `budget_remaining` / `token_count` in state and route to a finalizer node before hitting `recursion_limit`. |
| Caching nodes with non-deterministic or side-effectful state keys | Both | Cache miss on every run because `timestamp` or `steps_taken` is in the input | Pass a custom `key_func` / `keyFunc` that extracts only stable cache-key fields. |
| Setting `recursion_limit` too low for multi-tool agents | Both | Legitimate 6-step tool calls abort mid-workflow | Remember each agent->tool->agent cycle consumes 2 supersteps; set `recursion_limit >= 2 * max_tool_rounds + 5`. |
| Importing `InMemoryCache` from `@langchain/langgraph` in TS | TypeScript | `SyntaxError: does not provide an export named 'InMemoryCache'` | Import `InMemoryCache` from `@langchain/langgraph-checkpoint`. |

---

## 8. When to Use (and When NOT to Use)
- **Use `recursion_limit` + State Budgets + `CachePolicy` When:** Running cyclic tool-calling agents, multi-agent loops, or expensive retrieval/enrichment nodes in production.
- **Simplify When:** Your graph is a short, acyclic 2-step DAG (`START -> a -> b -> END`) with no loops—a fixed `recursion_limit` safety net is enough without state-level budget tracking.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `recursion_limit` and a state-level token/step budget?</summary>

- **Concise Answer:** `recursion_limit` / `recursionLimit` is a hard Pregel superstep cap that throws `GraphRecursionError`, whereas a state-level budget lets conditional edges route to a graceful summary node before failing.
- **Go Deeper:** Always pair both—state budgets handle expected exhaustion gracefully, while `recursion_limit` acts as an unbreakable circuit breaker against bugs.
- **Common Trap:** Assuming `recursion_limit` counts LLM tokens—it counts Pregel supersteps, not tokens.
</details>

<details>
<summary>2. [Intermediate] How does node-level `CachePolicy` work when a graph is compiled with `cache=...`?</summary>

- **Concise Answer:** Before executing a node with a `CachePolicy`, LangGraph computes a cache key from the node's input (or `key_func`) and checks the `BaseCache` store; on a hit within `ttl`, it returns the cached output without running the node.
- **Go Deeper:** Using a shared Redis `BaseCache` across stateless workers prevents duplicate expensive tool/LLM calls across the entire fleet.
- **Common Trap:** Caching a node that must perform a fresh side effect (like sending an email or charging a card) on every run.
</details>

<details>
<summary>3. [Advanced] Why might `CachePolicy` have a 0% hit rate on a `StateGraph` node if you don't specify `key_func`?</summary>

- **Concise Answer:** Because the default key hashes the entire state passed to the node; if state includes per-run fields like `request_id`, `messages` history, or `steps_taken`, every invocation produces a different key.
- **Go Deeper:** Specify `CachePolicy(key_func=lambda s: s["query"], ttl=300)` (or `cachePolicy: { keyFunc, ttl }`) so only the semantically relevant fields form the cache key.
- **Common Trap:** Setting `ttl=None` on unbounded user queries in `InMemoryCache`, causing unbounded RAM growth.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Scaling and Concurrency](./06-scaling-and-concurrency.md) | [Module Index](./README.md) | [Next: Queue-Based Execution with Redis](./08-queue-based-execution-with-redis.md)
