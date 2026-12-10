# Project 12: Design System with Storybook (`design-system-storybook`)

> An enterprise component library built on React 19 (native `ref` prop, zero `forwardRef`), Radix UI primitives, `class-variance-authority` (CVA), Tailwind CSS v4 tokens, `ThemeStorage` dependency inversion, and Storybook CSF3 + `axe` accessibility tests.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-12-design-system` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, Storybook 8.6+, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | Stateless `shared/ui` Primitives + Zustand v5 (`ThemeMode` / `Density`) |
| **Styling** | Tailwind CSS v4 + CVA + `clsx` + `tailwind-merge` |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Design-system primitives live in `src/shared/ui/` with zero feature imports, using React 19's native `ref` prop and Radix `Slot` (`asChild`) for polymorphic composition. The Storybook/Playground feature (`features/design-system/`) separates token metadata (`domain/`), persisted theme preferences (`api/themeStorage.ts` + `state/useThemeStore.ts`), and pure preview cards (`ui/`).

```text
+-------------------------------------------------------------------+
|                   Design System Layered Flow                      |
|                                                                   |
|  [ shared/ui/Button & shared/ui/Dialog ]  (React 19 ref + Radix)  |
|                 ^                                                 |
|                 |                                                 |
|  [ features/design-system/ui/TokenGallery ] (Props only)          |
|                 ^                                                 |
|                 |                                                 |
|  [ model/useThemeShowcaseViewModel ]                              |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ state/useThemeStore ] [ api/ThemeStorage ] [ domain/tokens.ts ]|
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   ├── utils/
│   │   └── cn.ts                      # clsx + tailwind-merge
│   └── ui/
│       ├── Button.tsx                 # React 19 ref prop + CVA + Radix Slot
│       ├── Badge.tsx                  # Semantic intent pills
│       └── Button.stories.tsx         # Storybook CSF3 matrix
├── features/
│   └── design-system/
│       ├── domain/
│       │   └── tokens.ts              # Pure token metadata & contrast rules
│       ├── api/
│       │   └── themeStorage.ts        # ThemeStorage interface + Local + InMemory
│       ├── state/
│       │   └── useThemeStore.ts       # Zustand v5 theme & density state
│       ├── model/
│       │   ├── useThemeShowcaseViewModel.ts
│       │   └── ThemeShowcaseContainer.tsx
│       └── ui/
│           └── TokenGallery.tsx       # Presentational showcase (props only)
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Shared Primitives (`src/shared/utils/cn.ts`, `src/shared/ui/Button.tsx`, `Button.stories.tsx`)

```ts
// src/shared/utils/cn.ts
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

```tsx
// src/shared/ui/Button.tsx
import type { ButtonHTMLAttributes, Ref } from 'react';
import { Slot } from '@radix-ui/react-slot';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '../utils/cn';

export const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-lg text-sm font-semibold transition-colors focus-visible:outline-2 focus-visible:outline-offset-2 disabled:pointer-events-none disabled:opacity-50',
  {
    variants: {
      variant: {
        default: 'bg-blue-600 text-white hover:bg-blue-700 focus-visible:outline-blue-600',
        destructive: 'bg-rose-600 text-white hover:bg-rose-700 focus-visible:outline-rose-600',
        outline: 'border border-slate-300 bg-transparent text-slate-700 hover:bg-slate-100',
        ghost: 'text-slate-700 hover:bg-slate-100',
      },
      size: {
        sm: 'h-8 px-3 text-xs',
        md: 'h-10 px-4 text-sm',
        lg: 'h-12 px-6 text-base',
      },
    },
    defaultVariants: {
      variant: 'default',
      size: 'md',
    },
  },
);

export interface ButtonProps
  extends ButtonHTMLAttributes<HTMLButtonElement>,
    VariantProps<typeof buttonVariants> {
  asChild?: boolean;
  ref?: Ref<HTMLButtonElement>; // React 19 native ref prop (replaces forwardRef)
}

export function Button({ className, variant, size, asChild = false, ref, ...props }: ButtonProps) {
  const Comp = asChild ? Slot : 'button';
  return <Comp ref={ref} className={cn(buttonVariants({ variant, size, className }))} {...props} />;
}
```

```tsx
// src/shared/ui/Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = {
  title: 'Shared/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: { control: 'select', options: ['default', 'destructive', 'outline', 'ghost'] },
    size: { control: 'select', options: ['sm', 'md', 'lg'] },
  },
};

export default meta;
type Story = StoryObj<typeof Button>;

export const Primary: Story = {
  args: { children: 'Save Changes', variant: 'default', size: 'md' },
};

export const Destructive: Story = {
  args: { children: 'Delete Account', variant: 'destructive', size: 'md' },
};
```

### 2.2 Domain, API, State & Model Layers (`src/features/design-system/...`)

```ts
// src/features/design-system/domain/tokens.ts
export type ThemeMode = 'light' | 'dark';

export interface ColorToken {
  name: string;
  cssVar: string;
  usage: string;
}

export const DESIGN_TOKENS: readonly ColorToken[] = [
  { name: 'Primary', cssVar: '--color-primary', usage: 'Primary CTAs and active focus rings' },
  { name: 'Danger', cssVar: '--color-danger', usage: 'Destructive actions and error alerts' },
];
```

```ts
// src/features/design-system/api/themeStorage.ts
import type { ThemeMode } from '../domain/tokens';

