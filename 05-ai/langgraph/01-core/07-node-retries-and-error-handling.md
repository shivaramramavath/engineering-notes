# Node Retries & Error Handling (Dual-Language Framework Note)

> Configure `RetryPolicy` for transient failures (network blips, 429/503) while routing permanent failures into structured error state for deterministic fallbacks.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`./06-recursion-limits-and-termination.md`](./06-recursion-limits-and-termination.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, Node 22+ (verified on Node 24.11.1) |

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
- **What It Is:** `RetryPolicy` attaches exponential-backoff retry behavior directly to a LangGraph node (`add_node(..., retry_policy=RetryPolicy(...))` in Python; `addNode(..., { retryPolicy: { ... } })` in TypeScript).
- **Transient vs Permanent Failures:**
  - **Transient failures** (HTTP 429 rate limits, 502/503/504, socket timeouts) are worth retrying with backoff and jitter via `RetryPolicy(..., retry_on=...)`.
  - **Permanent failures** (HTTP 400/401/403, schema validation errors, missing required records) should **not** be retried. Instead, filter them out in `retry_on` / `retryOn` and capture them as **structured error state** (e.g., `error: { code, message, retryable }`) so conditional edges can route to a fallback or human-escalation node.
- **Setup Reference:** Environment setup and shared provider interfaces live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    S(["START"]) --> N["flaky_api node"]
    N -- "TransientError & attempts < maxAttempts" --> R["RetryPolicy backoff + retry"]
    R --> N
    N -- "Success" --> E(["END"])
    N -- "PermanentError caught -> structured error state" --> C{"state.error != null?"}
    C -- "Yes" --> F["fallback node"] --> E
    C -- "No" --> E
```

---

## 3. Python Implementation
> **Setup:** Uses `langgraph.types.RetryPolicy` in `langgraph 1.3.3`.

```python
from typing import Literal, Optional
from typing_extensions import TypedDict

from langgraph.graph import StateGraph, START, END
from langgraph.types import RetryPolicy


class TransientError(Exception):
    pass


class PermanentError(Exception):
    pass


class JobState(TypedDict):
    mode: Literal["transient_then_ok", "permanent_fail"]
    attempts: int
    result: Optional[str]
    error: Optional[dict]


call_counts = {"transient_then_ok": 0, "permanent_fail": 0}


def flaky_api(state: JobState) -> dict:
    mode = state["mode"]
    call_counts[mode] += 1
    attempt = call_counts[mode]

    if mode == "transient_then_ok":
        if attempt < 3:
            raise TransientError(f"503 Service Unavailable (attempt {attempt})")
        return {"attempts": attempt, "result": "ok", "error": None}

    # Permanent failure: catch and record structured error state instead of retrying
    try:
        raise PermanentError("400 Invalid API key")
    except PermanentError as exc:
        return {
            "attempts": attempt,
            "result": None,
            "error": {"code": "PERMANENT_AUTH_ERROR", "message": str(exc), "retryable": False},
        }


def fallback_node(state: JobState) -> dict:
    return {"result": f"fallback_used ({state['error']['code']})"}


def route_after_api(state: JobState) -> Literal["fallback", "__end__"]:
    return "fallback" if state.get("error") else END


builder = StateGraph(JobState)
builder.add_node(
    "flaky_api",
    flaky_api,
    retry_policy=RetryPolicy(
        max_attempts=3,
        initial_interval=0.05,
        backoff_factor=2.0,
        jitter=False,
        retry_on=lambda exc: isinstance(exc, TransientError),
    ),
)
builder.add_node("fallback", fallback_node)
builder.add_edge(START, "flaky_api")
builder.add_conditional_edges("flaky_api", route_after_api)
builder.add_edge("fallback", END)
graph = builder.compile()

ok_res = graph.invoke({"mode": "transient_then_ok", "attempts": 0, "result": None, "error": None})
print("Transient recovered:", ok_res)

fail_res = graph.invoke({"mode": "permanent_fail", "attempts": 0, "result": None, "error": None})
print("Permanent structured error:", fail_res)
```

**Observed Output (Python, scratch-verified):**
```text
Transient recovered: {'mode': 'transient_then_ok', 'attempts': 3, 'result': 'ok', 'error': None}
Permanent structured error: {'mode': 'permanent_fail', 'attempts': 1, 'result': 'fallback_used (PERMANENT_AUTH_ERROR)', 'error': {'code': 'PERMANENT_AUTH_ERROR', 'message': '400 Invalid API key', 'retryable': False}}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `retryPolicy` in `StateGraph.addNode()` with `@langchain/langgraph 1.8.0`.

```typescript
import { StateGraph, Annotation, START, END } from "@langchain/langgraph";

class TransientError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "TransientError";
  }
}

class PermanentError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "PermanentError";
  }
}

interface StructuredError {
  code: string;
  message: string;
  retryable: boolean;
}

const JobState = Annotation.Root({
  mode: Annotation<"transient_then_ok" | "permanent_fail">(),
  attempts: Annotation<number>({ reducer: (_a, b) => b, default: () => 0 }),
  result: Annotation<string | null>({ reducer: (_a, b) => b, default: () => null }),
  error: Annotation<StructuredError | null>({ reducer: (_a, b) => b, default: () => null }),
});

const callCounts: Record<string, number> = { transient_then_ok: 0, permanent_fail: 0 };

const graph = new StateGraph(JobState)
  .addNode(
    "flaky_api",
    (state) => {
      callCounts[state.mode] += 1;
      const attempt = callCounts[state.mode];

      if (state.mode === "transient_then_ok") {
        if (attempt < 3) {
          throw new TransientError(`503 Service Unavailable (attempt ${attempt})`);
        }
        return { attempts: attempt, result: "ok", error: null };
      }

      try {
        throw new PermanentError("400 Invalid API key");
      } catch (err) {
        return {
          attempts: attempt,
          result: null,
          error: {
            code: "PERMANENT_AUTH_ERROR",
            message: err instanceof Error ? err.message : String(err),
            retryable: false,
          },
        };
      }
    },
    {
      retryPolicy: {
        maxAttempts: 3,
        initialInterval: 50,
        backoffFactor: 2,
        jitter: false,
        retryOn: (err) => err instanceof TransientError,
        logWarning: false,
      },
    }
  )
  .addNode("fallback", (state) => ({
    result: `fallback_used (${state.error?.code})`,
  }))
  .addEdge(START, "flaky_api")
  .addConditionalEdges("flaky_api", (state) => (state.error ? "fallback" : END))
  .addEdge("fallback", END)
  .compile();

const okRes = await graph.invoke({ mode: "transient_then_ok" });
console.log("Transient recovered:", JSON.stringify(okRes));

const failRes = await graph.invoke({ mode: "permanent_fail" });
console.log("Permanent structured error:", JSON.stringify(failRes));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Transient recovered: {"mode":"transient_then_ok","attempts":3,"result":"ok","error":null}
Permanent structured error: {"mode":"permanent_fail","attempts":1,"result":"fallback_used (PERMANENT_AUTH_ERROR)","error":{"code":"PERMANENT_AUTH_ERROR","message":"400 Invalid API key","retryable":false}}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Policy Type** | `RetryPolicy(...)` dataclass (`langgraph.types`) | `RetryPolicy` plain object in `addNode` options | Full parity on fields (`max_attempts`/`maxAttempts`, `backoff_factor`/`backoffFactor`, `jitter`, `retry_on`/`retryOn`) |
| **Time Units** | **Seconds** (`initial_interval=0.5`, `max_interval=128.0`) | **Milliseconds** (`initialInterval: 500`, `maxInterval: 128000`) | **Critical gotcha:** passing `500` in Python sleeps for 500 seconds! |
| **Default `max_attempts`** | `3` | `3` | Both include the initial attempt (1 initial + 2 retries) |
| **Feature Parity** | Full | Full | Identical retry semantics per node |

---

## 6. Interfaces, Swappability & Caching
- **Swappable HTTP/LLM Clients:** Keep external API calls behind an interface (`Protocol` in Python, `interface` in TypeScript) so tests can inject deterministic transient/permanent errors without hitting live APIs.
- **Structured Error State & Serialization:** Store errors as plain JSON/msgpack-serializable dicts/objects (`{ code, message, retryable }`), never raw `Exception` / `Error` instances, so checkpointers with `LANGGRAPH_STRICT_MSGPACK=true` can persist them safely.
- **Caching Interaction:** Failed/retried node attempts are **not** written to `CachePolicy` caches; only a successful node return value is cached.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing milliseconds to Python `initial_interval` | Python | Node appears hung for minutes between retries | Use seconds in Python (`0.5`), milliseconds in TypeScript (`500`) |
| Retrying `400 Bad Request` or `401 Unauthorized` | Both | Wasted latency and identical failures 3x in a row | Provide a strict `retry_on` / `retryOn` predicate for transient errors only |
| Putting raw `Exception` objects into graph state | Both | Checkpointer serialization fails (`LANGGRAPH_STRICT_MSGPACK=true`) | Convert exceptions into plain serializable error dicts (`code`, `message`, `retryable`) |
| Non-idempotent side effects inside a retried node | Both | Duplicate emails, charges, or DB inserts on retry | Wrap side effects in idempotency keys or move them to a separate downstream node |

---

## 8. When to Use (and When NOT to Use)
- **Use `RetryPolicy` When:** Calling external HTTP APIs, databases, vector stores, or LLM providers that can fail transiently (`429`, `503`, timeouts).
- **Use Structured Error State When:** Downstream nodes or users need a graceful fallback, partial result, or actionable error code instead of a crashed graph run.
- **Avoid `RetryPolicy` When:** Failures are deterministic (bad user input, schema mismatch) or when the node performs non-idempotent writes without an idempotency key.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between `initial_interval` in Python vs `initialInterval` in TypeScript `RetryPolicy`?</summary>

- **Concise Answer:** Python `RetryPolicy` uses **seconds** (default `0.5`), whereas TypeScript `RetryPolicy` uses **milliseconds** (default `500`).
- **Go Deeper:** Both default to `backoff_factor=2.0`, `max_attempts=3`, `jitter=True`, and `max_interval=128.0` (seconds) / `128000` (ms).
- **Common Trap:** Copy-pasting `initialInterval: 500` into Python as `initial_interval=500`, causing an 8-minute sleep before the first retry.
</details>

<details>
<summary>2. [Intermediate] How should you handle permanent vs transient errors in a LangGraph node?</summary>

- **Concise Answer:** Let transient errors raise so `RetryPolicy` (filtered via `retry_on` / `retryOn`) retries them automatically; catch permanent errors inside the node and return a serializable structured `error` object in state so conditional edges can route to a fallback node.
- **Go Deeper:** Keeping `retry_on` selective avoids burning latency on 4xx errors, while structured error state keeps the graph resilient and inspectable in checkpoints.
- **Common Trap:** Storing the raw `Exception` instance in state, which breaks msgpack/JSON checkpoint serialization.
</details>

<details>
<summary>3. [Advanced] Does `RetryPolicy` increment `recursion_limit` supersteps on each retry?</summary>

- **Concise Answer:** No. Node-level retries execute within the same Pregel task attempt before the superstep completes and commits its state update.
- **Go Deeper:** By contrast, graph-level retry loops (routing `node -> node` via an edge) *do* advance supersteps and count against `recursion_limit`.
- **Common Trap:** Using a graph cycle to retry a flaky HTTP call instead of `RetryPolicy`, which pollutes checkpoint history and consumes `recursion_limit`.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Recursion Limits & Termination](./06-recursion-limits-and-termination.md) | [Module Index](./README.md) | [Next: Caching & Deferred Nodes](./08-caching-and-deferred-nodes.md)
