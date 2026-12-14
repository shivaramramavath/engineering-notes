# Human Review Queues (Dual-Language Framework Note)

> Queueing paused graph executions by `thread_id` via `interrupt()`, inspecting pending items via `get_state`, and resuming them asynchronously with `Command(resume=...)` while protecting pre-interrupt side effects with `@task` / `task`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md), [`../03-persistence-and-memory/03-interrupts-and-resume-patterns.md`](../03-persistence-and-memory/03-interrupts-and-resume-patterns.md) |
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
- **What It Is:** Each pending work item runs on its own `thread_id` and pauses at `interrupt(payload)`. The `thread_id` (plus summary metadata) is placed in a review queue. Later—seconds or days later—a reviewer UI or worker pulls the `thread_id`, inspects `get_state(config)`, and resumes execution with `Command(resume=decision)`.
- **Critical Resume Semantics:** When resumed via `Command(resume=...)`, the interrupted node **re-executes from its start**. Any non-idempotent side effect before `interrupt()` (creating an audit record, reserving inventory, charging a card) **must** be wrapped in `@task` (Python) or `task` (TypeScript)—or guarded by an idempotency key—so it is replayed from the checkpointer rather than executed twice.
- **Setup Reference:** Provider interfaces, fake/mock models, and env setup live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Producer as Producer API
    participant Graph as StateGraph + Checkpointer
    participant Queue as Review Queue (thread_id)
    participant Reviewer as Human Reviewer

    Producer->>Graph: invoke(item, thread_id="ticket-101")
    Graph->>Graph: @task prepare_audit_record (runs once)
    Graph->>Graph: interrupt(payload) -> pauses
    Graph-->>Producer: __interrupt__ payload
    Producer->>Queue: Push thread_id="ticket-101"

    Note over Queue,Reviewer: Asynchronous human review
    Reviewer->>Queue: Pop thread_id="ticket-101"
    Reviewer->>Graph: get_state(thread_id="ticket-101")
    Reviewer->>Graph: invoke(Command(resume="approved"), thread_id)
    Graph->>Graph: Re-enter node from start (replays @task, resolves interrupt)
    Graph-->>Reviewer: Completed state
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


class ReviewState(TypedDict):
    ticket_id: str
    amount: int
    audit_id: str
    decision: str
    status: str


audit_writes = 0
node_starts = 0


@task
def prepare_audit_record(ticket_id: str, amount: int) -> str:
    global audit_writes
    audit_writes += 1
    return f"AUD-{ticket_id}-{amount}"


def human_review_node(state: ReviewState) -> dict:
    global node_starts
    node_starts += 1
    # Side effect wrapped in @task so resume replay does NOT duplicate it
    audit_id = prepare_audit_record(state["ticket_id"], state["amount"]).result()
    decision = interrupt({
        "ticket_id": state["ticket_id"],
        "amount": state["amount"],
        "audit_id": audit_id,
    })
    return {
        "audit_id": audit_id,
        "decision": decision,
        "status": f"completed:{decision}",
    }


checkpointer = InMemorySaver()
builder = StateGraph(ReviewState)
builder.add_node("human_review", human_review_node)
builder.add_edge(START, "human_review")
builder.add_edge("human_review", END)
graph = builder.compile(checkpointer=checkpointer)

# 1. Enqueue two items under separate thread_ids
queue: list[str] = ["ticket-101", "ticket-102"]
for tid, amt in [("ticket-101", 450), ("ticket-102", 1200)]:
    cfg = {"configurable": {"thread_id": tid}}
    paused = graph.invoke(
        {"ticket_id": tid, "amount": amt, "audit_id": "", "decision": "", "status": "pending"},
        config=cfg,
    )
    print("Queued interrupt:", paused["__interrupt__"][0].value)

# 2. Reviewer drains queue and resumes each thread_id
decisions = {"ticket-101": "approved", "ticket-102": "rejected"}
for tid in queue:
    cfg = {"configurable": {"thread_id": tid}}
    snapshot = graph.get_state(cfg)
    assert snapshot.interrupts, f"Expected pending interrupt for {tid}"
    resumed = graph.invoke(Command(resume=decisions[tid]), config=cfg)
    print(f"Resumed {tid}: status={resumed['status']}, audit_id={resumed['audit_id']}")

