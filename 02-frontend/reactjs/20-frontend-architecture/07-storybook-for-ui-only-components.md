# Storybook for UI-Only Components

- **Topic**: `20-frontend-architecture`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Storybook's Vite builder reuses `vite.config.ts` directly; because `ui/` components have zero `api/`, `state/`, or `model/` imports, stories render with **zero providers** (`QueryClientProvider`, `MemoryRouter`, or Zustand mocks).

---

## 1. Concept Overview

Teams often abandon Storybook because every story requires 40 lines of boilerplate: wrapping components in `<QueryClientProvider>`, `<MemoryRouter>`, `<AuthProvider>`, and mocking MSW endpoints just to preview a button or a list.

That pain is a symptom of **fat components**, not a flaw in Storybook. When you follow the [6-layer architecture](./01-layered-architecture.md) and enforce it with [ESLint & Dependency Cruiser](./06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md), every `ui/` component is **strictly props-in, events-out**. Writing a Storybook story becomes a 10-line exercise in passing data props—covering Loading, Empty, Error, and Interactive states with **zero providers**.

```mermaid
flowchart LR
    UI["features/*/ui/ProjectListView.tsx (Props only)"]
    Story["features/*/ui/ProjectListView.stories.tsx"]
    Vitest["features/*/ui/ProjectListView.test.tsx"]
    Model["features/*/model/useProjectsViewModel.ts (Production wiring)"]

    UI --> Story
    UI --> Vitest
    Model --> UI
```

---

## 2. Key Mechanics & Architecture

### Why Props-Only `ui/` Components Make Storybook Effortless

| Story Requirement | Fat Component (Anti-Pattern) | Pure `ui/` Component (6-Layer Architecture) |
| :--- | :--- | :--- |
| **Providers Needed** | `QueryClientProvider`, `MemoryRouter`, `AuthProvider` | **None** (just render `<ProjectListView {...args} />`) |
| **Network Mocking** | MSW handlers per story state (loading, 500, empty) | **None** (`isLoading: true`, `errorMessage: "..."`, `projects: []`) |
| **State Reset Between Stories** | Global Zustand store leaks across stories | **None** (stateless or isolated `args` per story) |
| **Interaction Testing** | Flaky async waits for mocked timers | Synchronous `play` function asserting `fn()` spy args |

### Technical Characteristics Table

| Characteristic | Behavior in Storybook + React 19 + Vite 8.4 |
| :--- | :--- |
| **Execution Phase** | Storybook Vite builder compiles `ui/*.tsx` and `*.stories.tsx` directly with native ESM HMR. |
| **Batching Semantics** | Interactive `play` functions trigger React 19 batched state updates via `userEvent`. |
| **StrictMode Behavior** | Pure `ui/` components render identically under Storybook's React `<StrictMode>` decorator. |
| **React Compiler Impact** | Pure `ui/` components in stories execute the exact same React Compiler 1.0 output as production. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Storybook Vite Configuration (`.storybook/main.ts`)

```ts
// .storybook/main.ts
import type { StorybookConfig } from '@storybook/react-vite';

const config: StorybookConfig = {
  stories: ['../src/shared/ui/**/*.stories.@(ts|tsx)', '../src/features/**/ui/**/*.stories.@(ts|tsx)'],
  addons: ['@storybook/addon-essentials', '@storybook/addon-a11y'],
  framework: {
    name: '@storybook/react-vite',
    options: {},
  },
};

export default config;
```

Notice the `stories` glob: **only `shared/ui/` and `features/**/ui/`** are indexed—never `model/` containers.

### 3.2 Realistic: CSF3 Stories Covering All States with Zero Providers

Using `ProjectListView` from `features/arch-projects/ui/ProjectListView.tsx`:

```tsx
// src/features/arch-projects/ui/ProjectListView.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { expect, fn, userEvent, within } from '@storybook/test';
import { ProjectListView } from './ProjectListView';

const meta = {
  title: 'Features/Projects/ProjectListView',
  component: ProjectListView,
  args: {
    statusFilter: 'all',
    search: '',
    isLoading: false,
    errorMessage: null,
    isArchiving: false,
    onStatusFilterChange: fn(),
    onSearchChange: fn(),
    onArchive: fn(),
  },
} satisfies Meta<typeof ProjectListView>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Default: Story = {
  args: {
    projects: [
      { id: 'p1', name: 'Core API', budgetLabel: '$500.00', isArchived: false },
      { id: 'p2', name: 'Legacy Billing', budgetLabel: '$1,200.00', isArchived: true },
    ],
  },
};

export const Loading: Story = {
  args: {
    projects: [],
    isLoading: true,
  },
};

export const Empty: Story = {
  args: {
    projects: [],
  },
};

export const ErrorState: Story = {
  args: {
    projects: [],
    errorMessage: 'Cannot reach the server. Check your connection and try again.',
  },
};
```

