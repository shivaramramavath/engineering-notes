# Research Agent with Human Approval (Production Pattern Recipe)

> Fan out parallel search queries with `Send`, pause before report synthesis using `interrupt()` so a human reviewer can approve or attach notes, and resume cleanly with `Command(resume=...)`.

| Metadata | Value |
| :--- | :--- |
| **Track** | langgraph |
| **Level** | Intermediate |
| **Prerequisites** | [Provider Interface](../00-setup/04-provider-interface-and-fake-model.md), [Patterns Module](../04-patterns/README.md) |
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
- **Scenario:** An analyst requests a research brief on a topic. The agent generates sub-queries, runs them in parallel, and pauses before spending tokens on final synthesis so a human can verify sources or inject guidance.
- **Success Criteria:** Parallel `Send` execution, human gate via `interrupt()`, and deterministic offline verification.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    START((START)) --> Plan[plan_queries]
    Plan -->|Send fan-out| Worker[search_worker]
    Worker --> Gate["human_approval (interrupt)"]
    Gate -->|approve| Synth[synthesize_report]
    Gate -->|reject| END((END))
    Synth --> END
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` / `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Search Port:** `SearchProvider` (`Protocol` in Python, `interface` in TS) with `StubSearchProvider` for offline tests.
- **Primitives:** `Send`, `interrupt()`, `Command(resume=...)`, `InMemorySaver` / `MemorySaver`.

---

## 4. Step-by-Step Implementation

> **Interrupt Semantics Note:** Resuming via `Command(resume=...)` re-executes `human_approval` from its start. Because `search_worker` already completed and checkpointed `findings` into state, parallel searches are **not** re-run on resume.

### Python Implementation

```python
from __future__ import annotations

import operator
from typing import Annotated, Protocol, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, Send, interrupt


class SearchProvider(Protocol):
    def search(self, query: str) -> str: ...


class StubSearchProvider:
    def search(self, query: str) -> str:
        return f"[{query}] -> Verified benchmark: 42% latency reduction with strict msgpack."


class ResearchState(TypedDict):
    topic: str
    queries: list[str]
    findings: Annotated[list[str], operator.add]
    approved: bool
    human_note: str
    report: str


class WorkerState(TypedDict):
    query: str


def build_research_graph(
    chat_provider: ChatProvider,
    search_provider: SearchProvider,
    checkpointer: InMemorySaver,
):
    model = chat_provider.get_chat_model()

    def plan_queries(state: ResearchState) -> dict:
        topic = state["topic"]
        return {"queries": [f"{topic} benchmarks", f"{topic} security"]}

    def dispatch_searches(state: ResearchState) -> list[Send]:
        return [Send("search_worker", {"query": q}) for q in state["queries"]]

    def search_worker(state: WorkerState) -> dict:
        return {"findings": [search_provider.search(state["query"])]}

    def human_approval(state: ResearchState) -> Command:
        # On resume via Command(resume=...), this node re-executes from its start.
        decision = interrupt(
            {
                "topic": state["topic"],
                "findings_count": len(state["findings"]),
                "findings": state["findings"],
                "prompt": "Approve findings for synthesis? ({action: 'approve'|'reject', note?: str})",
            }
        )
        if isinstance(decision, dict) and decision.get("action") == "approve":
            return Command(
                update={"approved": True, "human_note": str(decision.get("note", ""))},
                goto="synthesize_report",
            )
        return Command(
            update={"approved": False, "report": "Research cancelled by reviewer."},
            goto=END,
        )

    def synthesize_report(state: ResearchState) -> dict:
        prompt = (
            f"Topic: {state['topic']}\n"
            f"Findings: {state['findings']}\n"
            f"Reviewer Note: {state['human_note']}"
        )
        reply = model.invoke([HumanMessage(content=prompt)])
        return {"report": str(reply.content)}

    builder = StateGraph(ResearchState)
    builder.add_node("plan_queries", plan_queries)
    builder.add_node("search_worker", search_worker)
    builder.add_node("human_approval", human_approval)
    builder.add_node("synthesize_report", synthesize_report)

    builder.add_edge(START, "plan_queries")
    builder.add_conditional_edges("plan_queries", dispatch_searches, ["search_worker"])
    builder.add_edge("search_worker", "human_approval")
    builder.add_edge("synthesize_report", END)
    return builder.compile(checkpointer=checkpointer)
```