print(f"node_starts={node_starts} (2 items x 2 starts), audit_writes={audit_writes} (idempotent)")
```

**Observed Output (Python, scratch-verified):**
```text
Queued interrupt: {'ticket_id': 'ticket-101', 'amount': 450, 'audit_id': 'AUD-ticket-101-450'}
Queued interrupt: {'ticket_id': 'ticket-102', 'amount': 1200, 'audit_id': 'AUD-ticket-102-1200'}
Resumed ticket-101: status=completed:approved, audit_id=AUD-ticket-101-450
Resumed ticket-102: status=completed:rejected, audit_id=AUD-ticket-102-1200
node_starts=4 (2 items x 2 starts), audit_writes=2 (idempotent)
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
  task,
  interrupt,
  Command,
} from "@langchain/langgraph";

const ReviewState = Annotation.Root({
  ticketId: Annotation<string>(),
  amount: Annotation<number>(),
  auditId: Annotation<string>(),
  decision: Annotation<string>(),
  status: Annotation<string>(),
});

let auditWrites = 0;
let nodeStarts = 0;

const prepareAuditRecord = task(
  "prepareAuditRecord",
  async (input: { ticketId: string; amount: number }) => {
    auditWrites += 1;
    return `AUD-${input.ticketId}-${input.amount}`;
  },
);

const humanReviewNode = async (state: typeof ReviewState.State) => {
  nodeStarts += 1;
  // Side effect wrapped in task() so resume replay does NOT duplicate it
  const auditId = await prepareAuditRecord({
    ticketId: state.ticketId,
    amount: state.amount,
  });
  const decision = interrupt({
    ticketId: state.ticketId,
    amount: state.amount,
    auditId,
  }) as string;
  return {
    auditId,
    decision,
    status: `completed:${decision}`,
  };
};

const checkpointer = new MemorySaver();
const graph = new StateGraph(ReviewState)
  .addNode("humanReview", humanReviewNode)
  .addEdge(START, "humanReview")
  .addEdge("humanReview", END)
  .compile({ checkpointer });

const queue: string[] = ["ticket-101", "ticket-102"];
const items: Array<[string, number]> = [
  ["ticket-101", 450],
  ["ticket-102", 1200],
];

for (const [tid, amt] of items) {
  const cfg = { configurable: { thread_id: tid } };
  const paused = await graph.invoke(
    { ticketId: tid, amount: amt, auditId: "", decision: "", status: "pending" },
    cfg,
  );
  console.log(
    "Queued interrupt:",
    (paused as { __interrupt__: Array<{ value: unknown }> }).__interrupt__[0].value,
  );
}

const decisions: Record<string, string> = {
  "ticket-101": "approved",
  "ticket-102": "rejected",
};

for (const tid of queue) {
  const cfg = { configurable: { thread_id: tid } };
  const snapshot = await graph.getState(cfg);
  if (!snapshot.tasks.some((t) => t.interrupts?.length)) {
    throw new Error(`Expected pending interrupt for ${tid}`);
  }
  const resumed = await graph.invoke(new Command({ resume: decisions[tid] }), cfg);
  console.log(`Resumed ${tid}: status=${resumed.status}, auditId=${resumed.auditId}`);
}

