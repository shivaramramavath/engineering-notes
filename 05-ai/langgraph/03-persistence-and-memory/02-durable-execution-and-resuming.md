# Durable Execution and Resuming (Dual-Language Framework Note)

> Make multi-step workflows crash-safe using superstep checkpointing and `@task` / `task` idempotency, then resume failed runs from the last completed superstep with `invoke(None, config)` / `invoke(null, config)`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-checkpointers.md`](./00-checkpointers.md), [`../01-core/00-graph-api-vs-functional-api.md`](../01-core/00-graph-api-vs-functional-api.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** **Durable execution** means a workflow can crash mid-run (network timeout, OOM, pod restart) and resume from the exact point of failure without repeating already-succeeded side effects.
- **How LangGraph Achieves It:**
  1. **Superstep Checkpointing:** After each node/superstep completes, state updates are persisted to the checkpointer. Calling `invoke(None, config)` (Python) or `invoke(null, config)` (TS) resumes from the latest checkpoint's `.next` nodes.
  2. **`@task` / `task` Replay:** Any non-deterministic or side-effectful operation (payment charge, email send, LLM call, `uuid4()`) inside a node or `@entrypoint` should be wrapped in `@task` (Python) or `task(...)` (TS). Its return value is recorded in the checkpoint's pending writes; if the node is replayed, `@task` returns the cached result instead of re-executing.
- **Setup Reference:** Package installation and environment configuration live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant G as Compiled Graph
    participant T as @task / task (charge_payment)
    participant N2 as Node 2 (fulfill)
    participant CP as Checkpointer

    App->>G: invoke(initial_state, thread_id="order-42")
    G->>T: Execute charge_payment("42")
    T-->>G: "rcpt-42-ok" (api_calls=1)
    G->>CP: Save superstep 1 (receipt="rcpt-42-ok", next=("fulfill",))
    G->>N2: Execute fulfill()
    N2--xG: RuntimeError("Transient warehouse timeout")

    Note over App,CP: Process restarts / retries on same thread_id
    App->>G: invoke(None / null, thread_id="order-42")
    G->>CP: Load checkpoint (next=("fulfill",))
    G->>N2: Resume directly at fulfill() (charge_payment NOT re-run)
    N2-->>G: status="fulfilled:rcpt-42-ok"
    G-->>App: Final state (api_calls still 1)
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.func import task
from langgraph.checkpoint.memory import InMemorySaver


class JobState(TypedDict):
    order_id: str
    receipt: str
    status: str


api_calls = 0
process_attempts = 0


@task
def charge_payment(order_id: str) -> str:
    global api_calls
    api_calls += 1
    return f"rcpt-{order_id}-ok"


def step_charge(state: JobState) -> dict:
    # @task caches its result in the checkpoint; on replay it is NOT re-executed
    receipt = charge_payment(state["order_id"]).result()
    return {"receipt": receipt}


def step_fulfill(state: JobState) -> dict:
    global process_attempts
    process_attempts += 1
    if process_attempts == 1:
        raise RuntimeError("Transient warehouse timeout")
    return {"status": f"fulfilled:{state['receipt']}"}


builder = StateGraph(JobState)
builder.add_node("charge", step_charge)
builder.add_node("fulfill", step_fulfill)
builder.add_edge(START, "charge")
builder.add_edge("charge", "fulfill")
builder.add_edge("fulfill", END)

app = builder.compile(checkpointer=InMemorySaver())
cfg = {"configurable": {"thread_id": "order-42"}}

try:
    app.invoke({"order_id": "42", "receipt": "", "status": "pending"}, cfg)
except RuntimeError as exc:
    print("Run 1 crashed:", exc)

snap = app.get_state(cfg)
print("Paused/failed before next:", snap.next, "| receipt saved:", snap.values["receipt"])

# Resume from last successful superstep with None input
res = app.invoke(None, cfg)
print("Run 2 resumed result:", res)
print("Total charge_payment API calls:", api_calls, "| fulfill attempts:", process_attempts)
```

