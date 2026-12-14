# Support Ticket Triage & HITL Escalation (Production Pattern Recipe)

> Customer support agent built with `create_agent` / `createAgent`, `HumanInTheLoopMiddleware`, and LangGraph checkpointers that pauses sensitive refund actions for human approval via `Command(resume=...)`.

| Metadata | Value |
| :--- | :--- |
| **Track** | langchain |
| **Level** | Intermediate |
| **Prerequisites** | [`../03-agents-and-tools/03-human-in-the-loop-basics.md`](../03-agents-and-tools/03-human-in-the-loop-basics.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Implement** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Problem & Goal](#1-problem--goal)
2. [Architecture Diagram](#2-architecture-diagram)
3. [Components & Interfaces Used](#3-components--interfaces-used)
4. [Step-by-Step Implementation](#4-step-by-step-implementation)
5. [Verification & Expected Output](#5-verification--expected-output)
6. [Failure Modes, Retries & Fallbacks](#6-failure-modes-retries--fallbacks)
7. [Performance, Cost & Caching](#7-performance-cost--caching)
8. [Related Recipes & Further Reading](#8-related-recipes--further-reading)

---

## 1. Problem & Goal
- **Scenario:** A support triage agent can read ticket details and draft replies autonomously, but issuing a financial refund (`issue_refund`) must pause execution until a human agent approves or rejects it.
- **Success Criteria:**
  - Execution pauses cleanly at `__interrupt__` when `issue_refund` is called.
  - State is persisted per `thread_id` in a LangGraph checkpointer (`InMemorySaver` / `MemorySaver` in dev; Postgres in prod).
  - Resuming with `Command(resume={"decisions": [{"type": "approve"}]})` completes the tool call and returns the final response.

---

## 2. Architecture Diagram

```mermaid
sequenceDiagram
    participant User as Ticket Event
    participant Agent as create_agent + HITL Middleware
    participant CP as Checkpointer (thread_id)
    participant Human as Support Reviewer

    User->>Agent: invoke(ticket, thread_id="triage-404")
    Agent->>CP: Save state before issue_refund
    Agent-->>Human: __interrupt__ (approve / reject?)
    Human->>Agent: invoke(Command(resume=approve), thread_id="triage-404")
    Agent->>Agent: Execute issue_refund & finalize
```

---

## 3. Components & Interfaces Used
- **Shared Setup:** [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Interfaces:** `HumanInTheLoopMiddleware` / `humanInTheLoopMiddleware`, `InMemorySaver` / `MemorySaver`, `Command(resume=...)`.

---

## 4. Step-by-Step Implementation

### Step 1: Python Implementation (`HumanInTheLoopMiddleware` + `InMemorySaver`)

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain_core.messages import HumanMessage
from langchain_core.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command


@tool
def issue_refund(ticket_id: str, amount_usd: float) -> str:
    """Issue a customer refund (requires human approval)."""
    return f"Refund of ${amount_usd:.2f} issued for {ticket_id}."


def run_triage(model: object) -> tuple[bool, str]:
    agent = create_agent(
        model=model,
        tools=[issue_refund],
        middleware=[HumanInTheLoopMiddleware(interrupt_on={"issue_refund": True})],
        checkpointer=InMemorySaver(),
    )
    config = {"configurable": {"thread_id": "triage-404"}}
    paused = agent.invoke(
        {"messages": [HumanMessage(content="Ticket TCK-404: duplicate charge of $49")]},
        config=config,
    )
    resumed = agent.invoke(
        Command(resume={"decisions": [{"type": "approve"}]}),
        config=config,
    )
    return "__interrupt__" in paused, str(resumed["messages"][-1].content)
```

### Step 2: TypeScript Implementation (`humanInTheLoopMiddleware` + `MemorySaver`)

```typescript
import { createAgent, humanInTheLoopMiddleware, tool } from "langchain";
import type { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { HumanMessage } from "@langchain/core/messages";
import { Command, MemorySaver } from "@langchain/langgraph";
import { z } from "zod";

const issueRefund = tool(
  async ({ ticket_id, amount_usd }) =>
    `Refund of $${amount_usd.toFixed(2)} issued for ${ticket_id}.`,
  {
    name: "issue_refund",
    description: "Issue a customer refund (requires human approval).",
    schema: z.object({ ticket_id: z.string(), amount_usd: z.number() }),
  }
);

export async function runTriage(model: BaseChatModel) {
  const agent = createAgent({
    model,
    tools: [issueRefund],
    middleware: [humanInTheLoopMiddleware({ interruptOn: { issue_refund: true } })],
    checkpointer: new MemorySaver(),
  });
  const config = { configurable: { thread_id: "triage-404" } };
  const paused = await agent.invoke(
    { messages: [new HumanMessage("Ticket TCK-404: duplicate charge of $49")] },
    config
  );
  const resumed = await agent.invoke(
    new Command({ resume: { decisions: [{ type: "approve" }] } }),
    config
  );
  return { interrupted: "__interrupt__" in paused, final: resumed.messages.at(-1)?.content };
}
```

---

## 5. Verification & Expected Output

**Observed Output (Python `3.14.0` + `langchain 1.6.0`, scratch-verified offline):**
```text
=== Recipe 02: Support Ticket Triage ===
Interrupted: True
Final response: Ticket TCK-404 resolved: $49.00 refund approved and issued.
```

**Observed Output (TypeScript `vitest` on Node `v24.11.1`, scratch-verified offline):**
```text
ts_02_interrupted: true
ts_02_final: Ticket TCK-404: duplicate charge of $49-Ticket TCK-404: duplicate charge of $49-Refund of $49.00 issued for TCK-404.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| **Missing `checkpointer` or `thread_id`** | Interrupt cannot persist or resume | Always pass both `checkpointer` and `configurable.thread_id` |
| **In-memory checkpointer in multi-replica prod** | Resume hits another pod and loses state | Swap `InMemorySaver` / `MemorySaver` for PostgresSaver in production |
| **Duplicate refund on retry** | Customer refunded twice | Make `issue_refund` idempotent using `ticket_id` as an idempotency key |

---

## 7. Performance, Cost & Caching
- **Caching:** Cache static FAQ/policy snippets in Redis so triage classification only pays for dynamic ticket text.
- **Queues:** Push human-approval notifications (Slack/Zendesk webhooks) to a Redis queue when `__interrupt__` fires.

---

## 8. Related Recipes & Further Reading
- [Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)
- Prev: [01-sql-analytics-agent.md](./01-sql-analytics-agent.md) | Next: [03-research-assistant.md](./03-research-assistant.md)

---

**Navigation:** [Prev: SQL Analytics Agent](./01-sql-analytics-agent.md) | [Module Index](./README.md) | [Next: Research Assistant](./03-research-assistant.md)