### 3.3 Edge Case: Interactive `play` Function Testing

```tsx
export const ArchiveInteraction: Story = {
  args: {
    projects: [
      { id: 'p1', name: 'Design System', budgetLabel: '$900.00', isArchived: false },
    ],
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    const archiveBtn = canvas.getByRole('button', { name: 'Archive' });

    await userEvent.click(archiveBtn);
    await expect(args.onArchive).toHaveBeenCalledWith('p1');
  },
};
```

### 3.4 Failure Mode & Fix: Importing Containers into Stories

**Failure Mode:** A developer writes a story for `ProjectsPageContainer` (from `model/`). Suddenly Storybook crashes with `Error: No QueryClient set, use QueryClientProvider to set one`, forcing global decorators and MSW handlers into `.storybook/preview.tsx`.

**Fix:** Never write unit stories for `model/` containers. Write stories exclusively for `ui/` and `shared/ui/` components. Test `model/` hooks with Vitest `renderHook` + `InMemoryApiClient`.

### 3.5 Modern React 19: Ref & Action Props in Stories

In React 19, `ref` is a standard prop (no `forwardRef`), and `action` / `formAction` can be passed as `fn()` spies in `args`—making form `ui/` stories just as clean as button stories.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Writing stories for `model/` containers | Pulls TanStack Query, Zustand, and Router into Storybook | Write stories for `ui/` and `shared/ui/` props-only components only |
| Adding `QueryClientProvider` to `.storybook/preview.tsx` | Masks broken `ui/` layer boundaries | Remove provider from preview; let ESLint block `ui/` → `model/` |
| Creating stories only for the "happy path" | Loading, empty, error, and long-text states rot unnoticed | Add `Loading`, `Empty`, `ErrorState`, and `Overflow` stories per view |
| Using `console.log` in action props | Actions cannot be asserted in `play` functions | Use `fn()` from `@storybook/test` in `meta.args` |
| Duplicating design tokens in `.storybook/preview.tsx` | Styles drift between app and Storybook | Import the exact shared CSS (`@import "tailwindcss";`) in `preview.ts` |
| Skipping `addon-a11y` | Contrast and ARIA bugs ship to production | Enable `@storybook/addon-a11y` to audit every story state |

---

## 5. React Internals: Beneath the Abstraction

1. **Isolated Fiber Roots**: Each Storybook story mounts into its own clean root via React 19 `createRoot` inside an iframe. Because `ui/` components hold no module-level store singletons, switching between `Loading`, `Empty`, and `Default` stories leaves zero residual state.
2. **CSF3 `satisfies Meta<typeof Component>`**: TypeScript 7.0 validates `args` against `ProjectListViewProps` at compile time, catching prop renames across all stories immediately.

---

## 6. Performance, Bundling & React Compiler

- **Fast Storybook Startup**: Excluding `api/`, `state/`, and `model/` from story imports means Storybook's Vite bundler never compiles TanStack Query, Zod, or Axios/fetch adapters when previewing UI.
- **Portable Stories in Vitest**: Storybook's `composeStories` lets Vitest reuse your exact story `args` (`Default`, `Loading`, `ErrorState`) as unit test fixtures without duplicating mock data.

---

## 7. Accessibility (a11y) & Usability

- **`@storybook/addon-a11y`**: Automatically runs `axe-core` against every story state—verifying `role="status"` on `Loading`, `role="alert"` on `ErrorState`, accessible button labels, and color contrast in both light and dark themes.
- **Keyboard Walkthroughs**: Test `Tab`, `Enter`, and `Escape` navigation directly in Storybook `play` functions using `userEvent.keyboard`.

---

## 8. Testing & Verification Patterns

