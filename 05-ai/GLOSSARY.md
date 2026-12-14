# `05-ai/` Glossary (Seed Terms)

> Seed terminology across Machine Learning, LangChain, LangGraph, and LlamaIndex. Track links will be attached as each track is authored.

| Term | Domain | Concise Definition | Track |
| :--- | :--- | :--- | :--- |
| **Calibration** | ML | Aligning predicted probabilities (`predict_proba`) with true empirical frequencies (Platt / Isotonic). | [`machine-learning/`](./machine-learning/README.md) |
| **Checkpointer** | Agents | Persistence adapter saving graph state per `thread_id` after each superstep for resume and time-travel. | [`langgraph/`](./langgraph/README.md) |
| **Cross-Validation** | ML | Splitting data into $k$ folds (stratified/grouped/time-series) to estimate out-of-sample generalization without leakage. | [`machine-learning/`](./machine-learning/README.md) |
| **Data Leakage** | ML | Fitting scalers, encoders, or feature selectors on validation/test data before splitting. | [`machine-learning/`](./machine-learning/README.md) |
| **Embedding** | LLM / Retrieval | Dense vector representation of text used for semantic similarity search. | [`langchain/`](./langchain/README.md) |
| **Human-in-the-Loop (HITL)** | Agents | Pausing graph execution (`interrupt`) to wait for human approval or state edits before continuing. | [`langgraph/`](./langgraph/README.md) |
| **Inductive Bias** | ML | Assumptions a model family makes (linearity, axis-aligned splits, margin maximization) to generalize from finite data. | [`machine-learning/`](./machine-learning/README.md) |
| **Model Registry** | ML | Central mapping from string keys to model constructors/pipelines so experiments run via one shared interface. | [`machine-learning/`](./machine-learning/README.md) |
| **Query Engine** | Retrieval | High-level abstraction combining retrieval, optional reranking, and response synthesis over an index. | [`llamaindex/`](./llamaindex/README.md) |
| **Runnable / LCEL** | LLM Apps | Composable execution unit supporting uniform `invoke`, `batch`, `stream`, and async variants. | [`langchain/`](./langchain/README.md) |
| **SHAP** | ML | Game-theoretic local and global feature attribution method (Shapley values) explaining individual predictions. | [`machine-learning/`](./machine-learning/README.md) |
| **Structured Output** | LLM Apps | Constraining LLM responses to match a typed schema (Pydantic v2 in Python, Zod in TypeScript). | [`langchain/`](./langchain/README.md) |
| **Superstep** | Agents | One discrete execution wave in a Pregel/BSP-style agent graph where active nodes run and update shared state. | [`langgraph/`](./langgraph/README.md) |
| **Tool Calling** | LLM Apps | Model-emitted structured JSON arguments invoking external functions/APIs deterministically. | [`langchain/`](./langchain/README.md) |
| **Workflow (Event-Driven)** | Retrieval / Agents | Async step-based orchestration passing typed events between steps without rigid DAG constraints. | [`llamaindex/`](./llamaindex/README.md) |
