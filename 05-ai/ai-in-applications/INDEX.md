# Complete Track Index (`INDEX.md`)

> Master directory of all root guides, modules (`00`–`08`), pattern notes, blueprints, interview prep, and cheatsheets in `05-ai/ai-in-applications/`.

---

## Root Documentation

- [Track Overview (`README.md`)](./README.md)
- [Learning Roadmap (`ROADMAP.md`)](./ROADMAP.md)
- [A–Z Architecture Glossary (`GLOSSARY.md`)](./GLOSSARY.md)
- [Contributing & Verification Rules (`CONTRIBUTING.md`)](./CONTRIBUTING.md)

---

## Module `00` — Foundations ([`00-foundations/README.md`](./00-foundations/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | What Each Tool Is For | [`00-what-each-tool-is-for.md`](./00-foundations/00-what-each-tool-is-for.md) |
| 01 | Overlap Map and How to Choose | [`01-overlap-map-and-how-to-choose.md`](./00-foundations/01-overlap-map-and-how-to-choose.md) |
| 02 | ML vs LLM vs RAG vs Agent Decision Guide | [`02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md`](./00-foundations/02-ml-vs-llm-vs-rag-vs-agent-decision-guide.md) |
| 03 | Reference Architecture: Ports and Adapters | [`03-reference-architecture-ports-and-adapters.md`](./00-foundations/03-reference-architecture-ports-and-adapters.md) |
| 04 | Shared Interfaces in Python and TypeScript (13 Ports) | [`04-shared-interfaces-in-python-and-typescript.md`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md) |
| 05 | Fake Adapters and Contract Tests | [`05-fake-adapters-and-contract-tests.md`](./00-foundations/05-fake-adapters-and-contract-tests.md) |
| 06 | Project Layout: FastAPI | [`06-project-layout-fastapi.md`](./00-foundations/06-project-layout-fastapi.md) |
| 07 | Project Layout: NestJS and Next.js | [`07-project-layout-nestjs-and-nextjs.md`](./00-foundations/07-project-layout-nestjs-and-nextjs.md) |
| 08 | Configuration, Secrets, and Versioning | [`08-configuration-secrets-and-versioning.md`](./00-foundations/08-configuration-secrets-and-versioning.md) |

---

## Module `01` — Single-Tool Patterns ([`01-single-tool-patterns/README.md`](./01-single-tool-patterns/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | ML Model as a Prediction API | [`00-ml-model-as-a-prediction-api.md`](./01-single-tool-patterns/00-ml-model-as-a-prediction-api.md) |
| 01 | ML Batch Scoring and Scheduled Jobs | [`01-ml-batch-scoring-and-scheduled-jobs.md`](./01-single-tool-patterns/01-ml-batch-scoring-and-scheduled-jobs.md) |
| 02 | ML in a Queue Worker with Redis | [`02-ml-in-a-queue-worker-with-redis.md`](./01-single-tool-patterns/02-ml-in-a-queue-worker-with-redis.md) |
| 03 | LangChain Structured Extraction Endpoint | [`03-langchain-structured-extraction-endpoint.md`](./01-single-tool-patterns/03-langchain-structured-extraction-endpoint.md) |
| 04 | LangChain Chat Endpoint with Streaming | [`04-langchain-chat-endpoint-with-streaming.md`](./01-single-tool-patterns/04-langchain-chat-endpoint-with-streaming.md) |
| 05 | LangChain Tool-Calling Service | [`05-langchain-tool-calling-service.md`](./01-single-tool-patterns/05-langchain-tool-calling-service.md) |
| 06 | LlamaIndex Document QA Service | [`06-llamaindex-document-qa-service.md`](./01-single-tool-patterns/06-llamaindex-document-qa-service.md) |
| 07 | LlamaIndex Ingestion Pipeline as a Service | [`07-llamaindex-ingestion-pipeline-as-a-service.md`](./01-single-tool-patterns/07-llamaindex-ingestion-pipeline-as-a-service.md) |
| 08 | LangGraph Stateful Agent API | [`08-langgraph-stateful-agent-api.md`](./01-single-tool-patterns/08-langgraph-stateful-agent-api.md) |
| 09 | LangGraph Long-Running Agents with Queues | [`09-langgraph-long-running-agents-with-queues.md`](./01-single-tool-patterns/09-langgraph-long-running-agents-with-queues.md) |

---

