# `06-project-patterns/` — Master Execution Plan (`PP_PLAN.md`)

**Execution Order (by Priority):**
1. **Batch 1 (Root Governance & Templates)**: `README.md`, `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`, `LICENSE` (copied from `08-solid-design-patterns/LICENSE`), `_templates/`, lint script `lint_pp.js`, and backup of original `auth/` notes into `_trash-review/auth-originals/`.
2. **Batch 2 (`auth/` Conversion — Modules `00`–`04`)**: Convert all 29 notes in `00-setup` through `04-sessions` to `pseudo`/`sql`/`redis`/`mermaid`/`text` only, fix audit issues (e.g., `02-passwords/02-register-and-login.md` one-DB-hit signup, `03-tokens/05-atomic-rotation-lua.md` pseudocode+CAS+trace table), add 3 new notes (`single-statement-signup-check-and-create`, `login-in-one-query-with-lockout-fields`, `constant-time-and-uniform-responses`, `atomic-one-time-token-consumption`, `atomic-refresh-rotation-as-compare-and-swap`), add module `README.md`s.
3. **Batch 3 (`auth/` Conversion & Extension — Modules `05`–`10`)**: Convert 22 notes in `05-mfa` through `08-hardening`, add `06-oauth/get-or-create-user-and-link-identity-in-one-statement.md`, `06-oauth/account-linking-takeover-defences.md`, new modules `09-account-lifecycle/` (5 notes + README) and `10-advanced-flows/` (6 notes + README), plus `auth/README.md`.
4. **Batch 4 (`data-access/` — Priority 2)**: 7 modules (`00-foundations` through `06-datastore-variants`, 42 notes + READMEs) with SQLite 3.50.4 scratch validation & two-connection race reproductions.
5. **Batch 5 (`consistency-and-concurrency/` — Priority 3)**: 5 modules (`00-foundations` through `04-workflows`, 27 notes + READMEs) with trace tables & round-trip counts.
6. **Batch 6 (`frontend/` — Priority 4)**: 6 modules (`00-foundations` through `05-resilience-and-performance`, 38 notes + READMEs) with UI state-machine diagrams + backend contract pairings.
7. **Batch 7 (`end-to-end-flows/` — Priority 5)**: 19 end-to-end flow notes + README using `flow-template.md`.
8. **Batch 8 (`api-patterns/` — Priority 6)**: 4 modules (`00-foundations` through `03-cross-cutting`, 26 notes + READMEs).
9. **Batch 9 (`async-and-caching/` — Priority 7)**: 5 modules (`00-foundations` through `04-realtime`, 30 notes + READMEs) highlighting Redis write-behind for non-urgent DB updates.
10. **Batch 10 (`anti-patterns-and-decisions/`, `interview/`, `cheatsheets/` — Priority 8)**: 17 anti-pattern/decision notes, 11 interview guides/design cases, 7 numbered cheatsheets + READMEs.
11. **Batch 11 (Phase 4 Full Verification, Cross-Links & Final Report)**: Run `lint_pp.js` across entire `06-project-patterns/`, fix any failures, update `INDEX.md`, `GLOSSARY.md`, `ROADMAP.md`, `README.md`, regenerate `tree.txt`, write `PP_FINAL_REPORT.md`, final commit.
