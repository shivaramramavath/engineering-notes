# AI Curriculum Conventions (`05-ai/`)

> Authoring standard for all tracks under `05-ai/` (`machine-learning`, `langchain`, `langgraph`, `llamaindex`), aligned with `01-languages/typescript/` and `03-backend/fastapi/`.

---

## 1. Repository & File Rules

1. **Markdown-Only Discipline:** Every deliverable inside `05-ai/` is a `.md` file (except `LICENSE`). Zero `.py`, `.ts`, `.js`, `.ipynb`, or `.json` files inside `05-ai/`.
2. **Code in Fenced Blocks:** All code lives inside fenced blocks with explicit language tags (`python`, `typescript`, `bash`, `mermaid`, `text`, `json`). Multi-file examples include the file path in a comment on the first line.
3. **No Repeated Boilerplate:** Environment setup, provider interfaces (`Protocol`/`ABC` in Python; `interface` in TypeScript), fake/mock models, and toolkit helpers are written **once** in setup/toolkit notes and linked from everywhere else.
4. **Directory Naming:**
   - Top-level tracks: unnumbered kebab-case (`machine-learning/`, `langchain/`, `langgraph/`, `llamaindex/`).
   - Modules inside each track: `NN-kebab-case/` starting at `00-setup/`.
   - Notes inside each module: `NN-kebab-case.md` starting at `00-`.
   - Every folder has a `README.md`.
5. **Interfaces & Caching:** Replaceable components (LLM providers, vector stores, embedders, model registries, caches) sit behind interfaces (`Protocol`/`ABC` or `interface`). Caching and non-urgent background work default to Redis / Redis-backed queues.
6. **Version Tagging & Verified URLs:** Tag features with the version they appeared in; Further Reading sections contain verified official documentation URLs only.
7. **Honest Verification:** Never fake outputs. Anything requiring an API key, Docker, or GPU that is unavailable in scratch verification is marked `"unverified"` in the note and logged in `<PREFIX>_BLOCKERS.md`.

---

## 2. Templates (`_templates/`)

- [`concept-template.md`](./_templates/concept-template.md) — General 13-section AI/ML concept note.
- [`model-card-template.md`](./_templates/model-card-template.md) — ML algorithm instruction card (what it is, when to use, data it needs, how to use it, what it produces, hyperparameters, evaluation, pitfalls, comparison, interview questions).
- [`framework-note-template.md`](./_templates/framework-note-template.md) — Dual-language (`Python` + `TypeScript`) framework note for LangChain, LangGraph, and LlamaIndex.
- [`recipe-template.md`](./_templates/recipe-template.md) — End-to-end pattern/workflow recipe.

---

## 3. Quality Rubric (20 Points)

Scored in `AI_SCORES.md` (passing score: **18+/20**, zero `0`s):
1. Template conformance (0–2)
2. Accuracy verified against official docs (0–2)
3. Clear explanation: what, why, intuition (0–2)
4. Correct, minimal, runnable code verified in scratch (0–2)
5. No repeated boilerplate (0–2)
6. Real verified output where output is shown (0–2)
7. Pitfalls and best practices table (0–2)
8. Comparison / when-to-use guidance (0–2)
9. Interview questions with answers & exercises with solutions (0–2)
10. Writing quality, consistent terms, valid relative links & Prev/Next footer (0–2)