## Module `02` — Combination Patterns ([`02-combination-patterns/README.md`](./02-combination-patterns/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | LlamaIndex Retrieval + LangChain Generation | [`00-llamaindex-retrieval-plus-langchain-generation.md`](./02-combination-patterns/00-llamaindex-retrieval-plus-langchain-generation.md) |
| 01 | LangGraph Orchestrating LangChain Tools & LlamaIndex Query Engines | [`01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md`](./02-combination-patterns/01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md) |
| 02 | ML Model as a Node in a LangGraph Workflow | [`02-ml-model-as-a-node-in-a-langgraph-workflow.md`](./02-combination-patterns/02-ml-model-as-a-node-in-a-langgraph-workflow.md) |
| 03 | ML Classifier as Router and Guardrail in Front of an LLM | [`03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`](./02-combination-patterns/03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md) |
| 04 | LLM as Feature Extractor for ML | [`04-llm-as-feature-extractor-for-ml.md`](./02-combination-patterns/04-llm-as-feature-extractor-for-ml.md) |
| 05 | Embeddings + ML Clustering, Classification & Anomaly Detection | [`05-embeddings-plus-ml-clustering-classification-and-anomaly-detection.md`](./02-combination-patterns/05-embeddings-plus-ml-clustering-classification-and-anomaly-detection.md) |
| 06 | Explaining ML Predictions with an LLM | [`06-explaining-ml-predictions-with-an-llm.md`](./02-combination-patterns/06-explaining-ml-predictions-with-an-llm.md) |
| 07 | Anomaly Detection + LLM Triage Agent with Approval | [`07-anomaly-detection-plus-llm-triage-agent-with-approval.md`](./02-combination-patterns/07-anomaly-detection-plus-llm-triage-agent-with-approval.md) |
| 08 | Forecasting + LLM Report Generation | [`08-forecasting-plus-llm-report-generation.md`](./02-combination-patterns/08-forecasting-plus-llm-report-generation.md) |
| 09 | Recommender + LLM Reranking and Explanations | [`09-recommender-plus-llm-reranking-and-explanations.md`](./02-combination-patterns/09-recommender-plus-llm-reranking-and-explanations.md) |
| 10 | Text-to-SQL Analytics Assistant with ML Tools | [`10-text-to-sql-analytics-assistant-with-ml-tools.md`](./02-combination-patterns/10-text-to-sql-analytics-assistant-with-ml-tools.md) |
| 11 | Document Intelligence Pipeline | [`11-document-intelligence-pipeline.md`](./02-combination-patterns/11-document-intelligence-pipeline.md) |
| 12 | Conversational App with Memory | [`12-conversational-app-with-memory.md`](./02-combination-patterns/12-conversational-app-with-memory.md) |
| 13 | Multi-Tenant AI Backend | [`13-multi-tenant-ai-backend.md`](./02-combination-patterns/13-multi-tenant-ai-backend.md) |
| 14 | Human Feedback Loops and ML Retraining | [`14-human-feedback-loops-and-ml-retraining.md`](./02-combination-patterns/14-human-feedback-loops-and-ml-retraining.md) |
| 15 | Evaluation Across Components | [`15-evaluation-across-components.md`](./02-combination-patterns/15-evaluation-across-components.md) |

---

## Module `03` — Integration Concerns ([`03-integration-concerns/README.md`](./03-integration-concerns/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | Sync vs Async vs Streaming vs Batch | [`00-sync-vs-async-vs-streaming-vs-batch.md`](./03-integration-concerns/00-sync-vs-async-vs-streaming-vs-batch.md) |
| 01 | Queue Architecture with Redis | [`01-queue-architecture-with-redis.md`](./03-integration-concerns/01-queue-architecture-with-redis.md) |
| 02 | Caching Layers | [`02-caching-layers.md`](./03-integration-concerns/02-caching-layers.md) |
| 03 | Idempotency, Retries, and Timeouts | [`03-idempotency-retries-and-timeouts.md`](./03-integration-concerns/03-idempotency-retries-and-timeouts.md) |
| 04 | Rate Limiting, Quotas, and Cost Control | [`04-rate-limiting-quotas-and-cost-control.md`](./03-integration-concerns/04-rate-limiting-quotas-and-cost-control.md) |
| 05 | Observability (OpenTelemetry `gen_ai.*`) | [`05-observability.md`](./03-integration-concerns/05-observability.md) |
| 06 | Testing Strategy | [`06-testing-strategy.md`](./03-integration-concerns/06-testing-strategy.md) |
| 07 | Versioning Models, Prompts, Indices, and Schemas | [`07-versioning-models-prompts-indices-and-schemas.md`](./03-integration-concerns/07-versioning-models-prompts-indices-and-schemas.md) |
| 08 | Deployment Topologies | [`08-deployment-topologies.md`](./03-integration-concerns/08-deployment-topologies.md) |
| 09 | Security (OWASP LLM01 / LLM03) | [`09-security.md`](./03-integration-concerns/09-security.md) |
| 10 | Scaling and Capacity | [`10-scaling-and-capacity.md`](./03-integration-concerns/10-scaling-and-capacity.md) |

