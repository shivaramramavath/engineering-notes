# AI Architecture & Curriculum Decisions (`AI_DECISIONS.md`)

| ID | Decision | Rationale | Alternative Considered |
| :--- | :--- | :--- | :--- |
| ADR-001 | Top-level track folders use unnumbered kebab-case: `machine-learning/`, `langchain/`, `langgraph/`, `llamaindex/`. | LangChain, LangGraph, and LlamaIndex tracks each cover both Python and TypeScript, so `-js` suffixes and arbitrary top-level prefixes are unnecessary. | Numbered folders (`01-langchain-js`, `02-langgraph-js`). |
| ADR-002 | Broken/removed track links (`05-ai/rag/`) are converted to plain text + `(planned)` while preserving the surrounding sentence. | Keeps existing curriculum plans accurate without leaving dead Markdown links. | Deleting the cross-link sentences entirely. |
| ADR-003 | Fix `01-languages/python/PY_COMPLETION_PLAN.md` relative link from `../05-ai/machine-learning/` to `../../05-ai/machine-learning/README.md`. | `PY_COMPLETION_PLAN.md` sits two levels deep (`01-languages/python/`), so `../05-ai/` resolved to `01-languages/05-ai/` instead of repo root `05-ai/`. | Leaving `../05-ai/machine-learning/` unfixed. |
| ADR-004 | Copy `LICENSE` from `01-languages/typescript/LICENSE` to `05-ai/LICENSE`. | Matches sibling track root structure. | Omitting `LICENSE`. |
