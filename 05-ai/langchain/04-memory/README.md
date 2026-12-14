# 04-memory: Conversation State, Summarisation & Session Isolation (`00`–`03`)

> **Scope:** Dual-language (**Python & TypeScript**) memory architecture for LangChain v1.x: swappable chat history stores (in-memory, Redis, SQL), token-budgeted summarisation via `SummarizationMiddleware` / `summarizationMiddleware`, multi-tenant `thread_id` / `session_id` isolation with Redis TTL and concurrency locks, and cross-thread long-term semantic memory backed by LangGraph `Store`.
> **Prerequisites:** [`../00-setup/README.md`](../00-setup/README.md) (shared Python/TypeScript setup, `MODEL_NAME` config, and [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

---

## Module Index (`00`–`03`)

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-chat-history-stores.md`](./00-chat-history-stores.md) | `ChatHistoryStore` interface (`Protocol` / `interface`), in-memory (verified offline), Redis & SQL adapters, `ConversationBufferMemory` → `langchain-classic` migration | Complete |
| 01 | [`01-summarisation-memory.md`](./01-summarisation-memory.md) | `SummarizationMiddleware` / `summarizationMiddleware` vs legacy `ConversationSummaryMemory`, token & message budget triggers | Complete |
| 02 | [`02-session-management.md`](./02-session-management.md) | `thread_id` / `session_id` isolation, Redis TTL, distributed concurrency locks, cross-link to Node.js Redis notes | Complete |
| 03 | [`03-long-term-memory-pointer.md`](./03-long-term-memory-pointer.md) | Cross-thread semantic & user profile memory behind `UserMemoryStore` interface (`InMemoryStore`), cross-link to LangGraph | Complete |

---

## Memory Architecture at a Glance

```mermaid
flowchart LR
    Req["User Turn (tenant, user_id, thread_id)"] --> Lock["Concurrency Lock (Redis NX PX)"]
    Lock --> Short["Short-Term Thread State (Checkpointer / ChatHistoryStore)"]
    Short --> Sum["SummarizationMiddleware (Token / Message Budget)"]
    Sum --> Agent["create_agent / createAgent"]
    Agent <--> LTM["Long-Term Memory Store (Cross-Thread User Profile)"]
    Agent --> Persist["Save Checkpoint + Refresh Redis TTL"]
```

---

## Learning Outcomes
After completing `04-memory/`, you will be able to:
1. Decouple chat persistence behind a `ChatHistoryStore` interface (`Protocol` in Python, `interface` in TypeScript) with in-memory, Redis, and SQL adapters—without relying on deprecated `ConversationBufferMemory`.
2. Bound context-window growth using `SummarizationMiddleware` / `summarizationMiddleware` with explicit `trigger` and `keep` budgets.
3. Isolate multi-tenant sessions via deterministic `thread_id` keys, Redis TTLs, and distributed per-thread locks.
4. Separate **thread-scoped short-term memory** (checkpointers) from **cross-thread long-term memory** (LangGraph `Store` / vector profile store).

---

**Navigation:** [Prev Module: 03-agents](../03-agents-and-tools/README.md) | [LangChain Track](../README.md) | [Start: 00 Chat History Stores](./00-chat-history-stores.md)
