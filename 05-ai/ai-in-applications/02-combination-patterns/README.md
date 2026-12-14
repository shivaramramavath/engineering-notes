# Module 02: Combination Patterns (`02-combination-patterns/`)

> Production integration patterns that **compose multiple AI tools together**—LlamaIndex + LangChain, LangGraph + Tools + LlamaIndex, Classical ML (`Predictor`) + LangGraph, ML Guardrails/Routers + LLMs, SHAP/Anomaly/Forecasting + LLMs, and multi-tenant/feedback/evaluation loops—wired into **Python (FastAPI)** and **TypeScript (Express / NestJS / Next.js)** backends using the 13 shared ports.

---

## Prerequisites

Before reading this module, review the foundations, single-tool patterns, and tool-track fundamentals:

- **Application Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md) (especially [`04-shared-interfaces-in-python-and-typescript.md`](../00-foundations/04-shared-interfaces-in-python-and-typescript.md) and [`05-fake-adapters-and-contract-tests.md`](../00-foundations/05-fake-adapters-and-contract-tests.md))
- **Single-Tool Patterns:** [`../01-single-tool-patterns/README.md`](../01-single-tool-patterns/README.md)
- **Tool Tracks (Fundamentals):**
  - Classical ML & `ml_toolkit`: [`../../machine-learning/README.md`](../../machine-learning/README.md)
  - LangChain v1.x: [`../../langchain/README.md`](../../langchain/README.md)
  - LlamaIndex: [`../../llamaindex/README.md`](../../llamaindex/README.md)
  - LangGraph v1.x: [`../../langgraph/README.md`](../../langgraph/README.md)
- **Track Conventions & Verified Facts:** [`../AIA_CONVENTIONS.md`](../AIA_CONVENTIONS.md) | [`../AIA_FACTS.md`](../AIA_FACTS.md)

---

## Module Index (`00`–`15`)

| # | Note | Tools & Ports Combined | Focus | Link |
| :-: | :--- | :--- | :--- | :--- |
| **00** | **LlamaIndex Retrieval + LangChain Generation** | `Retriever` + `Reranker` + `LLMClient` + `Cache` | Grounded RAG with `<untrusted_context>`, citation validation, tenant-scoped caching | [`00-llamaindex-retrieval-plus-langchain-generation.md`](./00-llamaindex-retrieval-plus-langchain-generation.md) |
| **01** | **LangGraph Orchestrating LangChain Tools & LlamaIndex Query Engines** | `AgentRunner` + `Tool` + `Retriever` + `LLMClient` | Bounded-step agentic RAG with parameterized tools and SSE streaming | [`01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md`](./01-langgraph-orchestrating-langchain-tools-and-llamaindex-query-engines.md) |
| **02** | **ML Model as a Node in a LangGraph Workflow** | `Predictor` + `AgentRunner` + `LLMClient` | Deterministic ML risk scoring + conditional routing to fast path, LLM, or HITL | [`02-ml-model-as-a-node-in-a-langgraph-workflow.md`](./02-ml-model-as-a-node-in-a-langgraph-workflow.md) |
| **03** | **ML Classifier as Router & Guardrail in Front of an LLM** | `Predictor` + `LLMClient` + `Cache` | Pre-LLM PII/injection rules + ML complexity routing (small vs large model) | [`03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md`](./03-ml-classifier-as-router-and-guardrail-in-front-of-an-llm.md) |
| **04** | **LLM as Feature Extractor for ML** | `LLMClient` + `FeatureExtractor` + `Predictor` | Structured extraction from unstructured text feeding deterministic ML scoring | [`04-llm-as-feature-extractor-for-ml.md`](./04-llm-as-feature-extractor-for-ml.md) |
| **05** | **Embeddings + ML Clustering, Classification & Anomaly Detection** | `Embedder` + `Predictor` + `Cache` | Dense semantic embeddings fed into fast linear/tree classifiers and anomaly detectors | [`05-embeddings-plus-ml-clustering-classification-and-anomaly-detection.md`](./05-embeddings-plus-ml-clustering-classification-and-anomaly-detection.md) |
| **06** | **Explaining ML Predictions with an LLM** | `Predictor` + `LLMClient` | Grounded natural-language explanations of local SHAP/feature attributions | [`06-explaining-ml-predictions-with-an-llm.md`](./06-explaining-ml-predictions-with-an-llm.md) |
| **07** | **Anomaly Detection + LLM Triage Agent with Approval** | `Predictor` + `AgentRunner` + `Tool` + `Queue` | Statistical/ML anomaly detector triggering bounded LLM incident triage with HITL | [`07-anomaly-detection-plus-llm-triage-agent-with-approval.md`](./07-anomaly-detection-plus-llm-triage-agent-with-approval.md) |
| **08** | **Forecasting + LLM Report Generation** | `Predictor` + `LLMClient` + `Cache` | Numeric forecast intervals + grounded narrative synthesis without number drift | [`08-forecasting-plus-llm-report-generation.md`](./08-forecasting-plus-llm-report-generation.md) |
| **09** | **Recommender + LLM Reranking & Explanations** | `Predictor` + `Reranker` + `LLMClient` | Two-stage candidate generation + constraint-aware LLM reranking and explanations | [`09-recommender-plus-llm-reranking-and-explanations.md`](./09-recommender-plus-llm-reranking-and-explanations.md) |
| **10** | **Text-to-SQL Analytics Assistant with ML Tools** | `LLMClient` + `Tool` + `Predictor` | Read-only parameterized SQL generation feeding downstream ML scoring | [`10-text-to-sql-analytics-assistant-with-ml-tools.md`](./10-text-to-sql-analytics-assistant-with-ml-tools.md) |
| **11** | **Document Intelligence Pipeline** | `DocumentStore` + `Queue` + `LLMClient` + `Predictor` | Async OCR/chunking + structured extraction + classification + indexing | [`11-document-intelligence-pipeline.md`](./11-document-intelligence-pipeline.md) |
| **12** | **Conversational App with Memory** | `AgentRunner` + `Cache` + `Retriever` | Short-term thread state + long-term tenant-scoped semantic memory | [`12-conversational-app-with-memory.md`](./12-conversational-app-with-memory.md) |
| **13** | **Multi-Tenant AI Backend** | All 13 Ports | End-to-end tenant isolation across vectors, caches, queues, models, and traces | [`13-multi-tenant-ai-backend.md`](./13-multi-tenant-ai-backend.md) |
| **14** | **Human Feedback Loops & ML Retraining** | `Predictor` + `Queue` + `DocumentStore` | Capturing thumbs/corrections, golden dataset curation, shadow/canary rollout | [`14-human-feedback-loops-and-ml-retraining.md`](./14-human-feedback-loops-and-ml-retraining.md) |
| **15** | **Evaluation Across Components** | `Tracer` + `Retriever` + `Predictor` + `LLMClient` | End-to-end offline evals (retrieval recall, ML calibration, LLM faithfulness) | [`15-evaluation-across-components.md`](./15-evaluation-across-components.md) |

---

**Navigation:** [Prev: Module 01 Single-Tool Patterns](../01-single-tool-patterns/README.md) | [First Note: LlamaIndex Retrieval + LangChain Generation](./00-llamaindex-retrieval-plus-langchain-generation.md)
