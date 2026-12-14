# AI in Applications Track Plan (`AIA_PLAN.md`)

## 1. Target Modules (`00`–`08`)
- `00-foundations/` (9 notes): tool roles, overlap map, ML vs LLM vs RAG vs Agent decision guide, reference architecture, 13 shared interfaces, fake adapters & contract tests, FastAPI layout, NestJS/Next.js layout, config/secrets/versioning.
- `01-single-tool-patterns/` (10 notes): ML API, ML batch, ML Redis worker, LangChain extraction, LangChain streaming chat, LangChain tool service, LlamaIndex QA service, LlamaIndex ingestion pipeline, LangGraph stateful agent API, LangGraph queued agent.
- `02-combination-patterns/` (16 notes): LlamaIndex+LangChain, LangGraph+tools+LlamaIndex, ML node in LangGraph, ML classifier router/guardrail, LLM feature extractor for ML, embeddings+ML, SHAP+LLM explainer, anomaly+LLM triage, forecast+LLM report, recommender+LLM rerank, text-to-SQL+ML, document-intelligence pipeline, conversational app w/ memory, multi-tenant AI backend, human feedback + ML retraining, cross-component eval.
- `03-integration-concerns/` (11 notes): sync/async/streaming/batch, Redis queues (BullMQ/arq/Celery), caching layers, idempotency/retries/timeouts, rate-limiting/quotas/cost, observability (OTel `gen_ai.*`), testing strategy, versioning, deployment topologies, security (OWASP LLM01/LLM03), scaling/capacity.
- `04-language-bridging/` (6 notes): Python ML service from TS backend, ONNX Runtime in Node, SSE/WebSocket streaming, shared Pydantic+Zod schemas, monorepo + Docker Compose layout, when to stay in one language.
- `05-blueprints/` (7 blueprints): support copilot, internal knowledge assistant, document intelligence service, analytics & forecasting assistant, anomaly triage agent, recommendation assistant, multi-tenant AI SaaS backend.
- `06-decision-records-and-anti-patterns/` (3 notes): ADRs (3 worked examples), anti-patterns, migration paths.
- `07-interview/` (`00-aia-interview-bank.md`)
- `08-cheatsheets/` (`00-tool-selection-and-interfaces-cheatsheet.md`, `01-queues-caches-and-deployment-checklists.md`)
- Root docs: `README.md`, `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`, `AIA_FINAL_REPORT.md`

## 2. Batch Order
1. **Batch 1:** `E:\Learning\AIA-scratch\` setup + `00-foundations/` (9 notes + `README.md`, verified contract tests).
2. **Batch 2:** `01-single-tool-patterns/` (10 notes + `README.md`).
3. **Batch 3:** `02-combination-patterns/` (16 notes + `README.md`).
4. **Batch 4:** `03-integration-concerns/` (11 notes + `README.md`) + `04-language-bridging/` (6 notes + `README.md`).
5. **Batch 5:** `05-blueprints/` (7 blueprints + `README.md`) + `06-decision-records-and-anti-patterns/` (3 notes + `README.md`).
6. **Batch 6:** `07-interview/`, `08-cheatsheets/`, Root Docs, Lint, `tree.txt`, `AIA_FINAL_REPORT.md`.
