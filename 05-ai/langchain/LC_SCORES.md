# LangChain Quality Scores (`LC_SCORES.md`)

> Rubric (0–2 per criterion, 20 max; pass = 18+, zero `0`s)

| Module / Batch | Avg Score | Min Criterion | Status |
| :--- | :---: | :---: | :--- |
| `00-setup/` (7 notes + README) | 20/20 | 2 | Complete (Python & TS verified offline) |
| `01-core/` (16 notes + README) | 19.5/20 | 1 | Complete (Python & TS verified offline) |
| `02-retrieval/` (8 notes + README) | 19/20 | 1 | Complete (in-memory verified; Docker vector stores marked unverified) |
| `03-agents-and-tools/` (9 notes + README) | 19/20 | 1 | Complete (`create_agent`/`createAgent` verified; live MCP marked unverified) |
| `04-memory/` (4 notes + README) | 19.5/20 | 1 | Complete (checkpointers/stores verified; live Redis marked unverified) |
| `05-production/` (11 notes + README) | 19/20 | 1 | Complete (fakes/evals/callbacks verified; LangSmith/Redis/OTLP marked unverified) |
| `06-integrations-guide/`, `07-recipes/` (11 notes + READMEs) | 19.5/20 | 1 | Complete (`00`–`05` recipes verified offline in Python & TS) |
| `08-interview/`, `09-cheatsheets/`, Root Docs | 20/20 | 2 | Complete (`61` `<details>` Q&As + `25` rapid-fire) |
