# TypeScript and Linting Setup

- **Topic**: `00-setup`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10.16, `eslint-plugin-react-hooks` 7.1
- **Bundle / compiler notes**: TypeScript 7.0 (`tsgo`) provides fast native type-checking; `eslint-plugin-react-hooks` 7.1 includes built-in React Compiler 1.0 diagnostics.

---

## 1. Concept Overview

Three automated tools catch bugs before code ever runs in production: **TypeScript 7.0** (static type safety), **ESLint 10.16** (React Hooks, Compiler rules, and architectural layer boundaries), and **Prettier** (consistent formatting).

```mermaid
flowchart LR
    A["Source (.ts / .tsx)"] --> B["TypeScript 7.0 (tsc --noEmit)"]
    A --> C["ESLint 10.16 Flat Config"]
    C --> D["eslint-plugin-react-hooks 7.1 (Hooks + Compiler)"]
    C --> E["no-restricted-imports (ui/ & domain/ Boundaries)"]
    A --> F["Prettier (Formatting)"]
```

In our layered architecture (`domain/`, `api/`, `state/`, `model/`, `ui/`), ESLint is not just for style—it **enforces** that `ui/` components never import `api/`, `state/`, `model/`, or `domain/`, and that `domain/` never imports `react`.

---

## 2. Key Mechanics & Architecture

### TypeScript 7.0 (`tsconfig.app.json`)

