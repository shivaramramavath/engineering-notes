# Time Travel & Forking (Dual-Language Framework Note)

> Inspecting past checkpoints with `get_state_history` / `getStateHistory`, replaying from a `checkpoint_id`, and forking alternate execution branches with `update_state` / `updateState`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/02-setup-python.md](../00-setup/02-setup-python.md), [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md), [00-checkpointers.md](./00-checkpointers.md) |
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
- **What It Is:** Every superstep in a checkpointed LangGraph execution writes an immutable **checkpoint** identified by `(thread_id, checkpoint_id)`. **Time travel** lets you list those historical `StateSnapshot`s (`get_state_history` / `getStateHistory`), **replay** execution from any past `checkpoint_id` by invoking with `None` / `null` input, or **fork** a new branch from a past checkpoint using `update_state` / `updateState`.
- **Why It Exists:** In multi-step agent workflows, bugs or bad tool outputs often happen at step 2 of 6. Instead of re-running expensive upstream steps from scratch, time travel lets you inspect the exact state at step 2, patch a field, and resume forward—while preserving the original history for debugging and evals.
- **Setup Reference:** Workspace setup and shared provider interfaces live once in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    CP0["step=-1<br/>__start__"] --> CP1["step=0<br/>next=(plan)"]
    CP1 --> CP2["step=1<br/>next=(draft)<br/>outline='Outline for Caching'"]
    CP2 --> CP3["step=2 (Original)<br/>next=()<br/>article='Draft based on [Outline for Caching]'"]
    CP2 -. "update_state(past_config, {outline: 'Outline for Redis Caching'})" .-> CP2Fork["Forked Checkpoint<br/>next=(draft)"]
    CP2Fork --> CP3Fork["step=2 (Forked)<br/>next=()<br/>article='Draft based on [Outline for Redis Caching]'"]
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [00-setup/02-setup-python.md](../00-setup/02-setup-python.md).

```python
from typing import TypedDict
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph


class ArticleState(TypedDict):
    topic: str
    outline: str
    article: str


def plan_node(state: ArticleState) -> dict:
    return {"outline": f"Outline for {state['topic']}"}


def draft_node(state: ArticleState) -> dict:
    return {"article": f"Draft based on [{state['outline']}]"}


def main() -> None:
    builder = StateGraph(ArticleState)
    builder.add_node("plan", plan_node)
    builder.add_node("draft", draft_node)
    builder.add_edge(START, "plan")
    builder.add_edge("plan", "draft")
    builder.add_edge("draft", END)

    graph = builder.compile(checkpointer=InMemorySaver())
    base_config = {"configurable": {"thread_id": "tt-1"}}

    initial = graph.invoke({"topic": "Caching", "outline": "", "article": ""}, base_config)
    print("Initial result:", initial["article"])

    history = list(graph.get_state_history(base_config))
    print("\nState history (newest -> oldest):")
    for snap in history:
        step = snap.metadata.get("step")
        cp_id = snap.config["configurable"]["checkpoint_id"]
        print(f"  step={step} next={snap.next} cp={cp_id[:8]}... values={snap.values}")

    # Pick the checkpoint right before 'draft' ran (next == ('draft',))
    before_draft = next(s for s in history if s.next == ("draft",))
    past_config = before_draft.config

    # 1. Replay from past checkpoint (re-executes 'draft' with original outline)
    replayed = graph.invoke(None, past_config)
    print("\nReplayed:", replayed["article"])

    # 2. Fork from past checkpoint by updating state
    fork_config = graph.update_state(
        past_config,
        {"outline": "Outline for Redis Caching"},
    )
    forked = graph.invoke(None, fork_config)
    print("Forked:", forked["article"])

    latest = graph.get_state(base_config)
    print("Latest thread state:", latest.values["article"])


if __name__ == "__main__":
    main()
```

