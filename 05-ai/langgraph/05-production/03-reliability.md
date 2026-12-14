# Reliability (Dual-Language Framework Note)

> Make LangGraph workflows resilient to transient failures and timeouts using `RetryPolicy`, idempotent `@task` / `task` wrappers, `asyncio.wait_for` / `AbortSignal.timeout`, and dead-letter queues (DLQ) for unrecoverable payloads.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-persistence-and-memory/02-durable-execution-and-resuming.md`](../03-persistence-and-memory/02-durable-execution-and-resuming.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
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
- **What It Is:** A defense-in-depth reliability stack for LangGraph nodes:
  1. **`RetryPolicy`:** Automatically retries transient node errors (e.g., HTTP 503, rate limits) with exponential backoff.
  2. **Idempotent `@task` / `task`:** Checkpoints side-effect results so if a node retries or resumes from an `interrupt()` (which re-executes the node from its start), already-completed side effects are replayed from the checkpoint rather than executed twice.
  3. **Hard Timeouts:** `asyncio.wait_for` (Python) and `AbortSignal.timeout` (TypeScript) bound external I/O so hung APIs don't exhaust worker pools.
  4. **Dead-Letter Queue (DLQ):** Captures unrecoverable or timed-out items in a structured `dlq` state list / external queue instead of crashing an entire batch.
- **Why It Exists:** LLM and tool APIs fail transiently, hang indefinitely, or hit permanent payload errors. Without bounded timeouts, idempotency, and a DLQ, retries either duplicate charges/emails or drop failed jobs silently.
- **Setup Reference:** Durable execution fundamentals live in [`../03-persistence-and-memory/02-durable-execution-and-resuming.md`](../03-persistence-and-memory/02-durable-execution-and-resuming.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start([START]) --> Charge["charge node<br/>RetryPolicy(max=3)"]
    Charge -->|Transient 503| Charge
    Charge -->|Success| Task["@task / task<br/>charge_once (idempotent)"]
    Task --> Dispatch["dispatch node<br/>asyncio.wait_for / AbortSignal.timeout"]
    Dispatch -->|Within timeout| Done([END: dispatched])
    Dispatch -->|Timeout / Permanent Error| DLQ["Record in DLQ<br/>(state / Redis queue)"]
    DLQ --> EndDLQ([END: dead_lettered])
```

---

## 3. Python Implementation
> **Setup:** Uses `langgraph.types.RetryPolicy`, `langgraph.func.task`, and `asyncio.wait_for` with `InMemorySaver`.

```python
from __future__ import annotations

import asyncio
from typing import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.func import task
from langgraph.graph import END, START, StateGraph
from langgraph.types import RetryPolicy


class PaymentState(TypedDict):
    order_id: str
    status: str
    dlq: list[dict]


attempts = 0
side_effect_calls = 0


@task
async def charge_once(order_id: str) -> str:
    global side_effect_calls
    side_effect_calls += 1
    return f"charged:{order_id}"


async def flaky_gateway_node(state: PaymentState) -> dict:
    global attempts
    attempts += 1
    if attempts < 2:
        raise ConnectionError("transient 503 from payment gateway")

    # Bound external call with asyncio.wait_for + idempotent @task
    receipt = await asyncio.wait_for(charge_once(state["order_id"]), timeout=1.0)
    return {"status": receipt}


async def safe_dispatch_node(state: PaymentState) -> dict:
    try:
        await asyncio.wait_for(asyncio.sleep(0.05), timeout=0.01)
        return {"status": "dispatched"}
    except TimeoutError:
        dlq_entry = {"order_id": state["order_id"], "reason": "dispatch_timeout"}
        return {"status": "dead_lettered", "dlq": [*state["dlq"], dlq_entry]}


async def main() -> None:
    builder = StateGraph(PaymentState)
    builder.add_node(
        "charge",
        flaky_gateway_node,
        retry_policy=RetryPolicy(max_attempts=3, initial_interval=0.01, retry_on=ConnectionError),
    )
    builder.add_node("dispatch", safe_dispatch_node)
    builder.add_edge(START, "charge")
    builder.add_edge("charge", "dispatch")
    builder.add_edge("dispatch", END)

    graph = builder.compile(checkpointer=InMemorySaver())
    out = await graph.ainvoke(
        {"order_id": "ORD-99", "status": "pending", "dlq": []},
        config={"configurable": {"thread_id": "pay-99"}},
    )
    print("Attempts:", attempts, "Side-effect calls:", side_effect_calls)
    print("Final status:", out["status"], "DLQ:", out["dlq"])


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
Attempts: 2 Side-effect calls: 1
Final status: dead_lettered DLQ: [{'order_id': 'ORD-99', 'reason': 'dispatch_timeout'}]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `retryPolicy` on `addNode`, `task` from `@langchain/langgraph`, and `AbortSignal.timeout` with `MemorySaver`.

```typescript
import { Annotation, END, MemorySaver, START, StateGraph, task } from "@langchain/langgraph";

