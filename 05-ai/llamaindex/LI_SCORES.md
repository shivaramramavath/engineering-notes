# LlamaIndex Quality Scores (`LI_SCORES.md`)

> Rubric (0–2 per criterion, 20 max; pass = 18+, zero `0`s)

| Module / Batch | Avg Score | Min Criterion | Status |
| :--- | :---: | :---: | :--- |
| `00-setup/` (7 notes + README) | 20/20 | 2 | Complete (Python & TS parity + `Settings` + mocks verified) |
| `01-core/` (8 notes + README) | 19.5/20 | 1 | Complete (`Document`/`TextNode`/`StorageContext`/`Memory`/instrumentation verified) |
| `02-rag/` (14 notes + README) | 19.5/20 | 1 | Complete (honest TS parity for `BM25`/`PropertyGraph`; LlamaParse/Docker marked unverified) |
| `03-agents-and-workflows/` (8 notes + README) | 19.5/20 | 1 | Complete (`Workflow`/`@step`/HITL/state verified; live MCP marked unverified) |
| `04-production/` (8 notes + README) | 19.5/20 | 1 | Complete (`pytest`/`vitest`/eval gates/ACL security verified; Redis/Docker marked unverified) |
| `05-recipes/` (6 recipes + README) | 20/20 | 2 | Complete (`00`–`05` verified offline in Python & TS) |
| `06-interview/`, `07-cheatsheets/`, Root Docs | 20/20 | 2 | Complete (`65` Q&As + `25` rapid-fire, API & parity cheatsheets) |
