# Interrupts and Resume Patterns (Dual-Language Framework Note)

> Pause graph execution mid-node with `interrupt(payload)` and resume from human or external input with `Command(resume=...)`—while guarding against node re-execution from its start in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./00-checkpointers.md`](./00-checkpointers.md), [`./02-durable-execution-and-resuming.md`](./02-durable-execution-and-resuming.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |
| **Python Baseline** | `langgraph >= 1.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** `interrupt(value)` is a dynamic pause primitive called inside any node (or `@task`). It raises an internal `GraphInterrupt` signal, checkpoints the graph, and surfaces `value` in `result["__interrupt__"]` to the caller.
- **CRITICAL RULE — Re-execution from Start on Resume:** When you resume with `invoke(Command(resume=answer), config)` / `invoke(new Command({ resume: answer }), config)`, **LangGraph re-executes the interrupted node from its very first line!** When execution reaches `interrupt(...)` again, `interrupt(...)` does *not* pause—it immediately returns `answer`.
- **Why Side Effects Before `interrupt()` Must Be Guarded:** Because the node re-runs from line 1 on resume, any unguarded side effect before `interrupt()` (like charging a card, sending an email, or incrementing a counter) **will execute twice**! Wrap pre-interrupt side effects in `@task` / `task` (so their result is replayed from the checkpoint) or place them in a separate upstream node.
- **Setup Reference:** Package installation and environment configuration live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant App as Application / UI
    participant G as Compiled Graph
    participant N as review_node
    participant T as @task fetch_quote
    participant CP as Checkpointer

    App->>G: invoke({ amount: 250 }, cfg)
    G->>N: Enter review_node (start #1)
    N->>T: fetch_quote(250) -> "Q-250" (quote_fetches=1)
    N->>N: interrupt({ action: "send_invoice", quote_id: "Q-250" })
    N-->>CP: Checkpoint paused state + task write
    G-->>App: { __interrupt__: [{ value: ... }] }

    Note over App,CP: Human reviews & submits "approved"
    App->>G: invoke(Command(resume="approved"), cfg)
    G->>N: Re-enter review_node FROM LINE 1 (start #2)
    N->>T: fetch_quote(250) -> replayed "Q-250" (quote_fetches still 1!)
    N->>N: interrupt(...) returns "approved"
    N-->>G: { quote_id: "Q-250", status: "decision:approved" }
    G-->>App: Final state
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.func import task
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver


class InvoiceState(TypedDict):
    amount: int
    quote_id: str
    status: str


node_starts = 0
quote_fetches = 0


@task
def fetch_quote(amount: int) -> str:
    global quote_fetches
    quote_fetches += 1
    return f"Q-{amount}"


def review_node(state: InvoiceState) -> dict:
    global node_starts
    node_starts += 1
    print(f"[review_node] start #{node_starts}")

    # Wrapped in @task so it is NOT re-executed when review_node replays on resume
    quote_id = fetch_quote(state["amount"]).result()

    decision = interrupt({"action": "send_invoice", "amount": state["amount"], "quote_id": quote_id})
    return {"quote_id": quote_id, "status": f"decision:{decision}"}


builder = StateGraph(InvoiceState)
builder.add_node("review", review_node)
builder.add_edge(START, "review")
builder.add_edge("review", END)

app = builder.compile(checkpointer=InMemorySaver())
cfg = {"configurable": {"thread_id": "inv-1"}}

first = app.invoke({"amount": 250, "quote_id": "", "status": "draft"}, cfg)
print("First invoke __interrupt__:", first["__interrupt__"][0].value)

resumed = app.invoke(Command(resume="approved"), cfg)
print("Resumed result:", resumed)
print("node_starts:", node_starts, "| quote_fetches:", quote_fetches)
```

**Observed Output (Python, scratch-verified):**
```text
[review_node] start #1
First invoke __interrupt__: {'action': 'send_invoice', 'amount': 250, 'quote_id': 'Q-250'}
[review_node] start #2
Resumed result: {'amount': 250, 'quote_id': 'Q-250', 'status': 'decision:approved'}
node_starts: 2 | quote_fetches: 1
```
Notice `node_starts: 2` (proving `review_node` re-executed from its start on resume) while `quote_fetches: 1` (proving `@task` prevented duplicate execution).

---

## 4. TypeScript Implementation
> **Setup:** Uses packages installed in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

```typescript
import {
  Annotation,
  StateGraph,
  START,
  END,
  MemorySaver,
  task,
  interrupt,
  Command,
} from "@langchain/langgraph";

const InvoiceState = Annotation.Root({
  amount: Annotation<number>(),
  quoteId: Annotation<string>(),
  status: Annotation<string>(),
});

let nodeStarts = 0;
let quoteFetches = 0;

const fetchQuote = task("fetchQuote", async (amount: number) => {
  quoteFetches += 1;
  return `Q-${amount}`;
});

const reviewNode = async (state: typeof InvoiceState.State) => {
  nodeStarts += 1;
  console.log(`[reviewNode] start #${nodeStarts}`);

  // Wrapped in task() so it is NOT re-executed when reviewNode replays on resume
  const quoteId = await fetchQuote(state.amount);

  const decision = interrupt({
    action: "send_invoice",
    amount: state.amount,
    quoteId,
  });
  return { quoteId, status: `decision:${String(decision)}` };
};

const app = new StateGraph(InvoiceState)
  .addNode("review", reviewNode)
  .addEdge(START, "review")
  .addEdge("review", END)
  .compile({ checkpointer: new MemorySaver() });

const cfg = { configurable: { thread_id: "inv-1" } };

const first = await app.invoke({ amount: 250, quoteId: "", status: "draft" }, cfg);
console.log("First invoke __interrupt__:", (first as Record<string, unknown>).__interrupt__);

const resumed = await app.invoke(new Command({ resume: "approved" }), cfg);
console.log("Resumed result:", resumed);
console.log("nodeStarts:", nodeStarts, "| quoteFetches:", quoteFetches);
```

**Observed Output (TypeScript, scratch-verified):**
```text
[reviewNode] start #1
First invoke __interrupt__: [
  {
    id: '27ea1712fd6428c1133a8a775409796f',
    value: { action: 'send_invoice', amount: 250, quoteId: 'Q-250' }
  }
]
[reviewNode] start #2
Resumed result: { amount: 250, quoteId: 'Q-250', status: 'decision:approved' }
nodeStarts: 2 | quoteFetches: 1
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Interrupt Import** | `from langgraph.types import interrupt, Command` | `import { interrupt, Command } from "@langchain/langgraph"` | Different module path. |
| **Interrupt Payload** | `result["__interrupt__"][0].value` | `result.__interrupt__[0].value` | Both expose `.id` and `.value` on each interrupt entry. |
| **Resume Call** | `app.invoke(Command(resume=val), cfg)` | `await app.invoke(new Command({ resume: val }), cfg)` | Multiple parallel interrupts can be resumed via `{ interrupt_id: val }` map. |
| **Feature Parity** | Full | Full | Identical node re-execution from start on resume. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Keep the UI/webhook notification layer decoupled from the graph: when `result["__interrupt__"]` is present, push an approval ticket to a queue/database; when the human responds, a stateless API handler calls `app.invoke(Command(resume=...), cfg)`.
- **Caching & Queues:** Use `@task` / `task` for any pre-interrupt computation or API call, and Redis-backed queues to deliver webhook/Slack approval prompts asynchronously.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Unguarded side effects before `interrupt()` | Both | Email sent or DB row inserted **twice** (once before pause, once on resume) | Wrap pre-interrupt side effects in `@task` / `task` or move them to a preceding node. |
| Catching `Exception` / `Error` around `interrupt()` | Both | Swallows `GraphInterrupt` signal, breaking pause/resume | Never wrap `interrupt()` in a broad `try/except` or `try/catch` block. |
| Conditionally skipping `interrupt()` on replay | Both | `Command(resume=...)` index mismatch if multiple interrupts exist | Keep `interrupt()` call order deterministic across original run and replay. |
| Calling `interrupt()` without a checkpointer | Both | `ValueError` / `Error` at runtime | Always compile with a checkpointer (`InMemorySaver`/`MemorySaver`, `SqliteSaver`, `PostgresSaver`). |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - A workflow needs human input, clarification, or sign-off mid-execution and may wait seconds, hours, or days before resuming.
- **Avoid / Simplify When:**
  - You only need a synchronous confirmation in a CLI script with no persistence—a plain `input()` / `readline` prompt outside the graph is simpler.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What happens inside a node when `Command(resume=...)` is invoked?</summary>

- **Concise Answer:** LangGraph re-executes the interrupted node **from its start** (line 1). When execution hits `interrupt(...)` again, it returns the resume value instead of pausing.
- **Go Deeper:** State updates made *before* `interrupt()` inside the same node were never committed because the node never returned; only `@task` writes are preserved.
- **Common Trap:** Believing execution jumps directly to the line *after* `interrupt()` like a coroutine `yield`.
</details>

<details>
<summary>2. [Intermediate] Why should you never wrap `interrupt()` in a broad `try/except Exception` block?</summary>

- **Concise Answer:** `interrupt()` pauses execution by raising a special internal `GraphInterrupt` control-flow exception; catching it prevents LangGraph from checkpointing and pausing the graph.
- **Go Deeper:** If you need error handling around business logic, catch specific exceptions *outside* the `interrupt()` call or re-raise `GraphInterrupt`.
- **Common Trap:** Wrapping an entire node body in `try ... except Exception as e: return {"error": str(e)}`.
</details>

<details>
<summary>3. [Advanced] How do you handle multiple parallel nodes calling `interrupt()` in the same superstep?</summary>

- **Concise Answer:** Each interrupt gets a unique `id` in `__interrupt__`. You resume all of them in one `Command(resume={id_1: val_1, id_2: val_2})`.
- **Go Deeper:** Passing a single scalar `Command(resume=val)` when multiple interrupts are pending is ambiguous; mapping by interrupt ID ensures each node receives its intended answer.
- **Common Trap:** Assuming `__interrupt__` always has length 1 in fan-out graphs.
</details>

---

## 10. Further Reading
- [Official Python Human-in-the-Loop / Interrupts Docs](https://langchain-ai.github.io/langgraph/concepts/human_in_the_loop/)
- [Official TypeScript/JS Human-in-the-Loop Docs](https://langchain-ai.github.io/langgraphjs/concepts/human_in_the_loop/)

---

**Navigation:** [Prev: Durable Execution and Resuming](./02-durable-execution-and-resuming.md) | [Module Index](./README.md) | [Next: Approval and Edit Workflows](./04-approval-and-edit-workflows.md)
