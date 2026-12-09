# Feature-Based Architecture

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes feature `ui/` components; Vite 8.4 (Rolldown) tree-shakes unused exports and splits lazy feature routes cleanly when `index.ts` public APIs stay narrow.

---

## 1. Concept Overview

Most React applications start by grouping files by **technical role**: `components/`, `hooks/`, `utils/`, `api/`, `types/`, and `pages/`. That works for the first ten screens. By screen fifty, a single product change—such as adding a coupon code to checkout—touches five unrelated directories, `components/` becomes an unsearchable pile, and every pull request collides in the same folders.

**Feature-based architecture** groups code by **product capability ("who owns it?")** rather than technical file type. Inside each feature, code is further organized into six strict layers: `ui/`, `model/`, `state/`, `api/`, `domain/`, plus cross-cutting `shared/`.

```mermaid
flowchart TD
    App["src/app/ (Providers, Router, Global ErrorBoundary)"]
    Routes["src/routes/ (Lazy Route Pages composing features)"]
    subgraph Feature["src/features/projects/"]
        UI["ui/ (Presentational JSX only)"]
        Model["model/ (use*ViewModel hooks + thin containers)"]
        State["state/ (Zustand / nuqs client state)"]
        API["api/ (ApiClient interface, adapters, queryOptions)"]
        Domain["domain/ (Pure TS: Zod schemas, rules, mappers)"]
        Index["index.ts (Public API)"]
    end
    Shared["src/shared/ (ui/, dom-hooks/, utils/)"]

    App --> Routes
    Routes --> Index
    Index -. exposes .-> Model
    Index -. exposes .-> UI
    Index -. exposes .-> Domain
    UI --> Shared
    Model --> State
    Model --> API
    Model --> Domain
    Model --> Shared
    State --> Domain
    API --> Domain
```

### Where It Sits in the 6-Layer Architecture

| Directory | Responsibility | Allowed Dependencies |
| :--- | :--- | :--- |
| **`src/app/`** | App shell, global providers, router, root error boundary | `routes/`, `features/*/index.ts`, `shared/` |
| **`src/routes/`** | Route-level composition combining one or more features | `features/*/index.ts`, `shared/` |
| **`features/<name>/ui/`** | Pure presentational components (props in, events out) | `shared/ui/`, `shared/dom-hooks/` |
| **`features/<name>/model/`** | `use*ViewModel` hooks + 3-line thin containers | `state/`, `api/`, `domain/`, `shared/` |
| **`features/<name>/state/`** | Client-only UI/session/wizard state (Zustand, `nuqs`) | `domain/`, `shared/utils/` |
| **`features/<name>/api/`** | `ApiClient` interface, real/fake adapters, `queryOptions` | `domain/`, `shared/utils/` |
| **`features/<name>/domain/`** | Pure framework-free TypeScript (entities, Zod schemas, rules) | Nothing (pure TS) |
| **`src/shared/`** | Design-system primitives (`shared/ui`), neutral DOM hooks (`shared/dom-hooks`), pure helpers (`shared/utils`) | Nothing above it (never imports `features/*`) |

---

## 2. Key Mechanics & Architecture

### The Public API (`index.ts`)

Each feature exposes **only what other features or routes are permitted to use** through `src/features/<name>/index.ts`. Everything else—internal hooks, query keys, DTO schemas, subcomponents—remains private to the feature.

```ts
// src/features/projects/index.ts
export { ProjectsPageContainer } from './model/ProjectsPageContainer';
export { ProjectListView } from './ui/ProjectListView';
export type { Project } from './domain/project';
// NOT exported: projectKeys, HttpProjectsApiClient, useProjectsFilterStore
```

### Cross-Feature Interaction Rules

Features inevitably need to interact (e.g., a project header displaying the current billing plan). Prefer these mechanisms in order:

