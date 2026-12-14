# Customer Support Agent with Escalation (Production Pattern Recipe)

> Triage incoming support tickets automatically, resolve standard FAQs directly, and pause high-value refunds or outages for human supervisor approval via `interrupt()` and `Command(resume=...)`.

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md), [Patterns Module](../04-patterns/README.md) |
| **Time to Implement** | 20–30 minutes |
| **Status** | Complete (Python & TypeScript verified offline) |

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
- **Scenario:** A customer support backend receives mixed tickets (shipping FAQs, high-value refund requests > $50, and outage reports). Low-risk FAQs should resolve immediately; high-risk tickets must pause and wait for a human supervisor decision without losing conversation state.
- **Success Criteria:** Deterministic routing via `Command(goto=...)`, zero lost state across human pause/resume, and bounded execution via `recursion_limit` / `recursionLimit`.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    START((START)) --> Triage[triage_ticket]
    Triage -->|FAQ| Auto[auto_resolve]
    Triage -->|Refund > 50 or Outage| Escalate["human_escalation (interrupt)"]
    Auto --> END((END))
    Escalate -->|Command resume| END
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` and `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) (swap with `LiveChatProvider` via `MODEL_NAME` in production).
- **Checkpointer:** `InMemorySaver` (Python) / `MemorySaver` (TypeScript) for local verification; use `PostgresSaver` in production.
- **Primitives:** `StateGraph`, `Command(goto=..., update=...)`, `interrupt(payload)`, and `Command(resume=...)`.

---

## 4. Step-by-Step Implementation

> **Interrupt Semantics Note:** When resumed via `Command(resume=...)`, the interrupted node (`human_escalation`) **re-executes from its start**. Keep any non-idempotent side effects (e.g., issuing a Stripe refund) *after* `interrupt()` returns or wrap them in an idempotent `@task` / `task`.

### Python Implementation

```python
from __future__ import annotations

import operator
from typing import Annotated, Literal, TypedDict

from langchain_core.messages import BaseMessage, HumanMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class SupportState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]
    ticket_id: str
    category: Literal["faq", "refund", "outage", ""]
    refund_amount: float
    escalation_decision: str
    resolution: str


def build_support_graph(provider: ChatProvider, checkpointer: InMemorySaver):
    model = provider.get_chat_model()

    def triage_ticket(state: SupportState) -> Command[Literal["auto_resolve", "human_escalation"]]:
        text = state["messages"][-1].content.lower()
        if "refund" in text and state["refund_amount"] > 50.0:
            return Command(update={"category": "refund"}, goto="human_escalation")
        if "outage" in text:
            return Command(update={"category": "outage"}, goto="human_escalation")
        return Command(update={"category": "faq"}, goto="auto_resolve")

    def auto_resolve(state: SupportState) -> dict:
        reply = model.invoke(state["messages"])
        return {
            "messages": [reply],
            "resolution": f"Auto-resolved ({state['category']}): {reply.content}",
        }

    def human_escalation(state: SupportState) -> dict:
        # On resume via Command(resume=...), this node re-executes from its start.
        decision = interrupt(
            {
                "ticket_id": state["ticket_id"],
                "category": state["category"],
                "refund_amount": state["refund_amount"],
                "prompt": "Approve escalation resolution? (approve/deny)",
            }
        )
        reply = model.invoke(state["messages"])
        status = "Approved" if decision == "approve" else "Denied"
        return {
            "messages": [reply],
            "escalation_decision": str(decision),
            "resolution": f"Escalation {status} for {state['ticket_id']}: {reply.content}",
        }

    builder = StateGraph(SupportState)
    builder.add_node("triage_ticket", triage_ticket)
    builder.add_node("auto_resolve", auto_resolve)
    builder.add_node("human_escalation", human_escalation)
    builder.add_edge(START, "triage_ticket")
    builder.add_edge("auto_resolve", END)
    builder.add_edge("human_escalation", END)
    return builder.compile(checkpointer=checkpointer)
```

### TypeScript Implementation

