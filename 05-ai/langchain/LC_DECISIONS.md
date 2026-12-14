# LangChain Track Decisions (`LC_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| LC-ADR-001 | Verify all offline examples in `E:\Learning\LC-scratch\` using `GenericFakeChatModel` / `FakeListChatModel` (Python) and `@langchain/core/utils/testing` `FakeListChatModel` or interface-conforming fake adapters (TypeScript) without requiring paid API keys. | Ensures 100% deterministic, offline runnable verification across both Python and TypeScript. | Requiring live OpenAI/Anthropic keys in CI/scratch. |
| LC-ADR-002 | Read `MODEL_NAME` from environment variables in config examples and never hard-code model IDs in prose. | Prevents stale model IDs as providers deprecate snapshots. | Hard-coding specific model version strings. |
| LC-ADR-003 | Cross-link graph internals (`05-ai/langgraph/`), indexing/query engines (`05-ai/llamaindex/`), FastAPI (`03-backend/fastapi/16-ai-and-ml-serving/`), NestJS (`03-backend/nestjs/05-advanced/08-ai-and-llm/`), and Redis (`03-backend/nodejs/`) instead of duplicating them. | Keeps `05-ai/langchain/` focused and DRY. | Duplicating LangGraph/LlamaIndex/FastAPI content. |
