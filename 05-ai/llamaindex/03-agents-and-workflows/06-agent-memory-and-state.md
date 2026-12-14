# Agent Memory & Workflow State Checkpointing (Dual-Language Framework Note)

> Persist and restore workflow state across turns and server restarts using `ctx.store` + `JsonSerializer` (`ctx.to_dict` / `Context.from_dict`) in Python `llama-index-workflows`, and `createStatefulMiddleware` + a swappable `CheckpointStore` in TypeScript `@llamaindex/workflow`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LlamaIndex |
| **Level** | Intermediate |
| **Prerequisites** | [00-setup/03-setup-python.md](../00-setup/03-setup-python.md), [00-setup/04-setup-typescript.md](../00-setup/04-setup-typescript.md), [00-setup/05-provider-interface-and-fake-llm-and-embedder.md](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (verified offline in `E:\Learning\LI-scratch\`) |
| **Python Baseline** | `llama-index-workflows >= 2.26.1`, `llama-index-core >= 0.14.26`, Python 3.12+ |
| **TypeScript Baseline** | `@llamaindex/workflow >= 1.1.24`, Node 22+ / 24 LTS, TypeScript 5.x+ |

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
- **What It Is:**
  - **In-run state (`ctx.store`):** A per-run key-value store attached to `Context` that steps read and mutate (`await ctx.store.get(...)`, `await ctx.store.set(...)`).
  - **Cross-turn checkpointing (`JsonSerializer`):** Serializing the entire `Context` (state store, pending events, sequence counters) to JSON via `ctx.to_dict(serializer=JsonSerializer())` and rehydrating it on a later request via `Context.from_dict(wf, data, serializer=JsonSerializer())`.
- **Why It Exists:** HTTP APIs are stateless. Without serializable checkpoints, a multi-turn agent or paused workflow loses its conversation history, scratchpad, and counters whenever a request finishes or a worker restarts.
- **Setup Reference:** Provider interfaces, `MockLLM` / fake embedders, and `.env` (`MODEL_NAME`) setup live once in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

---

## 2. Architecture & Flow

```mermaid
sequenceDiagram
    participant Client as Client (Turn 1 -> Turn 2)
    participant API as Stateless API Worker
    participant WF as Workflow + Context
    participant Store as CheckpointStore (Redis / DB)
    Client->>API: Turn 1 ("hello")
    API->>WF: New Context(wf) -> wf.run()
    WF->>WF: ctx.store.set("history", [...])
    API->>WF: ctx.to_dict(serializer=JsonSerializer())
    API->>Store: SET session:42 <json>
    API-->>Client: Turn 1 reply
    Client->>API: Turn 2 ("follow-up")
    API->>Store: GET session:42
    Store-->>API: <json>
    API->>WF: Context.from_dict(wf, json, serializer=JsonSerializer())
    API->>WF: wf.run(ctx=restored_ctx)
    WF-->>Client: Turn 2 reply (with Turn 1 history)
```

---

## 3. Python Implementation
> **Setup:** Uses `llama-index-workflows` (`Context`, `JsonSerializer`); shared model/env setup lives in [`00-setup/05-provider-interface-and-fake-llm-and-embedder.md`](../00-setup/05-provider-interface-and-fake-llm-and-embedder.md).

```python
import asyncio
import json
from workflows import Context, Workflow, step
from workflows.events import JsonSerializer, StartEvent, StopEvent


class StatefulChatWorkflow(Workflow):
    @step
    async def handle_turn(self, ctx: Context, ev: StartEvent) -> StopEvent:
        history = await ctx.store.get("history", default=[])
        history.append({"role": "user", "content": ev.message})
        reply = f"Ack #{len(history)}: {ev.message}"
        history.append({"role": "assistant", "content": reply})
        await ctx.store.set("history", history)
        return StopEvent(result={"reply": reply, "turns": len(history) // 2})


async def main() -> None:
    wf = StatefulChatWorkflow(timeout=10)
    ctx1 = Context(wf)
    r1 = await wf.run(message="hello", ctx=ctx1)
    print("[06-py] Turn 1:", r1)

    # Checkpoint Context to JSON-serializable dict (persist to Redis/Postgres)
    saved_dict = ctx1.to_dict(serializer=JsonSerializer())
    saved_json = json.dumps(saved_dict)
    print("[06-py] Checkpoint keys:", sorted(saved_dict.keys()))

    # Restore in a fresh Context on a later request / different worker
    restored_ctx = Context.from_dict(wf, json.loads(saved_json), serializer=JsonSerializer())
    r2 = await wf.run(message="follow-up", ctx=restored_ctx)
    print("[06-py] Turn 2:", r2)


asyncio.run(main())
```

**Observed Output (Python, scratch-verified):**
```text
[06-py] Turn 1: {'reply': 'Ack #1: hello', 'turns': 1}
[06-py] Checkpoint keys: ['collection_release_states', 'deliveries', 'elapsed_alive', 'invocation_seq', 'is_running', 'journal_seq', 'last_alive_stamp', 'state', 'stream_seq', 'streams', 'version', 'work_item_seq', 'workers']
[06-py] Turn 2: {'reply': 'Ack #3: follow-up', 'turns': 2}
```

---

## 4. TypeScript Implementation
> **Setup:** Uses `@llamaindex/workflow` (`createStatefulMiddleware`, `createWorkflow`, `workflowEvent`); shared setup lives in [`00-setup/04-setup-typescript.md`](../00-setup/04-setup-typescript.md).

`@llamaindex/workflow` does not have a built-in `Context.to_dict(JsonSerializer())` method. Instead, combine `createStatefulMiddleware` with a `CheckpointStore` `interface` (backed by Redis or Postgres in production) to load and save JSON state around each run.

```typescript
import {
  createStatefulMiddleware,
  createWorkflow,
  workflowEvent,
} from "@llamaindex/workflow";

interface CheckpointStore {
  get(sessionId: string): Promise<string | null>;
  set(sessionId: string, stateJson: string): Promise<void>;
}

class InMemoryCheckpointStore implements CheckpointStore {
  private map = new Map<string, string>();
  async get(sessionId: string) {
    return this.map.get(sessionId) ?? null;
  }
  async set(sessionId: string, stateJson: string) {
    this.map.set(sessionId, stateJson);
  }
}

type ChatState = { history: Array<{ role: "user" | "assistant"; content: string }> };
const chatStart = workflowEvent<{ message: string }>();
const chatStop = workflowEvent<{ reply: string; turns: number }>();

async function main() {
  const store = new InMemoryCheckpointStore();
  const sessionId = "sess-42";

  const runTurn = async (message: string) => {
    const saved = await store.get(sessionId);
    const initialState: ChatState = saved ? JSON.parse(saved) : { history: [] };

    const { withState, getContext } = createStatefulMiddleware(() => initialState);
    const wf = withState(createWorkflow());

    wf.handle([chatStart], (_ctx, ev) => {
      const { state, sendEvent } = getContext();
      state.history.push({ role: "user", content: ev.data.message });
      const reply = `Ack #${state.history.length}: ${ev.data.message}`;
      state.history.push({ role: "assistant", content: reply });
      sendEvent(chatStop.with({ reply, turns: state.history.length / 2 }));
    });

    const ctx = wf.createContext();
    const stream = ctx.stream.until(chatStop);
    ctx.sendEvent(chatStart.with({ message }));

    let out: { reply: string; turns: number } | undefined;
    for await (const ev of stream) {
      if (chatStop.include(ev)) out = ev.data;
    }

    await store.set(sessionId, JSON.stringify(initialState));
    return out;
  };

  console.log("[06-ts] Turn 1:", await runTurn("hello"));
  console.log("[06-ts] Turn 2:", await runTurn("follow-up"));
}

await main();
```

**Observed Output (TypeScript, scratch-verified):**
```text
[06-ts] Turn 1: { reply: 'Ack #1: hello', turns: 1 }
[06-ts] Turn 2: { reply: 'Ack #3: follow-up', turns: 2 }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python (`llama-index-workflows`) | TypeScript (`@llamaindex/workflow`) | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **State Store API** | `await ctx.store.get(...)` / `await ctx.store.set(...)` | `createStatefulMiddleware(() => initialState)` + `getContext().state` | Python `ctx.store` is async; TS `state` is a plain synchronous object. |
| **Built-in Serialization** | `ctx.to_dict(serializer=JsonSerializer())` + `Context.from_dict(...)` | Manual `JSON.stringify(state)` / `JSON.parse()` | Python serializes full workflow runtime metadata (`deliveries`, `streams`, `state`); TS serializes only your `State` object. |
| **Atomic Edits** | `async with ctx.store.edit_state() as state:` | Single-threaded JS event loop per request | Use Python `edit_state()` when concurrent steps mutate the same list/dict. |
| **Feature Parity** | Full (runtime-level checkpointing) | Partial (state-only checkpointing) | For mid-flight event-queue checkpointing across workers, Python is stronger. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable Checkpoint Store (`Protocol` / `interface`):** Define a `CheckpointStore` (`get(session_id) -> str | None`, `set(session_id, payload, ttl_seconds)`) so local tests use `InMemoryCheckpointStore` while production uses Redis (`SET key val EX 86400`) or PostgreSQL.
- **Redis Hot Memory + Async Summarization:** Store recent turns in Redis with a sliding TTL for low-latency reads, and enqueue older turns to a Redis-backed background worker to summarize/compact into long-term vector memory so context windows don't grow unbounded.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Storing non-JSON-serializable objects (DB connections, LLM clients) in `ctx.store` | Python | `JsonSerializer` fails on `ctx.to_dict()` | Keep clients/services on the `Workflow` instance or via dependency injection; store only plain data/Pydantic models in `ctx.store`. |
| Unbounded `history` growth in `ctx.store` | Both | Token limit exceeded + huge Redis payloads | Cap `history` to a sliding window (e.g., last `N` turns) or summarize older turns. |
| Concurrent read-modify-write on `ctx.store` | Python | Lost updates when two parallel steps append to the same key | Use `async with ctx.store.edit_state() as state:` for atomic updates. |
| Mutating shared `initialState` across requests | TypeScript | Cross-request state leakage | Pass a fresh `() => JSON.parse(saved)` factory to `createStatefulMiddleware` per request. |

---

## 8. When to Use (and When NOT to Use)
- **Use When:** Building multi-turn conversational agents, resumable HITL workflows, or multi-step pipelines where intermediate results must survive HTTP request boundaries or worker restarts.
- **Avoid / Simplify When:** Running a single-shot stateless RAG query (`query_engine.query(...)`)—no `Context` checkpointing is needed.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between storing data on <code>self</code> (the Workflow instance) vs <code>ctx.store</code>?</summary>

- **Concise Answer:** Attributes on `self` are shared across all concurrent runs of that `Workflow` instance and are not serialized by `JsonSerializer`. `ctx.store` is isolated per `Context` (per run/session) and is serialized by `ctx.to_dict()`.
- **Go Deeper:** Put stateless dependencies (LLM client, DB pool, retriever) on `self`, and put per-run mutable data (chat history, tool scratchpad, counters) in `ctx.store`.
- **Common Trap:** Storing `self.history = []` on the `Workflow` class and leaking user A's messages into user B's request.
</details>

<details>
<summary>2. [Intermediate] Why use <code>JsonSerializer</code> instead of Python <code>pickle</code> for workflow checkpoints?</summary>

- **Concise Answer:** `JsonSerializer` produces portable, human-inspectable JSON that is safe across Python minor versions and cannot execute arbitrary code on deserialization (unlike `pickle.loads`).
- **Go Deeper:** In production, Redis/Postgres checkpoints may be read by workers running newer code versions; JSON with explicit schema versioning (`"version"`) is much safer to migrate.
- **Common Trap:** Putting a `threading.Lock` or `httpx.AsyncClient` into `ctx.store`, which breaks JSON serialization.
</details>

<details>
<summary>3. [Advanced] How do you prevent race conditions when multiple concurrent HTTP requests hit the same <code>session_id</code>?</summary>

- **Concise Answer:** Acquire a short-lived distributed lock (e.g., Redis `SET lock:sess-42 <token> NX PX 10000`) or use optimistic concurrency (`version` check) before loading the checkpoint, running the turn, and writing the updated checkpoint back.
- **Go Deeper:** Without locking or optimistic versioning, two simultaneous messages from the same user will both read turn 3, and the second writer will silently overwrite the first writer's turn 4.
- **Common Trap:** Relying on `ctx.store.edit_state()` (which is only in-process) to protect against two separate API containers racing on Redis.
</details>

---

## 10. Further Reading
- [LlamaIndex Workflows Docs (Python)](https://docs.llamaindex.ai/en/stable/module_guides/workflow/)
- [LlamaIndex Python Docs](https://docs.llamaindex.ai/)
- [LlamaIndex.TS Docs (archived reference)](https://ts.llamaindex.ai/)

---

**Navigation:** [Prev: MCP Integration](./05-mcp-integration.md) | [Module Index](./README.md) | [Next: Error Handling & Retries](./07-error-handling-and-retries.md)