**Observed Output (Python, scratch-verified):**
```text
Run 1 crashed: Transient warehouse timeout
Paused/failed before next: ('fulfill',) | receipt saved: rcpt-42-ok
Run 2 resumed result: {'order_id': '42', 'receipt': 'rcpt-42-ok', 'status': 'fulfilled:rcpt-42-ok'}
Total charge_payment API calls: 1 | fulfill attempts: 2
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, StateGraph, START, END, MemorySaver, task } from "@langchain/langgraph";

const JobState = Annotation.Root({
  orderId: Annotation<string>(),
  receipt: Annotation<string>(),
  status: Annotation<string>(),
});

let apiCalls = 0;
let processAttempts = 0;

const chargePayment = task("chargePayment", async (orderId: string) => {
  apiCalls += 1;
  return `rcpt-${orderId}-ok`;
});

const stepCharge = async (state: typeof JobState.State) => {
  const receipt = await chargePayment(state.orderId);
  return { receipt };
};

const stepFulfill = (state: typeof JobState.State) => {
  processAttempts += 1;
  if (processAttempts === 1) {
    throw new Error("Transient warehouse timeout");
  }
  return { status: `fulfilled:${state.receipt}` };
};

const app = new StateGraph(JobState)
  .addNode("charge", stepCharge)
  .addNode("fulfill", stepFulfill)
  .addEdge(START, "charge")
  .addEdge("charge", "fulfill")
  .addEdge("fulfill", END)
  .compile({ checkpointer: new MemorySaver() });

const cfg = { configurable: { thread_id: "order-42" } };

try {
  await app.invoke({ orderId: "42", receipt: "", status: "pending" }, cfg);
} catch (err) {
  console.log("Run 1 crashed:", (err as Error).message);
}

const snap = await app.getState(cfg);
console.log("Paused/failed before next:", snap.next, "| receipt saved:", snap.values.receipt);

const res = await app.invoke(null, cfg);
console.log("Run 2 resumed result:", res);
console.log("Total chargePayment API calls:", apiCalls, "| fulfill attempts:", processAttempts);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Run 1 crashed: Transient warehouse timeout
Paused/failed before next: [ 'fulfill' ] | receipt saved: rcpt-42-ok
Run 2 resumed result: {
  orderId: '42',
  receipt: 'rcpt-42-ok',
  status: 'fulfilled:rcpt-42-ok'
}
Total chargePayment API calls: 1 | fulfill attempts: 2
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Task Definition** | `@task` decorator (`langgraph.func`) | `task("name", fn)` (`@langchain/langgraph`) | TS requires an explicit string name for the task. |
| **Task Invocation** | `my_task(arg).result()` (sync) / `await my_task(arg)` (async) | `await myTask(arg)` | Python sync `@task` returns a `Future` needing `.result()`. |
| **Resume Input** | `app.invoke(None, config)` | `await app.invoke(null, config)` | Passing `{}` instead of `None`/`null` starts a new input turn instead of resuming `.next`. |
| **Feature Parity** | Full | Full | Identical superstep checkpointing and task-level replay caching. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Combine `BaseCheckpointSaver` (for durability) with `RetryPolicy` on nodes (for automatic transient-error retries before surfacing a crash) and idempotency keys (`order_id`) at external API boundaries.
- **Caching & Queues:** For long-running background jobs, enqueue the `(thread_id, input)` job in a Redis-backed worker queue so worker restarts automatically call `invoke(None, config)` / `invoke(null, config)` to resume.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `{}` instead of `None`/`null` on resume | Both | Graph restarts from `START` instead of resuming `.next` | Pass `None` (Python) or `null` (TS) to resume a crashed/paused thread. |
| Calling `charge_payment(id)` without `.result()` in sync Python | Python | `receipt` is a `SyncAsyncFuture` object, fails msgpack serialization | Always call `.result()` (or `await` in async nodes) on `@task` calls. |
| Placing non-deterministic logic (`random`, `datetime.now()`) outside `@task` | Both | Replay produces different values than the original run | Wrap non-deterministic calls or side effects in `@task` / `task`. |
| Using `InMemorySaver` in multi-pod production | Both | Pod restart loses all checkpoints, making `invoke(None, cfg)` start from scratch | Use `PostgresSaver` or `RedisSaver` in production. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Workflows span multiple external API calls, LLM steps, or long-running jobs where partial progress must survive crashes or restarts.
- **Avoid / Simplify When:**
  - Single-step idempotent requests where retrying the entire HTTP call from scratch is cheaper than checkpointing.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `app.invoke({}, cfg)` and `app.invoke(None, cfg)`?</summary>

- **Concise Answer:** `invoke(None, cfg)` (or `null` in TS) resumes execution from the latest checkpoint's `.next` nodes without injecting new input, whereas `invoke({}, cfg)` starts a new superstep from `START`.
- **Go Deeper:** If a graph crashed at node 2 of 3, `invoke(None, cfg)` picks up at node 2; `invoke({}, cfg)` would re-enter at `START`.
- **Common Trap:** Passing an empty dict `{}` when trying to resume a failed or interrupted run.
</details>

<details>
<summary>2. [Intermediate] Why use `@task` / `task` inside a `StateGraph` node if `StateGraph` already checkpoints between nodes?</summary>

- **Concise Answer:** `StateGraph` checkpoints *between* nodes. If a node makes two external calls or calls `interrupt()` mid-node, `@task` caches each sub-step's result so replaying the node does not repeat already-completed calls.
- **Go Deeper:** `@task` writes its output to the checkpoint's pending writes keyed by task invocation order.
- **Common Trap:** Assuming a node is atomic—if a node crashes halfway through or is interrupted, the entire node re-runs from its first line on resume.
</details>

<details>
<summary>3. [Advanced] What happens if you reorder two `@task` calls in code while a thread is paused in production?</summary>

- **Concise Answer:** Replay matching relies on deterministic execution order; changing task order between deployments can cause a mismatch or re-execution of the wrong cached write.
- **Go Deeper:** Version your graph/worker deployments or drain in-flight threads before deploying breaking node changes.
- **Common Trap:** Deploying non-backward-compatible node refactors over live long-lived checkpoints.
</details>

---

## 10. Further Reading
- [Official Python Durable Execution Docs](https://langchain-ai.github.io/langgraph/concepts/durable_execution/)
- [Official TypeScript/JS Persistence & Functional API Docs](https://langchain-ai.github.io/langgraphjs/concepts/persistence/)

---

**Navigation:** [Prev: Threads and Multi-Tenancy](./01-threads-and-multi-tenancy.md) | [Module Index](./README.md) | [Next: Interrupts and Resume Patterns](./03-interrupts-and-resume-patterns.md)
