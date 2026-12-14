# `05-ai/` Structure Plan (`AI_PLAN.md`)

> Master tree, priority order, and batch schedule for `ai-00-structure`.

## 1. Target Tree

```text
05-ai/
├── LICENSE
├── README.md
├── INDEX.md
├── ROADMAP.md
├── GLOSSARY.md
├── CONTRIBUTING.md
├── AI_CONVENTIONS.md
├── AI_FACTS.md
├── AI_DECISIONS.md
├── AI_AUDIT.md
├── AI_CHANGELOG.md
├── AI_PLAN.md
├── AI_PROGRESS.md
├── AI_BLOCKERS.md
├── AI_SCORES.md
├── AI_FINAL_REPORT.md
├── _templates/
│   ├── concept-template.md
│   ├── model-card-template.md
│   ├── framework-note-template.md
│   └── recipe-template.md
├── machine-learning/
│   └── README.md
├── langchain/
│   └── README.md
├── langgraph/
│   └── README.md
└── llamaindex/
    └── README.md
```

## 2. Batch Order (By Priority)

- **Batch 1 — Link Repair & Governance:** Fix `01-languages/python/PY_COMPLETION_PLAN.md`, write `AI_CONVENTIONS.md`, `AI_FACTS.md`, `AI_DECISIONS.md`, `AI_AUDIT.md`, `AI_CHANGELOG.md`, `AI_PLAN.md`, `AI_PROGRESS.md`, `AI_BLOCKERS.md`, `AI_SCORES.md`, `LICENSE`.
- **Batch 2 — Templates (`_templates/`):** `concept-template.md`, `model-card-template.md`, `framework-note-template.md`, `recipe-template.md`.
- **Batch 3 — Root Docs:** `README.md`, `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`.
- **Batch 4 — Track Scaffolds & Verification:** `machine-learning/README.md`, `langchain/README.md`, `langgraph/README.md`, `llamaindex/README.md`, repo-wide link check, `tree.txt`, `AI_FINAL_REPORT.md`.

## 3. Cross-Link Plan

- `01-languages/python/` -> `05-ai/machine-learning/README.md`
- `03-backend/fastapi/16-ai-and-ml-serving/` <-> `05-ai/machine-learning/`, `05-ai/langchain/`
- `03-backend/nestjs/05-advanced/08-ai-and-llm/` <-> `05-ai/langchain/`, `05-ai/langgraph/`
- `07-cs-fundamentals/machine-learning-core/` <-> `05-ai/machine-learning/README.md`
- `06-project-patterns/` <-> `05-ai/README.md` (Redis caching, queues, idempotency, interfaces)
