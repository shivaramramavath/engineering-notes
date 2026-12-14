# 08-interview: LangChain Interview Bank (`00`)

> **Scope:** Dual-language (**Python & TypeScript**) interview preparation for LangChain v1.x: 64 graded `<details>` Q&As (`[Basic]`, `[Intermediate]`, `[Advanced]`) across 5 core domains plus 25 rapid-fire one-liners.
> **Prerequisites:** [`../07-recipes/README.md`](../07-recipes/README.md) (and shared setup in [`../00-setup/04-provider-interface-and-fake-model.md`](../00-setup/04-provider-interface-and-fake-model.md)).

---

## Module Index

| # | Note | Focus | Status |
| :-: | :--- | :--- | :---: |
| 00 | [`00-langchain-interview-bank.md`](./00-langchain-interview-bank.md) | 64 graded Q&As (5 topics) + 25 rapid-fire one-liners (Python & TS v1.x) | Complete |

---

## Topics Covered

1. **Core Concepts & LCEL** — `Runnable`, messages, `content_blocks`, structured output (`Pydantic v2` / `Zod`), streaming, retries & fallbacks, provider interfaces.
2. **RAG & Retrieval** — chunking, embeddings, MMR, hybrid search (BM25 + dense + RRF), reranking, grounded citations, RAG evaluation, indirect injection defense.
3. **Agents, Tools & Middleware** — `create_agent` / `createAgent`, `AgentMiddleware` hooks, HITL `interrupt` + `Command(resume=...)`, call limits, MCP adapters, safe tool execution.
4. **Production, Caching & Resilience** — LangSmith, offline evals with fake models, Redis response/semantic caching & queues, OpenTelemetry, PII redaction, prompt injection defense.
5. **v1 Migration & Python/TS Parity** — `AgentExecutor` -> `create_agent`, `langchain-classic`, `ConversationBufferMemory` -> LangGraph checkpointers, Pydantic v2 vs Zod, parity differences.

---

**Navigation:** [Prev: 07-recipes](../07-recipes/README.md) | [LangChain Track](../README.md) | [Next: 09-cheatsheets](../09-cheatsheets/README.md)
