# Deployment Options (Dual-Language Framework Note)

> Compare self-hosting the **MIT-licensed** open-source `langgraph` / `@langchain/langgraph` runtime inside FastAPI or Express with Postgres against the **source-available (Elastic License 2.0)** `langgraph-api` / LangGraph Platform server requiring `LANGGRAPH_CLOUD_LICENSE_KEY`.

| Metadata | Value |
| :--- | :--- |
| **Framework** | LangGraph |
| **Level** | Intermediate |
| **Prerequisites** | [`./README.md`](./README.md), [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md), [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete (HTTP handler & `SqliteSaver` graph invocation scratch-verified; Postgres/Docker & LangGraph Platform `langgraph-api` server unverified — requires external service/license) |
| **Python Baseline** | `langgraph >= 1.0`, `langgraph-checkpoint-sqlite >= 3.0`, Python 3.12+ |
| **TypeScript Baseline** | `@langchain/langgraph >= 1.0`, `@langchain/langgraph-checkpoint-sqlite >= 1.0`, Node 22 LTS, TS 5.x |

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
- **What It Is:** LangGraph separates the **graph execution engine** (open-source MIT) from the **managed/self-hosted Agent Server** (`langgraph-api` / LangGraph Platform, Elastic License 2.0). You have two primary deployment paths:
  1. **Self-Hosted Open-Source Stack (100% MIT):** Wrap `StateGraph.compile(checkpointer=...)` inside your own FastAPI (Python) or Express/Fastify (TypeScript) HTTP/SSE service backed by `PostgresSaver` / `AsyncPostgresSaver` and optional Redis.
  2. **LangGraph Platform / `langgraph-api` (Elastic License 2.0):** Package your graph with a `langgraph.json` manifest and run LangChain's prebuilt Agent Server (Cloud SaaS, Hybrid, or Self-Hosted Enterprise with `LANGGRAPH_CLOUD_LICENSE_KEY`).
- **Why It Exists:** Teams with strict open-source licensing policies, custom auth/billing middleware, or existing FastAPI/Express microservices prefer owning the HTTP layer. Teams wanting out-of-the-box background run queues, cron jobs, assistant versioning, and LangGraph Studio compatibility adopt LangGraph Platform.
- **License & Cost Distinction:**
  - `langgraph` (Python) and `@langchain/langgraph` (TS) are **MIT-licensed**—free for commercial self-hosting with zero license keys.
  - `langgraph-api` (the LangGraph Agent Server) is **source-available under Elastic License 2.0**; production self-hosting requires a paid `LANGGRAPH_CLOUD_LICENSE_KEY`.
- **Related Cross-Links:**
  - FastAPI AI/ML serving patterns: [`../../../03-backend/fastapi/16-ai-and-ml-serving/README.md`](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
  - Containerization & Docker multi-stage builds: [`../../../04-devops/docker/README.md`](../../../04-devops/docker/README.md)
  - Provider interfaces & `.env` setup: [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)

---

## 2. Architecture & Flow

```mermaid
flowchart LR
    Client["Client (HTTP / SSE)"] --> Choice{"Deployment Option"}
    Choice -->|"100% MIT Open Source"| DIY["FastAPI / Express Service"]
    DIY --> Graph["Compiled StateGraph (MIT)"]
    Graph --> PG["PostgresSaver (DB)"]
    Choice -->|"Elastic License 2.0"| LGAPI["langgraph-api Server (LANGGRAPH_CLOUD_LICENSE_KEY)"]
    LGAPI --> BuiltinQ["Built-in Runs, Crons, Store & Studio API"]
    BuiltinQ --> PG2["Managed Postgres + Redis"]
```

---

## 3. Python Implementation
> **Setup:** Imports and `.env` conventions live in [`../00-setup/02-setup-python.md`](../00-setup/02-setup-python.md). Below, we verify the self-hosted MIT HTTP handler boundary offline using `SqliteSaver` (swap to `AsyncPostgresSaver` in production).

```python
import os
import sqlite3
from typing import TypedDict

from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.graph import END, START, StateGraph

# Harden msgpack deserialization in production
os.environ["LANGGRAPH_STRICT_MSGPACK"] = "true"


class ChatState(TypedDict):
    user_input: str
    reply: str


def respond(state: ChatState) -> dict:
    return {"reply": f"Echo: {state['user_input']}"}


# In production FastAPI lifespan, initialize AsyncPostgresSaver with a connection pool
conn = sqlite3.connect(":memory:", check_same_thread=False)
checkpointer = SqliteSaver(conn)

graph = (
    StateGraph(ChatState)
    .add_node("respond", respond)
    .add_edge(START, "respond")
    .add_edge("respond", END)
    .compile(checkpointer=checkpointer)
)


# FastAPI route adapter: @app.post("/runs")
def handle_post_run(thread_id: str, message: str) -> dict:
    config = {"configurable": {"thread_id": thread_id}, "recursion_limit": 10}
    result = graph.invoke({"user_input": message, "reply": ""}, config=config)
    return {"thread_id": thread_id, "reply": result["reply"]}


if __name__ == "__main__":
    print(handle_post_run("req-101", "Hello self-hosted LangGraph"))
```

**Observed Output (Python, scratch-verified):**
```text
{'thread_id': 'req-101', 'reply': 'Echo: Hello self-hosted LangGraph'}
```

> **Note:** Deploying the `langgraph-api` Docker image (`langgraph up` / `langgraph build`) with `LANGGRAPH_CLOUD_LICENSE_KEY` and `AsyncPostgresSaver` is **unverified (requires external service & license key)**.

---

## 4. TypeScript Implementation
> **Setup:** Package setup lives in [`../00-setup/03-setup-typescript.md`](../00-setup/03-setup-typescript.md). Below is the equivalent Express-ready handler wrapping MIT `@langchain/langgraph` + `SqliteSaver`.

```typescript
import { Annotation, END, START, StateGraph } from '@langchain/langgraph';
import { SqliteSaver } from '@langchain/langgraph-checkpoint-sqlite';

// Harden msgpack deserialization in production
process.env.LANGGRAPH_STRICT_MSGPACK = 'true';

const ChatState = Annotation.Root({
  userInput: Annotation<string>(),
  reply: Annotation<string>(),
});

const respond = (state: typeof ChatState.State) => ({
  reply: `Echo: ${state.userInput}`,
});

// In production Express startup, swap SqliteSaver for PostgresSaver
const checkpointer = SqliteSaver.fromConnString(':memory:');

const graph = new StateGraph(ChatState)
  .addNode('respond', respond)
  .addEdge(START, 'respond')
  .addEdge('respond', END)
  .compile({ checkpointer });

// Express route adapter: app.post('/runs', ...)
async function handlePostRun(threadId: string, message: string) {
  const config = { configurable: { thread_id: threadId }, recursionLimit: 10 };
  const result = await graph.invoke({ userInput: message, reply: '' }, config);
  return { thread_id: threadId, reply: result.reply };
}

console.log(await handlePostRun('req-101', 'Hello self-hosted LangGraph'));
```

**Observed Output (TypeScript, scratch-verified):**
```text
{ thread_id: 'req-101', reply: 'Echo: Hello self-hosted LangGraph' }
```

---

## 5. Python vs TypeScript Differences & Parity

| Aspect | Python | TypeScript | Impact / Gotcha |
| :--- | :--- | :--- | :--- |
| **MIT Self-Host Framework** | FastAPI / Starlette (`async def`, SSE via `StreamingResponse`) | Express / Fastify / Hono (`async` handlers, Web Streams / SSE) | Full parity; Python has native `AsyncPostgresSaver` (`psycopg` pool), TS uses `pg` Pool. |
| **LangGraph Platform Config** | `langgraph.json` (`python_version`, `dependencies`, `graphs`) | `langgraph.json` (`node_version`, `dependencies`, `graphs`) | Same `langgraph-cli` and `langgraph-api` server protocol; self-hosting requires `LANGGRAPH_CLOUD_LICENSE_KEY`. |
| **Recursion Config Key** | `recursion_limit` (snake_case) | `recursionLimit` (camelCase) | Always set explicitly on every API invocation. |
| **Feature Parity** | Full | Full | Both support MIT self-hosting and LangGraph Platform deployment. |

---

## 6. Interfaces, Swappability & Caching
- **Swappable HTTP & Persistence Boundary:** Keep your graph factory (`build_graph(checkpointer, llm)`) decoupled from FastAPI/Express routing so the exact same compiled graph can run in:
  1. Unit tests (`InMemorySaver` / `MemorySaver` + fake model),
  2. Self-hosted HTTP/worker containers (`PostgresSaver` + Redis), or
  3. `langgraph-api` (by exporting the graph object in `langgraph.json`).
- **Interrupt/Resume Across HTTP Requests:** When a graph hits `interrupt(payload)`, the HTTP handler persists the checkpoint and returns `{ thread_id, interrupted: true, payload }`. On the subsequent `POST /runs/{thread_id}/resume` request, invoke with `Command(resume=user_input)` / `new Command({ resume: userInput })`—remembering that LangGraph **re-executes the interrupted node from its start**, so any side effects before `interrupt()` must be idempotent or wrapped in `@task` / `task`.

---

## 7. Pitfalls & Best Practices

| Pitfall / Mistake | Language | Symptom | Fix |
| :--- | :--- | :--- | :--- |
| Assuming `langgraph-api` is MIT | Both | Licensing audit failure when self-hosting `langgraph-api` without `LANGGRAPH_CLOUD_LICENSE_KEY` | Wrap MIT `langgraph` in FastAPI/Express for 100% open-source self-hosting, or license LangGraph Platform. |
| Opening a new DB connection per HTTP request | Both | Postgres connection exhaustion under load | Initialize `AsyncPostgresSaver` / `PostgresSaver` once in app lifespan with a bounded connection pool. |
| Leaving `LANGGRAPH_STRICT_MSGPACK` unset | Both | Permissive msgpack deserialization of untrusted checkpoint payloads | Set `LANGGRAPH_STRICT_MSGPACK=true` in container env vars and keep state strictly JSON/msgpack-serializable. |
| Blocking event loop with sync `SqliteSaver` / `graph.invoke` in FastAPI | Python | FastAPI workers stall under concurrent requests | Use `AsyncPostgresSaver` + `await graph.ainvoke(...)` / `graph.astream(...)`. |

---

## 8. When to Use (and When NOT to Use)
- **Use MIT Self-Hosted (FastAPI/Express + Postgres) When:** You require 100% MIT open-source compliance, already run FastAPI/Express services with custom auth/rate-limiting/billing, or want full control over worker scaling and Redis queues.
- **Use LangGraph Platform (`langgraph-api`) When:** You want managed background runs, double-texting strategies, cron scheduling, and LangGraph Studio API compatibility out of the box and are comfortable with Elastic License 2.0 / Cloud pricing.
- **Avoid Complex Orchestration When:** A single stateless LLM call with structured output suffices—a plain SDK endpoint is simpler and cheaper to operate.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the licensing difference between `langgraph` and `langgraph-api`?</summary>

- **Concise Answer:** Core `langgraph` / `@langchain/langgraph` is **MIT-licensed** open source, whereas `langgraph-api` (the LangGraph Agent Server / Platform) is **source-available under Elastic License 2.0** and requires `LANGGRAPH_CLOUD_LICENSE_KEY` for production self-hosting.
- **Go Deeper:** You can build a 100% MIT-licensed production deployment by wrapping `StateGraph` in FastAPI or Express with `PostgresSaver` and Redis.
- **Common Trap:** Confusing `langgraph dev` (local development server) with free production self-hosting of `langgraph-api`.
</details>

<details>
<summary>2. [Intermediate] How do you handle `interrupt()` across stateless HTTP requests in a self-hosted FastAPI/Express service?</summary>

- **Concise Answer:** Compile the graph with a shared checkpointer (`PostgresSaver`), pass a consistent `thread_id` in `configurable`, return the interrupt payload to the client, and resume on a later HTTP request using `Command(resume=...)`.
- **Go Deeper:** Upon resume, the interrupted node **re-executes from its start**. Keep any pre-interrupt side effects idempotent or wrapped in `@task` / `task`.
- **Common Trap:** Storing pending approvals in in-memory Python/Node variables instead of the checkpointer—breaks as soon as a load balancer routes the resume request to another container.
</details>

<details>
<summary>3. [Advanced] Why should `build_graph(checkpointer)` remain framework-agnostic of FastAPI or Express?</summary>

- **Concise Answer:** Decoupling graph construction from HTTP transport lets you run the exact same graph in unit tests (`InMemorySaver`), HTTP streaming endpoints, background queue workers, or `langgraph-api` without rewriting node logic.
- **Go Deeper:** Pair this with `Protocol` (Python) / `interface` (TS) boundaries for the LLM and store so swapping providers or checkpointers requires zero graph changes.
- **Common Trap:** Importing FastAPI `Request` or Express `Response` objects inside graph nodes, which breaks checkpoint serialization and worker execution.
</details>

---

## 10. Further Reading
- [LangGraph Python Docs](https://langchain-ai.github.io/langgraph/)
- [LangGraph JS/TS Docs](https://langchain-ai.github.io/langgraphjs/)
- [LangChain / LangGraph Platform Docs](https://docs.langchain.com/)
- [FastAPI AI & ML Serving Notes](../../../03-backend/fastapi/16-ai-and-ml-serving/README.md)
- [Docker DevOps Notes](../../../04-devops/docker/README.md)

---

**Navigation:** [Prev: Security](./04-security.md) | [Module Index](./README.md) | [Next: Scaling and Concurrency](./06-scaling-and-concurrency.md)
