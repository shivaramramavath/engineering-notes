# Multi-Agent Content Pipeline (Production Pattern Recipe)

> Coordinate `Researcher`, `Writer`, and `Editor` agents using a `Command(goto=...)` supervisor with bounded revision cycles (`max_revisions` + `recursion_limit`).

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md), [Supervisor Multi-Agent](../04-patterns/01-supervisor-multi-agent.md) |
| **Time to Implement** | 25–35 minutes |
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
- **Scenario:** A content team automates technical blog drafting: a `Researcher` gathers facts, a `Writer` produces a draft, and an `Editor` either requests revisions (`REVISE`) or signs off (`APPROVED`).
- **Success Criteria:** Clean centralized routing via `Command(goto=...)`, deterministic trace logging, and guaranteed termination via `max_revisions` and `recursion_limit`.

---

## 2. Architecture Diagram

```mermaid
flowchart TD
    START((START)) --> Sup[supervisor]
    Sup -->|no notes| Res[researcher]
    Sup -->|no draft or REVISE| Wri[writer]
    Sup -->|needs review| Edi[editor]
    Sup -->|APPROVED or max_revisions| END((END))
    Res --> Sup
    Wri --> Sup
    Edi --> Sup
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` / `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Primitives:** `StateGraph`, `Command(goto=..., update=...)`, `operator.add` / array concat reducer for `trace`.

---

## 4. Step-by-Step Implementation

### Python Implementation

```python
from __future__ import annotations

import operator
from typing import Annotated, Literal, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command


class ContentState(TypedDict):
    topic: str
    research_notes: str
    draft: str
    feedback: str
    approved: bool
    revision_count: int
    max_revisions: int
    trace: Annotated[list[str], operator.add]


def build_content_pipeline(provider: ChatProvider):
    model = provider.get_chat_model()

    def supervisor(
        state: ContentState,
    ) -> Command[Literal["researcher", "writer", "editor", "__end__"]]:
        if not state["research_notes"]:
            return Command(update={"trace": ["supervisor->researcher"]}, goto="researcher")
        if not state["draft"] or (
            state["feedback"] == "REVISE" and state["revision_count"] < state["max_revisions"]
        ):
            return Command(update={"trace": ["supervisor->writer"]}, goto="writer")
        if not state["approved"] and state["revision_count"] <= state["max_revisions"]:
            return Command(update={"trace": ["supervisor->editor"]}, goto="editor")
        return Command(update={"trace": ["supervisor->END"]}, goto=END)

    def researcher(state: ContentState) -> dict:
        reply = model.invoke([HumanMessage(content=f"Research: {state['topic']}")])
        return {"research_notes": str(reply.content), "trace": ["researcher"]}

    def writer(state: ContentState) -> dict:
        prompt = f"Write about {state['topic']} using {state['research_notes']}. Feedback: {state['feedback']}"
        reply = model.invoke([HumanMessage(content=prompt)])
        return {
            "draft": str(reply.content),
            "feedback": "",
            "revision_count": state["revision_count"] + 1,
            "trace": ["writer"],
        }

    def editor(state: ContentState) -> dict:
        reply = model.invoke([HumanMessage(content=f"Review draft: {state['draft']}")])
        verdict = str(reply.content).strip()
        if verdict.startswith("APPROVED"):
            return {"feedback": verdict, "approved": True, "trace": ["editor:APPROVED"]}
        return {"feedback": "REVISE", "approved": False, "trace": ["editor:REVISE"]}

    builder = StateGraph(ContentState)
    builder.add_node("supervisor", supervisor)
    builder.add_node("researcher", researcher)
    builder.add_node("writer", writer)
    builder.add_node("editor", editor)

    builder.add_edge(START, "supervisor")
    builder.add_edge("researcher", "supervisor")
    builder.add_edge("writer", "supervisor")
    builder.add_edge("editor", "supervisor")
    return builder.compile()
```

### TypeScript Implementation

```typescript
import { HumanMessage } from "@langchain/core/messages";
import { Annotation, Command, END, START, StateGraph } from "@langchain/langgraph";

const ContentState = Annotation.Root({
  topic: Annotation<string>(),
  researchNotes: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  draft: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  feedback: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  approved: Annotation<boolean>({ reducer: (_, y) => y, default: () => false }),
  revisionCount: Annotation<number>({ reducer: (_, y) => y, default: () => 0 }),
  maxRevisions: Annotation<number>({ reducer: (_, y) => y, default: () => 2 }),
  trace: Annotation<string[]>({ reducer: (x, y) => x.concat(y), default: () => [] }),
});