### TypeScript Implementation

```typescript
import { HumanMessage } from "@langchain/core/messages";
import {
  Annotation,
  Command,
  END,
  interrupt,
  MemorySaver,
  Send,
  START,
  StateGraph,
} from "@langchain/langgraph";

export interface SearchProvider {
  search(query: string): string;
}

export class StubSearchProvider implements SearchProvider {
  search(query: string): string {
    return `[${query}] -> Verified benchmark: 42% latency reduction with strict msgpack.`;
  }
}

const ResearchState = Annotation.Root({
  topic: Annotation<string>(),
  queries: Annotation<string[]>({ reducer: (_, y) => y, default: () => [] }),
  findings: Annotation<string[]>({ reducer: (x, y) => x.concat(y), default: () => [] }),
  approved: Annotation<boolean>({ reducer: (_, y) => y, default: () => false }),
  humanNote: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  report: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
});

export function buildResearchGraph(
  chatProvider: ChatProvider,
  searchProvider: SearchProvider,
  checkpointer: MemorySaver,
) {
  const model = chatProvider.getChatModel();

  const planQueries = async (state: typeof ResearchState.State) => ({
    queries: [`${state.topic} benchmarks`, `${state.topic} security`],
  });

  const dispatchSearches = (state: typeof ResearchState.State) =>
    state.queries.map((q) => new Send("search_worker", { query: q }));

  const searchWorker = async (state: { query: string }) => ({
    findings: [searchProvider.search(state.query)],
  });

  const humanApproval = async (state: typeof ResearchState.State) => {
    // On resume via new Command({ resume }), this node re-executes from its start.
    const decision = interrupt({
      topic: state.topic,
      findingsCount: state.findings.length,
      findings: state.findings,
      prompt: "Approve findings for synthesis? ({ action: 'approve'|'reject', note?: string })",
    }) as { action?: string; note?: string };

    if (decision?.action === "approve") {
      return new Command({
        update: { approved: true, humanNote: decision.note ?? "" },
        goto: "synthesize_report",
      });
    }
    return new Command({
      update: { approved: false, report: "Research cancelled by reviewer." },
      goto: END,
    });
  };

  const synthesizeReport = async (state: typeof ResearchState.State) => {
    const prompt = `Topic: ${state.topic}\nFindings: ${state.findings.join("; ")}\nReviewer Note: ${state.humanNote}`;
    const reply = await model.invoke([new HumanMessage(prompt)]);
    return { report: String(reply.content) };
  };

  return new StateGraph(ResearchState)
    .addNode("plan_queries", planQueries)
    .addNode("search_worker", searchWorker)
    .addNode("human_approval", humanApproval, { ends: ["synthesize_report", END] })
    .addNode("synthesize_report", synthesizeReport)
    .addEdge(START, "plan_queries")
    .addConditionalEdges("plan_queries", dispatchSearches, ["search_worker"])
    .addEdge("search_worker", "human_approval")
    .addEdge("synthesize_report", END)
    .compile({ checkpointer });
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
Paused findings: 2
Approved: True
Report: Executive Summary: LangGraph + strict msgpack cuts latency by 42%.
```

**TypeScript (scratch-verified):**
```text
Paused findings: 2
Approved: true
Report: Executive Summary: LangGraph + strict msgpack cuts latency by 42%.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Search API timeout in one `Send` branch | Entire superstep fails | Wrap `search_worker` with `RetryPolicy` or per-worker fallback message |
| Reviewer rejects findings | Synthesis skipped | Route cleanly to `END` with explicit cancellation status |
| Unbounded `queries` list | Excessive fan-out cost | Cap `queries[:5]` in `plan_queries` |

---

## 7. Performance, Cost & Caching
- **Parallelism:** `Send` executes all `search_worker` tasks concurrently within a single superstep.
- **Caching:** Cache `search_provider.search(query)` results by normalized query key to avoid redundant external API calls.

---

## 8. Related Recipes & Further Reading
- [Customer Support Agent with Escalation](./00-customer-support-agent-with-escalation.md)
- [Code Review Assistant](./05-code-review-assistant.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Customer Support Agent](./00-customer-support-agent-with-escalation.md) | [Module Index](./README.md) | [Next: SQL Analyst Agent](./02-sql-analyst-agent.md)
