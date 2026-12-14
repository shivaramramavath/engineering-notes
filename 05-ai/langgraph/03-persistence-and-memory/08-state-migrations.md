# State Migrations (Dual-Language Framework Note)

> Evolving `StateGraph` schemas safely with additive fields, `schema_version`, and idempotent in-node / pre-resume upgrades for in-flight checkpointed threads.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Advanced |
| **Prerequisites** | [00-setup/02-setup-python.md](../00-setup/02-setup-python.md), [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md), [00-checkpointers.md](./00-checkpointers.md), [03-interrupts-and-resume-patterns.md](./03-interrupts-and-resume-patterns.md) |
| **Time to Read** | 20–25 minutes |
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
- **What It Is:** Long-running LangGraph threads (especially human-in-the-loop workflows paused at `interrupt()`) can sit in Postgres or SQLite for hours or days across application deployments. **State migration** is the discipline of evolving your state schema additively (`NotRequired` / optional defaults + `schema_version`) and normalizing old checkpoints lazily when a thread resumes.
- **Why It Exists:** Deleting or renaming a state key—or changing a reducer type—causes `KeyError`, `undefined` crashes, or deserialization failures when a `v2` graph resumes a `v1` checkpoint. Additive evolution + idempotent `migrate_to_v2(state)` upgraders let in-flight `v1` threads finish cleanly on `v2` code without downtime.
- **Setup Reference:** Workspace setup and shared provider interfaces live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    V1["V1 Deployment<br/>schema_version=1, query='refund_request'"] --> Pause["Paused at interrupt() in 'review'"]
    Pause -. "Deploy V2 Graph<br/>(same checkpointer)" .-> Resume["Command(resume='approved')"]
    Resume --> Reexec["'review' re-executes from start"]
    Reexec --> Migrate{"schema_version < 2?"}
    Migrate -- "Yes" --> Upgrade["Backfill intent=query, priority='normal', schema_version=2"]
    Migrate -- "No" --> Run["Read v2 fields directly"]
    Upgrade --> Run
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [00-setup/02-setup-python.md](../00-setup/02-setup-python.md).

```python
from typing import NotRequired, TypedDict
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


# --- V1 Graph (old deployment) ---
class TicketStateV1(TypedDict):
    schema_version: int
    query: str
    status: str


def intake_v1(state: TicketStateV1) -> dict:
    return {"schema_version": 1, "status": "triaged"}


def review_v1(state: TicketStateV1) -> dict:
    decision = interrupt({"query": state["query"]})
    return {"status": f"resolved:{decision}"}


# --- V2 Graph (new deployment: additive fields + migration) ---
class TicketStateV2(TypedDict):
    schema_version: int
    query: NotRequired[str]  # kept optional for v1 checkpoints
    intent: NotRequired[str]  # new canonical field
    priority: NotRequired[str]  # new additive field
    status: str


def migrate_to_v2(state: TicketStateV2) -> dict:
    """Idempotent pure upgrader from v1 -> v2."""
    if state.get("schema_version", 1) >= 2:
        return {}
    return {
        "schema_version": 2,
        "intent": state.get("intent") or state.get("query", "unknown"),
        "priority": state.get("priority") or "normal",
    }


def intake_v2(state: TicketStateV2) -> dict:
    migrated = migrate_to_v2(state)
    return {**migrated, "schema_version": 2, "status": "triaged"}


def review_v2(state: TicketStateV2) -> dict:
    # Migrate in-flight v1 checkpoint before reading v2 fields.
    # Remember: resuming via Command(resume=...) re-executes this node from its start.
    migrated = migrate_to_v2(state)
    intent = migrated.get("intent") or state.get("intent") or state.get("query", "unknown")
    priority = migrated.get("priority") or state.get("priority") or "normal"

    decision = interrupt({"intent": intent, "priority": priority})
    return {
        **migrated,
        "status": f"resolved:{decision} (intent={intent}, priority={priority})",
    }


def main() -> None:
    # Shared checkpointer simulating persisted storage across deployments
    checkpointer = InMemorySaver()

    v1_builder = StateGraph(TicketStateV1)
    v1_builder.add_node("intake", intake_v1)
    v1_builder.add_node("review", review_v1)
    v1_builder.add_edge(START, "intake")
    v1_builder.add_edge("intake", "review")
    v1_builder.add_edge("review", END)
    v1_graph = v1_builder.compile(checkpointer=checkpointer)

    config = {"configurable": {"thread_id": "ticket-99"}}

    # 1. Start thread on V1; it pauses at interrupt() inside 'review'
    paused = v1_graph.invoke(
        {"schema_version": 1, "query": "refund_request", "status": "new"},
        config,
    )
    print("V1 paused state:", {k: v for k, v in paused.items() if k != "__interrupt__"})

    # 2. Deploy V2 graph pointing at the SAME checkpointer
    v2_builder = StateGraph(TicketStateV2)
    v2_builder.add_node("intake", intake_v2)
    v2_builder.add_node("review", review_v2)
    v2_builder.add_edge(START, "intake")
    v2_builder.add_edge("intake", "review")
    v2_builder.add_edge("review", END)
    v2_graph = v2_builder.compile(checkpointer=checkpointer)

    # 3. Resume the in-flight V1 thread on V2
    resumed = v2_graph.invoke(Command(resume="approved"), config)
    print("V2 resumed state:", resumed)


if __name__ == "__main__":
    main()
```