export function buildContentPipeline(provider: ChatProvider) {
  const model = provider.getChatModel();

  const supervisor = async (state: typeof ContentState.State) => {
    if (!state.researchNotes) {
      return new Command({ update: { trace: ["supervisor->researcher"] }, goto: "researcher" });
    }
    if (!state.draft || (state.feedback === "REVISE" && state.revisionCount < state.maxRevisions)) {
      return new Command({ update: { trace: ["supervisor->writer"] }, goto: "writer" });
    }
    if (!state.approved && state.revisionCount <= state.maxRevisions) {
      return new Command({ update: { trace: ["supervisor->editor"] }, goto: "editor" });
    }
    return new Command({ update: { trace: ["supervisor->END"] }, goto: END });
  };

  const researcher = async (state: typeof ContentState.State) => {
    const reply = await model.invoke([new HumanMessage(`Research: ${state.topic}`)]);
    return { researchNotes: String(reply.content), trace: ["researcher"] };
  };

  const writer = async (state: typeof ContentState.State) => {
    const prompt = `Write about ${state.topic} using ${state.researchNotes}. Feedback: ${state.feedback}`;
    const reply = await model.invoke([new HumanMessage(prompt)]);
    return {
      draft: String(reply.content),
      feedback: "",
      revisionCount: state.revisionCount + 1,
      trace: ["writer"],
    };
  };

  const editor = async (state: typeof ContentState.State) => {
    const reply = await model.invoke([new HumanMessage(`Review draft: ${state.draft}`)]);
    const verdict = String(reply.content).trim();
    if (verdict.startsWith("APPROVED")) {
      return { feedback: verdict, approved: true, trace: ["editor:APPROVED"] };
    }
    return { feedback: "REVISE", approved: false, trace: ["editor:REVISE"] };
  };

  return new StateGraph(ContentState)
    .addNode("supervisor", supervisor, { ends: ["researcher", "writer", "editor", END] })
    .addNode("researcher", researcher)
    .addNode("writer", writer)
    .addNode("editor", editor)
    .addEdge(START, "supervisor")
    .addEdge("researcher", "supervisor")
    .addEdge("writer", "supervisor")
    .addEdge("editor", "supervisor")
    .compile();
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
Approved: True
Revisions: 2
Trace: ['supervisor->researcher', 'researcher', 'supervisor->writer', 'writer', 'supervisor->editor', 'editor:REVISE', 'supervisor->writer', 'writer', 'supervisor->editor', 'editor:APPROVED', 'supervisor->END']
Final Draft: Draft v2: LangGraph persists superstep state with checkpointers and hardens it via strict msgpack.
```

**TypeScript (scratch-verified):**
```text
Approved: true
Revisions: 2
Trace: ["supervisor->researcher","researcher","supervisor->writer","writer","supervisor->editor","editor:REVISE","supervisor->writer","writer","supervisor->editor","editor:APPROVED","supervisor->END"]
Final Draft: Draft v2: LangGraph persists superstep state with checkpointers and hardens it via strict msgpack.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Editor never approves | Infinite writer-editor loop | Enforce `revision_count < max_revisions` + `recursion_limit = 20` |
| Stale `feedback` triggers extra loop | Unnecessary rewrite | Clear `feedback: ""` inside `writer` when producing new draft |
| Lost routing visibility | Hard to debug agent handoffs | Append structured transitions to `trace` reducer |

---

## 7. Performance, Cost & Caching
- **Role-Based Model Routing:** Use a fast, low-cost model for `researcher` and `editor`, and reserve a stronger model for `writer` (configured via `ChatProvider` / `MODEL_NAME`).
- **Caching:** Cache `research_notes` by normalized `topic` when generating multiple content formats (blog, tweet thread, newsletter).

---

## 8. Related Recipes & Further Reading
- [Supervisor Multi-Agent](../04-patterns/01-supervisor-multi-agent.md)
- [Code Review Assistant](./05-code-review-assistant.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: SQL Analyst Agent](./02-sql-analyst-agent.md) | [Module Index](./README.md) | [Next: Long-Running Job Agent](./04-long-running-job-agent-with-redis-queue.md)
