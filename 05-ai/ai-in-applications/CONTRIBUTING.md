# Contributing to `ai-in-applications/` (`CONTRIBUTING.md`)

> Authoring, architectural, and verification standards for all notes and blueprints in `05-ai/ai-in-applications/`. Read [`AIA_CONVENTIONS.md`](./AIA_CONVENTIONS.md) and [`AIA_FACTS.md`](./AIA_FACTS.md) before writing.

---

## 1. Non-Negotiable Rules

1. **Markdown-Only Inside Repo:** Never create `.py`, `.ts`, `.js`, or `.json` files inside `05-ai/ai-in-applications/`. Executable code, contract tests, and verification scripts live in `E:\Learning\AIA-scratch\`.
2. **Integration, Not Re-Teaching:** Do not re-teach scikit-learn, LangChain LCEL, LangGraph `StateGraph`, or LlamaIndex `VectorStoreIndex` fundamentals. Link to [`../machine-learning/README.md`](../machine-learning/README.md), [`../langchain/README.md`](../langchain/README.md), [`../langgraph/README.md`](../langgraph/README.md), and [`../llamaindex/README.md`](../llamaindex/README.md), and focus on **ports, adapters, HTTP/queue boundaries, failure modes, and evaluation**.
3. **13-Port Rule:** All code examples must target the **13 shared ports** (`LLMClient`, `Embedder`, `VectorStore`, `Retriever`, `Reranker`, `Predictor`, `FeatureExtractor`, `Tool`, `AgentRunner`, `Cache`, `Queue`, `Tracer`, `DocumentStore`) defined once in [`00-foundations/04-shared-interfaces-in-python-and-typescript.md`](./00-foundations/04-shared-interfaces-in-python-and-typescript.md) and backed by fake adapters in [`00-foundations/05-fake-adapters-and-contract-tests.md`](./00-foundations/05-fake-adapters-and-contract-tests.md).
4. **Dual-Language Wiring Rule:** Every pattern (`01`–`04`) and blueprint (`05`) must provide both **Python (FastAPI)** and **TypeScript (Express/NestJS + Next.js App Router)** wiring. Classical ML (`Predictor`) is Python-only; in TypeScript backends it runs behind a Python HTTP/gRPC/queue service or `onnxruntime-node` where verified.
5. **No Repeated Boilerplate & No Hard-Coded Model IDs:** Never repeat `pip install`, `npm install`, or `.env` loading outside `00-foundations/`. Always read `MODEL_NAME` from environment configuration or inject a fake adapter.
6. **Do Not Manually Edit Tracking Files:** Never modify `LICENSE`, `AIA_PROGRESS.md`, `AIA_SCORES.md`, or `AIA_FINAL_REPORT.md` unless explicitly instructed by the track maintainer.

---

## 2. Templates & Required Sections

- **Pattern Notes (`01`–`04`):** Must follow [`../_templates/pattern-note-template.md`](../_templates/pattern-note-template.md) and include:
  1. Component-Choice & Role Table
  2. Mermaid Architecture / Data-Flow Diagram
  3. Interfaces Used (Ports)
  4. Python Implementation (FastAPI)
  5. TypeScript Implementation (Express / NestJS / Next.js)
  6. Python vs. TypeScript Differences & Language Bridging
  7. Failure Modes Table
  8. Test Plan
  9. Observability, Caching & Cost Control (Redis + OpenTelemetry `gen_ai.*`)
  10. `<details>` Interview Questions
  11. Verified Further Reading links & `**Navigation:**` footer
- **Blueprints (`05-blueprints/`):** Must follow [`../_templates/blueprint-template.md`](../_templates/blueprint-template.md).

---

## 3. Verification Workflow (`E:\Learning\AIA-scratch\`)

All runnable snippets must be tested in `E:\Learning\AIA-scratch\` before pasting outputs into Markdown:

- **Python:** Run with `E:\Learning\AIA-scratch\py\.venv\Scripts\python.exe` (or `pytest`).
- **TypeScript:** Run with `node --experimental-strip-types`, `npx vitest`, or `npx tsc --noEmit`.
- **Honest Output Labeling:**
  - Paste real observed outputs.
  - Mark code requiring live external services (Redis, BullMQ, arq, Postgres, gRPC, OTLP collector) as `"unverified (requires external service)"`.
  - Label any latency, throughput, or cache-hit numbers measured on fake adapters as `"indicative only"`.

---

## 4. Navigation & Hygiene Checklist

- [ ] Every folder has a `README.md`.
- [ ] Every note ends with a `**Navigation:**` footer.
- [ ] Zero unfinished placeholders or broken links.
- [ ] All relative `.md` links resolve to existing files.
- [ ] Security notes reference OWASP LLM Top 10 2025/2026 (`LLM01:2026` Prompt Injection, `LLM03:2026` Excessive Agency) where applicable.

---

**Navigation:** [← README](./README.md) · [Index](./INDEX.md) · [Roadmap](./ROADMAP.md) · [Glossary](./GLOSSARY.md)