---

## Module `04` — Language Bridging ([`04-language-bridging/README.md`](./04-language-bridging/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | Python ML Service Called from a TypeScript Backend | [`00-python-ml-service-called-from-a-typescript-backend.md`](./04-language-bridging/00-python-ml-service-called-from-a-typescript-backend.md) |
| 01 | ONNX Runtime in Node: When and How | [`01-onnx-runtime-in-node-when-and-how.md`](./04-language-bridging/01-onnx-runtime-in-node-when-and-how.md) |
| 02 | Streaming Agents to Web and Mobile Clients | [`02-streaming-agents-to-web-and-mobile-clients.md`](./04-language-bridging/02-streaming-agents-to-web-and-mobile-clients.md) |
| 03 | Shared Schemas: Pydantic and Zod | [`03-shared-schemas-pydantic-and-zod.md`](./04-language-bridging/03-shared-schemas-pydantic-and-zod.md) |
| 04 | Monorepo and Docker Compose Layout | [`04-monorepo-and-docker-compose-layout.md`](./04-language-bridging/04-monorepo-and-docker-compose-layout.md) |
| 05 | When to Stay in One Language | [`05-when-to-stay-in-one-language.md`](./04-language-bridging/05-when-to-stay-in-one-language.md) |

---

## Module `05` — Production Blueprints ([`05-blueprints/README.md`](./05-blueprints/README.md))

| # | Blueprint | Link |
| :-: | :--- | :--- |
| 00 | Support Copilot | [`00-support-copilot.md`](./05-blueprints/00-support-copilot.md) |
| 01 | Internal Knowledge Assistant | [`01-internal-knowledge-assistant.md`](./05-blueprints/01-internal-knowledge-assistant.md) |
| 02 | Document Intelligence Service | [`02-document-intelligence-service.md`](./05-blueprints/02-document-intelligence-service.md) |
| 03 | Analytics and Forecasting Assistant | [`03-analytics-and-forecasting-assistant.md`](./05-blueprints/03-analytics-and-forecasting-assistant.md) |
| 04 | Anomaly Triage Agent | [`04-anomaly-triage-agent.md`](./05-blueprints/04-anomaly-triage-agent.md) |
| 05 | Recommendation Assistant | [`05-recommendation-assistant.md`](./05-blueprints/05-recommendation-assistant.md) |
| 06 | Multi-Tenant AI SaaS Backend | [`06-multi-tenant-ai-saas-backend.md`](./05-blueprints/06-multi-tenant-ai-saas-backend.md) |

---

## Module `06` — Decision Records & Anti-Patterns ([`06-decision-records-and-anti-patterns/README.md`](./06-decision-records-and-anti-patterns/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | Architecture Decision Record Template with Three Worked Examples | [`00-architecture-decision-record-template-with-three-worked-examples.md`](./06-decision-records-and-anti-patterns/00-architecture-decision-record-template-with-three-worked-examples.md) |
| 01 | Anti-Patterns | [`01-anti-patterns.md`](./06-decision-records-and-anti-patterns/01-anti-patterns.md) |
| 02 | Migration Paths | [`02-migration-paths.md`](./06-decision-records-and-anti-patterns/02-migration-paths.md) |

---

## Module `07` — Interview Prep ([`07-interview/README.md`](./07-interview/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | AI in Applications Interview Bank | [`00-aia-interview-bank.md`](./07-interview/00-aia-interview-bank.md) |

---

## Module `08` — Cheatsheets ([`08-cheatsheets/README.md`](./08-cheatsheets/README.md))

| # | Topic | Link |
| :-: | :--- | :--- |
| 00 | Tool Selection and 13-Port Interfaces Cheatsheet | [`00-tool-selection-and-interfaces-cheatsheet.md`](./08-cheatsheets/00-tool-selection-and-interfaces-cheatsheet.md) |
| 01 | Queues, Caches, and Deployment Checklists | [`01-queues-caches-and-deployment-checklists.md`](./08-cheatsheets/01-queues-caches-and-deployment-checklists.md) |

---

**Navigation:** [← README](./README.md) · [Roadmap](./ROADMAP.md) · [Glossary](./GLOSSARY.md) · [Contributing](./CONTRIBUTING.md)
