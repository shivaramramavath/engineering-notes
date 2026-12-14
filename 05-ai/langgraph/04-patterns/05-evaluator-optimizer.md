# Evaluator-Optimizer Loop (Dual-Language Framework Note)

> A bounded cyclic `StateGraph` where a generator node drafts output, an evaluator node scores or validates it, and a conditional edge loops back with structured feedback until quality criteria pass or `max_iterations` is reached.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph 1.3.3`, `langchain-core 1.9.4`, Python `3.14.0` |
| **TypeScript Baseline** | `@langchain/langgraph ^1.8.0`, `@langchain/core ^1.5.4`, Node `v24.11.1` |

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
- **What It Is:** A two-role cyclic workflow (`generate -> evaluate -> [revise | END]`) where the evaluator can be deterministic (schema/regex/unit-test checks), an LLM judge, or a hybrid of both.
- **Why It Exists:** Single-shot LLM calls often miss formatting rules, safety constraints, or domain completeness. Separating generation from evaluation lets you apply strict verification and targeted revision feedback without bloating a single prompt.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> G["generate_node"]
    G --> E["evaluate_node"]
    E -->|"passed or iteration >= max_iterations"| END_NODE(["END"])
    E -->|"failed & under budget"| G
```

---

## 3. Python Implementation
> **Setup:** Uses packages and provider patterns from [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, START, END


class DraftState(TypedDict):
    topic: str
    draft: str
    feedback: str
    passed: bool
    iteration: int
    max_iterations: int


# Deterministic stubs simulating Generator and Evaluator LLMs
def stub_generator(topic: str, feedback: str, iteration: int) -> str:
    if iteration == 0:
        return f"Release note for {topic}: Minor updates."
    if iteration == 1:
        return f"Release note for {topic}: Added retry policy. Migration: none."
    return (
        f"Release note for {topic}: Added bounded retry policy with exponential backoff. "
        f"Breaking changes: none. Migration: set max_retries=3."
    )


def stub_evaluator(draft: str) -> tuple[bool, str]:
    missing = []
    if "Breaking changes:" not in draft:
        missing.append("Breaking changes section")
    if "Migration:" not in draft:
        missing.append("Migration section")
    if len(draft) < 80:
        missing.append("sufficient detail (>= 80 chars)")
    if missing:
        return False, "Missing: " + ", ".join(missing)
    return True, "Approved: all required sections present."


def generate_node(state: DraftState) -> dict:
    iteration = state["iteration"]
    draft = stub_generator(state["topic"], state.get("feedback", ""), iteration)
    return {"draft": draft, "iteration": iteration + 1}


def evaluate_node(state: DraftState) -> dict:
    passed, feedback = stub_evaluator(state["draft"])
    return {"passed": passed, "feedback": feedback}


def route_after_eval(state: DraftState) -> Literal["generate", "__end__"]:
    if state["passed"] or state["iteration"] >= state["max_iterations"]:
        return END
    return "generate"


builder = StateGraph(DraftState)
builder.add_node("generate", generate_node)
builder.add_node("evaluate", evaluate_node)
builder.add_edge(START, "generate")
builder.add_edge("generate", "evaluate")
builder.add_conditional_edges("evaluate", route_after_eval, {"generate": "generate", END: END})

graph = builder.compile()
result = graph.invoke(
    {
        "topic": "v2.4 Retry Middleware",
        "draft": "",
        "feedback": "",
        "passed": False,
        "iteration": 0,
        "max_iterations": 4,
    },
    config={"recursion_limit": 12},
)
print("Iterations:", result["iteration"])
print("Passed:", result["passed"])
print("Feedback:", result["feedback"])
print("Final Draft:", result["draft"])
```

**Observed Output (Python, scratch-verified):**
```text
Iterations: 3
Passed: True
Feedback: Approved: all required sections present.
Final Draft: Release note for v2.4 Retry Middleware: Added bounded retry policy with exponential backoff. Breaking changes: none. Migration: set max_retries=3.
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages and provider patterns from [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { Annotation, StateGraph, START, END } from "@langchain/langgraph";

const DraftState = Annotation.Root({
  topic: Annotation<string>(),
  draft: Annotation<string>(),
  feedback: Annotation<string>(),
  passed: Annotation<boolean>(),
  iteration: Annotation<number>(),
  maxIterations: Annotation<number>(),
});

function stubGenerator(topic: string, _feedback: string, iteration: number): string {
  if (iteration === 0) {
    return `Release note for ${topic}: Minor updates.`;
  }
  if (iteration === 1) {
    return `Release note for ${topic}: Added retry policy. Migration: none.`;
  }
  return (
    `Release note for ${topic}: Added bounded retry policy with exponential backoff. ` +
    `Breaking changes: none. Migration: set max_retries=3.`
  );
}

function stubEvaluator(draft: string): { passed: boolean; feedback: string } {
  const missing: string[] = [];
  if (!draft.includes("Breaking changes:")) missing.push("Breaking changes section");
  if (!draft.includes("Migration:")) missing.push("Migration section");
  if (draft.length < 80) missing.push("sufficient detail (>= 80 chars)");
  if (missing.length > 0) {
    return { passed: false, feedback: `Missing: ${missing.join(", ")}` };
  }
  return { passed: true, feedback: "Approved: all required sections present." };
}

const generateNode = async (state: typeof DraftState.State) => {
  const draft = stubGenerator(state.topic, state.feedback, state.iteration);
  return { draft, iteration: state.iteration + 1 };
};

const evaluateNode = async (state: typeof DraftState.State) => {
  const { passed, feedback } = stubEvaluator(state.draft);
  return { passed, feedback };
};

const routeAfterEval = (state: typeof DraftState.State) => {
  if (state.passed || state.iteration >= state.maxIterations) {
    return END;
  }
  return "generate";
};

const graph = new StateGraph(DraftState)
  .addNode("generate", generateNode)
  .addNode("evaluate", evaluateNode)
  .addEdge(START, "generate")
  .addEdge("generate", "evaluate")
  .addConditionalEdges("evaluate", routeAfterEval, { generate: "generate", [END]: END })
  .compile();

const result = await graph.invoke(
  {
    topic: "v2.4 Retry Middleware",
    draft: "",
    feedback: "",
    passed: false,
    iteration: 0,
    maxIterations: 4,
  },
  { recursionLimit: 12 },
);

console.log("Iterations:", result.iteration);
console.log("Passed:", result.passed);
console.log("Feedback:", result.feedback);
console.log("Final Draft:", result.draft);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Iterations: 3
Passed: true
Feedback: Approved: all required sections present.
Final Draft: Release note for v2.4 Retry Middleware: Added bounded retry policy with exponential backoff. Breaking changes: none. Migration: set max_retries=3.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **State Schema** | `TypedDict` or Pydantic `BaseModel` | `Annotation.Root(...)` or Zod | Both support JSON/msgpack-serializable state fields. |
| **Cycle Bound Config** | `config={"recursion_limit": 12}` | `{ recursionLimit: 12 }` | Snake_case in Python, camelCase in TypeScript. |
| **Conditional Mapping** | `{ "generate": "generate", END: END }` | `{ generate: "generate", [END]: END }` | `[END]` computed property key required in TS object literals. |
| **Feature Parity** | Full | Full | Identical superstep execution and loop termination semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep both the generator and evaluator behind `ChatProvider` (`Protocol` in Python, `interface` in TypeScript) or a dedicated `Evaluator` interface so you can swap deterministic rule checks for an LLM judge (configured via `MODEL_NAME` env var) without changing the graph topology.
- **Caching & Queues:** Cache deterministic evaluator results with `CachePolicy` (or Redis) keyed on a hash of `draft` + rubric version so identical revisions are not re-scored. Offload async evaluation telemetry (pass rate, average iterations) to a Redis queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Unbounded revision loop | Both | `GraphRecursionError` after 25 steps or runaway token spend | Always track `iteration` + `max_iterations` in state AND set `recursion_limit` / `recursionLimit`. |
| Vague evaluator feedback | Both | Generator repeats the same mistake across iterations | Return structured feedback (missing sections, failing assertions, or JSON schema errors). |
| Non-serializable evaluator objects in state | Both | `TypeError` / msgpack failure with `LANGGRAPH_STRICT_MSGPACK=true` | Store only primitive `passed: bool`, `feedback: str`, and `draft: str` in state. |
| Ignoring `max_iterations` exit status | Both | Caller treats an unapproved final draft as valid | Inspect `result["passed"]` / `result.passed` after `invoke` and handle fallback or human escalation. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Output quality has clear, testable criteria (code compilation, SQL validity, policy compliance, structured rubric) and iterative refinement measurably improves pass rate.
- **Avoid / Simplify When:** A single structured-output call (`with_structured_output` / `withStructuredOutput`) already satisfies constraints, or latency budget forbids multiple round-trips.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should an evaluator-optimizer graph enforce both <code>max_iterations</code> in state and <code>recursion_limit</code> in config?</summary>

- **Concise Answer:** `max_iterations` provides a graceful domain-level exit that returns the best draft so far, whereas `recursion_limit` / `recursionLimit` is a hard runtime safeguard against infinite loops.
- **Go Deeper:** Each loop pass (`generate` + `evaluate`) consumes 2 supersteps, so `recursion_limit` should be at least `2 * max_iterations + 2`.
- **Common Trap:** Relying only on `recursion_limit`, which throws `GraphRecursionError` instead of returning a controlled fallback state.
</details>

<details>
<summary>2. [Intermediate] When should the evaluator node be deterministic code vs an LLM judge?</summary>

- **Concise Answer:** Use deterministic checks first for syntax, schema, length, and regex/PII rules; reserve LLM judges for semantic quality, tone, or faithfulness.
- **Go Deeper:** Hybrid evaluators run fast deterministic gates first and short-circuit to revision before paying for an LLM judge call.
- **Common Trap:** Using an LLM to check things a 3-line parser or JSON schema validator can verify in microseconds.
</details>

<details>
<summary>3. [Advanced] How do you prevent oscillation where fixing one critique breaks another?</summary>

- **Concise Answer:** Store structured feedback history or best-draft tracking (`best_draft`, `best_score`) in state and pass the full list of failing criteria to the generator.
- **Go Deeper:** Without monotonic score tracking, hitting `max_iterations` might return a worse draft than iteration 1.
- **Common Trap:** Overwriting `feedback` with only the first failing check instead of all failing checks.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Agentic RAG](./04-agentic-rag.md) | [Module Index](./README.md) | [Next: Map-Reduce](./06-map-reduce.md)
