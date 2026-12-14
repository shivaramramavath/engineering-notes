# Planning & Reflection Loops (Plan-and-Execute + Bounded Self-Critique) (Dual-Language Framework Note)

> Separate high-level planning (`planner`), execution (`executor`), and quality verification (`reflector`) into distinct `StateGraph` nodes connected by a bounded revision loop.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [`../01-core/04-conditional-edges-and-loops.md`](../01-core/04-conditional-edges-and-loops.md), [`./03-structured-output-in-graphs.md`](./03-structured-output-in-graphs.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, `langchain-core >= 1.9.4`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `@langchain/core >= 1.5.4`, Node 22+ (verified on Node 24.11.1) |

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
- **What It Is:** A structured multi-node reasoning pattern:
  1. **`planner`**: Decomposes the user task into an explicit `plan` (ordered steps).
  2. **`executor`**: Produces or revises `draft` using `plan` and any prior `critique`, incrementing `revisions`.
  3. **`reflector`**: Evaluates `draft` against the acceptance criteria and emits a `critique` (`"PASS: ..."` or `"FAIL: ..."`).
  4. **Bounded Router:** Exits to `END` if `critique` passes or `revisions >= max_revisions`; otherwise loops back to `executor`.
- **Why It Exists:** Single-shot ReAct loops often drift on multi-requirement tasks (e.g., forgetting constraints or formatting). Separating planning and critique into dedicated nodes lets you swap in a stronger model for planning/critique and a faster model for execution, while keeping revisions strictly bounded.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> Plan["planner node (build plan)"]
    Plan --> Exec["executor node (draft / revise, +1)"]
    Exec --> Refl["reflector node (critique)"]
    Refl -->|"PASS or revisions >= max"| E(["END"])
    Refl -->|"FAIL & revisions < max"| Exec
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```python
import json
from typing import Literal, TypedDict
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langgraph.graph import START, StateGraph


class PlanReflectState(TypedDict):
    task: str
    plan: list[str]
    draft: str
    critique: str
    revisions: int
    max_revisions: int


planner_llm = FakeListChatModel(
    responses=[json.dumps(["Draft executive summary", "Include 99.9% uptime SLA metric"])]
)
executor_llm = FakeListChatModel(
    responses=[
        "Draft v1: Our platform is reliable and fast.",
        "Draft v2: Our platform delivers 99.9% uptime SLA with sub-50ms p95 latency.",
    ]
)
critic_llm = FakeListChatModel(
    responses=[
        "FAIL: Missing concrete SLA metrics from step 2.",
        "PASS: Executive summary includes concrete 99.9% uptime SLA metric.",
    ]
)


def plan_node(state: PlanReflectState) -> dict:
    reply = planner_llm.invoke([HumanMessage(content=f"Create plan for: {state['task']}")])
    steps = json.loads(str(reply.content))
    return {"plan": steps}


def execute_node(state: PlanReflectState) -> dict:
    prompt = f"Task: {state['task']}\nPlan: {state['plan']}\nCritique: {state['critique']}"
    reply = executor_llm.invoke([HumanMessage(content=prompt)])
    return {"draft": str(reply.content), "revisions": state["revisions"] + 1}


def reflect_node(state: PlanReflectState) -> dict:
    reply = critic_llm.invoke([HumanMessage(content=f"Critique draft: {state['draft']}")])
    return {"critique": str(reply.content)}


def route_reflection(state: PlanReflectState) -> Literal["executor", "__end__"]:
    if state["critique"].startswith("PASS"):
        return "__end__"
    if state["revisions"] >= state["max_revisions"]:
        return "__end__"
    return "executor"


graph = (
    StateGraph(PlanReflectState)
    .add_node("planner", plan_node)
    .add_node("executor", execute_node)
    .add_node("reflector", reflect_node)
    .add_edge(START, "planner")
    .add_edge("planner", "executor")
    .add_edge("executor", "reflector")
    .add_conditional_edges("reflector", route_reflection)
    .compile()
)

res = graph.invoke(
    {
        "task": "Write SLA overview",
        "plan": [],
        "draft": "",
        "critique": "",
        "revisions": 0,
        "max_revisions": 3,
    },
    config={"recursion_limit": 12},
)
print("plan_steps:", len(res["plan"]))
print("revisions:", res["revisions"])
print("critique:", res["critique"])
print("final_draft:", res["draft"])
```

**Observed Output (Python, scratch-verified):**
```text
plan_steps: 2
revisions: 2
critique: PASS: Executive summary includes concrete 99.9% uptime SLA metric.
final_draft: Draft v2: Our platform delivers 99.9% uptime SLA with sub-50ms p95 latency.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseChatModel` stub (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```typescript
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";
import { Annotation, END, START, StateGraph } from "@langchain/langgraph";

class FakeSeqModel extends BaseChatModel {
  private responses: string[];
  private idx = 0;
  constructor(responses: string[]) {
    super({});
    this.responses = responses;
  }
  _llmType(): string {
    return "fake-seq-model";
  }
  async _generate(_messages: BaseMessage[]): Promise<ChatResult> {
    const text = this.responses[this.idx++ % this.responses.length];
    return { generations: [{ text, message: new AIMessage(text) }] };
  }
}

const PlanReflectState = Annotation.Root({
  task: Annotation<string>(),
  plan: Annotation<string[]>({ reducer: (_x, y) => y, default: () => [] }),
  draft: Annotation<string>({ reducer: (_x, y) => y, default: () => "" }),
  critique: Annotation<string>({ reducer: (_x, y) => y, default: () => "" }),
  revisions: Annotation<number>({ reducer: (_x, y) => y, default: () => 0 }),
  maxRevisions: Annotation<number>({ reducer: (_x, y) => y, default: () => 3 }),
});

const plannerLlm = new FakeSeqModel([
  JSON.stringify(["Draft executive summary", "Include 99.9% uptime SLA metric"]),
]);
const executorLlm = new FakeSeqModel([
  "Draft v1: Our platform is reliable and fast.",
  "Draft v2: Our platform delivers 99.9% uptime SLA with sub-50ms p95 latency.",
]);
const criticLlm = new FakeSeqModel([
  "FAIL: Missing concrete SLA metrics from step 2.",
  "PASS: Executive summary includes concrete 99.9% uptime SLA metric.",
]);

const planNode = async (state: typeof PlanReflectState.State) => {
  const reply = await plannerLlm.invoke([new HumanMessage(`Create plan for: ${state.task}`)]);
  return { plan: JSON.parse(String(reply.content)) as string[] };
};

const executeNode = async (state: typeof PlanReflectState.State) => {
  const prompt = `Task: ${state.task}\nPlan: ${JSON.stringify(state.plan)}\nCritique: ${state.critique}`;
  const reply = await executorLlm.invoke([new HumanMessage(prompt)]);
  return { draft: String(reply.content), revisions: state.revisions + 1 };
};

const reflectNode = async (state: typeof PlanReflectState.State) => {
  const reply = await criticLlm.invoke([new HumanMessage(`Critique draft: ${state.draft}`)]);
  return { critique: String(reply.content) };
};

const routeReflection = (state: typeof PlanReflectState.State) => {
  if (state.critique.startsWith("PASS") || state.revisions >= state.maxRevisions) {
    return END;
  }
  return "executor";
};

const graph = new StateGraph(PlanReflectState)
  .addNode("planner", planNode)
  .addNode("executor", executeNode)
  .addNode("reflector", reflectNode)
  .addEdge(START, "planner")
  .addEdge("planner", "executor")
  .addEdge("executor", "reflector")
  .addConditionalEdges("reflector", routeReflection, ["executor", END])
  .compile();

const res = await graph.invoke(
  {
    task: "Write SLA overview",
    plan: [],
    draft: "",
    critique: "",
    revisions: 0,
    maxRevisions: 3,
  },
  { recursionLimit: 12 }
);
console.log("plan_steps:", res.plan.length);
console.log("revisions:", res.revisions);
console.log("critique:", res.critique);
console.log("final_draft:", res.draft);
```

**Observed Output (TypeScript, scratch-verified):**
```text
plan_steps: 2
revisions: 2
critique: PASS: Executive summary includes concrete 99.9% uptime SLA metric.
final_draft: Draft v2: Our platform delivers 99.9% uptime SLA with sub-50ms p95 latency.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Channel vs Node Name Collision** | Raises `ValueError` if a node name matches a state key | Throws `Error: <key> is already being used as a state attribute` at `addNode()` | Never name a node `"plan"` if state has a `"plan"` field; use `"planner"`, `"executor"`, `"reflector"`. |
| **Multi-Model Injection** | Pass distinct `ChatProvider`s (`planner`, `executor`, `critic`) | Same via `interface ChatProvider` | Lets you pair a reasoning model for critique with a fast model for drafting. |
| **Termination Bound** | `revisions >= max_revisions` + `recursion_limit` | `revisions >= maxRevisions` + `recursionLimit` | Prevents infinite critique ping-pong. |
| **Feature Parity** | Full | Full | Identical execution trace and state semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Inject separate `ChatProvider` instances (`planner_provider`, `executor_provider`, `critic_provider`) resolved via `MODEL_NAME` / role config so tests swap all three with deterministic stubs.
- **Caching & Queues:** Cache generated plans in Redis for recurring task templates, and emit final `(draft, critique, revisions)` pairs to an async evaluation queue (LangSmith / Redis) to measure how often `reflector` catches real defects.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Naming a node `"plan"` when state has a `"plan"` channel | Both (eagerly thrown in TS `addNode`) | `Error: plan is already being used as a state attribute` | Use distinct verb/agent nouns for nodes: `"planner"`, `"executor"`, `"reflector"`. |
| Unbounded reflection loops | Both | Critic nitpicks endlessly until `GraphRecursionError` | Always enforce `max_revisions` in state plus `recursion_limit` in config. |
| Relying on fragile string prefix `"PASS"` in production | Both | Critic writes `"Looks good! PASS"` and fails `.startswith("PASS")` | Use structured output (`bool approved`, `str feedback`) for `reflector` in production. |
| Re-running `planner` on every revision | Both | Plan changes mid-execution, invalidating earlier work | Route `reflector` back to `executor` (or add an explicit `replan` edge only when needed). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Generating high-stakes artifacts (reports, code patches, compliance docs, SQL queries) where a separate critique pass measurably improves quality.
- **Avoid / Simplify When:** Latency/cost is critical and a single-pass prompt or `create_agent` call already meets accuracy targets.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why separate `planner`, `executor`, and `reflector` into distinct graph nodes instead of one prompt?</summary>

- **Concise Answer:** Distinct nodes let you isolate state (`plan`, `draft`, `critique`), assign different models/temperatures per role, stream progress per stage, and checkpoint between revisions.
- **Go Deeper:** In `stream_mode="messages"`, separating nodes also lets the UI hide `planner` and `reflector` tokens using `meta.langgraph_node` while streaming `executor` output.
- **Common Trap:** Cramming planning, drafting, and self-critique into a single monolithic prompt where the model rationalizes its own mistakes.
</details>

<details>
<summary>2. [Intermediate] Why did `.addNode("plan", ...)` throw an error when `PlanReflectState` already had a `plan` channel?</summary>

- **Concise Answer:** LangGraph's Pregel engine shares a unified namespace for state channels and node names; a node cannot share the exact same name as a state field.
- **Go Deeper:** Using role nouns (`"planner"`, `"executor"`, `"reflector"`) for nodes and data nouns (`"plan"`, `"draft"`, `"critique"`) for state channels avoids collisions cleanly.
- **Common Trap:** Debugging this as a TypeScript type error when it is a runtime `StateGraph.addNode` validation rule.
</details>

<details>
<summary>3. [Advanced] How do you make a reflection loop resilient when `max_revisions` is reached without a `"PASS"`?</summary>

- **Concise Answer:** Route to `END` (or a `human_review` `interrupt()` node) with the latest `draft` and `critique` preserved in state rather than raising an exception.
- **Go Deeper:** You can also track `best_draft` / `best_score` across iterations so a regression in revision 3 doesn't overwrite a better revision 2.
- **Common Trap:** Letting `revisions` exceed `max_revisions` without a fallback path, causing `GraphRecursionError` to discard the partial draft.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: MCP Tools in Graphs](./04-mcp-tools-in-graphs.md) | [Module Index](./README.md) | [Next: Persistence & Memory Module](../03-persistence-and-memory/README.md)