**Observed Output (Python, scratch-verified):**
```text
Initial result: Draft based on [Outline for Caching]

State history (newest -> oldest):
  step=2 next=() cp=1f1f7aa5... values={'topic': 'Caching', 'outline': 'Outline for Caching', 'article': 'Draft based on [Outline for Caching]'}
  step=1 next=('draft',) cp=1f1f7aa5... values={'topic': 'Caching', 'outline': 'Outline for Caching', 'article': ''}
  step=0 next=('plan',) cp=1f1f7aa5... values={'topic': 'Caching', 'outline': '', 'article': ''}
  step=-1 next=('__start__',) cp=1f1f7aa5... values={}

Replayed: Draft based on [Outline for Caching]
Forked: Draft based on [Outline for Redis Caching]
Latest thread state: Draft based on [Outline for Redis Caching]
```

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [00-setup/03-setup-typescript.md](../00-setup/03-setup-typescript.md).

```typescript
import { Annotation, END, MemorySaver, START, StateGraph } from "@langchain/langgraph";

const ArticleState = Annotation.Root({
  topic: Annotation<string>(),
  outline: Annotation<string>(),
  article: Annotation<string>(),
});

function planNode(state: typeof ArticleState.State) {
  return { outline: `Outline for ${state.topic}` };
}

function draftNode(state: typeof ArticleState.State) {
  return { article: `Draft based on [${state.outline}]` };
}

async function main() {
  const graph = new StateGraph(ArticleState)
    .addNode("plan", planNode)
    .addNode("draft", draftNode)
    .addEdge(START, "plan")
    .addEdge("plan", "draft")
    .addEdge("draft", END)
    .compile({ checkpointer: new MemorySaver() });

  const baseConfig = { configurable: { thread_id: "tt-1" } };

  const initial = await graph.invoke(
    { topic: "Caching", outline: "", article: "" },
    baseConfig,
  );
  console.log("Initial result:", initial.article);

  const history = [];
  for await (const snap of graph.getStateHistory(baseConfig)) {
    history.push(snap);
  }

  console.log("\nState history (newest -> oldest):");
  for (const snap of history) {
    const step = snap.metadata?.step;
    const cpId = String(snap.config.configurable?.checkpoint_id ?? "");
    console.log(
      `  step=${step} next=${JSON.stringify(snap.next)} cp=${cpId.slice(0, 8)}... values=${JSON.stringify(snap.values)}`,
    );
  }

  const beforeDraft = history.find(
    (s) => s.next.length === 1 && s.next[0] === "draft",
  )!;
  const pastConfig = beforeDraft.config;

  // 1. Replay from past checkpoint
  const replayed = await graph.invoke(null, pastConfig);
  console.log("\nReplayed:", replayed.article);

  // 2. Fork from past checkpoint by updating state
  const forkConfig = await graph.updateState(pastConfig, {
    outline: "Outline for Redis Caching",
  });
  const forked = await graph.invoke(null, forkConfig);
  console.log("Forked:", forked.article);

  const latest = await graph.getState(baseConfig);
  console.log("Latest thread state:", latest.values.article);
}

main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
Initial result: Draft based on [Outline for Caching]

State history (newest -> oldest):
  step=2 next=[] cp=1f1f7aa5... values={"topic":"Caching","outline":"Outline for Caching","article":"Draft based on [Outline for Caching]"}
  step=1 next=["draft"] cp=1f1f7aa5... values={"topic":"Caching","outline":"Outline for Caching","article":""}
  step=0 next=["plan"] cp=1f1f7aa5... values={"topic":"Caching","outline":"","article":""}
  step=-1 next=["__start__"] cp=1f1f7aa5... values={}

Replayed: Draft based on [Outline for Caching]
Forked: Draft based on [Outline for Redis Caching]
Latest thread state: Draft based on [Outline for Redis Caching]
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **History Iteration** | `list(graph.get_state_history(config))` (sync generator) / `aget_state_history` | `for await (const s of graph.getStateHistory(config))` (async generator) | Both yield newest-to-oldest `StateSnapshot`s. |
| **Replay Input** | `graph.invoke(None, past_config)` | `await graph.invoke(null, pastConfig)` | Passing `{}` instead of `None`/`null` starts a *new* input rather than resuming/replaying. |
| **Forking API** | `graph.update_state(past_config, values, as_node=...)` | `await graph.updateState(pastConfig, values, asNode)` | Returns a **new** `config` pointing to the forked `checkpoint_id`. |
| **`next` Type** | `tuple[str, ...]` e.g. `("draft",)` | `string[]` e.g. `["draft"]` | Empty tuple/array means the graph reached `END`. |
| **Feature Parity** | Full | Full | Identical checkpoint DAG semantics and `parent_config` lineage. |

---

## 6. Interfaces, Swappability & Caching
- **Checkpointer Backend:** Time travel works identically across `InMemorySaver`, `SqliteSaver`, and `PostgresSaver` (unverified here—requires external Postgres service) because `get_state_history` / `update_state` operate on the `BaseCheckpointSaver` interface.
- **Immutability & Replay:** Because checkpoints are immutable, replaying from `checkpoint_id` never overwrites the original checkpoint—it appends new checkpoints with `parent_config` pointing back to the fork point. Always set `LANGGRAPH_STRICT_MSGPACK=true` in production.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Passing `{}` instead of `None` / `null` on replay | Both | Graph restarts from `START` instead of replaying `next` nodes. | Always pass `None` (Python) or `null` (TS) as input when replaying/resuming from a `checkpoint_id`. |
| Ignoring the return value of `update_state` / `updateState` | Both | Calling `invoke(None, past_config)` ignores your state edit and replays the old state. | Capture `fork_config = graph.update_state(...)` and pass `fork_config` to `invoke`. |
| Non-idempotent side effects during replay | Both | Replaying a node that sends an email or charges a card executes the side effect again. | Wrap side effects in `@task` / `task` or use idempotency keys; remember `Command(resume=...)` also re-executes the interrupted node from its start. |
| Unbounded checkpoint retention in Postgres/SQLite | Both | Storage grows indefinitely on high-traffic threads. | Schedule periodic checkpoint pruning/TTL retention for completed threads. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Debugging agent failures in staging/production, building "edit & retry from step N" UIs, or running counterfactual evaluations from an intermediate state.
- **Avoid / Simplify When:** Stateless single-turn requests where re-running from scratch costs milliseconds and has no intermediate state worth inspecting.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] In what order does `get_state_history` return checkpoints?</summary>

- **Concise Answer:** Newest-first (reverse chronological order by step), starting with the latest checkpoint (`next=()` if completed) down to `step=-1` (`__start__`).
- **Go Deeper:** Each `StateSnapshot` includes `values`, `next`, `config` (with `checkpoint_id`), `metadata` (`step`, `source`, `writes`), and `parent_config`.
- **Common Trap:** Assuming index `0` is the initial state—index `0` is the *most recent* state.
</details>

<details>
<summary>2. [Intermediate] Does `update_state(past_config, ...)` overwrite the historical checkpoint?</summary>

- **Concise Answer:** No. Checkpoints are immutable. `update_state` creates a **new** checkpoint whose `parent_config` points to `past_config`, forming a fork in the thread's checkpoint tree.
- **Go Deeper:** Subsequent `get_state(base_config)` (without `checkpoint_id`) resolves to the newest checkpoint on that thread, which is now the forked branch.
- **Common Trap:** Calling `invoke(None, past_config)` after `update_state`—that replays the *old* `past_config` rather than the newly returned `fork_config`.
</details>

<details>
<summary>3. [Advanced] How does `as_node` / `asNode` in `update_state` affect which node runs next?</summary>

- **Concise Answer:** `as_node` tells LangGraph to treat the state update as if it were written by that specific node, so routing/edges evaluate *after* that node when you resume.
- **Go Deeper:** Without `as_node`, LangGraph infers the effective node from the checkpoint's history or defaults appropriately; setting `as_node="plan"` explicitly routes execution along `plan`'s outgoing edges (including conditional edges).
- **Common Trap:** Updating state at a conditional branch without `as_node` and being surprised when the graph routes to a different node than expected.
</details>

---

## 10. Further Reading
- [LangGraph Python: Time Travel](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/time-travel/)
- [LangGraph JS/TS: Time Travel](https://langchain-ai.github.io/langgraphjs/how-tos/time-travel/)
- [LangChain / LangGraph Official Docs](https://docs.langchain.com/)

---

**Navigation:** [Prev: Summarising & Trimming State](./06-summarising-and-trimming-state.md) | [Module Index](./README.md) | [Next: State Migrations](./08-state-migrations.md)
