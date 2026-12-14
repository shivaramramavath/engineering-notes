# Versions & Migration Guide (Dual-Language Framework Note)

> Migrating from deprecated `langgraph.prebuilt.create_react_agent` / `createReactAgent` to `langchain.agents.create_agent` / `createAgent` (or custom `StateGraph`) in LangGraph v1.x.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph (`langgraph 1.3.3` / `@langchain/langgraph 1.8.0`) |
| **Level** | Beginner |
| **Prerequisites** | [00-langgraph-ecosystem-and-when-to-use-it.md](./00-langgraph-ecosystem-and-when-to-use-it.md) |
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
- **What Changed in v1.x:** `langgraph.prebuilt.create_react_agent` (Python) and `@langchain/langgraph/prebuilt` `createReactAgent` (TypeScript) are **deprecated**. In LangGraph v1.x, prebuilt tool-calling agents moved into LangChain (`langchain.agents.create_agent` / `createAgent`) with a composable `middleware` system, while `langgraph` focuses on the core graph & durable execution runtime (`StateGraph`, `Command`, `Send`, `interrupt`, `@entrypoint`/`@task`).
- **Why It Matters:** `create_react_agent` / `createReactAgent` overloaded parameters like `prompt`, `state_modifier`, `pre_model_hook`, and `post_model_hook`. `create_agent` / `createAgent` unifies these into `system_prompt` / `systemPrompt` and `middleware`, while custom `StateGraph` gives full control over topology.
- **Setup Reference:** Package installation and workspace config live once in [02-setup-python.md](./02-setup-python.md) and [03-setup-typescript.md](./03-setup-typescript.md). For full `create_agent` middleware patterns, see [`../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md`](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md).

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Old["Deprecated:<br/>langgraph.prebuilt.create_react_agent<br/>@langchain/langgraph/prebuilt createReactAgent"] --> Choice{"Need custom graph edges,<br/>Send, or multi-actor state?"}
    Choice -- "No (standard tool loop)" --> NewCA["Current:<br/>langchain.agents.create_agent / createAgent<br/>(system_prompt + middleware)"]
    Choice -- "Yes (custom workflow)" --> NewSG["Current:<br/>langgraph.graph.StateGraph<br/>(explicit nodes, edges, Command)"]
```

---

## 3. Python Implementation
> **Setup:** Uses the workspace in [02-setup-python.md](./02-setup-python.md) and `ChatProvider` from [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).

```python
# BEFORE (Deprecated — do NOT use in new code)
# from langgraph.prebuilt import create_react_agent
# agent = create_react_agent(model=chat_model, tools=[lookup_order], prompt="Be concise.")

# AFTER Option A: Standard tool-calling agent with middleware
# (Requires `langchain` package; see langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)
from langchain.agents import create_agent

agent = create_agent(
    model=provider.get_chat_model(),
    tools=[lookup_order],
    system_prompt="Be concise.",
    middleware=[],  # e.g., SummarizationMiddleware, HumanInTheLoopMiddleware
)

# AFTER Option B: Custom StateGraph when you own the topology
from typing import Annotated, TypedDict
import operator
from langchain_core.messages import BaseMessage
from langgraph.graph import END, START, StateGraph


class AgentState(TypedDict):
    messages: Annotated[list[BaseMessage], operator.add]


def call_model(state: AgentState) -> dict[str, list[BaseMessage]]:
    return {"messages": [provider.get_chat_model().invoke(state["messages"])]}


graph = (
    StateGraph(AgentState)
    .add_node("model", call_model)
    .add_edge(START, "model")
    .add_edge("model", END)
    .compile()
)
```

**Observed Output (Python, scratch-verified for `StateGraph` path):**
```text
human: Ready to deploy?
ai: [fake] Approved: proceed with deployment.
```
*(The `create_agent` snippet is a structural migration reference; see `langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md` for its verified output.)*

---

## 4. TypeScript Implementation
> **Setup:** Uses the workspace in [03-setup-typescript.md](./03-setup-typescript.md) and `ChatProvider` from [04-provider-interface-and-fake-model.md](./04-provider-interface-and-fake-model.md).

```typescript
// BEFORE (Deprecated — do NOT use in new code)
// import { createReactAgent } from "@langchain/langgraph/prebuilt";
// const agent = createReactAgent({ llm: chatModel, tools: [lookupOrder], prompt: "Be concise." });

// AFTER Option A: Standard tool-calling agent with middleware
// (Requires `langchain` package; see langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)
import { createAgent } from "langchain";

const agent = createAgent({
  model: provider.getChatModel(),
  tools: [lookupOrder],
  systemPrompt: "Be concise.",
  middleware: [],
});

// AFTER Option B: Custom StateGraph when you own the topology
import { BaseMessage } from "@langchain/core/messages";
import { Annotation, END, START, StateGraph } from "@langchain/langgraph";