1. **Compose at a higher level (`routes/`)**: The route page imports from `@/features/projects` and `@/features/billing` and passes `<PlanBadge />` into a `slot` or `actions` prop. Neither feature knows the other exists.
2. **Pass data and callbacks via props**: Keep coupling explicit at the composition boundary.
3. **Share state through the URL (`nuqs`)**: Selected IDs, tabs, and filters live in URL search params so features read them independently.
4. **Depend on another feature's `index.ts` sparingly**: Acceptable for genuinely cross-cutting capabilities like `auth` (`useCurrentUser`), provided dependencies stay one-directional and acyclic.
5. **Share server cache by exported invalidation helper**: If archiving a project affects billing usage, `features/billing` exports `invalidateBillingUsage(queryClient)` from its `index.ts` rather than letting `features/projects` reach into billing's query keys.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + Vite 8.4 |
| :--- | :--- |
| **Execution Phase** | Folder boundaries are static compile-time/lint-time constructs; zero runtime overhead. |
| **Batching Semantics** | View-model hooks in `model/` batch multiple state updates automatically in React 19 (including async callbacks and Promises). |
| **StrictMode Behavior** | Colocated `ui/` components and pure `domain/` functions are idempotent under React 19 StrictMode double-invocation. |
| **React Compiler Impact** | Keeping `ui/` components pure (props in, events out) allows React Compiler 1.0 to auto-memoize JSX subtrees without manual `React.memo`. |

---

## 3. Real-World Code Examples

### 3.1 Basic: The 6-Layer Feature Layout

```text
src/
├── app/
│   ├── App.tsx
│   └── router.tsx
├── shared/
│   ├── ui/Button.tsx
│   ├── dom-hooks/useMediaQuery.ts
│   └── utils/invariant.ts
└── features/
    └── projects/
        ├── domain/
        │   └── project.ts
        ├── api/
        │   └── projects-client.ts
        ├── state/
        │   └── projects-filter.store.ts
        ├── model/
        │   ├── useProjectsViewModel.ts
        │   └── ProjectsPageContainer.tsx
        ├── ui/
        │   └── ProjectListView.tsx
        └── index.ts
```

### 3.2 Realistic: Cross-Feature Composition in `routes/`

```tsx
// src/routes/ProjectDetailRoute.tsx
import { useParams } from 'react-router';
import { ProjectHeaderContainer } from '@/features/projects';
import { PlanBadgeContainer } from '@/features/billing';

export function ProjectDetailRoute() {
  const { projectId = '' } = useParams();

  return (
    <ProjectHeaderContainer
      projectId={projectId}
      actionsSlot={<PlanBadgeContainer projectId={projectId} />}
    />
  );
}
```

Neither `features/projects` nor `features/billing` imports the other. Deleting `features/billing` requires editing only the route composition.

### 3.3 Edge Case: The "Rule of Three" for `shared/`

Putting every reusable helper into `shared/` "just in case" recreates a global dumping ground. Keep code inside the owning feature until **at least two or three features** genuinely need it, and strip all feature-specific names when promoting it.

```tsx
// BAD in shared/ui/: mentions a feature domain concept
export function ProjectStatusBadge({ status }: { status: 'active' | 'archived' }) {
  return <span data-status={status}>{status}</span>;
}

// GOOD in shared/ui/: generic design-system primitive
export interface StatusBadgeProps {
  tone: 'success' | 'neutral' | 'danger';
  label: string;
}

export function StatusBadge({ tone, label }: StatusBadgeProps) {
  return <span data-tone={tone}>{label}</span>;
}
```

### 3.4 Failure Mode & Fix: Barrel File Bloat & Circular Imports

**Failure Mode:** A feature exports `export * from './api/...'` and `export * from './ui/...'` in `index.ts`, and another feature imports a single type from it. In dev servers and test runners, importing a fat barrel can evaluate dozens of modules and create circular import chains.

**Fix:** Export an explicit, minimal surface from `index.ts`, never nest barrels (`index.ts` re-exporting another `index.ts`), and use relative imports (`../domain/project`) inside the same feature.