**Observed Output (Python, scratch-verified):**
```text
V1 paused state: {'schema_version': 1, 'query': 'refund_request', 'status': 'triaged'}
V2 resumed state: {'schema_version': 2, 'query': 'refund_request', 'intent': 'refund_request', 'priority': 'normal', 'status': 'resolved:approved (intent=refund_request, priority=normal)'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md).

```typescript
import {
  Annotation,
  Command,
  END,
  MemorySaver,
  START,
  StateGraph,
  interrupt,
} from "@langchain/langgraph";

// --- V1 Graph (old deployment) ---
const TicketStateV1 = Annotation.Root({
  schema_version: Annotation<number>(),
  query: Annotation<string>(),
  status: Annotation<string>(),
});

function intakeV1(_state: typeof TicketStateV1.State) {
  return { schema_version: 1, status: "triaged" };
}

function reviewV1(state: typeof TicketStateV1.State) {
  const decision = interrupt({ query: state.query });
  return { status: `resolved:${decision}` };
}

// --- V2 Graph (new deployment: additive fields + migration) ---
const TicketStateV2 = Annotation.Root({
  schema_version: Annotation<number>({
    reducer: (_, next) => next,
    default: () => 1,
  }),
  query: Annotation<string | undefined>({
    reducer: (_, next) => next,
    default: () => undefined,
  }),
  intent: Annotation<string>({
    reducer: (_, next) => next,
    default: () => "unknown",
  }),
  priority: Annotation<string>({
    reducer: (_, next) => next,
    default: () => "normal",
  }),
  status: Annotation<string>(),
});

function migrateToV2(state: typeof TicketStateV2.State) {
  if ((state.schema_version ?? 1) >= 2) {
    return {};
  }
  return {
    schema_version: 2,
    intent: state.intent !== "unknown" ? state.intent : (state.query ?? "unknown"),
    priority: state.priority || "normal",
  };
}

function intakeV2(state: typeof TicketStateV2.State) {
  const migrated = migrateToV2(state);
  return { ...migrated, schema_version: 2, status: "triaged" };
}

function reviewV2(state: typeof TicketStateV2.State) {
  const migrated = migrateToV2(state);
  const intent = migrated.intent ?? state.intent ?? state.query ?? "unknown";
  const priority = migrated.priority ?? state.priority ?? "normal";

  const decision = interrupt({ intent, priority });
  return {
    ...migrated,
    status: `resolved:${decision} (intent=${intent}, priority=${priority})`,
  };
}

