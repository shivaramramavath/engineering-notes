# Structured Output in Graphs (Pydantic v2 / Zod + Bounded Validation Retry) (Dual-Language Framework Note)

> Guarantee schema-valid JSON outputs in LangGraph using a dedicated `validate` node with Pydantic v2 (Python) or Zod (TypeScript) and a bounded retry loop that feeds validation errors back to the generator node.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../01-core/01-state-schemas.md`](../01-core/01-state-schemas.md), [`../01-core/04-conditional-edges-and-loops.md`](../01-core/04-conditional-edges-and-loops.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.3.3`, `pydantic >= 2.10`, Python 3.12+ (verified on 3.14.0) |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.8.0`, `zod >= 3.24` (verified on `zod 4.6.7`), Node 22+ |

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
- **What It Is:** A two-node pattern (`generate` -> `validate`) inside `StateGraph` where `generate` produces a candidate payload and `validate` parses it against a strict Pydantic v2 (`model_validate_json`) or Zod (`safeParse`) schema. On failure, `validate` stores the exact error message in state and routes back to `generate` up to `max_attempts`.
- **Why It Exists:** Even with provider `with_structured_output()`, complex domain constraints (e.g., `priority` between `1` and `5`, cross-field invariants, or enum rules) can fail on weaker/local models or open-weights endpoints. A graph-level validation loop repairs errors deterministically without crashing the workflow.
- **Setup Reference:** Provider interfaces and fake models live in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    S(["START"]) --> Gen["generate node (passes prior error if any)"]
    Gen --> Val["validate node (Pydantic v2 / Zod)"]
    Val -->|"valid OR attempts >= max_attempts"| E(["END"])
    Val -->|"invalid & attempts < max_attempts"| Gen
```

---

