# Approval and Edit Workflows (Dual-Language Framework Note)

> Build human-in-the-loop tool gates that let reviewers **approve**, **edit** tool-call arguments, or **reject** an action before execution using `interrupt()` and `Command(update=..., goto=...)` in Python and TypeScript.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./03-interrupts-and-resume-patterns.md`](./03-interrupts-and-resume-patterns.md), [`../01-core/05-command-and-send.md`](../01-core/05-command-and-send.md) |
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
- **What It Is:** An **approval and edit gate** is a dedicated `human_gate` node placed *between* the planner/LLM node and the tool-execution node. It pauses with `interrupt(proposal)` and branches via `Command(update=..., goto=...)` based on the reviewer's structured decision:
  - **`approve`:** Route straight to `execute_tool` with the proposed arguments.
  - **`edit`:** Overwrite `proposal.args` in state via `Command(update=...)` and route to `execute_tool`.
  - **`reject`:** Route to `cancelled` (or back to the planner with feedback) so the tool never runs.
- **Why It Exists:** High-stakes actions (sending emails, issuing refunds, mutating production DBs) require a deterministic, auditable boundary where a human can inspect and sanitize arguments before side effects occur.
- **Setup Reference:** Package installation and environment configuration live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md) and [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Start((START)) --> Propose["propose_action (builds tool + args)"]
    Propose --> Gate["human_gate: interrupt(proposal)"]
    Gate -->|"resume: approve"| Exec["execute_tool (original args)"]
    Gate -->|"resume: edit (new args)"| Exec
    Gate -->|"resume: reject (reason)"| Cancel["cancelled (skip tool)"]
    Exec --> EndNode((END))
    Cancel --> EndNode
```

---

## 3. Python Implementation
> **Setup:** Uses packages installed in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md).

```python
from typing import Literal, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver


class ActionState(TypedDict):
    proposal: dict
    outcome: str


def propose_action(state: ActionState) -> dict:
    return {
        "proposal": {
            "tool": "send_email",
            "args": {"to": "all@acme.com", "subject": "Q4 Draft", "amount": 500},
        }
    }


def human_gate(state: ActionState) -> Command[Literal["execute_tool", "cancelled"]]:
    decision = interrupt({
        "proposal": state["proposal"],
        "allowed": ["approve", "edit", "reject"],
    })
    kind = decision["type"]
    if kind == "approve":
        return Command(goto="execute_tool")
    if kind == "edit":
        updated = {**state["proposal"], "args": decision["args"]}
        return Command(update={"proposal": updated}, goto="execute_tool")
    return Command(update={"outcome": f"rejected:{decision.get('reason', 'n/a')}"}, goto="cancelled")


def execute_tool(state: ActionState) -> dict:
    args = state["proposal"]["args"]
    return {"outcome": f"executed:send_email(to={args['to']}, amount={args['amount']})"}


def cancelled(state: ActionState) -> dict:
    return {"outcome": state["outcome"]}


builder = StateGraph(ActionState)
builder.add_node("propose", propose_action)
builder.add_node("human_gate", human_gate)
builder.add_node("execute_tool", execute_tool)
builder.add_node("cancelled", cancelled)
builder.add_edge(START, "propose")
builder.add_edge("propose", "human_gate")
builder.add_edge("execute_tool", END)
builder.add_edge("cancelled", END)

app = builder.compile(checkpointer=InMemorySaver())

# 1. Approve path
cfg1 = {"configurable": {"thread_id": "gate-approve"}}
p1 = app.invoke({"proposal": {}, "outcome": ""}, cfg1)
print("Interrupt 1:", p1["__interrupt__"][0].value["proposal"]["args"])
print("Approve:", app.invoke(Command(resume={"type": "approve"}), cfg1)["outcome"])

# 2. Edit path
cfg2 = {"configurable": {"thread_id": "gate-edit"}}
app.invoke({"proposal": {}, "outcome": ""}, cfg2)
edited = app.invoke(
    Command(resume={"type": "edit", "args": {"to": "finance@acme.com", "subject": "Q4 Final", "amount": 250}}),
    cfg2,
)
print("Edit:", edited["outcome"])

# 3. Reject path
cfg3 = {"configurable": {"thread_id": "gate-reject"}}
app.invoke({"proposal": {}, "outcome": ""}, cfg3)
rejected = app.invoke(Command(resume={"type": "reject", "reason": "wrong recipient"}), cfg3)
print("Reject:", rejected["outcome"])
```

