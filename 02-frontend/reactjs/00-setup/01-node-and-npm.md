# Node.js and npm

- **Topic**: `00-setup`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Node.js 24.11, npm 11.6
- **Bundle / compiler notes**: Node.js executes build tooling (Vite 8.4, TypeScript 7.0, ESLint 10.16, Vitest 5.1) at dev/CI time; only bundled browser code ships to users.

---

## 1. Concept Overview

React applications do not run raw JSX or TypeScript directly in the browser. Instead, **Node.js** executes your toolchain—dev server, bundler, type-checker, linter, and test runner—while **npm** (or `pnpm`/`yarn`) resolves and locks package versions in `package.json` and `package-lock.json`.

```mermaid
flowchart LR
    A["package.json + lockfile"] -->|npm ci / install| B["node_modules/"]
    B --> C["Vite 8.4 (Dev & Build)"]
    B --> D["TypeScript 7.0 (tsc)"]
    B --> E["ESLint 10.16 + Vitest 5.1"]
    C --> F["dist/ (Browser Bundle)"]
```

In our layered architecture, `package.json` scripts enforce quality gates across all layers (`domain/`, `api/`, `state/`, `model/`, `ui/`) before code ever reaches production.

---

## 2. Key Mechanics & Architecture

### Installing Node.js & Package Managers

- **LTS Release**: Always use an active **LTS** release (Node 22+ or Node 24+). Modern tools like React Router v8 and Vite 8 require Node 22.22+ / 20.19+.
- **Version Managers**: Use `fnm` or `nvm` (`nvm-windows` on Windows) so switching Node versions per repository takes one command.
- **One Package Manager Per Repo**: Pick `npm`, `pnpm`, or `yarn` and never mix them in the same project (mixing creates conflicting lockfiles).

### `package.json`, Semver, and Lockfiles

- **`scripts`**: Named CLI commands executed with `npm run <name>` (`npm test` and `npm start` omit `run`).
- **`dependencies` vs `devDependencies`**: Runtime libraries (`react`, `react-dom`, `zod`, `zustand`) belong in `dependencies`; build/test/lint tools (`vite`, `typescript`, `vitest`, `eslint`) belong in `devDependencies`.
- **Semver (`MAJOR.MINOR.PATCH`)**:
  - `^19.3.0`: Allows minor and patch updates (`>=19.3.0 <20.0.0`).
  - `~7.0.2`: Allows patch updates only (`>=7.0.2 <7.1.0`).
  - `19.3.0`: Exact pin.
- **Lockfile (`package-lock.json`)**: Records exact resolved versions and integrity hashes. **Commit it.** Use `npm ci` in CI pipelines so installs are deterministic and fail if `package.json` and `package-lock.json` diverge.
- **`npx`**: Runs package binaries (`npx tsc --noEmit`, `npx vitest run`) from local `node_modules/.bin` or fetches one-off CLIs without global installs.

### Technical Characteristics Table

| Dimension | Toolchain / Node.js Behavior |
| :--- | :--- |
| **Execution Phase** | Node.js runs **build-time / dev-time** only for SPA React apps; React itself executes in the browser (or SSR server). |
| **Batching Semantics** | N/A at Node CLI level; npm scripts run sequentially (`&&`) or in parallel via tooling. |
| **StrictMode Behavior** | `"type": "module"` in `package.json` enforces strict ES Module resolution in Node (`import`/`export` over `require`). |
| **React Compiler Impact** | `babel-plugin-react-compiler` (React Compiler 1.0) is installed as a `devDependency` and runs inside Node during Vite builds. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Verifying Your Environment

```bash
node --version
npm --version
```

Output (verified in workspace):

```text
v24.11.1
11.6.3
```

### 3.2 Realistic: Production `package.json` for a React 19.3 Layered App

```json
{
  "name": "react-layered-app",
  "private": true,
  "version": "0.1.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "test": "vitest run"
  },
  "dependencies": {
    "react": "^19.3.0",
    "react-dom": "^19.3.0",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.0",
    "@types/react": "^19.0.0",
    "@types/react-dom": "^19.0.0",
    "@vitejs/plugin-react": "^6.0.0",
    "eslint": "^10.16.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "typescript": "^7.0.2",
    "typescript-eslint": "^8.0.0",
    "vite": "^8.4.1",
    "vitest": "^5.1.2"
  }
}
```

### 3.3 Edge Case: `"type": "module"` and Tooling Config Files

When `"type": "module"` is set in `package.json`, Node treats `.js` files as ES Modules. Any legacy CommonJS config tool (such as `.dependency-cruiser.cjs`) must use the `.cjs` extension so Node loads it as CommonJS without throwing `ReferenceError: module is not defined in ES module scope`.

### 3.4 Failure Mode & Fix: `npm install` vs `npm ci` in CI

