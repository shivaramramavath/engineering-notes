# Testing Graphs (Dual-Language Framework Note)

> Test LangGraph nodes in isolation as pure functions and verify full multi-step checkpointed trajectories, `interrupt()` pauses, and `Command(resume=...)` resumptions offline using `pytest` (Python) and `vitest` (TypeScript) with `InMemorySaver` / `MemorySaver`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md), [`../03-persistence-and-memory/03-interrupts-and-resume-patterns.md`](../03-persistence-and-memory/03-interrupts-and-resume-patterns.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `pytest 9.2.0`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `vitest ^5.1.2`, Node `v24.11.1` |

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
- **What It Is:** A two-tier testing strategy for LangGraph: (1) **unit tests** that invoke individual node functions directly with synthetic state dicts, and (2) **integration/graph tests** that compile the full `StateGraph` with `InMemorySaver` / `MemorySaver` and a deterministic `FakeListChatModel` to assert state transitions, checkpoint snapshots (`get_state` / `getState`), and `interrupt()` / `Command(resume=...)` flows.
- **Why It Exists:** Live LLM calls are slow, non-deterministic, and expensive in CI. Separating pure node logic from graph wiring lets you run hundreds of graph topology and HITL resume tests in milliseconds with zero API keys.
- **Setup Reference:** Provider interfaces, `FakeListChatModel`, and workspace setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Unit["Tier 1: Unit Test<br/>classify_ticket(state)"] -->|Direct call| NodeFn["Pure Node Function"]
    Integ["Tier 2: Graph Test<br/>pytest / vitest"] -->|FakeListChatModel + InMemorySaver| Graph["Compiled StateGraph"]
    Graph -->|Pause at interrupt| Snap["get_state(config)<br/>next == ('gate',)"]
    Snap -->|Command(resume=True)| Graph
    Graph -->|Assert final state| Pass["CI Pass (0 API calls)"]
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` and workspace conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from __future__ import annotations

import operator
from typing import Annotated, TypedDict

import pytest
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import AIMessage, BaseMessage, HumanMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class SupportState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]
    ticket_tier: str
    approved: bool


def classify_ticket(state: SupportState) -> dict:
    last_text = state["messages"][-1].content.lower()
    tier = "urgent" if "outage" in last_text else "standard"
    return {"ticket_tier": tier}


def build_support_graph(model: FakeListChatModel, checkpointer: InMemorySaver):
    def draft_reply(state: SupportState) -> dict:
        reply = model.invoke(state["messages"])
        return {"messages": [reply]}

    def human_gate(state: SupportState) -> dict:
        if state["ticket_tier"] == "urgent":
            # Note: on Command(resume=...), human_gate re-executes from its start
            decision = interrupt({"tier": state["ticket_tier"], "draft": state["messages"][-1].content})
            return {"approved": bool(decision)}
        return {"approved": True}

    builder = StateGraph(SupportState)
    builder.add_node("classify", classify_ticket)
    builder.add_node("draft", draft_reply)
    builder.add_node("gate", human_gate)
    builder.add_edge(START, "classify")
    builder.add_edge("classify", "draft")
    builder.add_edge("draft", "gate")
    builder.add_edge("gate", END)
    return builder.compile(checkpointer=checkpointer)


def test_classify_ticket_unit() -> None:
    out = classify_ticket({"messages": [HumanMessage(content="API outage in us-east")], "ticket_tier": "", "approved": False})
    assert out == {"ticket_tier": "urgent"}


def test_urgent_interrupt_and_resume() -> None:
    model = FakeListChatModel(responses=["We are investigating the outage now."])
    saver = InMemorySaver()
    graph = build_support_graph(model, saver)
    config = {"configurable": {"thread_id": "t-prod-00"}}

    paused = graph.invoke(
        {"messages": [HumanMessage(content="Production outage")], "ticket_tier": "", "approved": False},
        config=config,
    )
    assert "__interrupt__" in paused
    assert graph.get_state(config).next == ("gate",)

    resumed = graph.invoke(Command(resume=True), config=config)
    assert resumed["approved"] is True
    assert resumed["ticket_tier"] == "urgent"
    assert isinstance(resumed["messages"][-1], AIMessage)
```

**Observed Output (Python, scratch-verified via `pytest -v`):**
```text
============================= test session starts =============================
platform win32 -- Python 3.14.0, pytest-9.2.0, pluggy-1.7.0 -- E:\Learning\LG-scratch\py\.venv\Scripts\python.exe
collecting ... collected 2 items

..\LG-scratch\py\test_prod00.py::test_classify_ticket_unit PASSED        [ 50%]
..\LG-scratch\py\test_prod00.py::test_urgent_interrupt_and_resume PASSED [100%]

============================== 2 passed in 1.59s ==============================
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeListChatModel` and workspace conventions from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { describe, expect, it } from "vitest";
import { FakeListChatModel } from "@langchain/core/utils/testing";
import { AIMessage, BaseMessage, HumanMessage } from "@langchain/core/messages";
import { Annotation, Command, END, MemorySaver, START, StateGraph, interrupt } from "@langchain/langgraph";

const SupportState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (prev, next) => prev.concat(next),
    default: () => [],
  }),
  ticketTier: Annotation<string>({ reducer: (_, next) => next, default: () => "" }),
  approved: Annotation<boolean>({ reducer: (_, next) => next, default: () => false }),
});

