# AI & Machine Learning Engineering (`05-ai/`)

> A modular, zero-boilerplate curriculum for **Machine Learning** (Python), **LangChain** (Python & TypeScript), **LangGraph** (Python & TypeScript), and **LlamaIndex** (Python & TypeScript). Built around reusable toolkit/setup notes, strict interfaces, and verified scratch outputs.

---

## 1. Scope & Tracks

| Track | Folder | Languages | Status | Focus |
| :--- | :--- | :--- | :---: | :--- |
| **Machine Learning** | [`machine-learning/`](./machine-learning/README.md) | Python | Complete | Reusable ML toolkit (preprocessing, registry, tuning, eval, SHAP, saving) + concise algorithm instruction cards |
| **LangChain** | [`langchain/`](./langchain/README.md) | Python & TypeScript | Complete | LCEL/runnables, models, structured outputs, tools, retrieval, middleware, callbacks |
| **LangGraph** | [`langgraph/`](./langgraph/README.md) | Python & TypeScript | Complete | Stateful agent graphs, persistence/checkpointing, human-in-the-loop, multi-agent patterns |
| **LlamaIndex** | [`llamaindex/`](./llamaindex/README.md) | Python & TypeScript | Complete | Document ingestion, indexing, query engines, agents, workflows, and Python/TS parity |
| **AI in Applications** | [`ai-in-applications/`](./ai-in-applications/README.md) | Python & TypeScript | Complete | Hexagonal 13-port integration, single & multi-tool wiring, bridging, blueprints, ADRs |

> **Note on Removed/Planned Tracks:** Dedicated standalone folders such as `rag/`, `deep-learning/`, `nlp/`, `computer-vision/`, `llm-fundamentals/`, `ai-agents/`, `fine-tuning/`, `multimodal/`, `llmops/`, and `ai-safety/` are not part of this rebuilt core. Conceptual ML theory lives in [`07-cs-fundamentals/machine-learning-core/`](../07-cs-fundamentals/machine-learning-core/README.md), and backend model serving lives in [`03-backend/fastapi/16-ai-and-ml-serving/`](../03-backend/fastapi/16-ai-and-ml-serving/README.md).

---

## 2. How the Tracks Relate

```mermaid
flowchart TD
    PY[01-languages/python] --> ML[machine-learning/ Python]
    TS[01-languages/typescript] --> LC[langchain/ Python + TS]
    PY --> LC
    LC --> LG[langgraph/ Python + TS]
    LC --> LI[llamaindex/ Python + TS]
    ML --> SERVE[03-backend/fastapi/16-ai-and-ml-serving]
    LG --> SERVE
    LI --> SERVE
    CS[07-cs-fundamentals/machine-learning-core] -. theory .-> ML
```

---

## 3. How to Read Notes in This Section

### Reading an ML Model Card (`_templates/model-card-template.md`)
- Every model note in `machine-learning/` is an **instruction card** rather than a 200-line boilerplate script.
- Shared preprocessing, model registry, evaluation, hyperparameter tuning, explainability, and model serialization live **once** in the toolkit notes.
- Each model card states **what it is, when to use/avoid it, data it needs, at most one 5-line toolkit call, what it produces, hyperparameters, pitfalls, comparison, and interview questions**.

### Reading a Dual-Language Framework Note (`_templates/framework-note-template.md`)
- Notes in `langchain/`, `langgraph/`, and `llamaindex/` teach the **concept first** in language-neutral terms.
- Shared environment setup, provider interfaces (`Protocol`/`ABC` in Python, `interface` in TypeScript), and fake/mock models live **once** in each track's `00-setup/` module.
- Every note then shows the minimal **Python** and **TypeScript** implementations side by side, followed by a **differences & parity table**, caching/queue guidance (Redis), pitfalls, and interview questions.

---

## 4. Navigation & Governance

- **[INDEX.md](./INDEX.md)** — Complete file and track index.
- **[ROADMAP.md](./ROADMAP.md)** — Role-based learning paths with time estimates.
- **[GLOSSARY.md](./GLOSSARY.md)** — Seed AI/ML & LLM engineering terms.
- **[CONTRIBUTING.md](./CONTRIBUTING.md)** — Markdown-only rules, templates, and verification workflow.
- **[AI_CONVENTIONS.md](./AI_CONVENTIONS.md)** — Authoring standards and 20-point rubric.
