# LlamaIndex Verified Facts (`LI_FACTS.md`)

> Verified ecosystem facts and official documentation URLs (verified 2026-12-14).

## 1. Python Reference Architecture (`llama-index-core` 0.11.x–0.14.x+)
- **Verified Local Scratch Versions (`E:\Learning\LI-scratch\`):**
  - Python `3.14.0`: `llama-index-core 0.14.26`, `llama-index-workflows 2.26.1`, `pydantic 2.14.4`
  - Node `v24.11.1`: `llamaindex ^0.12.1`, `@llamaindex/core ^0.6.22`, `@llamaindex/workflow ^1.1.24`, `zod ^4.6.7`, `typescript ^7.0.2`, `vitest ^5.1.2`
- **Global Config:** `Settings` (`Settings.llm`, `Settings.embed_model`, `Settings.chunk_size`) replaces deprecated `ServiceContext` and `set_global_service_context()`.
- **Workflows & Agents:** Event-driven `Workflow` (`@step`, `Event`, `StartEvent`, `StopEvent`) and `AgentWorkflow` / `FunctionAgent` (`llama_index.core.agent.workflow` / `llama-index-workflows`).
- **Instrumentation:** `llama_index.core.instrumentation` (spans & events) replaces legacy callback handlers.
- **Evaluation:** `FaithfulnessEvaluator`, `RelevancyEvaluator`, `CorrectnessEvaluator`, `RetrieverEvaluator`.
- **MCP:** `llama-index-tools-mcp` (`MCPToolSpec`).
- **LlamaParse / LlamaCloud Pricing (cited 2026-12-14):** Credit-based tiers — Pay-as-you-go (`$0/mo` base, `10,000` free credits/mo, ~`$1.25–$1.50` per `1,000` extra credits); Starter (~`$50/mo`); Pro (~`$500/mo`); Enterprise (custom, HIPAA, on-prem).

## 2. TypeScript Status & Honest Parity
- **`run-llama/LlamaIndexTS` (`llamaindex@0.12.x`, `@llamaindex/core@0.6.x`):** Deprecated/archived upstream; full Python parity is no longer maintained.
- **Supported in TS:** Core `Document`, `VectorStoreIndex`, `Settings`, basic retrievers/chat engines, and `@llamaindex/workflow` (`createWorkflow`).
- **Missing / Lagging in TS:** `PropertyGraphIndex`, `BM25Retriever`, `SubQuestionQueryEngine`, advanced evaluation suites, and `AgentWorkflow`. Recommended production pattern when needing those features: keep TS/Next.js at the API/UI edge and run LlamaIndex Python behind a FastAPI service (`../../03-backend/fastapi/16-ai-and-ml-serving/README.md`).

## 3. Official Documentation URLs
- LlamaIndex Python Docs: https://docs.llamaindex.ai/
- LlamaIndex Workflows: https://docs.llamaindex.ai/en/stable/module_guides/workflow/
- LlamaIndex.TS Docs (archived reference): https://ts.llamaindex.ai/
- LlamaCloud / LlamaParse: https://docs.cloud.llamaindex.ai/