### 3.5 Modern React 19: Lazy Feature Routes with `queryOptions`

```tsx
// src/app/router.tsx
import { createBrowserRouter } from 'react-router';

export const router = createBrowserRouter([
  {
    path: '/projects',
    lazy: async () => {
      const { ProjectsRoute } = await import('@/routes/ProjectsRoute');
      return { Component: ProjectsRoute };
    },
  },
]);
```

```text
Output (Vite 8.4 production build chunking):
dist/assets/ProjectsRoute-B9k2x1a0.js   14.82 kB │ gzip: 5.12 kB
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Grouping forever by `components/`, `hooks/`, `api/` | Technical grouping scatters single-feature changes across 5+ folders | Group by capability under `features/<name>/` with 6 internal layers |
| Importing `@/features/billing/api/billing.api` from `projects` | Bypassing public API couples features to private internals | Import only from `@/features/billing` (`index.ts`) or compose in `routes/` |
| Promoting single-use code to `src/shared/` immediately | Premature abstraction turns `shared/` into a god folder | Apply the Rule of Three; keep in the feature until reused across features |
| Putting `fetch()` or `useQuery()` inside `features/<name>/ui/` | Mixing transport/cache with JSX breaks testability and Storybook | Move data fetching to `api/` + `model/`; `ui/` accepts props only |
| Nesting `index.ts` barrels inside every subfolder | Increases module graph evaluation in Vitest and risks cycles | Use a single intentional `index.ts` at the feature root only |
| Circular imports between `features/a` and `features/b` | Shared domain concept was split arbitrarily across two features | Extract shared pure types to `shared/` or merge into one feature |

---

## 5. React Internals: Beneath the Abstraction

Feature folders are a compile-time organization pattern, yet they directly affect React's runtime **Fiber tree** and **Vite's Rollup/Rolldown module graph**:

1. **Code-Splitting Boundaries**: When `router.tsx` dynamically imports `@/routes/ProjectsRoute`, Vite's Rolldown bundler traces static `import` edges from that entry. Strict feature boundaries ensure that `features/projects` does not transitively pull `features/admin` into the `projects` chunk.
2. **Fiber Reconciliation & Compiler Granularity**: React Compiler 1.0 analyzes each component's data flow at build time (HIR → SSA → reactive scopes). Pure `ui/` components with flat props produce tight reactive scopes, so state changes in `model/` only re-render the affected leaf Fibers.

---

## 6. Performance, Bundling & React Compiler

- **Production Tree-Shaking**: Set `"sideEffects": false` in package manifests where appropriate and avoid top-level side effects in `index.ts` barrels so Vite 8.4 strips unused feature exports.
- **Test & Dev Cold Start**: Deep barrel chains force Vitest to transform unused files during test startup. Inside a feature, always import sibling files directly (`import { mapProjectDto } from '../domain/project'`) rather than through `./index.ts`.
- **React Compiler 1.0**: Keep `ui/` components free of store subscriptions and unstable inline object mutations; Compiler 1.0 memoizes callbacks and JSX elements automatically.

---

## 7. Accessibility (a11y) & Usability

- **Landmark & Heading Ownership**: Route compositions in `src/routes/` own top-level `<main>` and `<h1>` hierarchy, while feature `ui/` components use `<section aria-label="...">` and `<h2>`/`<h3>` so multiple features composed on one screen never create duplicate `<main>` landmarks or skipped heading levels.
- **Shared Accessible Primitives**: Focus trapping, keyboard navigation, and ARIA attributes (`aria-modal`, `aria-expanded`, `role="status"`) belong in `src/shared/ui/` primitives (built on Radix UI or React Aria Components) so every feature inherits WCAG 2.2 AA compliance automatically.

---

## 8. Testing & Verification Patterns

Each layer in a feature folder has a dedicated, fast verification strategy:

| Layer | Tooling | Example |
| :--- | :--- | :--- |
| **`domain/`** | Vitest plain unit tests | Zero React, zero DOM, zero mocks |
| **`model/`** | Vitest + `renderHook` | Inject `InMemoryProjectsApiClient` |
| **`ui/`** | Vitest + RTL | Props only, zero providers |

```tsx
// Verified in E:\Learning\rr-scratch-workspace\src\features\arch-projects\arch-projects.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { ProjectListView } from './ui/ProjectListView';

