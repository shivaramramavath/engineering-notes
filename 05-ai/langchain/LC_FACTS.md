# LangChain Verified Facts (`LC_FACTS.md`)

> Verified ecosystem facts and official documentation URLs (verified 2026-12-14).

## 1. Current Architecture (LangChain v1.x)
- **Verified Local Scratch Versions (`E:\Learning\LC-scratch\`):**
  - Python `3.14.0`: `langchain 1.6.0`, `langchain-core 1.9.4`, `langgraph 1.3.3`, `pydantic 2.14.4`
  - Node `v24.11.1`: `langchain ^1.6.11`, `@langchain/core ^1.5.4`, `@langchain/langgraph ^1.8.0`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2`
- **Agent Constructor:** `create_agent` (Python `from langchain.agents import create_agent`) and `createAgent` (TypeScript `import { createAgent } from "langchain"`) replace `AgentExecutor`, `initialize_agent`, and `langgraph.prebuilt.create_react_agent`.
- **Middleware:** `AgentMiddleware` / built-in middleware (`SummarizationMiddleware` / `summarizationMiddleware`, `HumanInTheLoopMiddleware` / `humanInTheLoopMiddleware`, `piiRedactionMiddleware`, `ToolErrorMiddleware`) replace scattered pre/post hooks via hooks (`before_model`, `modify_model_request` / `modifyModelRequest`, `after_model`, `wrap_tool_call`).
- **Messages & Content Blocks:** Modern multimodal messages expose structured `content_blocks` (`getattr(msg, "content_blocks", [])`) alongside `content`.
- **LCEL & Chains:** Core `Runnable` primitives (`RunnableSequence`, `RunnableParallel`, pipe `|` / `.pipe()`) remain valid in `@langchain/core` / `langchain-core`, while monolithic legacy chains (`LLMChain`, `RetrievalQA`, `ConversationalRetrievalChain`) and legacy memory classes (`ConversationBufferMemory`, `ConversationSummaryMemory`) are deprecated and moved to `langchain-classic` in Python.
- **Persistence & Memory:** Thread-level short-term memory uses LangGraph checkpointers (`InMemorySaver` / `MemorySaver` / Postgres) with `thread_id`; human-in-the-loop pauses surface as LangGraph `interrupt` + `Command(resume=...)`.
- **MCP Adapters:**
  - TypeScript: `@langchain/mcp-adapters` v2.x (`2.0.1+`, built on MCP TypeScript SDK 2, default `{server}_{tool}` naming prefix, elicitation mapped to LangGraph interrupts, requires `@langchain/core ^1.2.6`, `@langchain/langgraph ^1.4.13`, Node.js `>= 20.10`, Node 22+ recommended).
  - Python: `langchain-mcp-adapters` (`v0.3.x+`) / `langchain[mcp]`.
- **LangSmith:** `langsmith` JS/TS SDK `0.14.x`; Python `langsmith` SDK.

## 2. Official Documentation URLs
- Python LangChain Docs: https://python.langchain.com/docs/introduction/
- TypeScript LangChain Docs: https://js.langchain.com/docs/introduction/
- LangChain v1 Migration & Middleware: https://docs.langchain.com/
- LangSmith Docs: https://docs.smith.langchain.com/
- MCP Adapters (JS): https://www.npmjs.com/package/@langchain/mcp-adapters
