# LangGraph Verified Facts (`LG_FACTS.md`)

> Verified ecosystem facts and official documentation URLs (verified 2026-12-14).

## 1. Core Architecture & Packages (LangGraph v1.x)
- **Verified Local Scratch Versions (`E:\Learning\LG-scratch\`):**
  - Python `3.14.0`: `langgraph 1.3.3`, `langgraph-checkpoint-sqlite 3.2.0`, `langchain-core 1.9.4`, `pydantic 2.14.4`
  - Node `v24.11.1`: `@langchain/langgraph ^1.8.0`, `@langchain/langgraph-checkpoint-sqlite ^1.1.1`, `@langchain/core ^1.5.4`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2`
- **Core Library License:** Core `langgraph` (Python) and `@langchain/langgraph` (TS) are **MIT-licensed** open-source libraries.
- **LangGraph Agent Server / Platform (`langgraph-api`):** Source-available (Elastic License 2.0); self-hosting in production requires `LANGGRAPH_CLOUD_LICENSE_KEY` (whereas wrapping MIT `langgraph` in FastAPI/Express with Postgres is 100% open source).
- **Prebuilt Agent Migration:** `langgraph.prebuilt.create_react_agent` (Python) and `@langchain/langgraph/prebuilt` `createReactAgent` (TS) are **deprecated** in favor of `langchain.agents.create_agent` / `createAgent` (which runs on LangGraph with `middleware`).
- **Control Flow Primitives (Full Python/TS Parity):**
  - `StateGraph` (Python `TypedDict` / `Pydantic BaseModel`; TS `Annotation.Root` / Zod)
  - `Command(update=..., goto=..., resume=...)` / `new Command({ update, goto, resume })`
  - `Send(node, payload)` / `new Send(node, payload)` for dynamic map-reduce fan-out
  - `interrupt(value)` + `Command(resume=...)`: node **re-executes from its start** upon resume.
- **Functional API:** `@entrypoint` and `@task` (Python `langgraph.func`) / `entrypoint` and `task` (TS `@langchain/langgraph`).
- **Caching & Deferred Nodes:** `CachePolicy(key_func=..., ttl=...)` with `InMemoryCache` / Redis cache; deferred nodes (`defer=True`) postpone execution until all upstream parallel paths complete.
- **Checkpointers:**
  - `InMemorySaver` / `MemorySaver` (built-in, dev/test)
  - `langgraph-checkpoint-sqlite` (`SqliteSaver` / `AsyncSqliteSaver`) & `@langchain/langgraph-checkpoint-sqlite` (`SqliteSaver`)
  - `langgraph-checkpoint-postgres` (`PostgresSaver` / `AsyncPostgresSaver`) & `@langchain/langgraph-checkpoint-postgres`
  - `langgraph-checkpoint-redis` (`RedisSaver`, requires Redis 8.0+ or Redis Stack with RedisJSON + RediSearch)
  - Security: `LANGGRAPH_STRICT_MSGPACK=true` restricts msgpack deserialization types.

## 2. Official Documentation URLs
- LangGraph Python Docs: https://langchain-ai.github.io/langgraph/
- LangGraph JS/TS Docs: https://langchain-ai.github.io/langgraphjs/
- LangChain / LangGraph Docs: https://docs.langchain.com/
