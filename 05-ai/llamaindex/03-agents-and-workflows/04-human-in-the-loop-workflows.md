# Human-in-the-Loop (HITL) Workflows (Dual-Language Framework Note)

> Pause an executing LlamaIndex workflow to request human approval or clarification via typed events (`InputRequiredEvent` / `HumanResponseEvent` in Python `llama-index-workflows`, and custom pause/resume events in TypeScript `@llamaindex/workflow`), then resume cleanly without blocking worker threads.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/03-setup-python.md](../00-setup/03-setup-python.md), [00-setup/04-setup-typescript.md](../00-setup/04-setup-typescript.md), [00-setup/05-provider-interface-and-fake-llm-and-embedder.md](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `E:\Learning\LI-scratch\`) |
| **Python Baseline** | `llama-index-workflows >= 2.26.1`, `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `@llamaindex/workflow >= 1.1.24`, Node 22+ / 24 LTS, TypeScript 5.x+ |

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
- **What It Is:** Event-driven pause-and-resume inside a stateful workflow. Instead of calling `input()` inside a step (which blocks the event loop and breaks HTTP/WebSocket APIs), a step emits a typed prompt event (`InputRequiredEvent`) and suspends until a matching response event (`HumanResponseEvent`) arrives on the workflow's `Context`.
- **Why It Exists:** Production agents frequently need a human gate before high-stakes side effects (deployments, refunds, SQL writes, external emails) or when tool parameters are ambiguous. Decoupling the prompt from the reply lets a CLI, Slack bot, or React UI collect input asynchronously.
- **Setup Reference:** Provider interfaces, `MockLLM` / fake embedders, and `.env` (`MODEL_NAME`) setup live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant UI as Client / UI / Webhook
    participant WF as Workflow Runtime
    participant Step as "@step / wf.handle()"
    UI->>WF: Start workflow (action="prod-release")
    WF->>Step: Dispatch StartEvent
    Step->>WF: Emit InputRequiredEvent (wait_for_event)
    WF-->>UI: Stream InputRequiredEvent
    Note over Step,WF: Step suspended; no thread blocked
    UI->>WF: ctx.send_event(HumanResponseEvent)
    WF->>Step: Resume with HumanResponseEvent
    Step-->>WF: Return StopEvent(approved=True)
    WF-->>UI: Final workflow result
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-workflows` (`workflows` package); provider/fake model setup lives in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
from workflows import Context, Workflow, step
from workflows.events import (
    HumanResponseEvent,
    InputRequiredEvent,
    StartEvent,
    StopEvent,
)


class ApprovalWorkflow(Workflow):
    @step
    async def propose(self, ctx: Context, ev: StartEvent) -> StopEvent:
        action = ev.get("action", "deploy")
        reply = await ctx.wait_for_event(
            HumanResponseEvent,
            waiter_event=InputRequiredEvent(prefix=f"Approve '{action}'? (yes/no): "),
            waiter_id=f"approve-{action}",
        )
        approved = reply.response.strip().lower() == "yes"
        return StopEvent(result={"action": action, "approved": approved})


async def main() -> None:
    wf = ApprovalWorkflow(timeout=10)
    handler = wf.run(action="prod-release")
    async for ev in handler.stream_events():
        if isinstance(ev, InputRequiredEvent):
            print("[04-py] Prompt:", ev.prefix)
            assert handler.ctx is not None
            handler.ctx.send_event(HumanResponseEvent(response="yes"))
    result = await handler
    print("[04-py] Result:", result)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
[04-py] Prompt: Approve 'prod-release'? (yes/no): 
[04-py] Result: {'action': 'prod-release', 'approved': True}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/workflow` (`createWorkflow`, `workflowEvent`); shared setup lives in [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

In `@llamaindex/workflow`, there is no built-in `InputRequiredEvent` / `ctx.wait_for_event()` helper. Instead, you define typed `workflowEvent`s (`inputRequired` and `humanResponse`), subscribe to `ctx.stream.until(stopEvent)` **before** sending the start event, and resume via `ctx.sendEvent(humanResponse.with(...))`.

```typescript
import { createWorkflow, workflowEvent } from "@llamaindex/workflow";

const startApproval = workflowEvent<{ action: string }>();
const inputRequired = workflowEvent<{ prompt: string; action: string }>();
const humanResponse = workflowEvent<{ approved: boolean }>();
const stopApproval = workflowEvent<{ action: string; approved: boolean }>();

async function main() {
  const wf = createWorkflow();

  wf.handle([startApproval], (ctx, ev) => {
    ctx.sendEvent(
      inputRequired.with({
        prompt: `Approve '${ev.data.action}'? (yes/no): `,
        action: ev.data.action,
      })
    );
  });

  wf.handle([humanResponse], (ctx, ev) => {
    ctx.sendEvent(
      stopApproval.with({ action: "prod-release", approved: ev.data.approved })
    );
  });

  const ctx = wf.createContext();
  const stream = ctx.stream.until(stopApproval); // subscribe BEFORE sendEvent
  ctx.sendEvent(startApproval.with({ action: "prod-release" }));

  let finalResult: { action: string; approved: boolean } | undefined;
  for await (const ev of stream) {
    if (inputRequired.include(ev)) {
      console.log("[04-ts] Prompt:", ev.data.prompt);
      // Pause/resume boundary: UI, Slack, or webhook sends humanResponse
      ctx.sendEvent(humanResponse.with({ approved: true }));
    } else if (stopApproval.include(ev)) {
      finalResult = ev.data;
    }
  }
  console.log("[04-ts] Result:", finalResult);
}

await main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
[04-ts] Prompt: Approve 'prod-release'? (yes/no): 
[04-ts] Result: { action: 'prod-release', approved: true }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-workflows`) | TypeScript (`@llamaindex/workflow`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Built-in HITL Events** | `InputRequiredEvent`, `HumanResponseEvent` | Custom `workflowEvent<T>()` | TS requires explicit event definitions (`inputRequired`, `humanResponse`). |
| **Wait Mechanism** | `await ctx.wait_for_event(...)` suspends inside a single `@step` | Separate `wf.handle([humanResponse], ...)` handler | TS models pause/resume as two event handlers rather than a single suspended coroutine. |
| **Stream Subscription** | `async for ev in handler.stream_events():` | `const stream = ctx.stream.until(stopEv)` | **Critical TS gotcha:** subscribe to `ctx.stream.until(...)` *before* calling `ctx.sendEvent(startEv)`. |
| **Long-Lived HTTP Pause** | `ctx.to_dict(serializer=JsonSerializer())` | External `CheckpointStore` + state middleware | For multi-hour/multi-day approvals across server restarts, serialize state to Redis/DB (see Note 06). |
| **Package Status** | Actively maintained (`llama-index-workflows`) | `@llamaindex/workflow` active; `llamaindex` core TS archived | For complex multi-step HITL + `AgentWorkflow`, consider Python behind FastAPI. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Approval Channel (`Protocol` / `interface`):** Keep the human notification/collection transport behind a port (`ApprovalChannel` in Python `Protocol` or TS `interface`) so the same workflow works with CLI `stdin`, Slack interactive buttons, or a React approval modal.
- **Redis for Pending Approvals & Idempotency:** Store pending `waiter_id` / `correlation_id` payloads in Redis with a TTL matching the approval SLA (e.g., `EX 3600`). When a webhook delivers the human decision, use a Redis `SETNX` / atomic lock on `correlation_id` so duplicate button clicks cannot resume the workflow twice.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Calling `input()` inside `@step` | Python | Event loop freezes; timeouts in async servers | Always use `ctx.wait_for_event(HumanResponseEvent, waiter_event=InputRequiredEvent(...))`. |
| Calling `ctx.sendEvent()` before `ctx.stream.until()` | TypeScript | `for await` hangs forever (unsettled top-level await) | Create `const stream = ctx.stream.until(stopEv)` **before** `ctx.sendEvent(startEv.with(...))`. |
| Omitting `waiter_id` on concurrent approvals | Python | Second `wait_for_event` overwrites or collides with the first | Pass a unique `waiter_id` per approval request (e.g., `f"approve-{tool_call_id}"`). |
| Short `Workflow(timeout=...)` for human SLA | Both | `WorkflowTimeoutError` fires while human is still reading | Either set an explicit long timeout or checkpoint state to Redis and resume in a new run (Note 06). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** An agent proposes irreversible actions (DB writes, payments, deployments), needs disambiguation, or operates under compliance/audit rules requiring sign-off.
- **Avoid / Simplify When:** The action is read-only or low-risk—prefer deterministic validation rules or read-only tool permissions instead of interrupting the user.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why shouldn't you use Python's built-in <code>input()</code> inside a LlamaIndex workflow step?</summary>

- **Concise Answer:** `input()` blocks the OS thread and stalls the `asyncio` event loop, preventing other concurrent workflow runs and streaming events from progressing.
- **Go Deeper:** `ctx.wait_for_event(HumanResponseEvent, waiter_event=InputRequiredEvent(...))` yields control back to the event loop and emits the prompt over `handler.stream_events()`, letting an API server return immediately and inject the response later.
- **Common Trap:** Assuming `async def` automatically makes blocking I/O non-blocking.
</details>

<details>
<summary>2. [Intermediate] How do you handle human approvals that take hours or days across server restarts?</summary>

- **Concise Answer:** Don't keep the workflow alive in memory. Emit `InputRequiredEvent`, serialize the `Context` (`ctx.to_dict(serializer=JsonSerializer())` in Python or `CheckpointStore` in TS) to Redis/PostgreSQL, and exit cleanly. When the webhook arrives, rehydrate `Context.from_dict(...)` and resume.
- **Go Deeper:** Pair the checkpoint with an idempotency key (`correlation_id`) so retried webhooks don't double-execute the post-approval step.
- **Common Trap:** Setting `Workflow(timeout=86400)` in memory and losing all in-flight approvals on a container deploy.
</details>

<details>
<summary>3. [Advanced] How does TypeScript <code>@llamaindex/workflow</code> differ from Python <code>llama-index-workflows</code> for HITL?</summary>

- **Concise Answer:** Python supports mid-step coroutine suspension via `ctx.wait_for_event()`, whereas `@llamaindex/workflow` uses event-driven handlers (`wf.handle([humanResponse], ...)`), requiring you to split "before approval" and "after approval" into separate handlers and subscribe to `ctx.stream.until(...)` before dispatching the start event.
- **Go Deeper:** Splitting into explicit event handlers makes state transitions explicit and easy to serialize between HTTP requests.
- **Common Trap:** Calling `ctx.sendEvent()` before attaching `ctx.stream.until(stopEvent)` in TS, which drops synchronous events and deadlocks the stream consumer.
</details>

---

## 10. Further Reading
- [LlamaIndex Workflows Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: Agent Workflows & Multi-Agent Handoff](./03-agent-workflows-and-multi-agent-handoff.md) | [Module Index](./README.md) | [Next: MCP Integration](./05-mcp-integration.md)
