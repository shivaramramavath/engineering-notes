# Contributing to `05-ai/`

> All contributions to `05-ai/` must follow the Markdown-only, zero-boilerplate, and scratch-verification rules below.

---

## 1. Core Rules

1. **Markdown-Only:** Only `.md` files (plus `LICENSE`) are permitted under `05-ai/`. Never commit `.py`, `.ts`, `.js`, `.ipynb`, `.json`, or `examples/` directories inside `05-ai/`.
2. **Templates Required:** Use the matching template from [`_templates/`](./_templates/concept-template.md):
   - ML algorithm notes -> [`model-card-template.md`](./_templates/model-card-template.md)
   - LangChain / LangGraph / LlamaIndex notes -> [`framework-note-template.md`](./_templates/framework-note-template.md)
   - Concept notes -> [`concept-template.md`](./_templates/concept-template.md)
   - End-to-end patterns -> [`recipe-template.md`](./_templates/recipe-template.md)
3. **Zero Repeated Boilerplate:** Put environment setup, provider interfaces (`Protocol`/`ABC`, `interface`), fake/mock models, and ML toolkit helpers in the track's setup/toolkit notes and link to them.
4. **Scratch Verification:** Run all code snippets in `E:\Learning\AI-scratch\` (outside the repo) and paste real outputs. Anything requiring an API key, Docker, or GPU that cannot be run must be marked `"unverified"` and logged in `<PREFIX>_BLOCKERS.md`.
5. **Quality Gate:** Score every note in `<PREFIX>_SCORES.md` against the 20-point rubric in [`AI_CONVENTIONS.md`](./AI_CONVENTIONS.md) (minimum passing score: **18/20**, zero `0`s).
