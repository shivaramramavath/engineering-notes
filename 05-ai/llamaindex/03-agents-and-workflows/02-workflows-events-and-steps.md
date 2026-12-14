# Workflows: Events & Steps (Dual-Language Framework Note)

> Building explicit, type-safe, event-driven AI pipelines with `Workflow`, `@step`, `Event`, `StartEvent`, and `StopEvent` in Python (`llama-index-workflows`) and `createWorkflow` / `workflowEvent` in TypeScript (`@llamaindex/workflow`).

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md), [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `llama-index-workflows >= 2.0` (`2.26.1` verified), `llama-index-core >= 0.14.0`, Python 3.12+ |
| **TypeScript Baseline** | `@llamaindex/workflow >= 1.1.0` (`1.1.24` verified), Node 22+ LTS, TS 5.x |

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
- **What It Is:** A `Workflow` is an asynchronous, **event-driven** execution graph where each `@step` (Python) or `.handle([event], ...)` (TypeScript) subscribes to specific typed `Event`s and emits new `Event`s until a `StopEvent` terminates the run.
- **Why It Exists:** Rigid DAGs struggle with loops (retry-on-bad-JSON, iterative retrieval, human approval) and fan-out/fan-in parallelism. Event-driven workflows support cycles, branching, shared `Context` state, and streaming out of the box without forcing you into a heavyweight graph DSL.
- **Setup Reference:** Environment setup and fake models live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S["StartEvent(topic)"] --> D["Step 1: draft_step / handle(startEvent)"]
    D -->|ctx.store.set / state.topic| C[("Workflow Context / State")]
    D -->|Emits| DE["DraftEvent(topic, draft)"]
    DE --> A["Step 2: approve_step / handle(draftEvent)"]
    C -->|ctx.store.get / state.topic| A
    A -->|Emits| E["StopEvent(result)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-workflows` (`workflows` package) from the shared Python environment in [`00-setup/03-setup-python.md`](../00-setup/03-setup-python.md).

```python
import asyncio
from workflows import Context, Workflow, step
from workflows.events import Event, StartEvent, StopEvent


class DraftEvent(Event):
    topic: str
    draft: str


class ReviewWorkflow(Workflow):
    @step
    async def draft_step(self, ctx: Context, ev: StartEvent) -> DraftEvent:
        topic = getattr(ev, "topic", "untitled")
        await ctx.store.set("topic", topic)
        return DraftEvent(topic=topic, draft=f"Draft summary for {topic}")

    @step
    async def approve_step(self, ctx: Context, ev: DraftEvent) -> StopEvent:
        saved_topic = await ctx.store.get("topic")
        return StopEvent(
            result={"topic": saved_topic, "status": "approved", "text": ev.draft}
        )


async def main() -> None:
    wf = ReviewWorkflow(timeout=10, verbose=False)
    result = await wf.run(topic="event-driven-rag")
    print("02_WORKFLOW:", result)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
02_WORKFLOW: {'topic': 'event-driven-rag', 'status': 'approved', 'text': 'Draft summary for event-driven-rag'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/workflow` (`1.1.24`) from the shared TypeScript environment in [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

```typescript
import {
  createStatefulMiddleware,
  createWorkflow,
  workflowEvent,
} from "@llamaindex/workflow";

const startEvent = workflowEvent<{ topic: string }>();
const draftEvent = workflowEvent<{ topic: string; draft: string }>();
const stopEvent = workflowEvent<{
  topic: string;
  status: string;
  text: string;
}>();

const { withState, getContext } = createStatefulMiddleware(() => ({
  topic: "",
}));

const wf = withState(createWorkflow());

wf.handle([startEvent], (_ctx, ev) => {
  const { state } = getContext();
  state.topic = ev.data.topic;
  return draftEvent.with({
    topic: ev.data.topic,
    draft: `Draft summary for ${ev.data.topic}`,
  });
});

wf.handle([draftEvent], (_ctx, ev) => {
  const { state } = getContext();
  return stopEvent.with({
    topic: state.topic,
    status: "approved",
    text: ev.data.draft,
  });
});

const { sendEvent, stream } = wf.createContext();
sendEvent(startEvent.with({ topic: "event-driven-rag" }));

for await (const ev of stream.until(stopEvent)) {
  if (stopEvent.include(ev)) {
    console.log("02_WORKFLOW_TS:", JSON.stringify(ev.data));
  }
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
02_WORKFLOW_TS: {"topic":"event-driven-rag","status":"approved","text":"Draft summary for event-driven-rag"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Package / Import** | `from workflows import Workflow, step, Context` | `import { createWorkflow, workflowEvent } from "@llamaindex/workflow"` | Python uses class inheritance + `@step` decorators; TS uses functional `createWorkflow()` + `.handle()`. |
| **Event Definition** | Subclass `Event` (Pydantic `BaseModel`) | `workflowEvent<T>()` (or `zodEvent(z.object(...))`) | In Python, type annotations on `@step` parameters & return type drive routing! |
| **Shared State** | `await ctx.store.set(k, v)` / `await ctx.store.get(k)` | `createStatefulMiddleware(...)` (`withState`, `getContext`) | Python `Context.store` is built into every `Workflow` run; TS opts in via middleware. |
| **Execution / Output** | `await wf.run(**kwargs)` returns `StopEvent.result` | `sendEvent(...)` + `for await (const ev of stream.until(stopEvent))` | TS exposes the event stream directly; Python returns `StopEvent.result` unless streaming. |
| **Feature Parity** | Full (`llama-index-workflows 2.26.1` actively maintained) | High (`@llamaindex/workflow 1.1.24` works natively) | `@llamaindex/workflow` is standalone and solid in TS even though `llamaindex` core is archived. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Define a `WorkflowRunner` `Protocol` (Python) or `interface` (TypeScript) at your API/service boundary (`run(input) -> Result`) so HTTP handlers (FastAPI / Next.js) never depend directly on workflow event classes. Inside steps, inject `LlmProvider` and repository interfaces rather than hard-coding SDK clients.
- **Caching & Queues:**
  - **Step-Level Caching:** For expensive retrieval or classification steps, cache `(step_name, input_hash)` in **Redis** so retries or replayed workflows skip redundant LLM calls.
  - **Long-Running Workflows:** Trigger workflows asynchronously via a **Redis-backed job queue** (Celery/RQ/BullMQ) and persist serialized `Context` snapshots in Redis/Postgres between runs (`05-workflow-state-persistence-and-checkpoints.md`).

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Missing return type annotation on `@step` | Python | `WorkflowValidationError` at startup | Always annotate `@step` parameters (`ev: MyEvent`) and return types (`-> NextEvent \| StopEvent`). |
| Unbounded retry loops (Step A -> Step B -> Step A) | Both | Workflow hangs until `timeout` or hits max steps | Store a `retry_count` in `Context` / state and emit `StopEvent` with a fallback after `max_retries`. |
| Forgetting `stream.until(stopEvent)` in TS | TypeScript | `for await` hangs forever waiting for more events | Always bound the stream with `.until(stopEvent)` (or `break` when `stopEvent.include(ev)`). |
| Mutating shared objects across parallel steps | Both | Race conditions when using `ctx.send_event()` fan-out | Treat emitted `Event` payloads as immutable and store only well-scoped keys in `Context`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - You need multi-step orchestration with **loops, retries, branching, or fan-out/fan-in** (e.g., draft -> critique -> revise -> approve).
  - You want explicit control over every LLM call rather than letting an autonomous agent loop decide the control flow.
- **Avoid / Simplify When:**
  - A single `QueryEngine` call or plain `async` function with 2 sequential SDK calls is enough—don't add workflow boilerplate for trivial linear code.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How does a LlamaIndex `Workflow` know which `@step` runs next?</summary>

- **Concise Answer:** Routing is driven by **event types**: when a step returns (or calls `ctx.send_event` with) an `Event` instance, the workflow runtime dispatches it to every `@step` (Python) or `.handle([event])` (TS) subscribed to that event type.
- **Go Deeper:** In Python, `@step` inspects type annotations at `Workflow` instantiation time to validate that every emitted event has a consumer and `StartEvent` / `StopEvent` are reachable.
- **Common Trap:** Returning `None` from a `@step` without calling `ctx.send_event(...)`—unless the step intentionally waits for another parallel branch, the workflow will stall.
</details>

<details>
<summary>2. [Intermediate] How do you implement fan-out / fan-in parallelism in a `Workflow`?</summary>

- **Concise Answer:** A scatter step calls `ctx.send_event(...)` multiple times in a loop (fan-out), and a gather step calls `ctx.collect_events(ev, [WorkerResultEvent] * n)` (Python) to wait until all `n` results arrive before proceeding (fan-in).
- **Go Deeper:** `ctx.collect_events` buffers incoming events in `Context` and returns `None` until the expected list of event types is complete, keeping the gather step stateless and clean.
- **Common Trap:** Using `return [ev1, ev2]` instead of `ctx.send_event`—steps return a single `Event` (or `None`); multiple events must be dispatched via `ctx.send_event`.
</details>

<details>
<summary>3. [Advanced] How do `Workflow`s differ from `AgentWorkflow`, and when should you prefer a plain `Workflow`?</summary>

- **Concise Answer:** A plain `Workflow` gives you **deterministic, developer-authored** control flow (explicit steps and transitions), whereas `AgentWorkflow` delegates control flow to an LLM's tool-calling loop.
- **Go Deeper:** In production, deterministic `Workflow`s are easier to test, bound in latency/cost, and audit. You can even embed a single LLM structured-output call inside one `@step` while keeping the overall state machine deterministic.
- **Common Trap:** Reaching for an autonomous multi-agent loop for a fixed 3-step pipeline (Extract -> Validate -> Save), which adds unnecessary token cost and non-determinism.
</details>

---

## 10. Further Reading
- [LlamaIndex Python Workflows Docs](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex Workflows GitHub (`run-llama/workflows-py`)](https://github.com/run-llama/workflows-py)
- [LlamaIndex.TS Workflows (`@llamaindex/workflow`)](https://ts.llamaindex.ai/docs/llamaindex/modules/workflows)

---

**Navigation:** [Prev: 01 - Query Engine Tools](./01-query-engine-tools.md) | [Module Index](./README.md) | [Next: 03 - Agent Workflows & Multi-Agent Handoff](./03-agent-workflows-and-multi-agent-handoff.md)
