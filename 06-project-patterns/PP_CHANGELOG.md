# `06-project-patterns/` — Changelog (`PP_CHANGELOG.md`)

All conversions, verified corrections, and newly authored pattern families are logged here.

## Batch 2 — `auth/` Modules `00-setup` through `04-sessions`
- Converted all 29 existing notes in `00-setup`–`04-sessions` from `js`/`bash`/`json`/`yaml`/`lua`/`http` fences to `pseudo`/`redis`/`text` only, removing `import`/`require` and framework names.
- Fixed broken relative links in `00-setup/00`, `01`, `02` and `03-tokens/07`.
- Added 5 module `README.md` files (`00-setup` through `04-sessions`) and 5 new notes (`02-passwords/04`–`06` and `03-tokens/10`–`11`) with Trace Tables, Round-Trip counts, and SQLite 3.50.4 observed race/fix outputs.

## Batch 3 — `auth/` Modules `05-mfa` through `10-advanced-flows`
- Added `auth/README.md` and module `README.md`s for `05-mfa` through `10-advanced-flows`.
- Fixed broken relative links in `07-authorization/02` and `08-hardening/05`.
- Added `06-oauth/07-get-or-create-user-and-link-identity-in-one-statement.md`, `06-oauth/08-account-linking-takeover-defences.md`, `09-account-lifecycle/` (5 notes), and `10-advanced-flows/` (6 notes).

## Batch 4 — `data-access/` (Modules `00`–`06`)
- Authored all 7 modules of `data-access/` (42 notes + 8 `README.md`s) covering one-database-hit creates, expression updates, guarded counters, `SKIP LOCKED`, leases, keyset pagination, soft-delete partial indexes, transactions, and 6 datastore variant guides.
- Verified core SQL patterns and reproduced check-then-act & lost-update races locally on **SQLite 3.50.4** (`validate_data_access.py`).

## Batch 5 — `consistency-and-concurrency/` (Modules `00`–`04`)
- Authored all 5 modules of `consistency-and-concurrency/` (27 notes + 6 `README.md`s) covering race catalogue, idempotency keys (`409`/`422`), locking & fencing tokens, rate limiting/inventory/seat holds/double-spend, and Saga/Outbox/Inbox/reconciliation workflows.

## Batch 6 — `frontend/` (Modules `00`–`05`)
- Authored all 6 modules of `frontend/` (38 notes + 7 `README.md`s) covering state taxonomy, UI state machines, SWR/cancellation, optimistic updates with `409`/`412` & `Idempotency-Key`, single-flight token refresh, PKCE, realtime WS/SSE, and UI resilience/a11y.

## Batch 7 — `end-to-end-flows/` (19 Flows)
- Authored `end-to-end-flows/README.md` and all 19 end-to-end full-stack flow notes (`00`–`18`).

## Batch 8 — `api-patterns/` (Modules `00`–`03`)
- Authored all 4 modules of `api-patterns/` (26 notes + 5 `README.md`s).

## Batch 9 — `async-and-caching/` (Modules `00`–`04`)
- Authored all 5 modules of `async-and-caching/` (30 notes + 6 `README.md`s), including Redis write-behind for non-urgent DB updates, stampede protection, and realtime transport patterns.

## Batch 10 — `anti-patterns-and-decisions/`, `interview/`, `cheatsheets/`
- Authored `anti-patterns-and-decisions/` (17 notes + README), `interview/` (6 guides + README), and `cheatsheets/` (7 sheets + README).

## Batch 12 — Full 19-Section Template + JavaScript Reference Override
- Updated `_templates/pattern-template.md` and `PP_CONVENTIONS.md` to include `## 5. Pseudocode & JavaScript Implementation` with clean ES2024+ `js` code and step-by-step explanations.
- Upgraded all **287** pattern notes in `06-project-patterns/` to the complete 19-section template (`## 1. Problem` through `## 19. Further Reading`, TOC, Mermaid diagrams, JS naive & fixed code + explanation, SQL data models, Naive vs Fixed trace tables, round trips, failure modes, security notes, 6-datastore variant tables, test checklists, interview Q&As, worked exercises, and `Previous | Section Index | Next` footers).
- Re-ran `lint_pp.js`: **287** pattern notes checked, **0** errors.