const PaymentState = Annotation.Root({
  orderId: Annotation<string>(),
  status: Annotation<string>(),
  dlq: Annotation<Array<{ orderId: string; reason: string }>>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
});

let attempts = 0;
let sideEffectCalls = 0;

const chargeOnce = task("chargeOnce", async (orderId: string) => {
  sideEffectCalls += 1;
  return `charged:${orderId}`;
});

const flakyGatewayNode = async (state: typeof PaymentState.State) => {
  attempts += 1;
  if (attempts < 2) {
    throw new Error("transient 503 from payment gateway");
  }
  // Bound external call with AbortSignal.timeout + idempotent task()
  const signal = AbortSignal.timeout(1000);
  const receipt = await Promise.race([
    chargeOnce(state.orderId),
    new Promise<never>((_, reject) => {
      signal.addEventListener("abort", () => reject(new Error("charge_timeout")), { once: true });
    }),
  ]);
  return { status: receipt };
};

const safeDispatchNode = async (state: typeof PaymentState.State) => {
  try {
    const signal = AbortSignal.timeout(10);
    await new Promise<void>((resolve, reject) => {
      const timer = setTimeout(resolve, 50);
      signal.addEventListener(
        "abort",
        () => {
          clearTimeout(timer);
          reject(new Error("dispatch_timeout"));
        },
        { once: true }
      );
    });
    return { status: "dispatched" };
  } catch (err) {
    const reason = err instanceof Error ? err.message : "unknown_error";
    return {
      status: "dead_lettered",
      dlq: [{ orderId: state.orderId, reason }],
    };
  }
};

const graph = new StateGraph(PaymentState)
  .addNode("charge", flakyGatewayNode, {
    retryPolicy: {
      maxAttempts: 3,
      initialInterval: 10,
      retryOn: (err) => err instanceof Error && err.message.includes("503"),
    },
  })
  .addNode("dispatch", safeDispatchNode)
  .addEdge(START, "charge")
  .addEdge("charge", "dispatch")
  .addEdge("dispatch", END)
  .compile({ checkpointer: new MemorySaver() });

const out = await graph.invoke(
  { orderId: "ORD-99", status: "pending", dlq: [] },
  { configurable: { thread_id: "pay-99" } }
);