- **`strict: true`**: Enables `strictNullChecks`, `noImplicitAny`, and full strictness (default in TS 7.0).
- **`jsx: "react-jsx"`**: Uses the modern JSX transform (no `import React` needed).
- **`moduleResolution: "bundler"`**: Matches Vite 8.4 module resolution.
- **`noEmit: true`**: TypeScript checks types only; Vite/Rolldown performs the build emit.
- **`paths` (`@/*`)**: Must match `vite.config.ts` aliases (or Vite 8's `resolve.tsconfigPaths: true`).
- **Separate from Vite**: Vite strips types during `vite dev` without type-checking—always run `tsc --noEmit` (or `tsc -b`) in CI.

### ESLint 10.16 Flat Config & `eslint-plugin-react-hooks` 7.1

- **Flat Config Only**: ESLint 10 dropped legacy `.eslintrc.*` files; configuration lives exclusively in `eslint.config.js`.
- **Merged Compiler Diagnostics**: `eslint-plugin-react-hooks` 7.1 (`recommended` preset) includes both classic hook rules (`rules-of-hooks`, `exhaustive-deps`) and **React Compiler 1.0** rules (detecting render-phase mutations, invalid ref access, etc.). The older standalone `eslint-plugin-react-compiler` is deprecated.
- **Layer Boundary Enforcement**: `no-restricted-imports` blocks `**/ui/**` from importing data/store/router/domain modules and blocks `**/domain/**` from importing `react`.

### Technical Characteristics Table

| Dimension | Tooling Behavior |
| :--- | :--- |
| **Execution Phase** | Static analysis at **editor / pre-commit / CI time** (zero runtime overhead). |
| **Batching Semantics** | N/A (compiler/linter pipeline). |
| **StrictMode Behavior** | `eslint-plugin-react-hooks` 7.1 flags impure render code that `StrictMode` would expose at runtime. |
| **React Compiler Impact** | `reactHooks.configs.recommended` warns/errors on code patterns that prevent React Compiler 1.0 from auto-memoizing. |

---

## 3. Real-World Code Examples

### 3.1 Basic: `tsconfig.app.json` for React 19.3 + Vite 8.4

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noEmit": true,
    "skipLibCheck": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

### 3.2 Realistic: `eslint.config.js` (ESLint 10 + Hooks 7.1 + Layer Boundaries)

```js
// eslint.config.js
import js from "@eslint/js";
import globals from "globals";
import tseslint from "typescript-eslint";
import reactHooks from "eslint-plugin-react-hooks";
import eslintConfigPrettier from "eslint-config-prettier";

export default tseslint.config(
  { ignores: ["dist", "node_modules"] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ["**/*.{ts,tsx}"],
    languageOptions: {
      ecmaVersion: 2023,
      globals: globals.browser,
    },
    plugins: {
      "react-hooks": reactHooks,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
    },
  },
  // ARCHITECTURE BOUNDARY: ui/ components MUST NOT import api, state, model, domain, or data libs
  {
    files: ["**/ui/**/*.{ts,tsx}"],
    rules: {
      "no-restricted-imports": [
        "error",
        {
          patterns: [
            {
              group: ["**/api/**", "**/state/**", "**/model/**", "**/domain/**"],
              message:
                "UI components cannot import api/, state/, model/, or domain/. Pass props from model/.",
            },
          ],
          paths: [
            { name: "@tanstack/react-query", message: "UI cannot call TanStack Query." },
            { name: "zustand", message: "UI cannot read/write Zustand stores." },
            { name: "react-hook-form", message: "UI cannot call React Hook Form." },
            { name: "react-router", message: "UI cannot call router hooks." },
            { name: "@tanstack/react-router", message: "UI cannot call router hooks." },
          ],
        },
      ],
    },
  },
  // ARCHITECTURE BOUNDARY: domain/ must remain pure framework-free TypeScript
  {
    files: ["**/domain/**/*.ts"],
    rules: {
      "no-restricted-imports": [
        "error",
        {
          paths: [
            { name: "react", message: "domain/ must be pure TypeScript." },
            { name: "react-dom", message: "domain/ must be pure TypeScript." },
          ],
        },
      ],
    },
  },
  eslintConfigPrettier,
);
```

### 3.3 Edge Case: Negative Boundary-Lint Test

```tsx
// src/features/orders/ui/BadOrderCard.tsx — Deliberate boundary violation
import { useQuery } from "@tanstack/react-query";

export function BadOrderCard() {
  const { data } = useQuery({ queryKey: ["orders"], queryFn: async () => [] });
  return <div>{data?.length ?? 0}</div>;
}
```

Expected ESLint output when linting `ui/`:

```text
error  '@tanstack/react-query' import is restricted from being used. UI cannot call TanStack Query.  no-restricted-imports
```

### 3.4 Prettier & VS Code Integration

```json
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "typescript.tsdk": "node_modules/typescript/lib"
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Turning off `strict: true` in `tsconfig` | Hides `null`/`undefined` crashes and implicit `any` bugs | Keep `strict: true` and type boundaries explicitly |
| Assuming `vite dev` / `vite build` type-checks | Vite strips types without running `tsc` | Run `tsc --noEmit` (or `tsc -b`) in `package.json` and CI |
| Silencing `react-hooks/exhaustive-deps` with `eslint-disable` | Masks stale closure bugs in effects and callbacks | Fix dependencies, derive during render, or use `useEffectEvent` (React 19.2+) |
| Installing deprecated `eslint-plugin-react-compiler` | Compiler rules were merged into `eslint-plugin-react-hooks` v7+ | Use `eslint-plugin-react-hooks` 7.1 `recommended` config |
| Creating `.eslintrc.json` with ESLint 10 | ESLint 10 removed `.eslintrc.*` support completely | Use `eslint.config.js` (flat config) |
| Letting ESLint and Prettier fight over formatting | Conflicting quote/semicolon rules cause save loops | Place `eslint-config-prettier` last in `eslint.config.js` |

---

## 5. React Internals: Beneath the Abstraction

- **Hook Rules & Linked Lists**: React stores hooks as a singly linked list on each Fiber node (`memoizedState`). Calling a hook inside an `if` shifts list indices on re-render, corrupting state. `react-hooks/rules-of-hooks` statically prevents this.
- **Compiler Static Analysis**: `eslint-plugin-react-hooks` 7.1 runs the React Compiler analyzer to verify **Rules of React** (components/hooks are pure, props/state are immutable, refs are not read/written during render).

---

## 6. Performance, Bundling & React Compiler

- **TypeScript 7.0 (`tsgo`)**: Native Go-powered TypeScript compilation drastically cuts `tsc` check times in large monorepos.
- **Compiler Diagnostics**: Fixing `eslint-plugin-react-hooks` warnings ensures React Compiler 1.0 can optimize every `ui/` and `model/` file instead of bailing out on impure components.

---

## 7. Accessibility (a11y) & Usability

Add `eslint-plugin-jsx-a11y` to `eslint.config.js` to catch missing `alt` text, non-interactive `<div>` click handlers without keyboard support, and missing `<label>` associations right in the editor.

---

## 8. Testing & Verification Patterns

Verify all three static gates in CI:

```bash
npx tsc --noEmit
npx eslint src
npx prettier --check .
```

Combined with `dependency-cruiser` (`npx depcruise src --config .dependency-cruiser.cjs`), your CI pipeline guarantees both type safety and 6-layer architectural integrity.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Era / Version | Config / Linting Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + ESLint 8** | `.eslintrc.cjs` + `jsx: "react-jsx"` | Legacy extend syntax |
| **React 18 + ESLint 9** | Flat config introduced; `eslint-plugin-react-compiler` separate | Migrate `.eslintrc.*` to `eslint.config.js` |
| **React 19.3 + ESLint 10.16** | Flat config only; `eslint-plugin-react-hooks` 7.1 includes Compiler rules; TS 7.0 | Remove `eslint-plugin-react-compiler`; upgrade to `eslint-plugin-react-hooks@^7.1.1` |

---

## 10. Security & Hardening

- **Disallow `dangerouslySetInnerHTML` in `ui/`**: Add a custom ESLint rule or `no-restricted-syntax` check if your app should never render raw HTML without a sanitized wrapper.
- **Strict TypeScript (`noImplicitAny`)**: Prevents untyped `any` payloads from bypassing Zod validation at `api/` boundaries.

---

## 11. Real-World Case Study

An engineering team adopting React Compiler 1.0 noticed 15% of components were silently skipped during build optimization. Upgrading to ESLint 10.16 and `eslint-plugin-react-hooks` 7.1 immediately surfaced 24 render-phase `ref.current` reads and prop mutations in the IDE. Adding `no-restricted-imports` in `eslint.config.js` also stopped new PRs from importing Zustand directly into `ui/` components.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `vite build` succeed even when your TypeScript code has type errors?</summary>

Vite strips TypeScript syntax to produce JS without running full type-checking. You must run `tsc --noEmit` or `tsc -b` explicitly in your build/CI script.

</details>

<details>
<summary>2. What changed with `eslint-plugin-react-hooks` 7.1 and React Compiler 1.0?</summary>

React Compiler lint rules were merged directly into `eslint-plugin-react-hooks` (`recommended` preset), replacing the older standalone `eslint-plugin-react-compiler` package.

</details>

<details>
<summary>3. Why did ESLint 10 remove `.eslintrc.*` configuration files?</summary>

ESLint 10 standardized on **Flat Config** (`eslint.config.js`), which uses explicit ES module imports and array composition instead of implicit cascading `.eslintrc` resolution.

</details>

<details>
<summary>4. How does `eslint-config-prettier` work and where must it go in `eslint.config.js`?</summary>

It disables ESLint formatting rules that conflict with Prettier. It must be placed **last** in the `eslint.config.js` array so it overrides any earlier formatting rules.

</details>

<details>
<summary>5. Why is `react-hooks/rules-of-hooks` critical for React's internals?</summary>

React tracks hooks per component by call order in a Fiber linked list. Conditional or looped hook calls change the call order between renders and corrupt hook state.

</details>

<details>
<summary>6. How can ESLint enforce our `ui/` vs `model/` architectural boundary?</summary>

By adding a targeted `files: ["**/ui/**/*.{ts,tsx}"]` block with `no-restricted-imports` forbidding `**/api/**`, `**/state/**`, `**/model/**`, `**/domain/**`, TanStack Query, Zustand, React Hook Form, and router hooks.

</details>

<details>
<summary>7. Why should `typescript.tsdk` be set in `.vscode/settings.json`?</summary>

It tells VS Code to use the repository's installed `node_modules/typescript/lib` version rather than the editor's bundled version, ensuring teammates see identical type diagnostics.

</details>

<details>
<summary>8. What does `jsx: "react-jsx"` in `tsconfig.app.json` do?</summary>

It enables the automatic JSX runtime (`react/jsx-runtime`), so you do not need `import React from "react"` in every `.tsx` file.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure `tsconfig.app.json` Path Alias</summary>

Add `@/*` mapping to `src/*` in `tsconfig.app.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "jsx": "react-jsx",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add `eslint-config-prettier` to Flat Config</summary>

Place `eslintConfigPrettier` at the end of `tseslint.config(...)`:

```js
// Solution (eslint.config.js excerpt)
import eslintConfigPrettier from "eslint-config-prettier";

export default tseslint.config(
  { ignores: ["dist"] },
  // ...other configs
  eslintConfigPrettier,
);
```

</details>

<details>
<summary>Exercise 3 (Medium): Restrict `domain/` from Importing React</summary>

Write an ESLint flat-config block preventing `domain/**/*.ts` from importing `react` or `react-dom`:

```js
// Solution
{
  files: ["**/domain/**/*.ts"],
  rules: {
    "no-restricted-imports": [
      "error",
      {
        paths: [
          { name: "react", message: "domain/ must stay framework-free." },
          { name: "react-dom", message: "domain/ must stay framework-free." },
        ],
      },
    ],
  },
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Fix a Hook Rule Violation</summary>

Fix this conditional hook call so `react-hooks/rules-of-hooks` passes:

```tsx
// Before: if (isOpen) { const [val, setVal] = useState(""); }

// Solution: call hook unconditionally at top level
import { useState } from "react";

export function Drawer({ isOpen }: { isOpen: boolean }) {
  const [val, setVal] = useState("");
  if (!isOpen) return null;
  return <input value={val} onChange={(e) => setVal(e.target.value)} />;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Boundary-Safe `ui/` Component</summary>

Refactor a `ui/` component that violated `no-restricted-imports` by calling `useNavigate`:

```tsx
// Solution: features/auth/ui/LogoutButton.tsx (pure UI, props in, events out)
interface LogoutButtonProps {
  isLoggingOut: boolean;
  onLogout: () => void;
}

export function LogoutButton({ isLoggingOut, onLogout }: LogoutButtonProps) {
  return (
    <button type="button" disabled={isLoggingOut} onClick={onLogout}>
      {isLoggingOut ? "Signing out…" : "Sign out"}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Complete CI Verification Script</summary>

Write a `package.json` `"scripts"` setup combining TS 7, ESLint 10, Prettier, and Vitest 5:

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "format:check": "prettier --check .",
    "test": "vitest run",
    "verify": "npm run typecheck && npm run lint && npm run format:check && npm run test"
  }
}
```

</details>

---

**Navigation:** [← Previous: React DevTools](./04-react-devtools.md) | [Module Index](./README.md) | [Next: React Versions and Upgrade Guide →](./06-react-versions-and-upgrade-guide.md)