export interface ThemeStorage {
  getTheme(): ThemeMode;
  setTheme(mode: ThemeMode): void;
}

export class LocalThemeStorage implements ThemeStorage {
  constructor(private readonly key = 'ds_theme_mode') {}

  getTheme(): ThemeMode {
    const val = window.localStorage.getItem(this.key);
    return val === 'dark' ? 'dark' : 'light';
  }

  setTheme(mode: ThemeMode): void {
    window.localStorage.setItem(this.key, mode);
  }
}

export class InMemoryThemeStorage implements ThemeStorage {
  constructor(private mode: ThemeMode = 'light') {}
  getTheme(): ThemeMode {
    return this.mode;
  }
  setTheme(mode: ThemeMode): void {
    this.mode = mode;
  }
}
```

```ts
// src/features/design-system/state/useThemeStore.ts
import { create } from 'zustand';
import type { ThemeMode } from '../domain/tokens';

interface ThemeState {
  mode: ThemeMode;
  setMode: (mode: ThemeMode) => void;
}

export const useThemeStore = create<ThemeState>((set) => ({
  mode: 'light',
  setMode: (mode) => set({ mode }),
}));
```

```ts
// src/features/design-system/model/useThemeShowcaseViewModel.ts
import { useEffect } from 'react';
import type { ThemeStorage } from '../api/themeStorage';
import { DESIGN_TOKENS } from '../domain/tokens';
import { useThemeStore } from '../state/useThemeStore';

export function useThemeShowcaseViewModel(storage: ThemeStorage) {
  const mode = useThemeStore((s) => s.mode);
  const setMode = useThemeStore((s) => s.setMode);

  useEffect(() => {
    setMode(storage.getTheme());
  }, [storage, setMode]);

  const toggleTheme = () => {
    const next = mode === 'light' ? 'dark' : 'light';
    storage.setTheme(next);
    setMode(next);
  };

  return { mode, tokens: DESIGN_TOKENS, onToggleTheme: toggleTheme };
}
```

### 2.3 Presentational UI Layer (`src/features/design-system/ui/TokenGallery.tsx`)

```tsx
// src/features/design-system/ui/TokenGallery.tsx
import { Button } from '../../../shared/ui/Button';

export interface TokenItem {
  name: string;
  cssVar: string;
  usage: string;
}

export interface TokenGalleryProps {
  mode: 'light' | 'dark';
  tokens: readonly TokenItem[];
  onToggleTheme: () => void;
}

export function TokenGallery({ mode, tokens, onToggleTheme }: TokenGalleryProps) {
  return (
    <section className={mode === 'dark' ? 'bg-slate-950 p-6 text-white' : 'bg-white p-6 text-slate-900'}>
      <div className="mb-6 flex items-center justify-between">
        <h1 className="text-xl font-bold">Design System Tokens ({mode})</h1>
        <Button variant="outline" onClick={onToggleTheme}>
          Switch to {mode === 'light' ? 'Dark' : 'Light'}
        </Button>
      </div>
      <div className="grid gap-4 sm:grid-cols-2">
        {tokens.map((t) => (
          <div key={t.name} className="rounded-xl border border-slate-200 p-4">
            <div className="font-semibold">{t.name}</div>
            <code className="text-xs text-slate-500">{t.cssVar}</code>
            <p className="mt-1 text-sm">{t.usage}</p>
          </div>
        ))}
      </div>
    </section>
  );
}
```

---

## 3. Automated Boundary Enforcement (ESLint 10 + Dependency Cruiser 18.9)

```js
// eslint.config.js
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  ...tseslint.configs.recommended,
  reactHooks.configs.flat.recommended,
  {
    files: ['src/shared/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': ['error', { patterns: ['**/features/**', 'zustand'] }],
    },
  },
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'zustand'] },
      ],
    },
  },
);
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: 'shared-must-not-depend-on-features',
      severity: 'error',
      from: { path: '^src/shared/' },
      to: { path: '^src/features/' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/shared/ui/BadButton.tsx — VIOLATION DEMO
import { useThemeStore } from '../../features/design-system/state/useThemeStore'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```tsx
// src/shared/ui/Button.test.tsx
import { createRef } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { Button } from './Button';

describe('Button (React 19 ref prop)', () => {
  it('forwards ref directly as a regular prop without forwardRef', () => {
    const ref = createRef<HTMLButtonElement>();
    render(<Button ref={ref}>Click me</Button>);
    expect(ref.current).toBeInstanceOf(HTMLButtonElement);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });
});
```

```ts
// src/features/design-system/model/useThemeShowcaseViewModel.test.ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { InMemoryThemeStorage } from '../api/themeStorage';
import { useThemeShowcaseViewModel } from './useThemeShowcaseViewModel';

describe('useThemeShowcaseViewModel', () => {
  it('toggles theme and persists via ThemeStorage', () => {
    const storage = new InMemoryThemeStorage('light');
    const { result } = renderHook(() => useThemeShowcaseViewModel(storage));

    act(() => result.current.onToggleTheme());
    expect(result.current.mode).toBe('dark');
    expect(storage.getTheme()).toBe('dark');
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **React 19 `ref` prop instead of `forwardRef`:** React 19 passes `ref` as a standard prop, eliminating `forwardRef` boilerplate and `displayName` workarounds across every design-system primitive.
2. **CVA + `tailwind-merge` in `shared/ui/`:** Keeps variant styles declarative and collision-free while allowing consumers to override spacing/layout safely via `className`.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run storybook
```
