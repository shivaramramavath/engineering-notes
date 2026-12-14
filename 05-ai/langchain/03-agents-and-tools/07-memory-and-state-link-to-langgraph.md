# Memory & State (Link to LangGraph) (Dual-Language Framework Note)

> Separate short-term thread checkpointers (`InMemorySaver` / `MemorySaver`), custom `AgentState` / `stateSchema`, and long-term cross-thread stores (`InMemoryStore`)—and know when to step up to LangGraph.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangChain (`langchain`) + LangGraph (`langgraph` / `@langchain/langgraph`) |
| **Level** | Intermediate |
| **Prerequisites** | [Python Setup](../00-setup/02-setup-python.md), [TypeScript Setup](../00-setup/03-setup-typescript.md), [Provider Interface & Fake Models](../00-setup/04-provider-interface-and-fake-model.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `LC-scratch` with fake models) |
| **Python Baseline** | `langchain >= 1.6.0`, `langgraph >= 1.3.3`, Python 3.12+ |
| **TypeScript Baseline** | `langchain >= 1.6.11`, `@langchain/langgraph >= 1.8.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** `create_agent` / `createAgent` compiles down to a LangGraph `StateGraph` under the hood, giving every agent three distinct state/memory layers:
  1. **Short-Term Checkpointer (`checkpointer`):** Persists conversation `messages` and graph state per `configurable.thread_id`. Use `InMemorySaver` (Python) / `MemorySaver` (TS) in tests and Postgres/Redis checkpointers in production.
  2. **Custom `AgentState` / `stateSchema`:** Extends the built-in `messages` state with typed domain fields (e.g., `customer_tier`, `approved_actions`) that tools, middleware, and nodes can read and update during a run.
  3. **Long-Term Store (`store: BaseStore`):** Namespaced key-value (and optional semantic vector) storage (`InMemoryStore` in dev, Postgres store in prod) shared **across** `thread_id`s—ideal for user preferences, profiles, and learned facts.
- **Why It Exists:** Legacy `ConversationBufferMemory` only tracked a flat message list in RAM and broke on multi-worker deployments, branching, and human-in-the-loop interrupts.
- **Link to LangGraph:** When you need explicit multi-node routing, parallel fan-out, subgraphs, or custom reducers beyond the standard ReAct loop, move directly to [`05-ai/langgraph/`](../../langgraph/README.md).
- **Setup Reference:** Provider interfaces and fake models live once in [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

---

## 2. Architecture & Flow

```mermaid
flowchart TD
    Req["invoke(input, config={configurable:{thread_id}})"] --> Agent["create_agent / createAgent (Compiled StateGraph)"]
    Agent <-->|"Per-thread messages + custom state"| CP["Checkpointer (InMemorySaver / PostgresSaver)"]
    Agent <-->|"Cross-thread user/org namespaces"| Store["BaseStore (InMemoryStore / PostgresStore)"]
    Agent -->|"Typed fields (e.g. customer_tier)"| State["Custom AgentState / stateSchema"]
```

---

## 3. Python Implementation
> **Setup:** Uses the shared fake-model pattern from [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```python
from langchain.agents import AgentState, create_agent
from langchain_core.language_models.fake_chat_models import GenericFakeChatModel
from langchain_core.messages import AIMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore


class FakeToolChatModel(GenericFakeChatModel):
    def bind_tools(self, tools, **kwargs):
        return self


class SupportState(AgentState):
    customer_tier: str


checkpointer = InMemorySaver()
store = InMemoryStore()
store.put(("user_42", "prefs"), "currency", {"value": "USD"})

model = FakeToolChatModel(
    messages=iter([
        AIMessage(content="Noted, your tier is enterprise."),
        AIMessage(content="Yes, you are enterprise and prefer USD."),
    ])
)
agent = create_agent(
    model,
    tools=[],
    state_schema=SupportState,
    checkpointer=checkpointer,
    store=store,
)

cfg = {"configurable": {"thread_id": "thread-1"}}
r1 = agent.invoke(
    {"messages": [("user", "Hi")], "customer_tier": "enterprise"},
    config=cfg,
)
r2 = agent.invoke({"messages": [("user", "What is my tier?")]}, config=cfg)