function classifyTicket(state: typeof SupportState.State) {
  const lastText = String(state.messages[state.messages.length - 1]?.content ?? "").toLowerCase();
  return { ticketTier: lastText.includes("outage") ? "urgent" : "standard" };
}

function buildSupportGraph(model: FakeListChatModel, checkpointer: MemorySaver) {
  const draftReply = async (state: typeof SupportState.State) => {
    const reply = await model.invoke(state.messages);
    return { messages: [reply] };
  };

  const humanGate = (state: typeof SupportState.State) => {
    if (state.ticketTier === "urgent") {
      // Note: on Command({ resume }), humanGate re-executes from its start
      const lastMsg = state.messages[state.messages.length - 1];
      const decision = interrupt({ tier: state.ticketTier, draft: lastMsg?.content });
      return { approved: Boolean(decision) };
    }
    return { approved: true };
  };

  return new StateGraph(SupportState)
    .addNode("classify", classifyTicket)
    .addNode("draft", draftReply)
    .addNode("gate", humanGate)
    .addEdge(START, "classify")
    .addEdge("classify", "draft")
    .addEdge("draft", "gate")
    .addEdge("gate", END)
    .compile({ checkpointer });
}

describe("Support graph", () => {
  it("classifies outage tickets as urgent (unit test)", () => {
    const out = classifyTicket({
      messages: [new HumanMessage("API outage in us-east")],
      ticketTier: "",
      approved: false,
    });
    expect(out).toEqual({ ticketTier: "urgent" });
  });

  it("pauses on urgent ticket and resumes via Command", async () => {
    const model = new FakeListChatModel({ responses: ["We are investigating the outage now."] });
    const saver = new MemorySaver();
    const graph = buildSupportGraph(model, saver);
    const config = { configurable: { thread_id: "t-prod-00" } };

    const paused = await graph.invoke(
      { messages: [new HumanMessage("Production outage")] },
      config
    );
    expect("__interrupt__" in paused).toBe(true);
    const snapshot = await graph.getState(config);
    expect(snapshot.next).toEqual(["gate"]);

    const resumed = await graph.invoke(new Command({ resume: true }), config);
    expect(resumed.approved).toBe(true);
    expect(resumed.ticketTier).toBe("urgent");
    expect(resumed.messages[resumed.messages.length - 1]).toBeInstanceOf(AIMessage);
  });
});
```

**Observed Output (TypeScript, scratch-verified via `npx vitest run`):**
```text
 RUN  v5.1.2 E:/Learning/LG-scratch/ts

 ✓ prod00.test.ts (2 tests) 117ms

 Test Files  1 passed (1)
      Tests  2 passed (2)
   Start at  16:13:12
   Duration  2.93s (import 90%, tests 5%, transform 4%, worker 1%)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Test Runner** | `pytest` (`test_*.py`) | `vitest` (`*.test.ts`) | Both run async tests natively (`pytest-asyncio` / `anyio` vs native `async` in `vitest`). |
