# Frontend Architecture — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, ESLint 10 (`no-restricted-imports`), `dependency-cruiser`, Vite 8.4
- **Bundle / compiler notes**: Strict unidirectional layer boundaries enable tree-shaking, independent testability, and zero circular dependencies.

> Feature-based 6-layer architecture (`ui/`, `model/`, `state/`, `api/`, `domain/`, `shared/`), Feature-Sliced Design (FSD), Dependency Inversion for `ApiClient`/`AuthStore`, automated ESLint 10 + `dependency-cruiser` boundary enforcement, and Micro-Frontend trade-offs.

---

## Question 1: How does Feature-Sliced Design (FSD) and a 6-Layer Feature Architecture prevent codebase decay?

### The Problem with Technical-Type Grouping
Grouping files purely by technical role (`src/components/`, `src/hooks/`, `src/services/`) causes cross-feature spaghetti imports and circular dependencies. Deleting or refactoring one feature risks breaking unrelated pages.

### Feature-Based 6-Layer Architecture
Inside each feature (`src/features/<feature>/`), enforce strict unidirectional dependencies:

```text
ui/     ──▶ shared/ (ONLY)
model/  ──▶ state/, api/, domain/, shared/
state/  ──▶ domain/, shared/utils/
api/    ──▶ domain/, shared/utils/
domain/ ──▶ (nothing — pure TypeScript & Zod)
```

- **`domain/`**: Pure TS entity types, Zod v4 schemas, calculators, DTO-to-ViewModel mappers (zero React/DOM).
- **`api/`**: Typed `ApiClient` interface, real HTTP + fake/MSW adapters, TanStack Query key factories & `queryOptions`.
- **`state/`**: Client-only UI/wizard/session state (Zustand v5, `nuqs` URL state). Never duplicates server cache.
- **`model/`**: View-model hooks (`useFeatureViewModel`) + 3-line thin containers (`const vm = useFeatureViewModel(deps); return <FeatureView {...vm} />;`).
- **`ui/`**: Presentational components **only**—props in, events out.

---

## Question 2: How do you apply Dependency Inversion to `ApiClient`, `AuthStore`, and `Notifier` in React?

### Never Hardcode Concrete Singletons in `ui/` or `model/`
Instead of importing `axiosInstance` or `toast` directly inside components:
1. Define a **port interface** (e.g., `export interface OrderApi { listOrders(signal?: AbortSignal): Promise<Order[]>; }`).
2. Inject the interface into `useOrdersViewModel(api: OrderApi)` via parameter or a typed React Context provider (`<ServicesContext value={services}>`).
3. Provide the real HTTP adapter in `app/` and an in-memory fake in Vitest tests—no `vi.mock()` module-patching needed.

---

## Question 3: How do you enforce layer boundaries automatically in CI (ESLint 10 + `dependency-cruiser`)?

### 1. ESLint 10 Flat Config (`eslint.config.js`)
```js
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
          paths: [
            { name: '@tanstack/react-query', message: 'ui/ must stay pure. Move queries to model/.' },
            { name: 'zustand', message: 'ui/ must stay pure. Move store selectors to model/.' },
            { name: 'react-hook-form', message: 'ui/ must stay pure. Pass field props from model/.' },
            { name: 'react-router', message: 'ui/ must stay pure. Pass href/callbacks from model/.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': [
        'error',
        { paths: ['react', 'react-dom'] },
      ],
    },
  },
];
```

### 2. `dependency-cruiser` (`.dependency-cruiser.cjs`)
Validates the full module graph in CI so transitive or relative-path violations (`../api/client`) fail the build immediately.

---

## Question 4: When are Micro-Frontends (Module Federation) an anti-pattern versus an operational necessity?

### When Justified
- **Organizational Scale**: 15+ autonomous squads deploying independently multiple times per day without shared release trains.
- **Gradual Legacy Migration**: Strangling a legacy monolith without a big-bang rewrite.

### When an Anti-Pattern
- **Small/Medium Teams (<20 engineers)**: Spending engineering cycles on federated chunk versioning, runtime CSS isolation, and duplicate React bundles slows delivery and hurts Core Web Vitals. A well-structured monorepo (pnpm workspaces + Turborepo + strict feature boundaries) delivers 90% of the decoupling with zero runtime overhead.

---

## Question 5: How do you govern a shared Design System (`shared/ui/`) without turning it into a bottleneck?

### Separation of `shared/ui/` vs Feature `ui/`
- **`shared/ui/`** contains domain-agnostic primitives (`Button`, `Dialog`, `TextInput`, `Tabs`) built on headless accessible foundations (`@radix-ui/*` or `react-aria-components`) and Tailwind v4 tokens.
- **Feature `ui/`** composes `shared/ui/` primitives into feature-specific views (`CheckoutSummary`, `OrdersTable`) without adding business logic to `shared/ui/`.
- **Anti-pattern**: Adding `userRole` or `if (featureFlag === 'enterprise')` props inside `shared/ui/Button.tsx`—keep `shared/ui/` strictly visual and composable via `children` and `asChild`.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Can a `ui/` component import a pure TypeScript `type` from `domain/`?</summary>

In strict layering, `ui/` defines its own plain ViewProp interfaces (`{ title: string; formattedPrice: string }`) or imports only `shared/` types, keeping `ui/` decoupled from domain evolution. If `import type` is allowed for shared DTOs in a pragmatic team, `ui/` must still **never** import runtime Zod schemas or domain calculators.

</details>

<details>
<summary>Trap 2: Why do "fat components" (mixing `useQuery` + `useForm` + JSX) fail at scale?</summary>

They cannot be unit-tested without mocking half the app, cannot be reused across different data sources (e.g. REST vs local draft), and hide business rules inside 400-line JSX files.

</details>

---

**Navigation:** [← Previous: Accessibility (a11y)](./09-accessibility.md) | [Module Index](./README.md) | [Next: Frontend System Design →](./11-frontend-system-design.md)