```tsx
// Reusing stories or testing the same props-only contract in Vitest:
// Verified in E:\Learning\rr-scratch-workspace\src\features\arch-projects\arch-projects.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { ProjectListView } from './ui/ProjectListView';

describe('ui/ProjectListView story states', () => {
  it('renders loading and error states with accessible roles', () => {
    const { rerender } = render(
      <ProjectListView
        projects={[]}
        statusFilter="all"
        search=""
        isLoading={true}
        errorMessage={null}
        isArchiving={false}
        onStatusFilterChange={vi.fn()}
        onSearchChange={vi.fn()}
        onArchive={vi.fn()}
      />,
    );
    expect(screen.getByRole('status')).toHaveTextContent('Loading projects...');

    rerender(
      <ProjectListView
        projects={[]}
        statusFilter="all"
        search=""
        isLoading={false}
        errorMessage="Network error"
        isArchiving={false}
        onStatusFilterChange={vi.fn()}
        onSearchChange={vi.fn()}
        onArchive={vi.fn()}
      />,
    );
    expect(screen.getByRole('alert')).toHaveTextContent('Network error');
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| Era | Storybook Pattern | Modern Pattern (2026) |
| :--- | :--- | :--- |
| **CSF2 (2020–2022)** | `Template.bind({})` + `storiesOf` | CSF3 object syntax (`export const Default: Story = { args: ... }`) |
| **Webpack Storybook** | Slow rebuilds + Babel config drift | `@storybook/react-vite` sharing Vite 8.4 config |
| **React 19.3 + 6-Layer UI** | Heavy global decorators (`Provider`, `Router`) | Zero-provider stories strictly for `ui/` and `shared/ui/` |

---

## 10. Security & Hardening

- **No Real Credentials or Production Endpoints**: Because `ui/` stories accept plain props (`ProjectRowItem[]`), Storybook static builds (`storybook-static/`) never bundle API URLs, tokens, or internal `api/` client logic.
- **XSS Verification**: Add a story with untrusted string inputs (`<script>alert(1)</script>`) to verify React escapes all text props safely.

---

## 11. Real-World Case Study

**Scenario:** A product team's Storybook was broken for 8 months because every story wrapped components in 5 global providers and outdated MSW handlers.

1. **Enforced `ui/` Purity**: Split components into `model/` containers and `ui/` views, backed by ESLint `no-restricted-imports`.
2. **Restricted Storybook Glob**: Updated `.storybook/main.ts` to scan only `**/ui/**/*.stories.tsx` and removed `QueryClientProvider` from `preview.tsx`.
3. **Outcome**: Designers and engineers could inspect every edge state (`Loading`, `Empty`, `Error`, `LongTitle`) in seconds, and `addon-a11y` caught 14 contrast and ARIA issues in the first week.

---

## 12. Interview Q&A

<details>
<summary>1. Why do Storybook stories become painful in unlayered React apps?</summary>

When components call `useQuery`, Zustand, or `useNavigate` directly, every Storybook story must replicate the entire application's provider tree and network mocks. Separating `ui/` (props-only) from `model/` eliminates provider boilerplate completely.

</details>

<details>
<summary>2. Which layers of the 6-layer architecture should have Storybook stories?</summary>

Only `src/shared/ui/` (design-system primitives) and `src/features/*/ui/` (feature presentational views). `domain/`, `api/`, `state/`, and `model/` do not need Storybook stories.

</details>

<details>
<summary>3. What is CSF3, and why use satisfies Meta&lt;typeof Component&gt;?</summary>

Component Story Format 3 (CSF3) defines stories as plain objects (`{ args, play }`) instead of bound template functions. Using TypeScript's `satisfies Meta<typeof Component>` preserves strict typechecking on `args` while keeping `StoryObj<typeof meta>` autocomplete intact.

</details>

<details>
<summary>4. How do you test user interactions inside a Storybook story?</summary>

Use a `play` function with `within`, `userEvent`, `expect`, and `fn()` from `@storybook/test` to simulate clicks/typing and assert that callback props (`onArchive`, `onSearchChange`) were called with the expected arguments.

</details>

<details>
<summary>5. How does Storybook help verify error and loading states?</summary>

Instead of simulating network latency or 500 errors in MSW, pure `ui/` stories simply pass `isLoading: true` or `errorMessage: "..."` as `args`, making edge-state visual review and `axe` accessibility audits instantaneous.

</details>

<details>
<summary>6. What is the advantage of @storybook/react-vite with Vite 8.4?</summary>

It reuses the application's `vite.config.ts` (path aliases, Tailwind CSS v4, SVGR, React Compiler), ensuring components render identically in Storybook and production without maintaining a separate Webpack config.

</details>

<details>
<summary>7. How can Vitest reuse Storybook stories?</summary>

Storybook's `composeStories` utility converts CSF3 story exports into renderable React components with their `args` pre-applied, letting Vitest tests assert behavior on the exact same `Default`, `Loading`, and `ErrorState` fixtures.

</details>

<details>
<summary>8. When is a decorator in .storybook/preview.tsx still appropriate?</summary>

Only for purely visual global concerns—such as loading the design system's CSS/theme stylesheet or toggling light/dark theme classes—never for `QueryClientProvider`, Zustand stores, or routers.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a CSF3 Story for a Shared StatusBadge</summary>

Write `StatusBadge.stories.tsx` with `Success` and `Danger` variants.

**Solution:**
```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { StatusBadge } from './StatusBadge';

const meta = {
  title: 'Shared/StatusBadge',
  component: StatusBadge,
} satisfies Meta<typeof StatusBadge>;

export default meta;
type Story = StoryObj<typeof meta>;

export const Success: Story = { args: { tone: 'success', label: 'Active' } };
export const Danger: Story = { args: { tone: 'danger', label: 'Overdue' } };
```

</details>

<details>
<summary>Exercise 2 (Easy): Add Default Spy Args to Meta</summary>

Configure `meta.args` for `FilterBarView` (`search`, `onSearchChange`) using `fn()` so individual stories don't repeat them.

**Solution:**
```tsx
import type { Meta } from '@storybook/react';
import { fn } from '@storybook/test';
import { FilterBarView } from './FilterBarView';

const meta = {
  title: 'Features/Projects/FilterBarView',
  component: FilterBarView,
  args: {
    search: '',
    onSearchChange: fn(),
  },
} satisfies Meta<typeof FilterBarView>;

export default meta;
```

</details>

<details>
<summary>Exercise 3 (Medium): Write a play Function for Search Input</summary>

Add a `play` function that types `'Billing'` into the search input (`aria-label="Search projects"`) and asserts `args.onSearchChange` was called.

**Solution:**
```tsx
export const SearchTyping: Story = {
  args: { projects: [] },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    const input = canvas.getByLabelText('Search projects');
    await userEvent.type(input, 'Billing');
    await expect(args.onSearchChange).toHaveBeenCalled();
  },
};
```

</details>

<details>
<summary>Exercise 4 (Medium): Configure Storybook to Index Only ui/ Folders</summary>

Update `.storybook/main.ts` `stories` array so `model/` containers cannot be accidentally added as stories.

**Solution:**
```ts
stories: [
  '../src/shared/ui/**/*.stories.@(ts|tsx)',
  '../src/features/**/ui/**/*.stories.@(ts|tsx)',
],
```

</details>

<details>
<summary>Exercise 5 (Hard): Create a Visual Stress-Test Story for Long Text</summary>

Write an `Overflow` story for `ProjectListView` testing a 120-character project name and disabled archiving state.

**Solution:**
```tsx
export const LongNameAndArchiving: Story = {
  args: {
    isArchiving: true,
    projects: [
      {
        id: 'p-long',
        name: 'Enterprise Multi-Region Billing & Compliance Consolidation Initiative Phase 2026',
        budgetLabel: '$1,250,000.00',
        isArchived: false,
      },
    ],
  },
};
```

</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Provider-Coupled Story into a Pure UI Story</summary>

A story currently wraps `<BillingHeader />` in `<QueryClientProvider>` because `<BillingHeader />` calls `useBillingPlan()`. Describe the 2-step refactor to remove the provider from Storybook.

**Solution:**
1. Move `useBillingPlan()` into `features/billing/model/useBillingHeaderViewModel.ts` and `BillingHeaderContainer.tsx`.
2. Change `features/billing/ui/BillingHeaderView.tsx` to accept `{ planName: string; isPastDue: boolean }` props only, then point `BillingHeaderView.stories.tsx` at `BillingHeaderView` with plain `args` and zero providers.

</details>

---

**Navigation:** [← Previous: Enforcing Boundaries with ESLint & Dependency Cruiser](./06-enforcing-boundaries-with-eslint-and-dependency-cruiser.md) | [Module Index](./README.md) | Next: —
