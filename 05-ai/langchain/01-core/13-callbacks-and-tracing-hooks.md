# Callbacks & Tracing Hooks (Dual-Language Framework Note)

> Instrument LLM calls, token usage, latency, and tool failures cleanly via `BaseCallbackHandler` without polluting business logic.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain-core` / `@langchain/core`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface & Fake Model](../00-setup/04-provider-interface-and-fake-model.md) |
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
- **What It Is:** LangChain's callback system dispatches lifecycle events (`on_llm_start` / `handleLLMStart`, `on_llm_end` / `handleLLMEnd`, `on_tool_error` / `handleToolError`, plus chain and retriever hooks) to registered handlers.
- **Why It Exists:** Observability, token accounting, structured logging, and streaming to WebSockets/SSE should be decoupled from prompt composition and tool execution. Passing `callbacks=[handler]` in `RunnableConfig` propagates automatically through nested chains and tools.
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application
    participant Chain as Runnable / Tool
    participant Mgr as CallbackManager
    participant Handler as BaseCallbackHandler
    App->>Chain: invoke(input, config={callbacks: [handler]})
    Chain->>Mgr: dispatch start event
    Mgr->>Handler: on_llm_start / handleLLMStart
    Chain->>Chain: Execute model or tool
    alt Success
        Chain->>Mgr: dispatch end event
        Mgr->>Handler: on_llm_end / handleLLMEnd
    else Tool Exception
        Chain->>Mgr: dispatch error event
        Mgr->>Handler: on_tool_error / handleToolError
    end
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain_core.callbacks import BaseCallbackHandler
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.tools import tool


class AuditCallbackHandler(BaseCallbackHandler):
    def __init__(self) -> None:
        self.events: list[tuple[str, object]] = []

    def on_llm_start(self, serialized, prompts, **kwargs):
        self.events.append(("on_llm_start", len(prompts)))

    def on_llm_end(self, response, **kwargs):
        self.events.append(("on_llm_end", len(response.generations)))

    def on_tool_error(self, error, **kwargs):
        self.events.append(("on_tool_error", str(error)))


@tool
def divide(a: int, b: int) -> float:
    """Divide a by b."""
    return a / b


handler = AuditCallbackHandler()
model = FakeListChatModel(responses=["hello from model"])
res = model.invoke("ping", config={"callbacks": [handler]})
print(f"Model output: {res.content!r}")

try:
    divide.invoke({"a": 1, "b": 0}, config={"callbacks": [handler]})
except ZeroDivisionError:
    pass

print(f"Captured events: {handler.events}")
```

**Observed Output (Python, scratch-verified):**
```text
Model output: 'hello from model'
Captured events: [('on_llm_start', 1), ('on_llm_end', 1), ('on_tool_error', 'division by zero')]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the shared fake chat model from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { BaseCallbackHandler } from "@langchain/core/callbacks/base";
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { tool } from "@langchain/core/tools";
import { z } from "zod";

const events: Array<[string, unknown]> = [];

class AuditHandler extends BaseCallbackHandler {
  name = "AuditHandler";
  async handleLLMStart(_llm: unknown, prompts: string[]) {
    events.push(["handleLLMStart", prompts.length]);
  }
  async handleLLMEnd(output: { generations: unknown[][] }) {
    events.push(["handleLLMEnd", output.generations.length]);
  }
  async handleToolError(err: Error) {
    events.push(["handleToolError", err.message]);
  }
}

const handler = new AuditHandler();
const model = new FakeListChatModel({ responses: ["hello from TS model"] });
const res = await model.invoke("ping", { callbacks: [handler] });

const divideTool = tool(
  async ({ a, b }) => {
    if (b === 0) throw new Error("division by zero");
    return String(a / b);
  },
  {
    name: "divide",
    description: "Divide a by b",
    schema: z.object({ a: z.number(), b: z.number() }),
  }
);

try {
  await divideTool.invoke({ a: 1, b: 0 }, { callbacks: [handler] });
} catch {
  // expected
}

console.log("Model output:", res.content);
console.log("Captured events:", JSON.stringify(events));
```