console.log("Attempts:", attempts, "Side-effect calls:", sideEffectCalls);
console.log("Final status:", out.status, "DLQ:", out.dlq);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Retrying task "charge" after 405.10ms (attempt 1) after Error: Error: transient 503 from payment gateway
Attempts: 2 Side-effect calls: 1
Final status: dead_lettered DLQ: [ { orderId: 'ORD-99', reason: 'dispatch_timeout' } ]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Retry Configuration** | `retry_policy=RetryPolicy(max_attempts=3, initial_interval=0.01, retry_on=...)` | `{ retryPolicy: { maxAttempts: 3, initialInterval: 10, retryOn: fn } }` | `initial_interval` is in **seconds** in Python vs **milliseconds** in TypeScript. |
| **Task Decorator / Wrapper** | `@task` (`langgraph.func`) | `task("name", fn)` (`@langchain/langgraph`) | TS requires an explicit string task name as the first argument. |
| **Timeout Primitive** | `asyncio.wait_for(coro, timeout=...)` | `AbortSignal.timeout(ms)` | Pass `signal` directly to `fetch(..., { signal })` in real TS HTTP calls. |
| **Feature Parity** | Full | Full | Both support node-level retry policies and checkpointed task idempotency. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap dead-letter persistence behind a `DeadLetterQueue` (`Protocol` / `interface`) so tests append to state/memory while production pushes failed payloads to a Redis list/stream (`LPUSH` / `XADD`) or SQS queue for replay.
- **Caching & Queues:** Combine `RetryPolicy` for fast transient blips (< 5s) with a Redis-backed DLQ for long outages so worker threads stay free.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Mixing sync `@task` with `asyncio.to_thread(fn().result)` inside an `async` node | Python | `asyncio.exceptions.InvalidStateError: Result is not set.` | Define `@task` as `async def` and `await` it directly inside `async` nodes. |
| Confusing `initial_interval` units between Python and TS | Both | TS retries in 10s instead of 10ms, or Python retries in 10s | Remember: Python `RetryPolicy` uses **seconds**; TS `retryPolicy` uses **milliseconds**. |
| Retrying non-retryable errors (`ValueError`, HTTP 400, auth errors) | Both | Wastes latency and quota retrying deterministic failures | Filter with `retry_on` / `retryOn` to retry only transient network/429/5xx errors. |
| Placing side effects before `interrupt()` without `@task` / `task` | Both | Resuming via `Command(resume=...)` re-executes the node from its start and duplicates the side effect | Wrap side effects in `@task` / `task` or move them after `interrupt()`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Calling external payment, email, database, or LLM APIs from LangGraph nodes in production.
- **Avoid / Simplify When:** Running pure in-memory transformations (string formatting, routing)—no `RetryPolicy` or `@task` overhead is needed.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should `RetryPolicy` filter exceptions with `retry_on` / `retryOn` instead of retrying all errors?</summary>

- **Concise Answer:** Deterministic errors like `ValueError`, schema validation failures, or HTTP 400/401 will fail on every attempt; retrying them wastes latency, tokens, and worker capacity.
- **Go Deeper:** Restrict `retry_on` to transient failures (`TimeoutError`, `ConnectionError`, HTTP 429/502/503/504) and route permanent failures straight to a DLQ or error state.
- **Common Trap:** Using default catch-all retries on tool nodes that raise validation errors on bad LLM arguments.
</details>

<details>
<summary>2. [Intermediate] How do `@task` / `task` and `Command(resume=...)` interact in LangGraph?</summary>

- **Concise Answer:** When a node resumes via `Command(resume=...)`, LangGraph re-executes that node from its start. Wrapping side effects in `@task` / `task` checkpoints their return value so they are replayed from the checkpoint instead of re-executed.
- **Go Deeper:** The same applies to node retries or crash recovery—`charge_once` ran once even though `flaky_gateway_node` or a post-task step could retry.
- **Common Trap:** Assuming `interrupt()` pauses at the exact line of code like a Python generator/coroutine without re-running earlier lines in the node.
</details>

<details>
<summary>3. [Advanced] When should a failure be retried in-graph via `RetryPolicy` vs routed to a Dead-Letter Queue (DLQ)?</summary>

- **Concise Answer:** Retry in-graph for short-lived transient blips (milliseconds to a few seconds); route to a DLQ when `max_attempts` is exhausted, a hard timeout fires, or a permanent payload error occurs so the worker can move on.
- **Go Deeper:** In batch or queue-driven LangGraph workers, a single poisoned message without a DLQ causes infinite redelivery loops and head-of-line blocking.
- **Common Trap:** Raising an unhandled exception in a background worker without a DLQ, causing the queue consumer to crash-loop on the same `thread_id`.
</details>

---

## 10. Further Reading
- [LangGraph Python Durable Execution & Tasks](https://langchain-ai.github.io/langgraph/concepts/durable_execution/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Observability and Tracing](./02-observability-and-tracing.md) | [Module Index](./README.md) | [Next: Security](./04-security.md)
