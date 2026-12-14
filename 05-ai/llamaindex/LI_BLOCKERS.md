# LlamaIndex Blockers (`LI_BLOCKERS.md`)

> External services (`LLAMA_CLOUD_API_KEY` for LlamaParse, live LLM API keys for judge evaluators, Docker pgvector/Qdrant/Chroma/Neo4j/Redis, external MCP servers) are not provisioned in the offline local scratch environment:
> - Core Python (`llama-index-core`, `llama-index-workflows`, `MockLLM`, `MockEmbedding`, `SimpleVectorStore`, `StorageContext`) and TypeScript (`llamaindex`, `@llamaindex/workflow`) are verified offline in `E:\Learning\LI-scratch\`.
> - LlamaParse, external vector stores, Neo4j PropertyGraph, live MCP servers, and Redis caching/queues are marked `"unverified (requires API key / external service)"`.
