# Human-in-the-Loop Basics (`HumanInTheLoopMiddleware`, Checkpointers, `Command`) (Dual-Language Framework Note)

> Pausing sensitive tool executions for human approval, editing, or rejection using `HumanInTheLoopMiddleware` / `humanInTheLoopMiddleware`, LangGraph checkpointers (`InMemorySaver` / `MemorySaver`), and `Command(resume=...)`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`) + LangGraph (`langgraph` / `@langchain/langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [02-middleware-and-guardrails.md](./02-middleware-and-guardrails.md), [../../langgraph/README.md](../../langgraph/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langchain 1.6.0`, `langgraph 1.3.3`, Python `3.14.0` |
| **TypeScript Baseline** | `langchain ^1.6.11`, `@langchain/langgraph ^1.8.0`, Node `v24.11.1` |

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
- **What It Is:** Human-in-the-loop (HITL) middleware intercepts specified tool calls before execution, checkpoints the graph state under a `thread_id`, and emits a LangGraph `__interrupt__` payload. A human (or approval UI) then resumes the exact same thread with `Command(resume=...)` containing an `approve`, `edit`, or `reject` decision.
- **Why It Exists:** Destructive or irreversible actions (deleting records, sending emails, transferring funds) should never execute autonomously on LLM output alone. Because LangGraph persists the paused state in a checkpointer, the process can wait seconds or days without holding open HTTP connections or worker threads.
- **Cross-Link:** For deep-dive checkpointing, Postgres persistence, and custom `interrupt()` nodes, see [LangGraph Track](../../langgraph/README.md).
- **Setup Reference:** Shared fake models live in [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Caller / UI
    participant Agent as create_agent / createAgent
    participant HITL as HumanInTheLoopMiddleware
    participant CP as Checkpointer (InMemorySaver / MemorySaver)

    App->>Agent: invoke(input, { thread_id: "t1" })
    Agent->>HITL: Tool call "delete_record"
    HITL->>CP: Save graph state at interrupt
    HITL-->>App: Return __interrupt__ (action_requests)
    Note over App: Human reviews & approves
    App->>Agent: invoke(Command(resume={ decisions: [{ type: "approve" }] }), { thread_id: "t1" })
    Agent->>CP: Load checkpoint for "t1"
    Agent->>Agent: Execute delete_record -> ToolMessage -> Final AIMessage
    Agent-->>App: Completed result
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeToolChatModel` pattern from [../00-setup/04-provider-interface-and-fake-model.md](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import Any

from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.tools import tool
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage, HumanMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools: Any, **kwargs: Any) -> Any:
        return self


@tool
def delete_record(record_id: str) -> str:
    """Permanently delete a database record."""
    return f"Deleted record {record_id}"


fake_llm = FakeToolChatModel(
    messages=iter([
        AIMessage(
            content="",
            tool_calls=[{"name": "delete_record", "args": {"record_id": "rec-101"}, "id": "call_del_1", "type": "tool_call"}],
        ),
        AIMessage(content="Record rec-101 has been deleted."),
    ])
)

checkpointer = InMemorySaver()
agent = create_agent(
    model=fake_llm,
    tools=[delete_record],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"delete_record": True})],
    checkpointer=checkpointer,
)

cfg = {"configurable": {"thread_id": "hil-thread-1"}}
paused = agent.invoke({"messages": [HumanMessage(content="Delete rec-101")]}, config=cfg)
print("interrupted:", "__interrupt__" in paused)
if "__interrupt__" in paused:
    intr = paused["__interrupt__"][0]
    print("interrupt_action:", intr.value["action_requests"][0]["name"])

resumed = agent.invoke(
    Command(resume={"decisions": [{"type": "approve"}]}),
    config=cfg,
)
print("resumed_tool_msg:", resumed["messages"][-2].content)
print("resumed_final:", resumed["messages"][-1].content)
```

**Observed Output (Python, scratch-verified):**
```text
interrupted: True
interrupt_action: delete_record
resumed_tool_msg: Deleted record rec-101
resumed_final: Record rec-101 has been deleted.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` and `MemorySaver` / `Command` from `@langchain/langgraph`.

```typescript
import { createAgent, FakeToolCallingModel, HumanMessage, humanInTheLoopMiddleware, tool } from "langchain";
import { Command, MemorySaver } from "@langchain/langgraph";
import { z } from "zod";

const deleteRecord = tool(
  async ({ recordId }) => `Deleted record ${recordId}`,
  {
    name: "delete_record",
    description: "Permanently delete a database record.",
    schema: z.object({ recordId: z.string() }),
  }
);

const fakeModel = new FakeToolCallingModel({
  toolCalls: [
    [{ name: "delete_record", args: { recordId: "rec-101" }, id: "call_del_1" }],
    [],
  ],
});

const checkpointer = new MemorySaver();
const agent = createAgent({
  model: fakeModel,
  tools: [deleteRecord],
  middleware: [
    humanInTheLoopMiddleware({
      interruptOn: { delete_record: true },
    }),
  ],
  checkpointer,
});

