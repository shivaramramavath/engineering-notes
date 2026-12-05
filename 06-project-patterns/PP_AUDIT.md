# `06-project-patterns/` — Phase 1 Audit (`PP_AUDIT.md`)

**Audit Date:** 2026-12-05  
**Scope:** Existing `06-project-patterns/auth/` (51 notes across 9 modules) vs Target Pattern Library & Pseudocode Conventions.

---

## 1. Executive Summary

- **Existing Content**: `06-project-patterns/auth/` contains **51 well-written Markdown notes** across `00-setup` through `08-hardening`.
- **Missing Structural Files**:
  - No `README.md` at `06-project-patterns/`, `06-project-patterns/auth/`, or any of the 9 `auth/*/` modules.
  - No `INDEX.md`, `ROADMAP.md`, `GLOSSARY.md`, `CONTRIBUTING.md`, `LICENSE`, `PP_CONVENTIONS.md`, or `_templates/`.
  - Missing pattern families: `data-access/`, `consistency-and-concurrency/`, `api-patterns/`, `async-and-caching/`, `frontend/`, `end-to-end-flows/`, `anti-patterns-and-decisions/`, `interview/`, `cheatsheets/`.
- **Convention Violations in Existing `auth/` Notes**:
  - **46 of 51 notes** contain real-language/framework code fences (`js`, `jsx`, `bash`, `json`, `yaml`, `lua`, `http`) instead of `pseudo`, `sql`, `redis`, `mermaid`, `text`.
  - Several notes reference specific Node.js/Express/MongoDB/Mongoose/npm packages (`npm i argon2`, `libuv thread pool`, `MongoDB`, `express`, `ioredis`) rather than language-neutral interfaces (`UserRepository`, `TokenStore`, `Hasher`, `Cache`).
  - Missing template sections: metadata tables, TOC, trace tables (for concurrency notes like `03-tokens/05-atomic-rotation-lua.md`), round-trip counts, failure-mode tables, test checklists, interview Q&As, and worked exercises.

---

## 2. Inventory of Existing `auth/` Notes (51 Files)