pref = store.get(("user_42", "prefs"), "currency")
print("Turn 1 tier:", r1["customer_tier"], "| Turn 2 msgs:", len(r2["messages"]))
print("Long-term store pref:", pref.value if pref else None)
```

**Observed Output (Python, scratch-verified):**
```text
Turn 1 tier: enterprise | Turn 2 msgs: 4
Long-term store pref: {'value': 'USD'}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `FakeToolCallingModel` from `langchain` following [`00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md).

```typescript
import { createAgent, FakeToolCallingModel } from "langchain";
import { InMemoryStore, MemorySaver } from "@langchain/langgraph";
import { z } from "zod";

const checkpointer = new MemorySaver();
const store = new InMemoryStore();
await store.put(["user_42", "prefs"], "currency", { value: "USD" });

const stateSchema = z.object({
  customerTier: z.string().default("standard"),
});

const model = new FakeToolCallingModel({ toolCalls: [[], []] });
const agent = createAgent({
  model,
  tools: [],
  stateSchema,
  checkpointer,
  store,
});

const cfg = { configurable: { thread_id: "thread-1" } };
const r1 = await agent.invoke(
  { messages: [{ role: "user", content: "Hi" }], customerTier: "enterprise" },
  cfg
);
const r2 = await agent.invoke(
  { messages: [{ role: "user", content: "What is my tier?" }] },
  cfg
);

const pref = await store.get(["user_42", "prefs"], "currency");
console.log("Turn 1 tier:", r1.customerTier, "| Turn 2 msgs:", r2.messages.length);
console.log("Long-term store pref:", pref?.value ?? null);
```

**Observed Output (TypeScript, scratch-verified):**
```text
Turn 1 tier: enterprise | Turn 2 msgs: 4
Long-term store pref: { value: 'USD' }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **In-Memory Checkpointer** | `InMemorySaver` (alias `MemorySaver`) | `MemorySaver` | Dev/test only; data vanishes on process restart |
| **Custom State Definition** | `class SupportState(AgentState): ...` (`TypedDict`) | `stateSchema: z.object({ ... })` (Zod) | Python uses `state_schema=`; TS uses `stateSchema` |
| **Long-Term Store** | `InMemoryStore` (`store.put((ns,), key, val)`) | `InMemoryStore` (`await store.put([ns], key, val)`) | TS store methods are `async` and take string arrays for namespaces |
| **Feature Parity** | Full | Full | Both compile to LangGraph `StateGraph` with identical `thread_id` semantics |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Boundary:** Both `BaseCheckpointSaver` and `BaseStore` are abstract interfaces in LangGraph (`Protocol`/ABC in Python, abstract class in TypeScript). Inject `InMemorySaver`/`InMemoryStore` in unit tests and Postgres-backed implementations in production.
- **Caching & Queues:** Use Redis as a fast read-through cache for hot user profile/preference lookups from `BaseStore`, and offload slow memory consolidation (summarizing past threads into long-term store facts) to a Redis-backed background queue.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Omitting `configurable.thread_id` when checkpointer is set | Both | Runtime error or state fails to persist across turns | Always pass `{"configurable": {"thread_id": ...}}` on every `invoke` / `stream` |
| Using `InMemorySaver` in multi-worker production | Both | Alternating requests lose conversation history | Use a shared DB checkpointer (`PostgresSaver`) in production |
| Storing cross-thread user preferences in `AgentState` | Both | New chat threads start with blank preferences | Put per-turn state in `AgentState` and cross-thread profile data in `BaseStore` |
| Letting `messages` grow unbounded in checkpointer | Both | Context window overflow and rising token latency | Pair checkpointer with `SummarizationMiddleware` / message trimming |

---

## 8. When to Use (and When NOT to Use)
- **Use Checkpointer + `AgentState` When:** You have multi-turn conversations, human-in-the-loop approvals, or per-session metadata on a single `thread_id`.
- **Use `BaseStore` When:** Facts must survive across separate conversations for the same `user_id` or `tenant_id`.
- **Step Up to LangGraph Directly When:** You need custom branching edges, parallel subgraphs, or non-ReAct state machines (see [`05-ai/langgraph/README.md`](../../langgraph/README.md)).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between a LangGraph Checkpointer and a `BaseStore`?</summary>

- **Concise Answer:** A checkpointer stores thread-scoped execution state (`messages` + custom `AgentState`) keyed by `thread_id`, while a `BaseStore` stores cross-thread long-term memory keyed by `(namespace, key)`.
- **Go Deeper:** Checkpointers also power time-travel debugging and `interrupt`/`Command(resume=...)` pauses; `BaseStore` supports cross-session user preferences and semantic search over memories.
- **Common Trap:** Trying to query across all `thread_id`s in a checkpointer to recall user preferences instead of using `BaseStore`.
</details>

<details>
<summary>2. [Intermediate] Why did LangChain v1 replace `ConversationBufferMemory` with LangGraph checkpointers?</summary>

- **Concise Answer:** `ConversationBufferMemory` was in-process, lacked thread isolation, couldn't checkpoint intermediate tool-calling steps, and didn't support resumable interrupts.
- **Go Deeper:** Checkpointers persist atomic superstep snapshots so an agent can pause before a sensitive tool call, survive a server restart, and resume from the exact node where it paused.
- **Common Trap:** Importing `ConversationBufferMemory` from `langchain-classic` for new v1.x projects.
</details>

<details>
<summary>3. [Advanced] How do you prevent checkpointer state from causing context-length overflow on long threads?</summary>

- **Concise Answer:** Keep full history in the checkpointer for auditability, but trim or summarize messages before each model call via middleware (`SummarizationMiddleware` or `before_model`).
- **Go Deeper:** Separating *persisted state* from *model-visible window* ensures you don't lose audit logs while keeping prompt tokens bounded.
- **Common Trap:** Deleting messages directly from the database without updating checkpoint state, or sending all 200+ turns to the model on every step.
</details>

---

## 10. Further Reading
- [LangGraph Track Overview](../../langgraph/README.md)
- [Official Python LangChain Docs](https://python.langchain.com/docs/introduction/)
- [Official TypeScript LangChain Docs](https://js.langchain.com/docs/introduction/)

---

**Navigation:** [Prev: Safe Code Execution](./06-safe-code-execution.md) | [Module Index](./README.md) | [Next: Loop Limits & Agent Errors](./08-loop-limits-and-agent-errors.md)
