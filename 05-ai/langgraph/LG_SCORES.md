# LangGraph Quality Scores (`LG_SCORES.md`)

> Rubric (0–2 per criterion, 20 max; pass = 18+, zero `0`s)

| Module / Batch | Avg Score | Min Criterion | Status |
| :--- | :---: | :---: | :--- |
| `00-setup/` (7 notes + README) | 20/20 | 2 | Complete (Python & TS verified offline) |
| `01-core/` (11 notes + README) | 20/20 | 2 | Complete (Python & TS verified offline, incl. `CachePolicy` & `defer=True`) |
| `02-agents/` (6 notes + README) | 19.5/20 | 1 | Complete (`ToolNode`, streaming modes verified; live MCP marked unverified) |
| `03-persistence-and-memory/` (9 notes + README) | 19.5/20 | 1 | Complete (`InMemorySaver`, `SqliteSaver`, `interrupt`/`Command(resume=...)` verified; Postgres/Redis marked unverified) |
| `04-patterns/` (10 notes + README) | 19.5/20 | 1 | Complete (subgraphs, supervisor, swarm, `Send` map-reduce verified; live Redis marked unverified) |
| `05-production/` (9 notes + README) | 19.5/20 | 1 | Complete (traj tests, security, MIT vs Elastic License 2.0 verified; external services marked unverified) |
| `06-recipes/` (7 recipes + README) | 20/20 | 2 | Complete (`00`–`06` verified offline in Python & TS) |
| `07-interview/`, `08-cheatsheets/`, Root Docs | 20/20 | 2 | Complete (`65` `<details>` Q&As + `25` rapid-fire) |