const AgentState = Annotation.Root({
  messages: Annotation<BaseMessage[]>({
    reducer: (curr, next) => curr.concat(next),
    default: () => [],
  }),
});

const graph = new StateGraph(AgentState)
  .addNode("model", async (state) => ({
    messages: [await provider.getChatModel().invoke(state.messages)],
  }))
  .addEdge(START, "model")
  .addEdge("model", END)
  .compile();
```

**Observed Output (TypeScript, scratch-verified for `StateGraph` path):**
```text
human: Ready to deploy?
ai: [fake] Approved: proceed with deployment.
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **Deprecated API** | `langgraph.prebuilt.create_react_agent` | `@langchain/langgraph/prebuilt` `createReactAgent` | Both emit deprecation warnings / are legacy in v1.x |
| **Current Agent API** | `langchain.agents.create_agent` | `createAgent` from `"langchain"` | Both accept `system_prompt`/`systemPrompt` and `middleware` |
| **Prompt Parameter** | `prompt=` -> `system_prompt=` | `prompt:` -> `systemPrompt:` | Renaming required during migration |
| **Feature Parity** | Full | Full | Both compile to LangGraph `CompiledStateGraph` |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Both `create_agent` / `createAgent` and custom `StateGraph` nodes accept any `BaseChatModel` returned by `ChatProvider`, so migrating from `create_react_agent` does not require changing your provider adapter or fake model tests.
- **Caching & Queues:** Attach `CachePolicy` to `StateGraph` nodes for expensive deterministic steps, and offload trace/eval exports to Redis-backed queues.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Keeping `create_react_agent` in new code | Both | Deprecation warnings; missing `middleware` API | Migrate to `create_agent` / `createAgent` or custom `StateGraph` |
| Passing `state_modifier` to `create_agent` | Python | `TypeError` (unexpected keyword argument) | Use `system_prompt=` or a `middleware` hook |
| Mixing v0 `messagesStateReducer` patterns blindly | TypeScript | Redundant boilerplate | Use `Annotation.Root` or `MessagesAnnotation` in LangGraph v1.x |
| Assuming `create_agent` replaces all `StateGraph` | Both | Fighting `middleware` for multi-agent or `Send` fan-out | Use `StateGraph` whenever you need custom edges, `Send`, or `Command` |

---

## 8. When to Use (and When NOT to Use)
- **Use `create_agent` / `createAgent` When:** You are migrating a standard ReAct tool-calling agent and want built-in `middleware` (HITL, summarization, PII redaction).
- **Use Custom `StateGraph` When:** You need explicit node/edge topology, parallel `Send` fan-out, multi-agent handoffs, or non-ReAct state machines.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why was `create_react_agent` / `createReactAgent` deprecated in LangGraph v1.x?</summary>

- **Concise Answer:** It was moved from `langgraph.prebuilt` to `langchain.agents.create_agent` / `createAgent` to separate the high-level agent abstraction (with `middleware`) from LangGraph's low-level graph runtime.
- **Go Deeper:** `create_agent` still runs on LangGraph under the hood, so it supports LangGraph checkpointers, streaming, and interrupts.
- **Common Trap:** Thinking `create_agent` is a completely separate runtime from LangGraph—it is a LangGraph-backed constructor.
</details>

<details>
<summary>2. [Intermediate] How do `pre_model_hook` and `state_modifier` map in the new `create_agent` API?</summary>

- **Concise Answer:** Static instructions map to `system_prompt` / `systemPrompt`, while dynamic pre-model/post-model transformations map to `middleware` hooks.
- **Go Deeper:** Middleware composes cleanly across multiple concerns (e.g., context trimming + guardrail checks) without stuffing everything into one hook function.
- **Common Trap:** Trying to pass legacy `state_modifier` or `prompt` kwargs directly to `create_agent`.
</details>

<details>
<summary>3. [Advanced] When migrating a complex `create_react_agent`, how do you decide between `create_agent` and a custom `StateGraph`?</summary>

- **Concise Answer:** If the agent's control flow is still a single model-tool loop, migrate to `create_agent` + `middleware`. If you previously hacked `pre_model_hook` or custom tools to route between distinct personas or parallel branches, rewrite it as an explicit `StateGraph` using `Command` and `Send`.
- **Go Deeper:** Explicit `StateGraph` topologies are easier to visualize (`draw_mermaid()`), unit-test node-by-node, and bound with per-branch recursion/retry counters.
- **Common Trap:** Overloading `middleware` to simulate a multi-agent state machine.
</details>

---

## 10. Further Reading
- [LangChain `create_agent` Current Constructor Note](../../langchain/03-agents-and-tools/01-agents-with-the-current-constructor.md)
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)

---

**Navigation:** [Prev: 00 Ecosystem & When to Use](./00-langgraph-ecosystem-and-when-to-use-it.md) | [Module Index](./README.md) | [Next: 02 Python Setup](./02-setup-python.md)