**Observed Output (Python, scratch-verified):**
```text
Interrupt 1: {'to': 'all@acme.com', 'subject': 'Q4 Draft', 'amount': 500}
Approve: executed:send_email(to=all@acme.com, amount=500)
Edit: executed:send_email(to=finance@acme.com, amount=250)
Reject: rejected:wrong recipient
```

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
  interrupt,
  Command,
} from "@langchain/langgraph";

interface Proposal {
  tool: string;
  args: { to: string; subject: string; amount: number };
}

const ActionState = Annotation.Root({
  proposal: Annotation<Proposal>(),
  outcome: Annotation<string>(),
});

const proposeAction = () => ({
  proposal: {
    tool: "send_email",
    args: { to: "all@acme.com", subject: "Q4 Draft", amount: 500 },
  },
});

const humanGate = (state: typeof ActionState.State) => {
  const decision = interrupt({
    proposal: state.proposal,
    allowed: ["approve", "edit", "reject"],
  }) as
    | { type: "approve" }
    | { type: "edit"; args: Proposal["args"] }
    | { type: "reject"; reason?: string };

  if (decision.type === "approve") {
    return new Command({ goto: "executeTool" });
  }
  if (decision.type === "edit") {
    return new Command({
      update: { proposal: { ...state.proposal, args: decision.args } },
      goto: "executeTool",
    });
  }
  return new Command({
    update: { outcome: `rejected:${decision.reason ?? "n/a"}` },
    goto: "cancelled",
  });
};

const executeTool = (state: typeof ActionState.State) => {
  const { to, amount } = state.proposal.args;
  return { outcome: `executed:send_email(to=${to}, amount=${amount})` };
};

const cancelled = (state: typeof ActionState.State) => ({
  outcome: state.outcome,
});

const app = new StateGraph(ActionState)
  .addNode("propose", proposeAction)
  .addNode("humanGate", humanGate, { ends: ["executeTool", "cancelled"] })
  .addNode("executeTool", executeTool)
  .addNode("cancelled", cancelled)
  .addEdge(START, "propose")
  .addEdge("propose", "humanGate")
  .addEdge("executeTool", END)
  .addEdge("cancelled", END)
  .compile({ checkpointer: new MemorySaver() });

const empty = { proposal: { tool: "", args: { to: "", subject: "", amount: 0 } }, outcome: "" };

// 1. Approve path
const cfg1 = { configurable: { thread_id: "gate-approve" } };
const p1 = await app.invoke(empty, cfg1);
console.log("Interrupt 1:", (p1 as Record<string, any>).__interrupt__[0].value.proposal.args);
console.log("Approve:", (await app.invoke(new Command({ resume: { type: "approve" } }), cfg1)).outcome);

// 2. Edit path
const cfg2 = { configurable: { thread_id: "gate-edit" } };
await app.invoke(empty, cfg2);
const edited = await app.invoke(
  new Command({
    resume: { type: "edit", args: { to: "finance@acme.com", subject: "Q4 Final", amount: 250 } },
  }),
  cfg2
);
console.log("Edit:", edited.outcome);

