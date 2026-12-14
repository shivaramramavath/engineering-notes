# Async Patterns (Dual-Language Framework Note)

> Scale I/O-bound LLM workflows safely using `ainvoke`, `abatch`, `astream`, and bounded fan-out (`asyncio.Semaphore` / `Promise.all` + `Semaphore`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Rate Limits & Concurrency](./12-rate-limits-and-concurrency.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain-core >= 1.9.4`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/core >= 1.5.4`, Node 22 LTS, TS 5.x |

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
- **Why Async Matters for LLMs:** LLM applications spend 95%+ of wall-clock time waiting on network I/O (provider APIs, vector DBs, tool HTTP calls). Blocking a thread or event loop per request destroys throughput.
- **Core Async Primitives:**
  - Single call: `await model.ainvoke(...)` (Python) / `await model.invoke(...)` (TypeScript).
  - Batch call: `await model.abatch([...])` (Python) / `await model.batch([...])` (TypeScript).
  - Token streaming: `async for chunk in model.astream(...)` (Python) / `for await (const chunk of await model.stream(...))` (TypeScript).
  - Bounded fan-out: `asyncio.gather` + `asyncio.Semaphore` (Python) / `Promise.all` + `Semaphore` (TypeScript) to prevent unbounded socket/quota exhaustion.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Tasks["N Independent Prompts"] --> Sem["Semaphore (max_in_flight = 2)"]
    Sem -->|Acquire slot| AsyncCall["ainvoke / invoke (non-blocking I/O)"]
    AsyncCall -->|Yields event loop| Net["Provider HTTP / Stream"]
    Net -->|Response / Chunk| Release["Release Semaphore slot"]
    Release --> Gather["asyncio.gather / Promise.all"]
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
import asyncio
from langchain_core.language_models.fake_chat_models import FakeListChatModel

model = FakeListChatModel(responses=["a1", "a2", "a3", "stream-chunk"])


async def main() -> None:
    sem = asyncio.Semaphore(2)

    async def bounded_call(prompt: str):
        async with sem:
            return await model.ainvoke(prompt)

    gathered = await asyncio.gather(
        bounded_call("p1"),
        bounded_call("p2"),
        bounded_call("p3"),
    )
    print(f"asyncio.gather (Semaphore=2): {[m.content for m in gathered]}")

    chunks = [chunk.content async for chunk in model.astream("stream test")]
    print(f"astream chunks: {chunks}")


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
asyncio.gather (Semaphore=2): ['a1', 'a2', 'a3']
astream chunks: ['s', 't', 'r', 'e', 'a', 'm', '-', 'c', 'h', 'u', 'n', 'k']
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { FakeListChatModel } from "@langchain/core/utils/testing";

class Semaphore {
  private queue: Array<() => void> = [];
  private active = 0;
  constructor(private max: number) {}

  async run<T>(fn: () => Promise<T>): Promise<T> {
    if (this.active >= this.max) {
      await new Promise<void>((resolve) => this.queue.push(resolve));
    }
    this.active++;
    try {
      return await fn();
    } finally {
      this.active--;
      this.queue.shift()?.();
    }
  }
}

const model = new FakeListChatModel({
  responses: ["a1", "a2", "a3", "stream-chunk"],
});

const sem = new Semaphore(2);
const gathered = await Promise.all(
  ["p1", "p2", "p3"].map((p) => sem.run(() => model.invoke(p)))
);
console.log("Promise.all (Semaphore=2):", gathered.map((m) => m.content));

const chunks: string[] = [];
for await (const chunk of await model.stream("stream test")) {
  chunks.push(String(chunk.content));
}
console.log("stream chunks:", chunks);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Promise.all (Semaphore=2): [ 'a1', 'a2', 'a3' ]
stream chunks: [
  's', 't', 'r', 'e',
  'a', 'm', '-', 'c',
  'h', 'u', 'n', 'k'
]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Method Naming** | `ainvoke`, `abatch`, `astream` (`a`-prefixed) | `invoke`, `batch`, `stream` (always `Promise` / `AsyncIterable`) | Calling sync `.invoke()` inside Python `async def` blocks the event loop! |
| **Fan-out Primitive** | `asyncio.gather(*coros)` + `asyncio.Semaphore(n)` | `Promise.all(items.map(...))` + `Semaphore` / `p-limit` | Unbounded `Promise.all` or `asyncio.gather` over 500 items will spike `429`s. |
| **Streaming Iteration** | `async for chunk in model.astream(...)` | `for await (const chunk of await model.stream(...))` | Notice `await model.stream(...)` in TS returns an `IterableReadableStream`. |
| **Feature Parity** | Full (`ainvoke`, `abatch`, `astream`, `astream_events`) | Full (`invoke`, `batch`, `stream`, `streamEvents`) | Both support cancellation (`asyncio.CancelledError` / `AbortController` `signal`). |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep your async model port (`Protocol` with `async def ainvoke(...)` in Python; `interface` returning `Promise<AIMessage>` in TypeScript) independent of transport so HTTP handlers, CLI scripts, and background workers share the same `Runnable` pipelines.
- **Caching & Queues:** For long-running fan-outs (e.g., summarizing 10,000 documents), don't hold an HTTP request open with `asyncio.gather` / `Promise.all`. Enqueue jobs onto a **Redis-backed queue** and cache intermediate results in Redis so retries resume idempotently.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling sync `.invoke()` inside `async def` (e.g., FastAPI route) | Python | Entire event loop freezes; concurrent requests serialize | Always use `await runnable.ainvoke(...)` in async frameworks. |
| Unbounded `asyncio.gather` or `Promise.all` on large arrays | Both | `429 Too Many Requests`, socket timeouts, memory spikes | Bound with `Semaphore` or use `.abatch(..., config={"max_concurrency": N})` / `.batch(..., { maxConcurrency: N })`. |
| Forgetting `await` before `model.stream(...)` in `for await...of` | TypeScript | TypeError: `Promise<IterableReadableStream>` is not async iterable | Write `for await (const chunk of await model.stream(...))`. |
| Ignoring request cancellation (`AbortSignal` / `CancelledError`) | Both | Orphaned LLM calls keep burning tokens after client disconnects | Pass `signal` in TS config or handle `asyncio.CancelledError` cleanly in Python. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building web APIs (FastAPI, Next.js, Express), streaming chat UIs, or parallel retrieval/extraction pipelines.
- **Avoid / Simplify When:** Writing a quick 10-line sequential CLI script where synchronous Python `.invoke()` is simpler to read and debug.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does calling `model.invoke()` inside a Python `async def` FastAPI endpoint hurt concurrency?</summary>

- **Concise Answer:** `invoke()` performs synchronous blocking I/O, which freezes the single-threaded `asyncio` event loop so no other coroutines can run until the LLM responds.
- **Go Deeper:** Use `await model.ainvoke(...)`, `await model.abatch(...)`, or `async for ... in model.astream(...)` so the event loop yields while waiting on sockets.
- **Common Trap:** Assuming `async def` automatically makes synchronous calls inside it non-blocking.
</details>

<details>
<summary>2. [Intermediate] When would you choose `abatch(..., max_concurrency=N)` over `asyncio.gather` + `Semaphore`?</summary>

- **Concise Answer:** Use `abatch` / `batch` when running the same `Runnable` over a list of inputs with built-in concurrency capping and callback/LangSmith batch grouping; use `gather` / `Promise.all` + `Semaphore` when fanning out heterogeneous async tasks.
- **Go Deeper:** `abatch` also supports `return_exceptions=True` (Python) / `returnExceptions: true` (TS) to isolate per-item failures.
- **Common Trap:** Using `asyncio.gather` without `return_exceptions=True` or a `Semaphore`, causing one failure to cancel or leak sibling tasks.
</details>

<details>
<summary>3. [Advanced] How do you handle client disconnects mid-stream so you stop paying for unused output tokens?</summary>

- **Concise Answer:** Propagate cancellation signals (`AbortController.signal` in TypeScript via `{ signal }` config; `asyncio.CancelledError` on task cancellation in Python) down to the HTTP client.
- **Go Deeper:** Closing the underlying HTTP stream aborts server-side generation on most providers, stopping further token billing.
- **Common Trap:** Catching `CancelledError` and swallowing it, or failing to wire the HTTP framework's disconnect event to `AbortController.abort()`.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangChain v1 Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Callbacks & Tracing Hooks](./13-callbacks-and-tracing-hooks.md) | [Module Index](./README.md) | [Next: Errors & Fallbacks](./15-errors-and-fallbacks.md)
