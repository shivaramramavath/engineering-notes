# Router and Guardrail Nodes (Dual-Language Framework Note)

> Front-door classification and PII/policy guardrail nodes using `Command(goto=..., update=...)` to either short-circuit unsafe requests to a refusal path or route valid requests to specialized handlers.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../01-core/04-edges-routing-and-command.md`](../01-core/04-edges-routing-and-command.md) |
| **Time to Read** | 12–15 minutes |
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
- **What It Is:** A single entry node inspects incoming user input for policy violations (PII, leaked API keys, prompt injection) and intent category, returning `Command(goto=..., update=...)` to atomically update state and jump to either `refusal` (short-circuit) or a domain node (`billing`, `technical`).
- **Why It Exists:** Running an expensive RAG pipeline or tool-calling agent on blocked or misrouted inputs wastes tokens and risks leaking sensitive data into logs or model providers.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> G["guardrail_and_route"]
    G -->|"PII / key detected"| R["refusal_node"]
    G -->|"invoice / refund"| B["billing_node"]
    G -->|"default"| T["technical_node"]
    R --> E(["END"])
    B --> E
    T --> E
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
import re
from typing import TypedDict, Literal
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command


class SupportState(TypedDict):
    user_input: str
    category: str
    blocked_reason: str
    response: str


PII_PATTERN = re.compile(r"\b\d{3}-\d{2}-\d{4}\b|sk-[A-Za-z0-9]{8,}")


def guardrail_and_route(
    state: SupportState,
) -> Command[Literal["refusal", "billing", "technical"]]:
    text = state["user_input"]
    if PII_PATTERN.search(text):
        return Command(
            goto="refusal",
            update={"blocked_reason": "Sensitive PII or API key detected in input."},
        )
    lowered = text.lower()
    if "invoice" in lowered or "refund" in lowered:
        return Command(goto="billing", update={"category": "billing"})
    return Command(goto="technical", update={"category": "technical"})


def refusal_node(state: SupportState) -> dict:
    return {"response": f"BLOCKED: {state['blocked_reason']}"}


def billing_node(state: SupportState) -> dict:
    return {"response": f"[Billing Desk] Handling: {state['user_input']}"}


def technical_node(state: SupportState) -> dict:
    return {"response": f"[Tech Support] Handling: {state['user_input']}"}


builder = StateGraph(SupportState)
builder.add_node("guardrail", guardrail_and_route)
builder.add_node("refusal", refusal_node)
builder.add_node("billing", billing_node)
builder.add_node("technical", technical_node)

builder.add_edge(START, "guardrail")
builder.add_edge("refusal", END)
builder.add_edge("billing", END)
builder.add_edge("technical", END)

graph = builder.compile()

for query in [
    "My SSN is 123-45-6789, please check my account.",
    "I need a refund for invoice #8821.",
    "How do I configure recursion_limit?",
]:
    out = graph.invoke({
        "user_input": query,
        "category": "",
        "blocked_reason": "",
        "response": "",
    })
    print(f"Input: {query!r} -> {out['response']}")
```

**Observed Output (Python, scratch-verified):**
```text
Input: 'My SSN is 123-45-6789, please check my account.' -> BLOCKED: Sensitive PII or API key detected in input.
Input: 'I need a refund for invoice #8821.' -> [Billing Desk] Handling: I need a refund for invoice #8821.
Input: 'How do I configure recursion_limit?' -> [Tech Support] Handling: How do I configure recursion_limit?
```

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, StateGraph, START, END, Command } from "@langchain/langgraph";

const SupportState = Annotation.Root({
  userInput: Annotation<string>(),
  category: Annotation<string>(),
  blockedReason: Annotation<string>(),
  response: Annotation<string>(),
});

const PII_PATTERN = /\b\d{3}-\d{2}-\d{4}\b|sk-[A-Za-z0-9]{8,}/;

const guardrailAndRoute = async (state: typeof SupportState.State) => {
  const text = state.userInput;
  if (PII_PATTERN.test(text)) {
    return new Command({
      goto: "refusal",
      update: { blockedReason: "Sensitive PII or API key detected in input." },
    });
  }
  const lowered = text.toLowerCase();
  if (lowered.includes("invoice") || lowered.includes("refund")) {
    return new Command({
      goto: "billing",
      update: { category: "billing" },
    });
  }
  return new Command({
    goto: "technical",
    update: { category: "technical" },
  });
};

const refusalNode = async (state: typeof SupportState.State) => ({
  response: `BLOCKED: ${state.blockedReason}`,
});

const billingNode = async (state: typeof SupportState.State) => ({
  response: `[Billing Desk] Handling: ${state.userInput}`,
});

const technicalNode = async (state: typeof SupportState.State) => ({
  response: `[Tech Support] Handling: ${state.userInput}`,
});