```bash
# Bad in CI: can silently update package-lock.json or drift
npm install

# Fix in CI: clean, reproducible install from lockfile
npm ci
```

### 3.5 Modern React 19: Installing Layered Architecture Dependencies

```bash
# Runtime packages mapped to layers:
# domain/: zod | api/: @tanstack/react-query | state/: zustand nuqs | model/: react-hook-form
npm install zod @tanstack/react-query zustand nuqs react-hook-form

# Dev/verification packages:
npm install -D vitest @testing-library/react @testing-library/user-event jsdom dependency-cruiser
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Committing `node_modules/` to Git | Hundreds of megabytes of regenerable files pollute diffs and slow clones | Add `node_modules` and `dist` to `.gitignore`; commit `package-lock.json` |
| Deleting `package-lock.json` to "fix" errors | Destroys reproducible dependency resolution and can introduce breaking minor updates | Inspect the conflict, update the specific package, and regenerate cleanly |
| Mixing `npm`, `pnpm`, and `yarn` in one repo | Multiple lockfiles (`package-lock.json`, `pnpm-lock.yaml`) drift out of sync | Enforce one package manager via `packageManager` field or team docs |
| Installing project tools globally (`npm i -g eslint`) | Teammates and CI run different versions than your local machine | Install tools in `devDependencies` and invoke via `npm run` or `npx` |
| Running an outdated Node.js version | Modern Vite 8 / React Router 8 require Node 22+ APIs and ESM support | Manage Node versions with `fnm` or `nvm` and document `.nvmrc` |
| Adding UI/state packages directly inside `domain/` scripts | Couples pure domain logic to framework runtime | Keep `domain/` pure TS; only import `zod` where schema validation lives |

---

## 5. React Internals: Beneath the Abstraction

- **Why `react` and `react-dom` are separate packages**: `react` contains platform-agnostic core primitives (components, hooks, `createElement`, Fiber reconciliation contracts), while `react-dom` provides the browser host renderer (`createRoot`, DOM event delegation, `hydrateRoot`). React Native swaps `react-dom` for native renderers while keeping `react` identical.
- **Development vs Production Builds**: Node tooling (`vite`) injects `process.env.NODE_ENV` (`"development"` vs `"production"`). In dev, React includes `StrictMode` double-invocation, `captureOwnerStack`, and prop/hook warnings; in production, those checks are tree-shaken out.

---

## 6. Performance, Bundling & React Compiler

- **Bundle Size Discipline**: Every package added to `dependencies` potentially enters the user's browser bundle. Before installing a utility library, check whether native browser/JS APIs (`Intl.DateTimeFormat`, `structuredClone`, `crypto.randomUUID()`) already solve the problem.
- **Tree-Shaking**: Prefer ESM-native packages (`zod/mini`, `motion/react`) so Vite 8.4's Rolldown bundler eliminates unused exports.
- **React Compiler 1.0**: Installed as a build-time dev dependency; adds zero runtime overhead to `dependencies` while automatically memoizing components during `vite build`.

---

## 7. Accessibility (a11y) & Usability

- Install `axe-core` (or `vitest-axe`) and `@testing-library/user-event` in `devDependencies` so keyboard navigation and ARIA compliance are tested in CI via `npm test`.
- Keep `.env.local` out of Git (in `.gitignore`) and provide an `.env.example` so new contributors have a frictionless onboarding experience.

---

## 8. Testing & Verification Patterns

```json
{
  "scripts": {
    "verify": "npm run typecheck && npm run lint && npm run test && npm run build"
  }
}
```

Running a single `npm run verify` script in CI ensures:
1. `tsc --noEmit` catches type errors across `domain/`, `api/`, `state/`, `model/`, `ui/`.
2. `eslint src` enforces React Hooks, Compiler rules, and layer import boundaries.
3. `vitest run` executes unit, `renderHook`, and props-only UI tests.
4. `vite build` verifies production bundling succeeds.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Node 12–16 era; Webpack/CRA dominant | `ReactDOM.render` entry point; legacy CommonJS configs common |
| **React 18** | Node 16–20; Vite replaces CRA | `createRoot` from `react-dom/client`; ESM `"type": "module"` becomes standard |
| **React 19 (19.3)** | Node 22+; Vite 8.4 + ESLint 10 | Remove `propTypes` / `forwardRef` shims; install React Compiler & ESLint hooks v7+ |

---

## 10. Security & Hardening

- **Supply-Chain Audits**: Run `npm audit` regularly to detect known CVEs in transitive dependencies.
- **Exact Lockfiles in CI**: `npm ci` verifies SHA-512 integrity hashes in `package-lock.json` against the registry tarball.
- **Lifecycle Script Caution**: Avoid running untrusted packages with `postinstall` scripts; review diffs to `package-lock.json` in PRs.
- **Never Commit Secrets**: Add `.env`, `.env.local`, and `*.pem` to `.gitignore`.

---

## 11. Real-World Case Study

A team experienced "works on my machine" build failures where CI passed but a developer's local build crashed with cryptic JSX errors. Investigation showed the developer had `node_modules` partially installed with `yarn` on top of an `npm` lockfile and was running Node 18 while CI ran Node 24. Adding `.nvmrc` (`24`), removing `yarn.lock`, standardizing on `npm ci` in CI, and adding a unified `npm run verify` script eliminated environment drift across all 12 engineers.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `dependencies` and `devDependencies` in a React SPA?</summary>

`dependencies` are packages required by the application at runtime (e.g., `react`, `react-dom`, `zod`), whereas `devDependencies` are build, lint, type-check, and test tools (e.g., `vite`, `typescript`, `vitest`, `eslint`) that are not shipped in the production bundle.

</details>

<details>
<summary>2. Why should you use `npm ci` instead of `npm install` in CI/CD pipelines?</summary>

`npm ci` performs a clean install strictly from `package-lock.json`, never modifies the lockfile, and fails immediately if `package.json` and `package-lock.json` are out of sync—guaranteeing deterministic builds.

</details>

<details>
<summary>3. What do `^` and `~` mean in `package.json` version ranges?</summary>

`^19.3.0` permits minor and patch updates (`19.x.x`), while `~19.3.0` permits patch updates only (`19.3.x`). Major version bumps (`20.0.0`) are never installed automatically by either range.

</details>

<details>
<summary>4. Why are `react` and `react-dom` separate packages?</summary>

`react` holds the platform-agnostic component/hook model, while `react-dom` implements the browser DOM renderer. This separation allows React Native and custom renderers to reuse `react` without pulling in browser DOM code.

</details>

<details>
<summary>5. What does `"type": "module"` in `package.json` do?</summary>

It instructs Node.js to treat `.js` files in the project as ES Modules (`import`/`export`) by default. CommonJS files must then use the `.cjs` extension.

</details>

<details>
<summary>6. Should `package-lock.json` be committed to Git? Why?</summary>

Yes. Without the lockfile, two developers running `npm install` at different times can receive different minor/patch versions of transitive dependencies, leading to subtle bugs.

</details>

<details>
<summary>7. What does `npx` do and when is it useful?</summary>

`npx` executes a package binary from local `node_modules/.bin` (or downloads it temporarily if missing) without requiring a global installation, ensuring everyone uses the project's pinned tool version.

</details>

<details>
<summary>8. How do you prevent a React project from accidentally being published to the public npm registry?</summary>

Set `"private": true` in `package.json`. npm refuses to publish any package with `"private": true`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `.gitignore` for a Vite + React App</summary>

Create a `.gitignore` excluding dependencies, build artifacts, and local secrets:

```gitignore
# Solution
node_modules/
dist/
.env
.env.local
*.local
coverage/
```

</details>

<details>
<summary>Exercise 2 (Easy): Add Typecheck and Test Scripts to `package.json`</summary>

Add `typecheck`, `test`, and `verify` scripts to a `package.json` `"scripts"` block:

```json
{
  "scripts": {
    "dev": "vite",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "test": "vitest run",
    "build": "tsc -b && vite build",
    "verify": "npm run typecheck && npm run lint && npm run test && npm run build"
  }
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Classify Packages into `dependencies` vs `devDependencies`</summary>

Given `react`, `zod`, `vitest`, `@tanstack/react-query`, `eslint`, `@types/react`, `zustand`, `typescript`:

```text
# Solution
dependencies:     react, zod, @tanstack/react-query, zustand
devDependencies:  vitest, eslint, @types/react, typescript
```

</details>

<details>
<summary>Exercise 4 (Medium): Resolve `"type": "module"` Conflict with a CJS Config</summary>

A project has `"type": "module"` in `package.json` and `.dependency-cruiser.js` fails with `module is not defined`. Fix it:

```bash
# Solution: rename to .cjs so Node loads it as CommonJS
mv .dependency-cruiser.js .dependency-cruiser.cjs
```

</details>

<details>
<summary>Exercise 5 (Hard): Pin Node Version and Enforce Package Manager</summary>

Add `.nvmrc` and `engines` + `packageManager` fields to `package.json`:

```json
{
  "engines": {
    "node": ">=22.22.0",
    "npm": ">=10.0.0"
  },
  "packageManager": "npm@11.6.3"
}
```

</details>

<details>
<summary>Exercise 6 (Hard): CI Workflow Command Sequence</summary>

Write the minimal CI shell sequence that installs deterministically and runs all quality gates:

```bash
# Solution
npm ci
npm run typecheck
npm run lint
npm run test
npm run build
```

</details>

---

**Navigation:** [← Previous: JavaScript for React](./00-javascript-for-react.md) | [Module Index](./README.md) | [Next: Vite →](./02-vite.md)
