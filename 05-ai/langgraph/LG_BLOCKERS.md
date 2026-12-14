# LangGraph Blockers (`LG_BLOCKERS.md`)

> External services (Docker PostgreSQL, Docker Redis 8.0+ / Redis Stack with RedisJSON & RediSearch, LangGraph Platform server / `LANGGRAPH_CLOUD_LICENSE_KEY`, live LLM API keys) are not running in the local offline scratch environment:
> - `InMemorySaver` / `MemorySaver` and `SqliteSaver` (`:memory:` / temp file) are verified live in `E:\Learning\LG-scratch\`.
> - `PostgresSaver`, `RedisSaver`, and LangGraph Platform CLI deployment are marked `"unverified (requires external service / license)"`.
