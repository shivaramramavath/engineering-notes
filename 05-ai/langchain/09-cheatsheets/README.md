# LangChain v1 Cheatsheets (`09-cheatsheets/`)

> **Scope:** High-density, dual-language (**Python & TypeScript**) quick references for LangChain v1 APIs, `stream_events` v2, and legacy-to-v1 migration paths.

---

## Contents

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-langchain-api-cheatsheet.md`](./00-langchain-api-cheatsheet.md) | Side-by-side Python & TypeScript API quick reference: messages, prompts, structured output, tools, `create_agent` / `createAgent`, middleware, and checkpointers | Complete |
| 01 | [`01-streaming-events-and-migration.md`](./01-streaming-events-and-migration.md) | Streaming modes, `stream_events` v2 event table, and legacy-to-v1 migration matrix (`AgentExecutor`, `LLMChain`, `RetrievalQA`, `ConversationBufferMemory` -> `create_agent`, `Runnable`, `langchain-classic`, LangGraph checkpointers) | Complete |

---

## Prerequisites
- [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md) — Shared `ChatProvider` / `EmbeddingProvider` interfaces and offline fake models.

## How to Use These Cheatsheets
- **During Implementation:** Keep `00-langchain-api-cheatsheet.md` open for exact v1 imports and side-by-side Python/TypeScript parity.
- **During Debugging or Upgrades:** Use `01-streaming-events-and-migration.md` to filter `stream_events` v2 payloads or replace deprecated `langchain-classic` patterns.

---

**Navigation:** [Prev: 08-interview](../08-interview/README.md) | [LangChain Index](../README.md) | [Next: LangChain Index](../README.md)
