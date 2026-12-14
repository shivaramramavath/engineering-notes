# Versions & Migration Guide (Dual-Language Framework Note)

> Modern LlamaIndex (`0.11.x`–`0.14.x+`) replaces `ServiceContext` with `Settings`, legacy chains/agent runners with event-driven `Workflow` & `AgentWorkflow`, and legacy callback managers with `llama_index.core.instrumentation`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Beginner |
| **Prerequisites** | [`01-python-vs-typescript-feature-parity-table.md`](./01-python-vs-typescript-feature-parity-table.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`, `llama-index-instrumentation 0.6.0` |
| **TypeScript Baseline** | `llamaindex 0.12.1`, `@llamaindex/workflow 1.1.24` |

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
- **Three Major Modernizations (v0.10 -> v0.14+):**
  1. **Configuration:** `ServiceContext` & `set_global_service_context()` are **deprecated/removed**. Use `Settings` (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`) or explicit per-index/per-query arguments.
  2. **Orchestration:** Legacy `AgentRunner` / `QueryPipeline` chains are superseded by event-driven `Workflow` (`@step`, `Event`, `StartEvent`, `StopEvent`) and `AgentWorkflow` / `FunctionAgent` (`llama_index.core.agent.workflow`).
  3. **Observability:** Legacy `CallbackManager` / `LlamaDebugHandler` are superseded by `llama_index.core.instrumentation` (`get_dispatcher()`, `BaseEventHandler`, `BaseSpanHandler`).