async function main() {
  const checkpointer = new MemorySaver();

  const v1Graph = new StateGraph(TicketStateV1)
    .addNode("intake", intakeV1)
    .addNode("review", reviewV1)
    .addEdge(START, "intake")
    .addEdge("intake", "review")
    .addEdge("review", END)
    .compile({ checkpointer });

  const config = { configurable: { thread_id: "ticket-99" } };

  // 1. Start thread on V1; pauses at interrupt() inside 'review'
  const paused = await v1Graph.invoke(
    { schema_version: 1, query: "refund_request", status: "new" },
    config,
  );
  const { __interrupt__: _ign, ...pausedClean } = paused as Record<string, unknown>;
  console.log("V1 paused state:", JSON.stringify(pausedClean));

  // 2. Deploy V2 graph pointing at the SAME checkpointer
  const v2Graph = new StateGraph(TicketStateV2)
    .addNode("intake", intakeV2)
    .addNode("review", reviewV2)
    .addEdge(START, "intake")
    .addEdge("intake", "review")
    .addEdge("review", END)
    .compile({ checkpointer });

  // 3. Resume the in-flight V1 thread on V2
  const resumed = await v2Graph.invoke(new Command({ resume: "approved" }), config);
  console.log("V2 resumed state:", JSON.stringify(resumed));
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
V1 paused state: {"schema_version":1,"query":"refund_request","status":"triaged"}
V2 resumed state: {"schema_version":2,"query":"refund_request","intent":"refund_request","priority":"normal","status":"resolved:approved (intent=refund_request, priority=normal)"}
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Optional / Additive Fields** | `NotRequired[T]` in `TypedDict` (or `Field(default=...)` in Pydantic) | `Annotation<T>({ reducer, default: () => ... })` | TS `default` runs automatically when loading a checkpoint missing that channel. |
| **Safe Field Access** | `state.get("intent", "unknown")` | `state.intent ?? "unknown"` | Always use `.get()` in Python `TypedDict`s for newly added keys. |
| **Strict Serialization** | `LANGGRAPH_STRICT_MSGPACK=true` | JSON-safe checkpoint serialization | Never store custom Python/TS class instances in state; stick to primitives/dicts/lists. |
| **Feature Parity** | Full | Full | Both support lazy in-node upgrades and eager `update_state` batch migrations. |

---

## 6. Interfaces, Swappability & Caching
- **Dual-Read / Expand-and-Contract:** Treat graph state like a database schema. **Expand** (`v2` reads both `intent` and legacy `query`, writes `intent` + `schema_version=2`), wait until all `v1` threads drain or expire, then **Contract** (remove `query` in `v3`).
- **Eager vs Lazy Migration:** Lazy migration (`migrate_to_v2` inside nodes) requires zero downtime; eager migration uses `get_state` + `update_state(config, migrate_to_v2(snap.values))` in a maintenance script for threads that must be upgraded before resuming.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Renaming or deleting a node that has active `interrupt()` checkpoints | Both | Resuming fails because `next=("old_node_name",)` no longer exists in the `v2` graph. | Keep the old node name as a pass-through/adapter until all in-flight threads drain. |
| Changing a field's reducer type in-place (e.g., `str` -> `list[str]`) | Both | TypeError / reducer crash when `v2` merges a `v1` checkpoint value. | Introduce a new field name (`tags_v2`) rather than changing an existing field's type. |
| Forgetting `Command(resume=...)` re-execution semantics | Both | Side effects placed *before* `interrupt()` run again on `v2` resume. | Keep `migrate_to_v2` pure and idempotent; wrap external side effects in `@task` / `task`. |
| Using `state["new_key"]` instead of `state.get("new_key")` | Python | `KeyError` when resuming an in-flight `v1` checkpoint. | Mark new keys `NotRequired` and access with `.get(...)`. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** You run persistent, multi-step, or human-in-the-loop workflows across multiple application releases where threads stay open longer than a single deployment cycle.
- **Avoid / Simplify When:** All threads are ephemeral (no checkpointer) or complete within seconds and can be safely drained before deploying breaking graph changes.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is renaming a state key or node name dangerous in checkpointed LangGraph apps?</summary>

- **Concise Answer:** Existing checkpoints in SQLite/Postgres still hold the old key names and `next=(old_node,)` pointers. When the new deployment resumes an in-flight thread, missing keys raise `KeyError` / `undefined` and missing node names fail graph routing.
- **Go Deeper:** Follow expand-and-contract: add the new key as optional (`NotRequired` / `default`), support reading the old key via `migrate_to_v2`, and keep old node names alive until active threads finish.
- **Common Trap:** Testing only fresh `invoke()` calls in CI—migrations only break when *resuming* an older checkpoint.
</details>

<details>
<summary>2. [Intermediate] How do you test state migrations before deploying to production?</summary>

- **Concise Answer:** Capture real `v1` checkpoint snapshots (e.g., in an `InMemorySaver` or `SqliteSaver` test fixture), compile the `v2` graph against that same checkpointer, and assert that `Command(resume=...)` completes cleanly.
- **Go Deeper:** Include a golden-checkpoint regression test in CI whenever `schema_version` increments.
- **Common Trap:** Writing unit tests that only invoke `v2` from `START`—that never exercises the `v1` -> `v2` resume path.
</details>

<details>
<summary>3. [Advanced] What happens if a `v1` checkpoint is paused at `interrupt()` and `v2` adds a new node *before* the interrupted node?</summary>

- **Concise Answer:** Resuming via `Command(resume=...)` jumps straight to the interrupted node recorded in `next` and re-executes it from its start—it does **not** re-run earlier nodes, so the newly added upstream node will be skipped for that in-flight thread.
- **Go Deeper:** That is why `migrate_to_v2(state)` must be callable inside the interrupted node itself (or applied via `update_state` before resuming), not only in an entry node.
- **Common Trap:** Putting migration logic exclusively in `START -> migrate_node` and forgetting that resumed `interrupt()` threads bypass `START`.
</details>

---

## 10. Further Reading
- [LangGraph Python Persistence Concepts](https://langchain-ai.github.io/langgraph/concepts/persistence/)
- [LangGraph JS/TS Persistence Concepts](https://langchain-ai.github.io/langgraphjs/concepts/persistence/)
- [LangChain / LangGraph Official Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Time Travel & Forking](./07-time-travel-and-forking.md) | [Module Index](./README.md) | [Next: Patterns Overview](../04-patterns/README.md)
