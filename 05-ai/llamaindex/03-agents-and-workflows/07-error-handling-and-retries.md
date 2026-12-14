# Error Handling, Retries & Timeouts in Workflows (Dual-Language Framework Note)

> Harden LlamaIndex workflows against transient LLM/tool failures and malformed inputs using `retry_policy` (`wait_fixed` / `stop_after_attempt`), `Workflow(timeout=...)` (`WorkflowTimeoutError`), typed `StopEvent` error payloads, and Pydantic/Zod input validation.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/03-setup-python.md](../00-setup/03-setup-python.md), [00-setup/04-setup-typescript.md](../00-setup/04-setup-typescript.md), [00-setup/05-provider-interface-and-fake-llm-and-embedder.md](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `E:\Learning\LI-scratch\`) |
| **Python Baseline** | `llama-index-workflows >= 2.26.1`, `pydantic >= 2.x`, Python 3.12+ |
| **TypeScript Baseline** | `@llamaindex/workflow >= 1.1.24`, `zod >= 3.x / 4.x`, Node 22+ / 24 LTS |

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
- **What It Is:** Four complementary reliability layers for agentic workflows:
  1. **Schema Validation:** Reject malformed tool/start arguments immediately with Pydantic (Python) or Zod `safeParse` (TS) before wasting an LLM or DB call.
  2. **Step Retries:** Automatically retry transient failures (`503`, rate limits, network blips) with bounded attempts and backoff (`@step(retry_policy=retry_policy(...))` in Python; explicit `withRetry` wrapper in TS).
  3. **Timeout Bounds:** Cap total workflow runtime (`Workflow(timeout=...)` -> `WorkflowTimeoutError` in Python; `AbortController` / `Promise.race` in TS) so hung tools never exhaust worker pools.
  4. **Structured `StopEvent` Error Payloads:** Return typed error objects (`{"status": "error", "code": ...}`) from `StopEvent` for expected business/validation failures rather than crashing the caller with raw stack traces.
- **Setup Reference:** Provider interfaces, `MockLLM` / fake embedders, and `.env` (`MODEL_NAME`) setup live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start[StartEvent / Tool Input] --> Validate{Pydantic / Zod<br/>Validation}
    Validate -- Invalid --> ErrStop["StopEvent(status='error', code='VALIDATION_ERROR')"]
    Validate -- Valid --> Step["Flaky Step (with RetryPolicy)"]
    Step -- "Transient Error (attempt < max)" --> Backoff[Wait / Backoff] --> Step
    Step -- "Success" --> OkStop["StopEvent(status='ok', data=...)"]
    Step -- "Exceeds Workflow(timeout=...)" --> Timeout["WorkflowTimeoutError / AbortError"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-workflows` (`retry_policy`, `wait_fixed`, `stop_after_attempt`, `WorkflowTimeoutError`) and `pydantic`; shared setup lives in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

Note: `ConstantDelayRetryPolicy` is deprecated in `llama-index-workflows >= 2.26.x`; use `retry_policy(wait=wait_fixed(...), stop=stop_after_attempt(...))` (or `wait_random_exponential`).

```python
import asyncio
from pydantic import BaseModel, Field, ValidationError
from workflows import Workflow, step
from workflows.events import Event, StartEvent, StopEvent
from workflows.retry_policy import retry_policy, stop_after_attempt, wait_fixed


class ToolArgs(BaseModel):
    query: str = Field(min_length=2)
    top_k: int = Field(ge=1, le=20)


class FetchEvent(Event):
    query: str
    top_k: int


class ResilientWorkflow(Workflow):
    attempts: int = 0

    @step
    async def validate_input(self, ev: StartEvent) -> FetchEvent | StopEvent:
        try:
            args = ToolArgs(query=ev.get("query", ""), top_k=ev.get("top_k", 0))
            return FetchEvent(query=args.query, top_k=args.top_k)
        except ValidationError as exc:
            return StopEvent(
                result={
                    "status": "error",
                    "code": "VALIDATION_ERROR",
                    "errors": [e["msg"] for e in exc.errors()],
                }
            )

    @step(retry_policy=retry_policy(wait=wait_fixed(0.02), stop=stop_after_attempt(3)))
    async def flaky_fetch(self, ev: FetchEvent) -> StopEvent:
        self.attempts += 1
        if self.attempts < 3:
            raise RuntimeError(f"Transient upstream 503 (attempt {self.attempts})")
        return StopEvent(
            result={"status": "ok", "query": ev.query, "attempts": self.attempts}
        )


async def main() -> None:
    print("[07-py] Validation error StopEvent:", await ResilientWorkflow(timeout=5).run(query="a", top_k=0))
    print("[07-py] Retry success:", await ResilientWorkflow(timeout=5).run(query="llamaindex", top_k=5))

    class SlowWorkflow(Workflow):
        @step
        async def hang(self, ev: StartEvent) -> StopEvent:
            await asyncio.sleep(0.5)
            return StopEvent(result="never")

    try:
        await SlowWorkflow(timeout=0.05).run()
    except Exception as exc:
        print("[07-py] Timeout exception:", type(exc).__name__, str(exc)[:60])


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
[07-py] Validation error StopEvent: {'status': 'error', 'code': 'VALIDATION_ERROR', 'errors': ['String should have at least 2 characters', 'Input should be greater than or equal to 1']}
[07-py] Retry success: {'status': 'ok', 'query': 'llamaindex', 'attempts': 3}
[07-py] Timeout exception: WorkflowTimeoutError Operation timed out after 0.05 seconds. Currently active ste
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/workflow` and `zod`; shared setup lives in [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

`@llamaindex/workflow` does not ship a built-in `@step(retry_policy=...)` decorator, so wrap transient calls in a typed `withRetry()` helper, validate inputs with `zod.safeParse()`, return a discriminated union on `stopEvent`, and bound execution with `AbortController`.

```typescript
import { createWorkflow, workflowEvent } from "@llamaindex/workflow";
import { z } from "zod";

const ToolArgsSchema = z.object({
  query: z.string().min(2),
  topK: z.number().int().min(1).max(20),
});

type WorkflowResult =
  | { status: "ok"; query: string; attempts: number }
  | { status: "error"; code: string; errors: string[] };

const reqStart = workflowEvent<{ query: string; topK: number }>();
const reqValidated = workflowEvent<{ query: string; topK: number }>();
const reqStop = workflowEvent<WorkflowResult>();

async function withRetry<T>(fn: () => Promise<T>, maxAttempts = 3, baseDelayMs = 20): Promise<T> {
  let lastErr: unknown;
  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    try {
      return await fn();
    } catch (err) {
      lastErr = err;
      if (attempt < maxAttempts) {
        await new Promise((r) => setTimeout(r, baseDelayMs * attempt));
      }
    }
  }
  throw lastErr;
}

async function main() {
  let attempts = 0;
  const wf = createWorkflow();

  wf.handle([reqStart], (ctx, ev) => {
    const parsed = ToolArgsSchema.safeParse(ev.data);
    if (!parsed.success) {
      ctx.sendEvent(
        reqStop.with({
          status: "error",
          code: "VALIDATION_ERROR",
          errors: parsed.error.issues.map((i) => i.message),
        })
      );
      return;
    }
    ctx.sendEvent(reqValidated.with(parsed.data));
  });

  wf.handle([reqValidated], async (ctx, ev) => {
    const res = await withRetry(async () => {
      attempts += 1;
      if (attempts < 3) throw new Error(`Transient 503 (attempt ${attempts})`);
      return { status: "ok" as const, query: ev.data.query, attempts };
    });
    ctx.sendEvent(reqStop.with(res));
  });

  const runOnce = async (payload: { query: string; topK: number }) => {
    const ctx = wf.createContext();
    const stream = ctx.stream.until(reqStop);
    ctx.sendEvent(reqStart.with(payload));
    for await (const ev of stream) {
      if (reqStop.include(ev)) return ev.data;
    }
    throw new Error("Stream ended without stop event");
  };

  console.log("[07-ts] Validation error stopEvent:", await runOnce({ query: "a", topK: 0 }));
  console.log("[07-ts] Retry success:", await runOnce({ query: "llamaindex", topK: 5 }));

  // Timeout bound via AbortController
  try {
    const ac = new AbortController();
    const timer = setTimeout(() => ac.abort(new Error("WorkflowTimeoutError")), 30);
    await new Promise((_, reject) => {
      ac.signal.addEventListener("abort", () => reject(ac.signal.reason), { once: true });
    }).finally(() => clearTimeout(timer));
  } catch (err) {
    console.log("[07-ts] Timeout error:", err instanceof Error ? err.message : String(err));
  }
}

await main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
[07-ts] Validation error stopEvent: {
  status: 'error',
  code: 'VALIDATION_ERROR',
  errors: [
    'Too small: expected string to have >=2 characters',
    'Too small: expected number to be >=1'
  ]
}
[07-ts] Retry success: { status: 'ok', query: 'llamaindex', attempts: 3 }
[07-ts] Timeout error: WorkflowTimeoutError
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-workflows`) | TypeScript (`@llamaindex/workflow`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Step Retry Policy** | Built-in `@step(retry_policy=retry_policy(...))` | Custom `withRetry()` helper | Python supports composable `wait_*`, `stop_*`, and `retry_if_exception_type` primitives. |
| **Workflow Timeout** | `Workflow(timeout=seconds)` -> `WorkflowTimeoutError` | `AbortController` + `setTimeout` / `Promise.race` | Python cancels active steps automatically on timeout. |
| **Input Validation** | Pydantic `BaseModel` (`ValidationError`) | Zod `safeParse()` | Both return structured field-level error messages without crashing. |
| **Error Payloads** | `StopEvent(result={"status": "error", ...})` | `stopEvent.with({ status: "error", ... })` | TS discriminated unions give compile-time exhaustiveness checking. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Retry & Circuit Breaker Port:** Keep external LLM/API calls behind a `Protocol` / `interface` so retry/circuit-breaker decorators wrap the port rather than duplicating retry loops in every step.
- **Redis Circuit Breakers & Dead-Letter Queues (DLQ):** Track upstream failure rates in Redis (sliding window counter) to trip a circuit breaker before exhausting retries, and push unrecoverable failed payloads to a Redis-backed DLQ for replay/inspection.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Retrying non-transient `ValidationError` or `400 Bad Request` | Both | Wastes latency and quota on deterministic failures | Only retry transient errors (`429`, `503`, timeouts); use `retry_if_exception_type(...)` in Python. |
| Using deprecated `ConstantDelayRetryPolicy` | Python | `DeprecationWarning` in `workflows >= 2.26` | Use `retry_policy(wait=wait_fixed(...), stop=stop_after_attempt(...))` or `wait_random_exponential`. |
| Unbounded retries without jitter | Both | Thundering herd against rate-limited LLM APIs | Always cap `stop_after_attempt(N)` and add exponential backoff + jitter. |
| Swallowing exceptions silently inside a step | Both | Workflow hangs waiting for an event that is never emitted | Either let transient errors raise (so `retry_policy` runs) or emit a typed `StopEvent` error payload. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Calling external LLM APIs, vector DBs, or MCP servers in production where `429`/`503`s, malformed tool arguments, and hung sockets are inevitable.
- **Avoid / Simplify When:** Writing pure deterministic in-memory unit tests—keep retry delays tiny (`0.01s`) or inject a `NoopRetryPolicy` so tests stay fast.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you return a structured <code>StopEvent</code> error payload for validation errors instead of raising an exception?</summary>

- **Concise Answer:** Validation errors (e.g., bad user input or malformed LLM tool args) are expected domain outcomes, not transient infrastructure crashes. Returning `StopEvent(result={"status": "error", ...})` lets the caller handle them cleanly without triggering retry policies or 500 Internal Server Errors.
- **Go Deeper:** In an agent loop, feeding the structured validation error back to the LLM allows it to self-correct its tool arguments on the next step.
- **Common Trap:** Attaching a `retry_policy` to a step that raises `ValidationError`, causing 3 pointless retries on the exact same bad input.
</details>

<details>
<summary>2. [Intermediate] How do you avoid thundering-herd retries when an LLM provider returns <code>429 Too Many Requests</code>?</summary>

- **Concise Answer:** Use exponential backoff with random jitter (`wait_random_exponential` in Python `workflows.retry_policy`) and a hard `stop_after_attempt` cap, rather than fixed-delay retries.
- **Go Deeper:** Combine per-step retries with a Redis-backed rate limiter or circuit breaker across workers so all pods back off together.
- **Common Trap:** Using `wait_fixed(1.0)` across 50 concurrent workers, which synchronizes their retry spikes every second.
</details>

<details>
<summary>3. [Advanced] What happens to in-flight steps when <code>Workflow(timeout=...)</code> fires in Python?</summary>

- **Concise Answer:** The workflow runtime raises `WorkflowTimeoutError` and cancels active step tasks. Any external HTTP/DB calls inside those steps must respect `asyncio` cancellation (and ideally have their own client-level socket timeouts) so resources don't leak.
- **Go Deeper:** Always use `async` clients (`httpx.AsyncClient`, `asyncpg`) with explicit request timeouts; synchronous blocking calls inside `async def` cannot be interrupted promptly by `asyncio` cancellation.
- **Common Trap:** Setting `Workflow(timeout=5)` while calling a synchronous `requests.get()` without a timeout, which blocks the thread long after `WorkflowTimeoutError` is raised.
</details>

---

## 10. Further Reading
- [LlamaIndex Workflows Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Agent Memory & State](./06-agent-memory-and-state.md) | [Module Index](./README.md) | [Next: Production](../04-production/README.md)