console.log(`nodeStarts=${nodeStarts} (2 items x 2 starts), auditWrites=${auditWrites} (idempotent)`);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Queued interrupt: { ticketId: 'ticket-101', amount: 450, auditId: 'AUD-ticket-101-450' }
Queued interrupt: {
  ticketId: 'ticket-102',
  amount: 1200,
  auditId: 'AUD-ticket-102-1200'
}
Resumed ticket-101: status=completed:approved, auditId=AUD-ticket-101-450
Resumed ticket-102: status=completed:rejected, auditId=AUD-ticket-102-1200
nodeStarts=4 (2 items x 2 starts), auditWrites=2 (idempotent)
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Task Wrapper** | `@task` decorator; call `.result()` | `task("name", fn)`; `await fn(arg)` | Both persist task results in the checkpointer for replay. |
| **Checking Pending Interrupts** | `snapshot.interrupts` | `snapshot.tasks.some((t) => t.interrupts?.length)` | TS exposes interrupts on `snapshot.tasks`. |
| **Resume Payload** | `Command(resume=val)` | `new Command({ resume: val })` | Both re-execute the interrupted node from line 1. |
| **Feature Parity** | Full | Full | Identical durable pause/resume behavior. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Swap `InMemorySaver` / `MemorySaver` for `PostgresSaver` or `SqliteSaver` (`../03-persistence-and-memory/00-checkpointers.md`) in production so paused review threads survive process restarts. Keep the review queue behind a `ReviewQueue` interface (`Protocol` / `interface`).
- **Caching & Queues:** Store only lightweight queue pointers (`thread_id`, `priority`, `created_at`, `assignee`) in Redis or a DB table—never duplicate full graph state in the queue; read authoritative state via `get_state(config)`. Set `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Non-idempotent side effect before `interrupt()` | Both | Email sent or DB row inserted twice on resume | Wrap side effects in `@task` / `task` or place them in a downstream node after `interrupt()`. |
| Missing checkpointer on compiled graph | Both | `interrupt()` raises an error or cannot resume | Always pass `checkpointer=...` to `compile(...)`. |
| Reusing the same `thread_id` across queue items | Both | Queue items overwrite each other's checkpoints | Generate a unique `thread_id` per review item (e.g., `f"review-{item_id}"`). |
| Non-serializable `interrupt()` payload | Both | Checkpoint serialization fails (`LANGGRAPH_STRICT_MSGPACK=true`) | Pass only JSON/msgpack-serializable dicts/primitives to `interrupt()`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** High-risk actions (refunds, production deploys, legal sign-off) require asynchronous human approval across minutes, hours, or days.
- **Avoid / Simplify When:** The user is in a synchronous chat turn and a simple confirmation prompt in application code suffices without durable multi-day persistence.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What happens inside an interrupted node when you invoke <code>Command(resume=...)</code>?</summary>

- **Concise Answer:** LangGraph re-executes the interrupted node **from its start**, and `interrupt(...)` returns the `resume` value instead of pausing.
- **Go Deeper:** Because execution restarts from line 1 of that node, any code before `interrupt()` runs again unless wrapped in `@task` / `task`.
- **Common Trap:** Assuming `Command(resume=...)` jumps straight to the line after `interrupt()`.
</details>

<details>
<summary>2. [Intermediate] How should a human review dashboard list and claim pending items?</summary>

- **Concise Answer:** Store a lightweight queue index (`thread_id`, `status`, `assignee`) in Redis or Postgres, and fetch live interrupt payloads from `graph.get_state({"configurable": {"thread_id": tid}})`.
- **Go Deeper:** Using `thread_id` as an optimistic lock or claiming items in Redis prevents two reviewers from resuming the same thread concurrently.
- **Common Trap:** Polling all checkpoints in the database on every UI page load instead of maintaining a dedicated queue index.
</details>

<details>
<summary>3. [Advanced] What if you have multiple <code>interrupt()</code> calls inside one node?</summary>

- **Concise Answer:** `interrupt()` calls are matched **by index order** on replay; you must ensure deterministic control flow before each `interrupt()` so the order never changes between pause and resume.
- **Go Deeper:** Prefer splitting multi-step approvals into separate nodes (or separate `@task`s) rather than branching conditionally around multiple `interrupt()` calls in one node.
- **Common Trap:** Using `random()` or current wall-clock time before `interrupt()` to decide whether to call `interrupt()`.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Router & Guardrail Nodes](./07-router-and-guardrail-nodes.md) | [Module Index](./README.md) | [Next: Long-Running Background Agents](./09-long-running-background-agents.md)