| **In-Memory Checkpointer** | `InMemorySaver` (`langgraph.checkpoint.memory`) | `MemorySaver` (`@langchain/langgraph`) | Identical checkpoint semantics; class names differ. |
| **State Snapshot `next`** | `tuple` (`("gate",)`) | `string[]` (`["gate"]`) | Assert tuple equality in Python, array equality (`toEqual`) in TS. |
| **Feature Parity** | Full | Full | Both support `FakeListChatModel`, `get_state`/`getState`, and `Command(resume=...)`. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject `ChatProvider` (`Protocol` / `interface`) and `BaseCheckpointSaver` into `build_support_graph(model, checkpointer)` so tests swap in `FakeListChatModel` + `InMemorySaver`/`MemorySaver` while production injects live models + `PostgresSaver`.
- **Caching & Isolation:** Always create a fresh `InMemorySaver()` / `MemorySaver()` per test case (or unique `thread_id`) so checkpoint state never leaks between tests.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Reusing a single `InMemorySaver` and `thread_id` across tests | Both | Second test resumes stale state from the first test | Instantiate a fresh checkpointer per test or generate a UUID `thread_id`. |
| Placing side effects before `interrupt()` without `@task` / `task` | Both | Side effect executes twice when `Command(resume=...)` re-runs the node from its start | Move side effects after `interrupt()` or wrap them in `@task` / `task`. |
| Hard-coding live model IDs in unit tests | Both | CI fails without API keys and incurs latency/cost | Inject `FakeListChatModel` via `ChatProvider`; gate live smoke tests behind an env flag. |
| Omitting `recursion_limit` / `recursionLimit` on cyclic test graphs | Both | Infinite loop in buggy routing tests hangs until default limit (25) | Set a tight `recursion_limit: 5` in tests for cyclic graphs. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building any multi-node workflow, conditional router, or HITL `interrupt()` flow—every PR should run deterministic node unit tests and `InMemorySaver` / `MemorySaver` graph tests.
- **Avoid / Simplify When:** Testing prompt quality or semantic tone—use trajectory/invariant evals (`01-evaluating-agent-trajectories.md`) or an LLM-as-judge eval suite rather than brittle exact-string assertions.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you test LangGraph nodes both in isolation and inside a compiled StateGraph?</summary>

- **Concise Answer:** Node unit tests verify pure business logic and edge cases fast, while compiled graph tests with `InMemorySaver`/`MemorySaver` verify state reducers, conditional edge routing, and checkpointed `interrupt()`/`Command(resume=...)` behavior.
- **Go Deeper:** Reducers (like `operator.add` or `Annotation` concat) only run inside `StateGraph`; a node returning `{"messages": [msg]}` looks identical in isolation, but a broken reducer only surfaces in a compiled graph test.
- **Common Trap:** Only testing nodes in isolation and missing broken edge names or missing `checkpointer` wiring.
</details>

<details>
<summary>2. [Intermediate] How do you test an `interrupt()` human-in-the-loop gate without manual input?</summary>

- **Concise Answer:** Compile with `InMemorySaver`/`MemorySaver`, invoke with a `thread_id`, assert `"__interrupt__" in result` and `get_state(config).next == ("gate",)`, then invoke again with `Command(resume=...)` on the same `thread_id`.
- **Go Deeper:** You can also assert the exact payload inside `result["__interrupt__"]` to verify the UI receives the expected approval prompt.
- **Common Trap:** Forgetting that resuming re-executes the interrupted node from its start—test that any pre-interrupt logic is idempotent.
</details>

<details>
<summary>3. [Advanced] How do you prevent flaky tests when testing cyclic agent graphs?</summary>

- **Concise Answer:** Inject a scripted `FakeListChatModel` (returning deterministic tool calls then a final answer), set a tight `recursion_limit`/`recursionLimit`, and assert both the final state and the visited node sequence.
- **Go Deeper:** Combine `FakeListChatModel` with `stream_mode="updates"` so you assert not just the end state, but that the graph didn't take an unintended extra loop.
- **Common Trap:** Asserting only the final `AIMessage` string, which hides infinite-loop regressions or unnecessary tool calls.
</details>

---

## 10. Further Reading
- [LangGraph Python Testing Guide](https://langchain-ai.github.io/langgraph/how-tos/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Module Index](./README.md) | [Module Index](./README.md) | [Next: Evaluating Agent Trajectories](./01-evaluating-agent-trajectories.md)
