# Code Review Assistant (Production Pattern Recipe)

> Parse a PR diff, fan out in parallel via `Send` to `security_reviewer`, `style_reviewer`, and `logic_reviewer`, and synchronize results in a deferred (`defer=True`) aggregator node.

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
- **Scenario:** Every pull request diff must be checked concurrently for security vulnerabilities, code style, and unbounded logic bugs, then merged into a single `APPROVED` or `CHANGES_REQUESTED` verdict.
- **Success Criteria:** Parallel `Send` execution across all three reviewer dimensions and single-pass `defer=True` fan-in aggregation.

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    START((START)) --> Parse[parse_diff]
    Parse -->|Send| Sec[security_reviewer]
    Parse -->|Send| Sty[style_reviewer]
    Parse -->|Send| Log[logic_reviewer]
    Sec --> Agg["aggregate_report (defer=True)"]
    Sty --> Agg
    Log --> Agg
    Agg --> END((END))
```

---

## 3. Components & Interfaces Used
- **Shared Setup & Provider Port:** `ChatProvider` / `FakeChatProvider` from [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).
- **Primitives:** `Send`, `defer=True` / `{ defer: true }`, and list-concat reducers (`operator.add` / `x.concat(y)`).

---

## 4. Step-by-Step Implementation

### Python Implementation

```python
from __future__ import annotations

import operator
from typing import Annotated, TypedDict

from langchain_core.messages import HumanMessage
from langgraph.graph import END, START, StateGraph
from langgraph.types import Send


class ReviewState(TypedDict):
    diff: str
    files: list[str]
    findings: Annotated[list[str], operator.add]
    verdict: str
    summary: str


class FilePayload(TypedDict):
    file_diff: str


def build_code_review_graph(provider: ChatProvider):
    model = provider.get_chat_model()

    def parse_diff(state: ReviewState) -> dict:
        chunks = [c.strip() for c in state["diff"].split("---") if c.strip()]
        return {"files": chunks}

    def fan_out_reviewers(state: ReviewState) -> list[Send]:
        sends: list[Send] = []
        for chunk in state["files"]:
            sends.append(Send("security_reviewer", {"file_diff": chunk}))
            sends.append(Send("style_reviewer", {"file_diff": chunk}))
            sends.append(Send("logic_reviewer", {"file_diff": chunk}))
        return sends

    def security_reviewer(state: FilePayload) -> dict:
        if "eval(" in state["file_diff"] or "API_KEY" in state["file_diff"]:
            return {"findings": ["[SECURITY][HIGH] Unsafe eval() or hardcoded secret detected."]}
        return {"findings": ["[SECURITY][OK] No security issues."]}

    def style_reviewer(state: FilePayload) -> dict:
        reply = model.invoke([HumanMessage(content=f"Style check:\n{state['file_diff']}")])
        return {"findings": [f"[STYLE] {reply.content}"]}

    def logic_reviewer(state: FilePayload) -> dict:
        if "while True:" in state["file_diff"] and "break" not in state["file_diff"]:
            return {"findings": ["[LOGIC][HIGH] Unbounded loop without break."]}
        return {"findings": ["[LOGIC][OK] Control flow looks bounded."]}

    def aggregate_report(state: ReviewState) -> dict:
        has_high = any("[HIGH]" in f for f in state["findings"])
        verdict = "CHANGES_REQUESTED" if has_high else "APPROVED"
        summary = f"{verdict} ({len(state['findings'])} checks): " + " | ".join(sorted(state["findings"]))
        return {"verdict": verdict, "summary": summary}

    builder = StateGraph(ReviewState)
    builder.add_node("parse_diff", parse_diff)
    builder.add_node("security_reviewer", security_reviewer)
    builder.add_node("style_reviewer", style_reviewer)
    builder.add_node("logic_reviewer", logic_reviewer)
    builder.add_node("aggregate_report", aggregate_report, defer=True)

    builder.add_edge(START, "parse_diff")
    builder.add_conditional_edges(
        "parse_diff",
        fan_out_reviewers,
        ["security_reviewer", "style_reviewer", "logic_reviewer"],
    )
    builder.add_edge("security_reviewer", "aggregate_report")
    builder.add_edge("style_reviewer", "aggregate_report")
    builder.add_edge("logic_reviewer", "aggregate_report")
    builder.add_edge("aggregate_report", END)
    return builder.compile()
```

### TypeScript Implementation

```typescript
import { HumanMessage } from "@langchain/core/messages";
import { Annotation, END, Send, START, StateGraph } from "@langchain/langgraph";

const ReviewState = Annotation.Root({
  diff: Annotation<string>(),
  files: Annotation<string[]>({ reducer: (_, y) => y, default: () => [] }),
  findings: Annotation<string[]>({ reducer: (x, y) => x.concat(y), default: () => [] }),
  verdict: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
  summary: Annotation<string>({ reducer: (_, y) => y, default: () => "" }),
});