| Module | File | Lines | Non-Allowed Fences | Status | Primary Issues |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `00-setup` | `00-project-setup.md` | 154 | `bash`, `json`, `js` | Needs conversion | Node/npm/Express setup code -> language-neutral architecture & ports setup |
| `00-setup` | `01-env-and-secrets.md` | 165 | `bash`, `js` | Needs conversion | Node `process.env` / `.env` scripts -> config boundary pseudocode |
| `00-setup` | `02-dev-tooling.md` | 141 | `yaml`, `bash`, `js` | Needs conversion | Docker/npm tooling -> concept + datastore verification overview |
| `01-fundamentals` | `00-authn-vs-authz.md` | 106 | `js` | Needs conversion | JS middleware snippet -> `pseudo` + sequence diagram |
| `01-fundamentals` | `01-credential-types.md` | 99 | `bash` | Needs conversion | `bash` curl snippets -> `text` / `pseudo` |
| `01-fundamentals` | `02-threat-model.md` | 101 | *(none)* | Needs template align | Concept good; add metadata, TOC, checklist |
| `01-fundamentals` | `03-crypto-primitives.md` | 135 | `js` | Needs conversion | Node `crypto` API -> `Hasher`/`Crypto` interface pseudocode |
| `01-fundamentals` | `04-data-ownership.md` | 119 | *(none)* | Needs template align | Concept good; add metadata, constraints, checklist |
| `02-passwords` | `00-hashing-argon2id.md` | 140 | `bash`, `js` | Needs conversion | `npm i argon2`, Node `libuv`, MongoDB refs -> `Hasher` interface + OWASP params |
| `02-passwords` | `01-password-policy.md` | 130 | `js` | Needs conversion | JS validation -> `pseudo` + breach-check interface |
| `02-passwords` | `02-register-and-login.md` | 181 | `js` | Needs conversion + race fix | Check-then-insert signup risk -> highlight one-DB-hit `ON CONFLICT` |
| `02-passwords` | `03-password-change-and-reset.md` | 206 | `js` | Needs conversion | JS snippets -> `pseudo` + atomic token consumption cross-link |
| `03-tokens` | `00-secure-random-tokens.md` | 106 | `js` | Needs conversion | `crypto.randomBytes` -> `TokenGenerator` interface |
| `03-tokens` | `01-token-hashing.md` | 135 | `js` | Needs conversion | Node `crypto.createHash` -> `pseudo` |
| `03-tokens` | `02-jwt-access-tokens.md` | 187 | `json`, `bash`, `js` | Needs conversion | `jsonwebtoken` code -> `pseudo` + `alg` confusion & revocation notes |
| `03-tokens` | `03-opaque-tokens.md` | 126 | `js` | Needs conversion | JS -> `pseudo` + `TokenStore` interface |
| `03-tokens` | `04-refresh-token-rotation.md` | 187 | `js` | Needs conversion | JS -> `pseudo` + trace table |
| `03-tokens` | `05-atomic-rotation-lua.md` | 182 | `lua`, `js` | Needs conversion | Raw Lua + Node `fs.readFileSync` -> `redis` / `pseudo` CAS + trace table |
| `03-tokens` | `06-token-storage.md` | 168 | `js` | Needs conversion | JS cookie/localStorage -> `pseudo` + trade-off table |
| `03-tokens` | `07-jwt-algorithms-and-keys.md` | 201 | `js`, `bash` | Needs conversion | OpenSSL bash + `jose` JS -> `text` + `pseudo` |
| `03-tokens` | `08-email-verification-tokens.md` | 145+ | `js` | Needs conversion | JS -> `pseudo` + `DELETE RETURNING` atomic consume |
| `03-tokens` | `09-reset-tokens.md` | 140+ | `js` | Needs conversion | JS -> `pseudo` + uniform timing response |
| `04-sessions` | `00-06` (7 files) | ~130-190 ea | `js`, `http`, etc. | Needs conversion | Express/Redis/cookie JS -> `SessionStore` interface `pseudo` + `redis` |
| `05-mfa` | `00-05` (6 files) | ~157-288 ea | `js`, `bash` | Needs conversion | Speakeasy/SimpleWebAuthn JS -> `pseudo` + WebAuthn flow |
| `06-oauth` | `00-06` (7 files) | ~169-299 ea | `js`, `jsx`, `http`, `json` | Needs conversion | `00` has no bad fences; `01`–`06` need `pseudo` + PKCE/OAuth 2.1 alignment |
| `07-authorization` | `00-02` (3 files) | ~198-328 ea | `js` | Needs conversion | Express middleware JS -> `PolicyEngine` interface `pseudo` |
| `08-hardening` | `00-05` (6 files) | ~225-327 ea | `js`, `lua`, `http`, `bash`, `json` | Needs conversion | Express/Lua/JSON -> `pseudo`, `redis`, `text` |

---

## 3. Accuracy & Security Audit Findings

1. **Check-Then-Insert in Signup (`02-passwords/02-register-and-login.md`)**: Needs explicit one-DB-hit `INSERT ... ON CONFLICT DO NOTHING RETURNING` (and note that `DO NOTHING` returns 0 rows on conflict) plus a trace table showing the naive `SELECT` → `INSERT` race.
2. **Lua / Node Coupling (`03-tokens/05-atomic-rotation-lua.md`)**: Concept is sound (single-threaded atomic compare-and-swap in Redis), but raw Lua + `ioredis` JS violates the pseudocode-only rule. Keep the concept intact, express the script as `redis` / `pseudo` CAS, and add a naive vs fixed trace table.
3. **Argon2id & MongoDB/libuv (`02-passwords/00-hashing-argon2id.md`)**: OWASP minimum parameters (19 MiB, t=2, p=1) are already noted accurately; remove Node `libuv` and MongoDB-specific wording in favor of generic thread-pool/datastore capacity math.
4. **OAuth 2.1 & Account Linking (`06-oauth/`)**: Ensure PKCE is noted as required for *all* clients under OAuth 2.1, and add dedicated notes for atomic OAuth get-or-create and account-linking takeover defenses.
5. **Gap Against Target Structure**: Missing 9 pattern families (`data-access`, `consistency-and-concurrency`, `api-patterns`, `async-and-caching`, `frontend`, `end-to-end-flows`, `anti-patterns-and-decisions`, `interview`, `cheatsheets`), 2 new `auth` modules (`09-account-lifecycle`, `10-advanced-flows`), plus 7 new `auth` notes in `02-passwords`, `03-tokens`, `06-oauth`, and all root/module READMEs & governance files.