// 3. Reject path
const cfg3 = { configurable: { thread_id: "gate-reject" } };
await app.invoke(empty, cfg3);
const rejected = await app.invoke(
  new Command({ resume: { type: "reject", reason: "wrong recipient" } }),
  cfg3
);
console.log("Reject:", rejected.outcome);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Interrupt 1: { to: 'all@acme.com', subject: 'Q4 Draft', amount: 500 }
Approve: executed:send_email(to=all@acme.com, amount=500)
Edit: executed:send_email(to=finance@acme.com, amount=250)
Reject: rejected:wrong recipient
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Routing Type Hint** | `Command[Literal["execute_tool", "cancelled"]]` | `.addNode("humanGate", humanGate, { ends: ["executeTool", "cancelled"] })` | Both declare valid `goto` targets for graph validation and Mermaid rendering. |
| **Command Construction** | `Command(update=..., goto=...)` | `new Command({ update, goto })` | Identical semantics. |
| **Feature Parity** | Full | Full | Identical approve/edit/reject branching. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Validate `decision` against a Pydantic model (Python) or Zod schema (TS) inside `human_gate` so malformed UI payloads fail fast before reaching `execute_tool`.
- **Caching & Queues:** Store pending approval requests in Postgres/Redis with an expiration TTL so stale unapproved threads can be automatically rejected or archived.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `ends` / `Literal[...]` on `Command`-returning nodes | Both | Runtime routing error or incomplete Mermaid graph | Annotate `Command[Literal[...]]` in Python and `{ ends: [...] }` in TS. |
| Executing the tool in the same node before `interrupt()` | Both | Tool executes before human approves, and runs twice on resume | Always separate `propose` -> `human_gate` -> `execute_tool` into distinct nodes. |
| Trusting edited args without schema validation | Both | Invalid types or missing keys crash `execute_tool` | Validate `decision["args"]` with Pydantic/Zod inside `human_gate`. |
| Returning `Command(goto=...)` without a checkpointer | Both | `interrupt()` cannot pause | Always compile with a checkpointer when using `interrupt()`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:**
  - Agents invoke irreversible or high-risk tools (payments, external emails, destructive APIs) that require human sign-off or parameter correction.
- **Avoid / Simplify When:**
  - Tools are read-only (web search, DB `SELECT`)—let the agent execute them autonomously without human friction.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should `human_gate` and `execute_tool` be separate nodes?</summary>

- **Concise Answer:** Because resuming an interrupted node re-executes it from the start; keeping `execute_tool` downstream ensures it only runs *after* `human_gate` returns `Command(goto="execute_tool")`.
- **Go Deeper:** Separating proposal, approval, and execution also gives clean checkpoint boundaries for auditing and time-travel replay.
- **Common Trap:** Putting `interrupt()` and `send_email()` in the same node.
</details>

<details>
<summary>2. [Intermediate] How does the `edit` path update tool arguments without re-running the planner LLM?</summary>

- **Concise Answer:** `human_gate` returns `Command(update={"proposal": updated}, goto="execute_tool")`, mutating state directly and jumping to execution.
- **Go Deeper:** If you instead want the LLM to *re-plan* after a rejection, return `Command(update={"feedback": reason}, goto="propose")`.
- **Common Trap:** Mutating `state["proposal"]` in place without returning it in `Command(update=...)`.
</details>

<details>
<summary>3. [Advanced] How do you combine `create_agent` middleware with this approve/edit/reject pattern?</summary>

- **Concise Answer:** Modern LangChain/LangGraph agents (`create_agent` / `createAgent`) support `HumanInTheLoopMiddleware` (wrapping tool calls with `interrupt()` + `Command(resume=...)`) so you don't have to hand-wire `human_gate` for standard tool-calling agents.
- **Go Deeper:** Use custom `StateGraph` `human_gate` nodes when you have non-agentic multi-step approval workflows or custom UI payloads.
- **Common Trap:** Using deprecated `create_react_agent(..., interrupt_before=["tools"])` instead of `interrupt()` / `HumanInTheLoopMiddleware`.
</details>

---

## 10. Further Reading
- [Official Python Human-in-the-Loop Tool Approval Docs](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/review-tool-calls/)
- [Official TypeScript/JS Human-in-the-Loop Docs](https://langchain-ai.github.io/langgraphjs/concepts/human_in_the_loop/)

---

**Navigation:** [Prev: Interrupts and Resume Patterns](./03-interrupts-and-resume-patterns.md) | [Module Index](./README.md) | [Next: Long-Term Memory with the Store](./05-long-term-memory-with-the-store.md)
