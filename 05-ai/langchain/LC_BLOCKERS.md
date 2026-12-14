# LangChain Blockers (`LC_BLOCKERS.md`)

> External services (live OpenAI/Anthropic/Google API keys, running Docker Postgres/pgvector/Qdrant/Chroma/Redis servers, LangSmith cloud API key) are not provisioned in the offline local environment:
> - All core abstractions, messages, runnables, structured output, tool calling, streaming, agents (`create_agent` / `createAgent`), middleware, in-memory retrieval, and testing patterns are verified offline using fake models/embeddings in `E:\Learning\LC-scratch\`.
> - Live-provider / external vector-DB / LangSmith cloud calls are marked `"unverified (needs API key / external service)"` where applicable.