const config = { configurable: { thread_id: "ts-hil-1" } };
const paused = (await agent.invoke(
  { messages: [new HumanMessage("Delete rec-101")] },
  config
)) as Record<string, unknown>;

const interrupts = paused["__interrupt__"] as Array<{ value: { actionRequests: Array<{ name: string }> } }> | undefined;
console.log("ts_interrupted:", Boolean(interrupts?.length));
console.log("ts_interrupt_action:", interrupts?.[0]?.value?.actionRequests?.[0]?.name);

const resumed = await agent.invoke(
  new Command({ resume: { decisions: [{ type: "approve" }] } }),
  config
);
const msgs = resumed.messages;
console.log("ts_resumed_tool_msg:", msgs[msgs.length - 2]?.content);
```

**Observed Output (TypeScript, scratch-verified):**
```text
ts_interrupted: true
ts_interrupt_action: delete_record
ts_resumed_tool_msg: Deleted record rec-101
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Middleware** | `HumanInTheLoopMiddleware(interrupt_on={...})` | `humanInTheLoopMiddleware({ interruptOn: {...} })` | Same decision types: `approve`, `edit`, `reject` |
| **In-Memory Checkpointer** | `InMemorySaver` (alias `MemorySaver`) from `langgraph.checkpoint.memory` | `MemorySaver` from `@langchain/langgraph` | For dev/tests only; swap to Postgres checkpointer in prod |
| **Interrupt Payload Keys** | `intr.value["action_requests"]` (snake_case) | `interrupts[0].value.actionRequests` (camelCase) | Watch key casing when building shared approval UIs |
| **Resume Command** | `Command(resume={"decisions": [...]})` | `new Command({ resume: { decisions: [...] } })` | Must pass the exact same `thread_id` in `config` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the checkpointer behind a factory/interface (`BaseCheckpointSaver` in Python & TS) so local tests use `InMemorySaver` / `MemorySaver` while production injects Postgres/Redis persistence without touching agent logic.
- **Caching & Queues:** When an interrupt fires, enqueue a notification (Slack, email, webhook) in a Redis-backed queue keyed by `thread_id` so human reviewers can approve asynchronously.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `checkpointer` | Both | Interrupt cannot persist state or resume fails | Always pass `checkpointer=InMemorySaver()` (dev) or Postgres saver (prod) |
| Missing `thread_id` in `config` | Both | `ValueError` / checkpointer key error on invoke | Always supply `{"configurable": {"thread_id": ...}}` |
| Using a new `thread_id` on resume | Both | Agent starts a fresh run instead of resuming | Reuse the exact `thread_id` from the interrupted invocation |
| Interrupting read-only tools | Both | Annoying approval fatigue for users | Only set `interrupt_on` for mutating, costly, or external-facing tools |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Tools perform irreversible mutations, financial actions, external communications, or high-privilege operations requiring human sign-off.
- **Avoid / Simplify When:** Tools are strictly read-only and low-risk—let them run automatically to keep latency low.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does HumanInTheLoopMiddleware require a LangGraph checkpointer and thread_id?</summary>

- **Concise Answer:** Pausing an agent frees the server process; the checkpointer serializes the exact graph state under `thread_id` so `Command(resume=...)` can reload and continue from the interrupted tool call.
- **Go Deeper:** Without a checkpointer, there is nowhere to store the pending `AIMessage(tool_calls=...)` between HTTP requests.
- **Common Trap:** Using `InMemorySaver` / `MemorySaver` in multi-worker production deployments—state is lost on restart or across workers.
</details>

<details>
<summary>2. [Intermediate] What three decision types can a human send back in Command(resume=...)?</summary>

- **Concise Answer:** `approve` (run tool as-is), `edit` (modify tool arguments before execution), and `reject` (skip execution and return feedback to the model).
- **Go Deeper:** In `batched` interrupt mode, multiple pending tool calls in one turn receive a matching list of `decisions`.
- **Common Trap:** Sending a single decision object instead of `{"decisions": [...]}` when resuming `HumanInTheLoopMiddleware`.
</details>

<details>
<summary>3. [Advanced] How does HITL behave if an agent emits two sensitive tool calls in parallel?</summary>

- **Concise Answer:** By default (`interrupt_mode="batched"`), `HumanInTheLoopMiddleware` surfaces all matching tool calls together in `action_requests` so the reviewer submits one `decisions` array in order.
- **Go Deeper:** You can also configure per-tool `allowed_decisions` via `InterruptOnConfig` (e.g., allow `approve`/`reject` but disallow `edit`).
- **Common Trap:** Assuming each tool call triggers a separate round-trip when `batched` mode is active.
</details>

---

## 10. Further Reading
- [LangGraph Track Overview](../../langgraph/README.md)
- [LangChain Python Human-in-the-Loop Docs](https://python.langchain.com/docs/introduction/)
- [LangChain JS/TS Human-in-the-Loop Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: 02 Middleware & Guardrails](./02-middleware-and-guardrails.md) | [Module Index](./README.md) | [Next: 04 MCP Tools via Adapters](./04-mcp-tools-via-adapters.md)