```typescript
import { BaseMessage, HumanMessage } from "@langchain/core/messages";
import {
  Annotation,
  Command,
  END,
  interrupt,
  MemorySaver,
  START,
  StateGraph,
} from "@langchain/langgraph";

const SupportState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (x, y) => x.concat(y),
    default: () => [],
  }),
  ticketId: Annotation<string>(),
  category: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  refundAmount: Annotation<number>({ reducer: (_, y) => y, default: () => 0 }),
  escalationDecision: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  resolution: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
});

export function buildSupportGraph(provider: ChatProvider, checkpointer: MemorySaver) {
  const model = provider.getChatModel();

  const triageTicket = async (state: typeof SupportState.State) => {
    const text = String(state.messages[state.messages.length - 1].content).toLowerCase();
    if (text.includes("refund") && state.refundAmount > 50) {
      return new Command({ update: { category: "refund" }, goto: "human_escalation" });
    }
    if (text.includes("outage")) {
      return new Command({ update: { category: "outage" }, goto: "human_escalation" });
    }
    return new Command({ update: { category: "faq" }, goto: "auto_resolve" });
  };

  const autoResolve = async (state: typeof SupportState.State) => {
    const reply = await model.invoke(state.messages);
    return {
      messages: [reply],
      resolution: `Auto-resolved (${state.category}): ${reply.content}`,
    };
  };

  const humanEscalation = async (state: typeof SupportState.State) => {
    // On resume via new Command({ resume }), this node re-executes from its start.
    const decision = interrupt({
      ticketId: state.ticketId,
      category: state.category,
      refundAmount: state.refundAmount,
      prompt: "Approve escalation resolution? (approve/deny)",
    });
    const reply = await model.invoke(state.messages);
    const status = decision === "approve" ? "Approved" : "Denied";
    return {
      messages: [reply],
      escalationDecision: String(decision),
      resolution: `Escalation ${status} for ${state.ticketId}: ${reply.content}`,
    };
  };

  return new StateGraph(SupportState)
    .addNode("triage_ticket", triageTicket, {
      ends: ["auto_resolve", "human_escalation"],
    })
    .addNode("auto_resolve", autoResolve)
    .addNode("human_escalation", humanEscalation)
    .addEdge(START, "triage_ticket")
    .addEdge("auto_resolve", END)
    .addEdge("human_escalation", END)
    .compile({ checkpointer });
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
Case 1: Auto-resolved (faq): Standard shipping takes 3-5 business days.
Case 2 paused interrupt: {'ticket_id': 'T-202', 'category': 'refund', 'refund_amount': 120.0, 'prompt': 'Approve escalation resolution? (approve/deny)'}
Case 2 resumed: Escalation Approved for T-202: Refund of $120.00 has been issued to your card.
```

**TypeScript (scratch-verified):**
```text
Case 1: Auto-resolved (faq): Standard shipping takes 3-5 business days.
Case 2 paused interrupt: {"ticketId":"T-202","category":"refund","refundAmount":120,"prompt":"Approve escalation resolution? (approve/deny)"}
Case 2 resumed: Escalation Approved for T-202: Refund of $120.00 has been issued to your card.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Duplicate side effect on resume | Refund issued twice | Keep payment API calls *after* `interrupt()` and pass `ticket_id` as an idempotency key |
| Missing `thread_id` in config | `interrupt()` cannot resume | Enforce `configurable.thread_id` validation at the API boundary |
| Unserializable state object | Checkpointer serialization fails | Store only JSON/msgpack-safe primitives; set `LANGGRAPH_STRICT_MSGPACK=true` |

---

## 7. Performance, Cost & Caching
- **Fast-Path Triage:** Deterministic keyword/rule checks in `triage_ticket` avoid an extra LLM call for obvious refund/outage escalations.
- **Checkpointer Serialization:** Keep `messages` bounded (e.g., summarize or trim older turns) and enable `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 8. Related Recipes & Further Reading
- [Research Agent with Human Approval](./01-research-agent-with-human-approval.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Research Agent with Human Approval](./01-research-agent-with-human-approval.md)