export function buildCodeReviewGraph(provider: ChatProvider) {
  const model = provider.getChatModel();

  const parseDiff = async (state: typeof ReviewState.State) => ({
    files: state.diff.split("---").map((c) => c.trim()).filter(Boolean),
  });

  const fanOutReviewers = (state: typeof ReviewState.State) => {
    const sends: Send[] = [];
    for (const chunk of state.files) {
      sends.push(new Send("security_reviewer", { fileDiff: chunk }));
      sends.push(new Send("style_reviewer", { fileDiff: chunk }));
      sends.push(new Send("logic_reviewer", { fileDiff: chunk }));
    }
    return sends;
  };

  const securityReviewer = async (state: { fileDiff: string }) => {
    if (state.fileDiff.includes("eval(") || state.fileDiff.includes("API_KEY")) {
      return { findings: ["[SECURITY][HIGH] Unsafe eval() or hardcoded secret detected."] };
    }
    return { findings: ["[SECURITY][OK] No security issues."] };
  };

  const styleReviewer = async (state: { fileDiff: string }) => {
    const reply = await model.invoke([new HumanMessage(`Style check:\n${state.fileDiff}`)]);
    return { findings: [`[STYLE] ${reply.content}`] };
  };

  const logicReviewer = async (state: { fileDiff: string }) => {
    if (state.fileDiff.includes("while (true)") && !state.fileDiff.includes("break")) {
      return { findings: ["[LOGIC][HIGH] Unbounded loop without break."] };
    }
    return { findings: ["[LOGIC][OK] Control flow looks bounded."] };
  };

  const aggregateReport = async (state: typeof ReviewState.State) => {
    const hasHigh = state.findings.some((f) => f.includes("[HIGH]"));
    const verdict = hasHigh ? "CHANGES_REQUESTED" : "APPROVED";
    const summary = `${verdict} (${state.findings.length} checks): ${[...state.findings].sort().join(" | ")}`;
    return { verdict, summary };
  };

  return new StateGraph(ReviewState)
    .addNode("parse_diff", parseDiff)
    .addNode("security_reviewer", securityReviewer)
    .addNode("style_reviewer", styleReviewer)
    .addNode("logic_reviewer", logicReviewer)
    .addNode("aggregate_report", aggregateReport, { defer: true })
    .addEdge(START, "parse_diff")
    .addConditionalEdges("parse_diff", fanOutReviewers, [
      "security_reviewer",
      "style_reviewer",
      "logic_reviewer",
    ])
    .addEdge("security_reviewer", "aggregate_report")
    .addEdge("style_reviewer", "aggregate_report")
    .addEdge("logic_reviewer", "aggregate_report")
    .addEdge("aggregate_report", END)
    .compile();
}
```

---

## 5. Verification & Expected Output

**Python (scratch-verified):**
```text
Verdict: CHANGES_REQUESTED
Summary: CHANGES_REQUESTED (3 checks): [LOGIC][OK] Control flow looks bounded. | [SECURITY][HIGH] Unsafe eval() or hardcoded secret detected. | [STYLE] Missing type annotations on run_cmd.
```

**TypeScript (scratch-verified):**
```text
Verdict: CHANGES_REQUESTED
Summary: CHANGES_REQUESTED (3 checks): [LOGIC][OK] Control flow looks bounded. | [SECURITY][HIGH] Unsafe eval() or hardcoded secret detected. | [STYLE] Missing explicit return type on runCmd.
```

---

## 6. Failure Modes, Retries & Fallbacks

| Failure Mode | Impact | Mitigation |
| :--- | :--- | :--- |
| Large PR with 100+ files | Fan-out rate-limit (429) | Filter out lockfiles/generated assets in `parse_diff` and cap chunks |
| Non-deterministic finding order | Flaky diff snapshots | Sort `findings` inside `aggregate_report` |
| Aggregator runs too early | Partial review verdict | Use `defer=True` / `{ defer: true }` on `aggregate_report` |

---

## 7. Performance, Cost & Caching
- **Deterministic First:** `security_reviewer` and `logic_reviewer` run zero-token static checks before invoking LLMs.
- **Node Caching:** Attach `CachePolicy` keyed by `sha256(file_diff)` so unchanged files across PR force-pushes hit cache.

---

## 8. Related Recipes & Further Reading
- [Research Agent with Human Approval](./01-research-agent-with-human-approval.md)
- [Workflow Engine on LangGraph](./06-workflow-engine-on-langgraph.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: Long-Running Job Agent](./04-long-running-job-agent-with-redis-queue.md) | [Module Index](./README.md) | [Next: Workflow Engine on LangGraph](./06-workflow-engine-on-langgraph.md)
