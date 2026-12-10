# Storybook (`@storybook/react-vite`)

- **Category**: Testing & UI Documentation
- **Package**: `storybook`, `@storybook/react-vite`, `@storybook/test`
- **Version tested**: `8.5+` / `9.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` & `shared/ui/` (props-only stories; optional container stories with MSW)

---

## 1. Purpose & When to Use (and Not Use)

Storybook develops, documents, and visually tests `ui/` and `shared/ui/` components in isolation using **Component Story Format 3 (CSF 3)** (`Meta` + `StoryObj`), interactive `args` controls, `autodocs`, and browser-based `play()` interaction tests.

**Use Storybook when:**
- You are building a design system in `shared/ui/` or presentational `ui/` components with multiple visual states (loading, empty, error, disabled).
- You want living component documentation (`tags: ['autodocs']`) and automated `play()` interaction + accessibility checks.

**Do NOT use Storybook when:**
- Writing stories that require complex Redux/Query/Router/Auth provider trees just to render a button or card — if a `ui/` component needs providers, it is violating `RR_ARCHITECTURE_RULES.md`. Keep `ui/` **props-only** so stories need zero providers!

---

## 2. Installation & Setup

```bash
npx storybook@latest init
```

Import your Tailwind CSS v4 stylesheet once in `.storybook/preview.ts`:

```ts
// .storybook/preview.ts
import type { Preview } from '@storybook/react';
import '../src/index.css';

const preview: Preview = {
  parameters: {
    controls: { expanded: true },
  },
};

export default preview;
```

---

## 3. Minimal Layered Example

Because `ui/` components only accept plain props and emit callbacks, Storybook stories require **zero** `QueryClientProvider`, Zustand stores, or routers:

```tsx
// features/tasks/ui/TaskDueBadge.tsx
export interface TaskDueBadgeProps {
  title: string;
  formattedDueDate: string;
  isOverdue: boolean;
  onComplete: () => void;
}

export function TaskDueBadge({
  title,
  formattedDueDate,
  isOverdue,
  onComplete,
}: TaskDueBadgeProps) {
  return (
    <div className="flex items-center justify-between gap-4 rounded-lg border p-3">
      <div>
        <h3 className="font-medium text-slate-900">{title}</h3>
        <p className={isOverdue ? 'text-xs text-red-600' : 'text-xs text-slate-500'}>
          Due: {formattedDueDate}
        </p>
      </div>
      <button
        type="button"
        onClick={onComplete}
        className="rounded border px-2.5 py-1 text-xs font-medium hover:bg-slate-50"
      >
        Complete
      </button>
    </div>
  );
}
```

```tsx
// features/tasks/ui/TaskDueBadge.stories.tsx
// Props-only CSF 3 story — zero providers, zero API mocks!
import type { Meta, StoryObj } from '@storybook/react';
import { expect, fn, userEvent, within } from '@storybook/test';
import { TaskDueBadge } from './TaskDueBadge';

const meta: Meta<typeof TaskDueBadge> = {
  title: 'Features/Tasks/TaskDueBadge',
  component: TaskDueBadge,
  tags: ['autodocs'],
  args: {
    onComplete: fn(),
  },
};

export default meta;
type Story = StoryObj<typeof TaskDueBadge>;

export const Default: Story = {
  args: {
    title: 'Review architecture PR',
    formattedDueDate: 'Dec 15, 2026',
    isOverdue: false,
  },
};

export const OverdueInteraction: Story = {
  args: {
    title: 'Rotate API keys',
    formattedDueDate: 'Dec 01, 2026',
    isOverdue: true,
  },
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button', { name: /complete/i }));
    await expect(args.onComplete).toHaveBeenCalledOnce();
  },
};
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `Meta<typeof Component>` | Story metadata, `tags: ['autodocs']`, `argTypes` | `ui/` stories | Configures controls and docs page |
| `StoryObj<typeof Component>` | Typed CSF 3 story object | `ui/` stories | Replaces legacy CSF 2 template functions |
| `fn()` (`@storybook/test`) | Spy callback for action props | `ui/` stories | Logs calls in Actions panel & asserts in `play()` |
| `play({ canvasElement, args })` | Automated browser interaction test | `ui/` stories | Uses Testing Library (`within`, `userEvent`, `expect`) |
| `decorators` | Global/story-level wrapper | `.storybook/preview.ts` | Keep to theme/font wrappers for `ui/` stories |

---

## 5. Gotchas & Common Mistakes

- **Wrapping every story in `QueryClientProvider` + `MemoryRouter`:** Signals that your `ui/` component is a fat component importing `model/` or `api/`. Refactor the component to props-only `ui/` and story that instead.
- **Using legacy CSF 2 function templates (`const Template = (args) => ...`):** Loses CSF 3 type inference and concise `args` composition.
- **Connecting stories to real staging/production APIs:** Causes flaky CI runs. For the rare container story, use `msw-storybook-addon` or inject a fake `ApiClient`.
- **Omitting `tags: ['autodocs']`:** Disables automatic prop-table documentation.

---

## 6. Layer Fit & Replaceability

Storybook targets **`shared/ui/`** and **`features/*/ui/`** exclusively with **props-only stories**. This validates your architectural boundary automatically: if a component cannot be rendered in Storybook with plain `args` and `fn()`, it has leaked `model/`, `state/`, or `api/` dependencies into `ui/`.

---

## 7. Official Links & Further Reading

- [Official Docs (storybook.js.org)](https://storybook.js.org/docs)
- Deep dive in this track: [UI Components](../09-ui-components/README.md) & [Testing & Debugging](../18-testing-and-debugging/README.md)
