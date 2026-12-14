# AI in Applications Conventions (`AIA_CONVENTIONS.md`)

> Authoring standards for `05-ai/ai-in-applications/`, extending [`../AI_CONVENTIONS.md`](../AI_CONVENTIONS.md).

---

## 1. Core Architectural Rule: Integration, Not Re-Teaching

1. **Link Tool Fundamentals, Show Only Wiring:** Do not re-teach scikit-learn, LangChain LCEL, LangGraph `StateGraph`, or LlamaIndex `VectorStoreIndex` basics. Link to [`../machine-learning/README.md`](../machine-learning/README.md), [`../langchain/README.md`](../langchain/README.md), [`../langgraph/README.md`](../langgraph/README.md), and [`../llamaindex/README.md`](../llamaindex/README.md), and focus on ports, adapters, HTTP/queue boundaries, failure modes, and evaluation.
2. **Shared Ports Defined Once:** All 13 ports (`LLMClient`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `Predictor`, `FeatureExtractor`, `Tool`, `AgentRunner`, `Cache`, `Queue`, `Tracer`, `DocumentStore`) and their fake adapters are defined **once** in `00-foundations/04-shared-interfaces-in-python-and-typescript.md` and `05-fake-adapters-and-contract-tests.md`.
3. **Dual-Language Backends:** Python (FastAPI) AND TypeScript (Express/NestJS + Next.js route-handler streaming) in every pattern and blueprint. Classical ML (`Predictor`) is Python-only; in TypeScript backends it runs behind a Python HTTP/gRPC/queue service or `onnxruntime-node` where verified.
4. **Redis Default:** Use Redis for caching (`Cache` port) and Redis-backed queues (`BullMQ` in TS; `arq`/`RQ`/`Celery` in Python) for slow/non-urgent work.
5. **Templates & Lint:**
   - Patterns (`01`–`04`) follow [`../_templates/pattern-note-template.md`](../_templates/pattern-note-template.md) (must include Component-Choice Table, Data-Flow Diagram, Interfaces List, Python + TS Wiring, Failure-Modes Table).
   - Blueprints (`05-blueprints/`) follow [`../_templates/blueprint-template.md`](../_templates/blueprint-template.md).
6. **Markdown-Only Inside Repo:** Zero `.py`, `.ts`, `.js`, `.json` files inside `05-ai/ai-in-applications/`.