**Observed Output (TypeScript, scratch-verified):**
```text
Model output: hello from TS model
Captured events: [["handleLLMStart",1],["handleLLMEnd",1],["handleToolError","division by zero"]]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Base Class & Import** | `langchain_core.callbacks.BaseCallbackHandler` | `@langchain/core/callbacks/base` (`BaseCallbackHandler`) | TS requires a `name` string property on subclasses. |
| **Hook Naming** | `on_llm_start`, `on_llm_end`, `on_tool_error` | `handleLLMStart`, `handleLLMEnd`, `handleToolError` | Python uses `on_*` (snake_case); TS uses `handle*` (camelCase). |
| **Async Variant** | `AsyncCallbackHandler` (`async def on_llm_start`) | All `handle*` methods on `BaseCallbackHandler` are `async` | In Python, use `AsyncCallbackHandler` for non-blocking I/O in `ainvoke`/`astream`. |
| **Feature Parity** | Full (`run_id`, `parent_run_id`, `tags`, `metadata`) | Full (`runId`, `parentRunId`, `tags`, `metadata`) | Both propagate callbacks automatically down `Runnable` trees. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap telemetry sinks behind a `TelemetrySink` `Protocol` (Python) / `interface` (TypeScript) injected into your `BaseCallbackHandler`, so local dev logs to stdout while production emits OpenTelemetry spans or LangSmith traces.
- **Caching & Queues:** Never perform synchronous HTTP trace exports or heavy DB writes inside `on_llm_end` / `handleLLMEnd`. Push telemetry events onto an in-memory ring buffer or a **Redis-backed queue** and flush them asynchronously in a background worker.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Blocking I/O inside `on_llm_new_token` / `handleLLMNewToken` | Both | Streaming throughput collapses per token | Buffer tokens or push to a non-blocking queue; flush off the hot path. |
| Mutating shared handler state across concurrent requests | Both | Cross-request token counts and trace IDs get mixed up | Instantiate a fresh per-request handler or key state by `run_id` / `runId`. |
| Using sync `BaseCallbackHandler` with slow I/O in `async` code | Python | Event loop stalls during `ainvoke` / `astream` | Subclass `AsyncCallbackHandler` when doing async network/DB operations. |
| Logging raw prompts/responses without PII redaction | Both | Sensitive user data leaks into centralized logs | Redact PII before emitting or use LangChain middleware / sanitizers. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building custom token-cost meters, streaming tokens to a UI socket, capturing tool failure alerts, or integrating OpenTelemetry.
- **Avoid / Simplify When:** You only need standard LLM trace visualization—enabling LangSmith via env vars gives zero-code tracing out of the box (see `05-production/00-langsmith-tracing-and-datasets.md`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do callbacks propagate through nested chains and tools?</summary>

- **Concise Answer:** When passed via `config={"callbacks": [handler]}` (Python) or `{ callbacks: [handler] }` (TS), LangChain's `CallbackManager` forwards the handler and `parent_run_id` to every child `Runnable`, model, and tool invocation.
- **Go Deeper:** Attaching callbacks at `.invoke()` time (per-request) is safer than attaching them at model construction time because it isolates per-request state.
- **Common Trap:** Sharing one stateful handler instance globally across concurrent async requests without keying by `run_id`.
</details>

<details>
<summary>2. [Intermediate] How do `on_llm_start` and `on_chat_model_start` differ in Python?</summary>

- **Concise Answer:** `on_chat_model_start` receives structured `BaseMessage` lists, whereas `on_llm_start` receives serialized string prompts (and also fires as a fallback for chat models in many flows).
- **Go Deeper:** If you need exact role/tool-call metadata from chat messages, implement `on_chat_model_start` (Python) or `handleChatModelStart` (TS).
- **Common Trap:** Implementing both without deduplicating by `run_id` and double-counting requests.
</details>

<details>
<summary>3. [Advanced] Why should callback handlers never throw unhandled exceptions or block the event loop?</summary>

- **Concise Answer:** Slow or blocking callbacks add direct tail latency to every LLM token/request, and telemetry failures should degrade gracefully rather than failing user requests.
- **Go Deeper:** Offload trace batching to a background worker or Redis queue, and wrap sink writes in try/catch with circuit breaking.
- **Common Trap:** Making a synchronous HTTP POST to an analytics endpoint inside `on_llm_end`.
</details>

---

## 10. Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- [LangSmith Docs](https://docs.smith.langchain.com/)

---

**Navigation:** [Prev: Rate Limits & Concurrency](./12-rate-limits-and-concurrency.md) | [Module Index](./README.md) | [Next: Async Patterns](./14-async-patterns.md)