const graph = new StateGraph(SupportState)
  .addNode("guardrail", guardrailAndRoute, {
    ends: ["refusal", "billing", "technical"],
  })
  .addNode("refusal", refusalNode)
  .addNode("billing", billingNode)
  .addNode("technical", technicalNode)
  .addEdge(START, "guardrail")
  .addEdge("refusal", END)
  .addEdge("billing", END)
  .addEdge("technical", END)
  .compile();

for (const query of [
  "My SSN is 123-45-6789, please check my account.",
  "I need a refund for invoice #8821.",
  "How do I configure recursionLimit?",
]) {
  const out = await graph.invoke({
    userInput: query,
    category: "",
    blockedReason: "",
    response: "",
  });
  console.log(`Input: ${JSON.stringify(query)} -> ${out.response}`);
}
```

**Observed Output (TypeScript, scratch-verified):**
```text
Input: "My SSN is 123-45-6789, please check my account." -> BLOCKED: Sensitive PII or API key detected in input.
Input: "I need a refund for invoice #8821." -> [Billing Desk] Handling: I need a refund for invoice #8821.
Input: "How do I configure recursionLimit?" -> [Tech Support] Handling: How do I configure recursionLimit?
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **`Command` Target Declaration** | Return type hint `Command[Literal["refusal", ...]]` | `addNode("guardrail", fn, { ends: [...] })` | Required so `get_graph()` / Studio can draw outgoing edges. |
| **`Command` Instantiation** | `Command(goto="...", update={...})` | `new Command({ goto: "...", update: {...} })` | Positional/keyword args in Py vs options object in TS. |
| **Regex / Classification** | `re.compile(...)` | `RegExp` literal `/.../` | Keep deterministic checks fast before any LLM classifier call. |
| **Feature Parity** | Full | Full | Identical atomic state update + routing semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Wrap semantic intent classification behind `ChatProvider` (`Protocol` / `interface`) so you can start with fast regex/keyword rules and upgrade to an LLM router (`MODEL_NAME` env var) or dedicated moderation API without changing downstream nodes.
- **Caching & Queues:** Cache classification decisions in Redis for identical normalized queries; push blocked-input audit events to a Redis queue for security monitoring without slowing down the refusal response.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Missing `ends` / `Command[Literal[...]]` | Both | Graph visualization (`draw_mermaid`) omits dynamic edges | Always declare `Command[Literal[...]]` (Py) or `{ ends: [...] }` (TS). |
| Adding both `add_edge` and `Command(goto=...)` | Both | Unintended parallel execution of the static edge target | Let `Command(goto=...)` own all outgoing transitions from the router node. |
| Logging raw PII in `blocked_reason` | Both | Sensitive SSN/API key persisted in checkpoints | Store only the rule name or redacted mask in state. |
| Using an LLM for regex-solvable PII checks | Both | Extra latency and sending PII to an external LLM | Run deterministic PII regex/checksums *before* any LLM call. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Your workflow has distinct downstream specialists (billing, tech, RAG) or requires a fast safety/PII gate before invoking expensive models or tools.
- **Avoid / Simplify When:** A single agent with 2–3 tools handles all queries cleanly without needing separate state schemas or pre-execution guardrails.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use <code>Command(goto=..., update=...)</code> instead of a normal node + <code>add_conditional_edges</code>?</summary>

- **Concise Answer:** `Command` combines state mutation and routing in a single node return value, eliminating a separate routing function that has to re-read state.
- **Go Deeper:** It also enables parent-graph navigation (`graph=Command.PARENT`) from inside subgraphs.
- **Common Trap:** Forgetting `Command[Literal[...]]` (Python) or `{ ends: [...] }` (TypeScript), which hides the routes from graph inspection tools.
</details>

<details>
<summary>2. [Intermediate] Why should deterministic PII guardrails run before an LLM classifier?</summary>

- **Concise Answer:** Sending raw PII or leaked API keys to an external LLM classifier already violates data-minimization policies and adds unnecessary latency.
- **Go Deeper:** Layer guardrails as fast deterministic regex/entropy checks -> local/small classifier -> specialized handler.
- **Common Trap:** Saving the raw `user_input` unredacted into a persistent checkpointer when a violation is detected—consider redacting or omitting sensitive fields before checkpointing.
</details>

<details>
<summary>3. [Advanced] How do you combine a guardrail node with an output guardrail before returning to the user?</summary>

- **Concise Answer:** Add a post-processing `output_guardrail` node before `END` (or use `Command(goto="output_guardrail")` from each specialist) to redact leaked secrets or enforce format compliance.
- **Go Deeper:** Keeping input and output guardrails as explicit graph nodes makes them independently testable and observable in traces.
- **Common Trap:** Putting guardrail logic inside `try/except` wrappers around `graph.invoke()`, which bypasses LangGraph's trace and checkpoint visibility.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Map-Reduce](./06-map-reduce.md) | [Module Index](./README.md) | [Next: Human Review Queues](./08-human-review-queues.md)