- **Setup Reference:** See [`03-setup-python.md`](./03-setup-python.md) and [`04-setup-typescript.md`](./04-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Start["StartEvent"] -->|"@step"| Process["Workflow Step (async)"]
    Process -->|"Emits typed Event"| Next["Next @step / Tool Call"]
    Next -->|"StopEvent"| Done["Result"]
    Process -.->|"Spans & Events"| Inst["llama_index.core.instrumentation Dispatcher"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-workflows` (`workflows`) and `llama_index.core.instrumentation` from [`03-setup-python.md`](./03-setup-python.md).

```python
import asyncio
from pydantic import Field
from llama_index.core.instrumentation import get_dispatcher
from llama_index.core.instrumentation.event_handlers import BaseEventHandler
from llama_index.core.instrumentation.events import BaseEvent
from workflows import Workflow, step
from workflows.events import StartEvent, StopEvent


class EchoWorkflow(Workflow):
    @step
    async def run_step(self, ev: StartEvent) -> StopEvent:
        query = str(ev.get("query", ""))
        return StopEvent(result=f"echo:{query}")


class PrintEventHandler(BaseEventHandler):
    events_seen: list[str] = Field(default_factory=list)

    @classmethod
    def class_name(cls) -> str:
        return "PrintEventHandler"

    def handle(self, event: BaseEvent, **kwargs: object) -> None:
        self.events_seen.append(type(event).__name__)


async def main() -> str:
    get_dispatcher().add_event_handler(PrintEventHandler())
    wf = EchoWorkflow(timeout=10)
    return str(await wf.run(query="hello-v0.14"))


print("PY_WORKFLOW_OK:", asyncio.run(main()))
```

**Observed Output (Python, scratch-verified):**
```text
PY_WORKFLOW_OK: echo:hello-v0.14
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/workflow` (`createWorkflow`, `workflowEvent`) from [`04-setup-typescript.md`](./04-setup-typescript.md).

```typescript
import { createWorkflow, workflowEvent } from "@llamaindex/workflow";

const startEvent = workflowEvent<string>();
const stopEvent = workflowEvent<string>();

const wf = createWorkflow();
wf.handle([startEvent], (_context, event) => {
  return stopEvent.with(`echo:${event.data}`);
});

const { sendEvent, stream } = wf.createContext();
sendEvent(startEvent.with("hello-ts"));

for await (const ev of stream.until(stopEvent)) {
  if (stopEvent.include(ev)) {
    console.log("TS_WORKFLOW_OK:", ev.data);
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
TS_WORKFLOW_OK: echo:hello-ts
```

---

## 5. Python vs TypeScript Differences & Parity

| Migration Area | Legacy (Do Not Use) | Modern Python (`0.14.x`) | Modern TypeScript (`0.12.x` / `workflow 1.1.x`) |
| :--- | :--- | :--- | :--- |
| **Global Config** | `ServiceContext` | `Settings.llm`, `Settings.embed_model` | `Settings.llm`, `Settings.embedModel` |
| **Workflows** | `QueryPipeline` | `Workflow` (`@step`, `StartEvent`, `StopEvent`) | `createWorkflow()`, `workflowEvent()` |
| **Agents** | `AgentRunner`, `OpenAIAgent` | `AgentWorkflow`, `FunctionAgent` | `AgentWorkflow`, `FunctionAgent` in `@llamaindex/workflow` |
| **Observability** | `CallbackManager` | `llama_index.core.instrumentation` | Event streams on `WorkflowStream` / custom logger |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `Workflow` steps thin—each `@step` or `wf.handle(...)` callback should call your `LlmProvider` / `EmbedderProvider` or repository interface rather than embedding raw SDK clients.
- **Caching & Queues:** Attach instrumentation span handlers to emit metrics/traces asynchronously via a Redis queue, avoiding blocking user-facing latency on telemetry exports.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `asyncio.run(wf.run(...))` directly | Python | `RuntimeError: no running event loop` because `wf.run()` schedules an `asyncio` task eagerly | Call `await wf.run(...)` inside an `async def` coroutine passed to `asyncio.run(...)`. |
| Using mutable `events_seen: list[str] = []` on `BaseEventHandler` | Python | `ruff` `RUF012` / shared state across instances | Use `Field(default_factory=list)` on Pydantic-backed `BaseEventHandler`. |
| Importing `ServiceContext` from old blog posts | Both | `ImportError` or deprecation warnings | Replace with `Settings` or explicit `llm=` / `embed_model=` kwargs. |
| Blocking `stream.until(stopEvent)` without error/timeout handling | TypeScript | Hanging workflow on unhandled step error | Wrap `for await` in `try/catch` and enforce an `AbortSignal` timeout. |

---

## 8. When to Use (and When NOT to Use)
- **Use `Workflow` / `AgentWorkflow` when:** You have multi-step branching, retries, parallel fan-out/fan-in, or human-in-the-loop events.
- **Avoid / Simplify When:** A single `VectorStoreIndex.as_query_engine().query(...)` call satisfies the requirement.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why was `ServiceContext` replaced by `Settings` in LlamaIndex?</summary>

- **Concise Answer:** `ServiceContext` had to be threaded manually through nearly every index, node parser, and query engine constructor, causing verbose boilerplate. `Settings` provides clean global defaults while still allowing explicit per-call overrides.
- **Go Deeper:** In multi-tenant services, global `Settings` should still be paired with explicit per-request `llm=` / `embed_model=` injection when tenants use different models.
- **Common Trap:** Thinking `Settings` prevents per-index overrides—it only supplies defaults when explicit arguments are omitted.
</details>

<details>
<summary>2. [Intermediate] How does `llama_index.core.instrumentation` improve on legacy `CallbackManager`?</summary>

- **Concise Answer:** `instrumentation` models nested **spans** (`BaseSpanHandler`) and typed **events** (`BaseEventHandler`) via a central `Dispatcher`, aligning cleanly with OpenTelemetry and async execution.
- **Go Deeper:** Legacy callbacks struggled with nested async tasks and lacked structured span start/end/drop lifecycle hooks.
- **Common Trap:** Mutating class-level lists on `BaseEventHandler` (which is a Pydantic model) instead of using `Field(default_factory=list)`.
</details>

<details>
<summary>3. [Advanced] Why does `asyncio.run(wf.run(...))` fail in Python `llama-index-workflows`?</summary>

- **Concise Answer:** `wf.run(...)` is a synchronous method that immediately calls `asyncio.create_task(...)` and returns an awaitable `WorkflowHandler`. Evaluating `wf.run(...)` as an argument to `asyncio.run(...)` happens *before* `asyncio.run` creates the event loop.
- **Go Deeper:** Always invoke `wf.run(...)` inside an `async def` function and pass that coroutine to `asyncio.run(...)`.
- **Common Trap:** Assuming `wf.run(...)` is an `async def` coroutine function just because its return value is awaited.
</details>

---

## 10. Further Reading
- [LlamaIndex Workflows Docs](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex Instrumentation Docs](https://docs.llamaindex.ai/en/stable/module_guides/observability/instrumentation/)

---

**Navigation:** [Prev: Python vs TypeScript Parity](./01-python-vs-typescript-feature-parity-table.md) | [Module Index](./README.md) | [Next: Python Setup](./03-setup-python.md)