describe('ui/ProjectListView', () => {
  it('renders props and emits events with zero providers', async () => {
    const user = userEvent.setup();
    const onArchive = vi.fn();
    render(
      <ProjectListView
        projects={[
          { id: 'p1', name: 'Design System', budgetLabel: '$900.00', isArchived: false },
        ]}
        statusFilter="all"
        search=""
        isLoading={false}
        errorMessage={null}
        isArchiving={false}
        onStatusFilterChange={vi.fn()}
        onSearchChange={vi.fn()}
        onArchive={onArchive}
      />,
    );

    await user.click(screen.getByRole('button', { name: 'Archive' }));
    expect(onArchive).toHaveBeenCalledWith('p1');
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React / Ecosystem Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + CRA** | File-type folders (`components/`, `reducers/`) common | Migrate incrementally: create `features/` and `shared/`, move one feature at a time |
| **React 18 + Vite 4/5** | Feature folders + TanStack Query v4/v5 + `forwardRef` in `shared/ui` | Enforce boundaries with ESLint `no-restricted-imports` |
| **React 19.3 + Vite 8.4** | `ref` as a regular prop in `shared/ui/` (no `forwardRef`), React Compiler 1.0, Rolldown bundling | Remove `forwardRef` wrappers in `shared/ui/`, adopt 6-layer `ui/model/state/api/domain` split |

---

## 10. Security & Hardening

- **No Secrets in `features/`**: Environment variables (`import.meta.env.VITE_*`) are parsed and validated with Zod once in `src/shared/config/env.ts`, never read ad hoc inside feature `ui/` components.
- **Sanitized Boundaries**: DTO validation (`zod`) lives in `features/<name>/domain/` or `api/`, ensuring untrusted backend payloads are validated before reaching `ui/`.
- **Safe Prop Spreading**: In `shared/ui/`, explicitly destructure props or restrict `...rest` to typed HTML attributes so unexpected props cannot leak into DOM elements.

---

## 11. Real-World Case Study

**Scenario:** A 35-engineer SaaS portal migrated from a monolithic `src/components/` (420 files) and `src/redux/` setup to `src/features/*` with the 6-layer structure.

1. **Phase 1 (Guardrails)**: Added `eslint.config.js` `no-restricted-imports` rules in `warn` mode for new `features/` directories.
2. **Phase 2 (Strangler Fig)**: Migrated `features/billing` first—moving Stripe pricing rules into `domain/`, `BillingApiClient` into `api/`, and `useBillingViewModel` into `model/`.
3. **Phase 3 (Ownership)**: Mapped `CODEOWNERS` directly to `/src/features/billing/` and `/src/shared/ui/`.
4. **Result**: Cross-team merge conflicts dropped sharply because billing PRs no longer touched shared `components/` or `reducers/`, and `ui/` component tests ran without Redux or router wrappers.

---

## 12. Interview Q&A

<details>
<summary>1. Why does feature-based architecture scale better than grouping by file type (components/, hooks/, utils/)?</summary>

Grouping by file type maximizes distance between files that change together. Adding one product capability requires editing five folders, creates merge conflicts across teams, and hides ownership. Feature-based architecture colocates `ui/`, `model/`, `state/`, `api/`, and `domain/` for one capability so changes stay localized and features can be owned, lazy-loaded, or deleted cleanly.

</details>

<details>
<summary>2. What is the purpose of index.ts in a feature folder, and what are its pitfalls?</summary>

`index.ts` defines the feature's public API—the explicit set of containers, components, or types other features and routes may import. The pitfall is turning `index.ts` into a giant `export *` barrel, which slows down Vitest/Vite cold starts and can introduce circular dependencies. Keep `index.ts` small and never import from it inside the same feature.

</details>

<details>
<summary>3. How should two features communicate without creating circular dependencies?</summary>

Prefer composition in `src/routes/` (passing one feature's component as a prop or `children` slot to another), sharing state via URL search params (`nuqs`), or exporting an explicit invalidation helper or public hook from one feature's `index.ts` in a single direction. If two features constantly need each other's internals, merge them or extract the shared pure logic to `shared/`.

</details>

<details>
<summary>4. When should a component or helper move from a feature folder into src/shared/?</summary>

Follow the "Rule of Three": keep code inside the owning feature until at least two or three features genuinely need it. When promoting to `shared/`, strip all domain-specific naming and assumptions (e.g., `ProjectStatusBadge` becomes a generic `StatusBadge` accepting `tone` and `label`).

</details>

<details>
<summary>5. Why must src/shared/ never import from src/features/?</summary>

`shared/` sits at the bottom of the dependency graph. If `shared/` imports from `features/auth`, then every feature that uses `shared/ui/Button` transitively depends on `features/auth`, creating circular dependencies and breaking code splitting.

</details>

<details>
<summary>6. Do small features need all six subfolders (ui, model, state, api, domain) on day one?</summary>

No. The six layers represent separation of concerns, not mandatory empty folders. A tiny feature can start with `domain.ts`, `useFeatureViewModel.ts`, and `FeatureView.tsx` in a flat folder, and split into subdirectories once the file count grows—while still respecting the import rules.

</details>

<details>
<summary>7. How does Feature-Sliced Design (FSD) compare to this 6-layer feature structure?</summary>

Feature-Sliced Design formalizes horizontal layers (`app`, `pages`, `widgets`, `features`, `entities`, `shared`) with strict downward imports. Our 6-layer feature structure (`app` / `routes` / `features/<name>/{ui,model,state,api,domain}` / `shared`) applies the same dependency-direction discipline with less ceremony, making it easier for small-to-medium React teams to adopt.

</details>

<details>
<summary>8. How do you migrate an existing type-based React app to feature-based architecture without halting feature work?</summary>

Use an incremental strangler-fig migration: create `features/` and `shared/`, configure ESLint boundary rules in `warn` mode, migrate one feature at a time leaving temporary re-export shims if needed, flip lint rules to `error` per completed feature, and delete legacy folders once empty.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify Files into the 6-Layer Feature Structure</summary>

Given these five files from a legacy app, assign each to its exact layer (`domain/`, `api/`, `state/`, `model/`, `ui/`, or `shared/ui/`):
1. `calculateInvoiceTax(subtotalCents, region)`
2. `useInvoiceFilterStore` (Zustand store for selected status tab)
3. `<InvoiceTable rows={...} onDownload={...} />`
4. `HttpInvoiceApiClient` implementing `InvoiceApiClient`
5. `<Button variant="primary" />`

**Solution:**
1. `features/invoices/domain/invoice-tax.ts` (pure business rule, zero React)
2. `features/invoices/state/invoice-filter.store.ts` (client-only UI filter state)
3. `features/invoices/ui/InvoiceTable.tsx` (presentational JSX, props in, events out)
4. `features/invoices/api/invoice-client.ts` (transport adapter)
5. `src/shared/ui/Button.tsx` (generic design-system primitive)

</details>

<details>
<summary>Exercise 2 (Easy): Fix a Leaky Feature Public API</summary>

Identify and fix the boundary violation in `src/routes/DashboardRoute.tsx`:
```tsx
import { invoiceKeys } from '@/features/invoices/api/invoice-client';
import { InvoiceListView } from '@/features/invoices/ui/InvoiceListView';
```

**Solution:**
Export `InvoicesPageContainer` (or `InvoiceListView` if composed at route level) from `src/features/invoices/index.ts`, keep `invoiceKeys` private, and import only from `@/features/invoices`:
```tsx
import { InvoicesPageContainer } from '@/features/invoices';
```

</details>

<details>
<summary>Exercise 3 (Medium): Decouple Two Features via Route Composition</summary>

`features/orders` currently imports `CustomerBadge` directly from `@/features/customers/ui/CustomerBadge`. Refactor using slot composition in `src/routes/OrderDetailRoute.tsx` so neither feature imports the other.

**Solution:**
```tsx
// features/orders/ui/OrderHeaderView.tsx
import type { ReactNode } from 'react';

export interface OrderHeaderViewProps {
  orderNumber: string;
  customerSlot?: ReactNode;
}

export function OrderHeaderView({ orderNumber, customerSlot }: OrderHeaderViewProps) {
  return (
    <header>
      <h1>Order #{orderNumber}</h1>
      {customerSlot}
    </header>
  );
}

// src/routes/OrderDetailRoute.tsx
import { OrderHeaderContainer } from '@/features/orders';
import { CustomerBadgeContainer } from '@/features/customers';

export function OrderDetailRoute({ orderId, customerId }: { orderId: string; customerId: string }) {
  return (
    <OrderHeaderContainer
      orderId={orderId}
      customerSlot={<CustomerBadgeContainer customerId={customerId} />}
    />
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Promote a Component to shared/ui/</summary>

Refactor `features/billing/ui/BillingAlertBanner.tsx` (which takes `invoiceId` and `overdueDays`) into a generic `src/shared/ui/AlertBanner.tsx` suitable for any feature.

**Solution:**
```tsx
// src/shared/ui/AlertBanner.tsx
import type { ReactNode } from 'react';

export interface AlertBannerProps {
  tone: 'info' | 'warning' | 'danger';
  title: string;
  description?: string;
  action?: ReactNode;
}

export function AlertBanner({ tone, title, description, action }: AlertBannerProps) {
  return (
    <div role="alert" data-tone={tone}>
      <strong>{title}</strong>
      {description ? <p>{description}</p> : null}
      {action}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Design Cross-Feature Cache Invalidation Without Tight Coupling</summary>

When `features/projects` archives a project, `features/billing` must refetch its usage summary. Implement this without `features/projects` importing `billingKeys` or `billingApi`.

**Solution:**
```ts
// features/billing/api/billing-invalidation.ts
import type { QueryClient } from '@tanstack/react-query';
import { billingKeys } from './billing-client';

export function invalidateBillingUsage(queryClient: QueryClient): Promise<void> {
  return queryClient.invalidateQueries({ queryKey: billingKeys.usage() });
}

// features/billing/index.ts
export { invalidateBillingUsage } from './api/billing-invalidation';

// features/projects/model/useProjectsViewModel.ts (or injected callback)
// Accepts onProjectArchived?: () => Promise<void> from routes/ or calls invalidateBillingUsage(queryClient)
```

</details>

<details>
<summary>Exercise 6 (Hard): Incremental Migration Plan for a Legacy Folder</summary>

Write a 4-step migration checklist to move `src/components/UserProfile.tsx` (which currently calls `fetch('/api/users/me')` inside `useEffect` and formats `full_name`) into `src/features/profile/` using the 6-layer layout.

**Solution:**
1. Create `src/features/profile/domain/profile.ts` with `UserProfileDtoSchema` and `mapProfileDto` (pure TS).
2. Create `src/features/profile/api/profile-client.ts` with `ProfileApiClient` interface, `HttpProfileApiClient`, `InMemoryProfileApiClient`, and `profileQueries`.
3. Create `src/features/profile/model/useProfileViewModel.ts` using `useQuery(queries.me())` and returning `{ fullName, isLoading, errorMessage }`.
4. Create `src/features/profile/ui/ProfileView.tsx` (props only), export `ProfileContainer` from `src/features/profile/index.ts`, and replace legacy `src/components/UserProfile.tsx`.

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Layered Architecture →](./01-layered-architecture.md)