## 3. Python Implementation
> **Setup:** Uses `FakeListChatModel` (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```python
from typing import Literal, TypedDict
from langchain_core.language_models.fake_chat_models import FakeListChatModel
from langchain_core.messages import HumanMessage
from langgraph.graph import START, StateGraph
from pydantic import BaseModel, Field, ValidationError


class SupportTicket(BaseModel):
    category: Literal["billing", "technical", "account"]
    priority: int = Field(ge=1, le=5)
    summary: str = Field(min_length=5)


class TicketState(TypedDict):
    raw_input: str
    draft_json: str
    error: str | None
    ticket: dict | None
    attempts: int
    max_attempts: int


fake_llm = FakeListChatModel(
    responses=[
        '{"category": "billing", "priority": 99, "summary": "ok"}',
        '{"category": "billing", "priority": 2, "summary": "Duplicate invoice charge"}',
    ]
)


def generate_node(state: TicketState) -> dict:
    prompt = f"Extract ticket JSON for: {state['raw_input']}"
    if state.get("error"):
        prompt += f"\nFix previous validation error: {state['error']}"
    reply = fake_llm.invoke([HumanMessage(content=prompt)])
    return {"draft_json": str(reply.content), "attempts": state["attempts"] + 1}


def validate_node(state: TicketState) -> dict:
    try:
        parsed = SupportTicket.model_validate_json(state["draft_json"])
        return {"ticket": parsed.model_dump(), "error": None}
    except ValidationError as exc:
        return {"ticket": None, "error": str(exc.errors()[0]["msg"])}


def route_after_validate(state: TicketState) -> Literal["generate", "__end__"]:
    if state["ticket"] is not None:
        return "__end__"
    if state["attempts"] >= state["max_attempts"]:
        return "__end__"
    return "generate"


graph = (
    StateGraph(TicketState)
    .add_node("generate", generate_node)
    .add_node("validate", validate_node)
    .add_edge(START, "generate")
    .add_edge("generate", "validate")
    .add_conditional_edges("validate", route_after_validate)
    .compile()
)

result = graph.invoke(
    {
        "raw_input": "Charged twice on invoice #441",
        "draft_json": "",
        "error": None,
        "ticket": None,
        "attempts": 0,
        "max_attempts": 3,
    },
    config={"recursion_limit": 10},
)
print("attempts:", result["attempts"])
print("error:", result["error"])
print("ticket:", result["ticket"])
```

**Observed Output (Python, scratch-verified):**
```text
attempts: 2
error: None
ticket: {'category': 'billing', 'priority': 2, 'summary': 'Duplicate invoice charge'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `BaseChatModel` stub (see [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

```typescript
import { z } from "zod";
import { BaseChatModel } from "@langchain/core/language_models/chat_models";
import { AIMessage, HumanMessage, type BaseMessage } from "@langchain/core/messages";
import type { ChatResult } from "@langchain/core/outputs";
import { Annotation, END, START, StateGraph } from "@langchain/langgraph";

const SupportTicketSchema = z.object({
  category: z.enum(["billing", "technical", "account"]),
  priority: z.number().int().min(1).max(5),
  summary: z.string().min(5),
});

class FakeJsonModel extends BaseChatModel {
  private responses: string[];
  private idx = 0;
  constructor(responses: string[]) {
    super({});
    this.responses = responses;
  }
  _llmType(): string {
    return "fake-json-model";
  }
  async _generate(_messages: BaseMessage[]): Promise<ChatResult> {
    const text = this.responses[this.idx++ % this.responses.length];
    return { generations: [{ text, message: new AIMessage(text) }] };
  }
}

const TicketState = Annotation.Root({
  rawInput: Annotation<string>(),
  draftJson: Annotation<string>({ reducer: (_x, y) => y, default: () => "" }),
  error: Annotation<string | null>({ reducer: (_x, y) => y, default: () => null }),
  ticket: Annotation<z.infer<typeof SupportTicketSchema> | null>({
    reducer: (_x, y) => y,
    default: () => null,
  }),
  attempts: Annotation<number>({ reducer: (_x, y) => y, default: () => 0 }),
  maxAttempts: Annotation<number>({ reducer: (_x, y) => y, default: () => 3 }),
});

const fakeLlm = new FakeJsonModel([
  '{"category": "billing", "priority": 99, "summary": "ok"}',
  '{"category": "billing", "priority": 2, "summary": "Duplicate invoice charge"}',
]);

const generateNode = async (state: typeof TicketState.State) => {
  let prompt = `Extract ticket JSON for: ${state.rawInput}`;
  if (state.error) {
    prompt += `\nFix previous validation error: ${state.error}`;
  }
  const reply = await fakeLlm.invoke([new HumanMessage(prompt)]);
  return { draftJson: String(reply.content), attempts: state.attempts + 1 };
};

const validateNode = (state: typeof TicketState.State) => {
  try {
    const raw = JSON.parse(state.draftJson);
    const parsed = SupportTicketSchema.safeParse(raw);
    if (parsed.success) {
      return { ticket: parsed.data, error: null };
    }
    return { ticket: null, error: parsed.error.issues[0]?.message ?? "Validation failed" };
  } catch (err) {
    return { ticket: null, error: (err as Error).message };
  }
};

const routeAfterValidate = (state: typeof TicketState.State) => {
  if (state.ticket !== null || state.attempts >= state.maxAttempts) {
    return END;
  }
  return "generate";
};

const graph = new StateGraph(TicketState)
  .addNode("generate", generateNode)
  .addNode("validate", validateNode)
  .addEdge(START, "generate")
  .addEdge("generate", "validate")
  .addConditionalEdges("validate", routeAfterValidate, ["generate", END])
  .compile();

const result = await graph.invoke(
  {
    rawInput: "Charged twice on invoice #441",
    draftJson: "",
    error: null,
    ticket: null,
    attempts: 0,
    maxAttempts: 3,
  },
  { recursionLimit: 10 }
);
console.log("attempts:", result.attempts);
console.log("error:", result.error);
console.log("ticket:", result.ticket);
```

**Observed Output (TypeScript, scratch-verified):**
```text
attempts: 2
error: null
ticket: {
  category: 'billing',
  priority: 2,
  summary: 'Duplicate invoice charge'
}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Validator** | `SupportTicket.model_validate_json(...)` (Pydantic v2) | `JSON.parse(...)` + `SupportTicketSchema.safeParse(...)` (Zod) | Pydantic parses JSON in Rust directly; Zod requires `JSON.parse` first. |
| **State Serialization** | Store `parsed.model_dump()` (`dict`) in state | Store `parsed.data` (plain object) in state | Keeps state JSON/msgpack-serializable (`LANGGRAPH_STRICT_MSGPACK=true`). |
| **Native Structured Output** | `model.with_structured_output(SupportTicket)` | `model.withStructuredOutput(SupportTicketSchema)` | Can be used inside `generate_node` as the primary extractor, with `validate_node` enforcing business rules. |
| **Feature Parity** | Full | Full | Identical bounded-retry semantics. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep `SupportTicket` / `SupportTicketSchema` in a shared domain module and inject `ChatProvider` (`MODEL_NAME` in production, `FakeListChatModel` / `FakeJsonModel` in tests).
- **Caching & Queues:** Cache validated structured extractions in Redis keyed by `sha256(raw_input + schema_version)` so identical inputs skip LLM calls entirely.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Storing a Pydantic `BaseModel` instance directly in checkpointer state when `LANGGRAPH_STRICT_MSGPACK=true` | Python | Strict msgpack rejects custom class instances on resume | Store `parsed.model_dump()` (`dict`) in state instead. |
| Missing `max_attempts` bound | Both | Unfixable input loops until `GraphRecursionError` | Always bound retries with `attempts >= max_attempts` and `recursion_limit`. |
| Not clearing `error: None` (`null`) on success | Both | Downstream nodes see stale `error` from attempt 1 | Explicitly return `{"ticket": ..., "error": None}` on validation success. |
| Calling `JSON.parse` without `try/catch` in TS `validateNode` | TypeScript | Non-JSON prose from LLM throws an unhandled `SyntaxError` | Wrap `JSON.parse` in `try/catch` and return the parse error to `generateNode`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Extracting strict domain objects (tickets, invoices, SQL/filter ASTs) where business rules (`ge=1, le=5`, cross-field checks) must be enforced and auto-repaired.
- **Avoid / Simplify When:** Provider `with_structured_output()` already enforces your simple schema and a single call outside a graph is enough.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why store `parsed.model_dump()` instead of the Pydantic `BaseModel` instance in graph state?</summary>

- **Concise Answer:** Storing plain dicts/primitives guarantees JSON and strict msgpack serializability (`LANGGRAPH_STRICT_MSGPACK=true`) across SQLite/Postgres/Redis checkpointers and LangGraph API boundaries.
- **Go Deeper:** Plain dicts also serialize cleanly across Python/TS polyglot APIs without custom msgpack extension hooks.
- **Common Trap:** Putting ORM models, Pydantic objects, or `datetime` objects directly into state without serialization checks.
</details>

<details>
<summary>2. [Intermediate] How does a graph-level validation loop improve on `with_structured_output()`?</summary>

- **Concise Answer:** `with_structured_output()` enforces JSON Schema at the provider level, but cannot enforce custom Python/TS validators (e.g., cross-field invariants, DB foreign-key checks). A `validate` node catches those and feeds the exact error back for self-correction.
- **Go Deeper:** You can combine both: use `with_structured_output()` for syntax compliance and `validate_node` for domain invariants.
- **Common Trap:** Retrying blindly with the exact same prompt instead of passing `state["error"]` back to `generate`.
</details>

<details>
<summary>3. [Advanced] What happens if `attempts == max_attempts` and `ticket` is still `None`?</summary>

- **Concise Answer:** The router exits cleanly to `END` with `ticket=None` and `error` populated, allowing the caller (or a downstream `fallback` node) to route to human review instead of crashing with `GraphRecursionError`.
- **Go Deeper:** In production, pair this with an `interrupt()` human-review node when `ticket is None`.
- **Common Trap:** Raising an exception inside `validate_node` on final failure, which discards the diagnostic `error` and `attempts` state.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Streaming Modes](./02-streaming-modes.md) | [Module Index](./README.md) | [Next: MCP Tools in Graphs](./04-mcp-tools-in-graphs.md)
