# Contributing to `06-project-patterns/`

1. Follow [PP_CONVENTIONS.md](./PP_CONVENTIONS.md) strictly: **Concept + Pseudocode Only**.
2. Allowed code-fence tags only: `pseudo`, `sql`, `redis`, `mermaid`, `text`.
3. Every concurrency or one-database-hit note must include: Naive vs Fixed pseudocode, Trace Tables, Round-Trip Count, Data Model Constraints, and Failure Modes Table.
4. Use [\_templates/pattern-template.md](./_templates/pattern-template.md) for pattern notes and [\_templates/flow-template.md](./_templates/flow-template.md) for end-to-end flows.
5. Never invent syntax, RFCs, or guarantees; verify against official docs or local SQLite scratch validation.
