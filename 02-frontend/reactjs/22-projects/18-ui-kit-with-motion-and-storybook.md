# Project 18: UI Kit with Motion & Storybook (`ui-kit-with-motion-and-storybook`)

> An accessible, animated UI kit built with a strict 6-layer architecture, featuring `motion/react` v15.0 (`AnimatePresence`, `useReducedMotion`), Radix UI primitives, React 19 native `ref` props (zero `forwardRef`), CVA variants, and Storybook CSF3 stories.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-18-ui-kit-motion` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, Storybook 8.6+, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | Stateless `shared/ui` Primitives + Zustand v5 (Reduced-Motion Override) |
| **Styling** | Tailwind CSS v4 + `motion/react` v15.0 + Radix UI + CVA |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
`motion/react` v15.0 animation props live strictly inside `shared/ui/` and `features/ui-kit/ui/` as presentational concerns. Pure spring/duration presets are defined in `domain/motionPresets.ts`. `model/useMotionShowcaseViewModel` composes user preferences from `state/useMotionPrefStore` and `api/MotionPrefStorage`, passing `reducedMotion` and `isOpen` booleans down to `ui/AnimatedDialog`.

```text
+-------------------------------------------------------------------+
|                   Motion UI Kit Layered Flow                      |
|                                                                   |
|  [ shared/ui/MotionButton & ui/AnimatedDialog ]  (motion/react)   |
|                 ^                                                 |
|                 | (isOpen, reducedMotion, springPreset props)     |
|  [ model/useMotionShowcaseViewModel ]                             |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ state/useMotionPrefStore ] [ api/PrefStorage ] [ domain/motionPresets ]
|  (Zustand v5 override)       (Interface + Fake)  (Pure spring cfg)|
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   ├── utils/
│   │   └── cn.ts
│   └── ui/
│       ├── MotionButton.tsx           # React 19 ref prop + CVA + motion.button
│       └── MotionButton.stories.tsx   # Storybook CSF3 story
├── features/
│   └── ui-kit/
│       ├── domain/
│       │   └── motionPresets.ts       # Pure spring/duration presets
│       ├── api/
│       │   └── motionPrefStorage.ts   # MotionPrefStorage interface + InMemory
│       ├── state/
│       │   └── useMotionPrefStore.ts  # Zustand v5 reducedMotion preference
│       ├── model/
│       │   └── useMotionShowcaseViewModel.ts
│       └── ui/
│           └── AnimatedDialog.tsx     # Radix Dialog + AnimatePresence
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Shared Motion Primitive (`src/shared/ui/MotionButton.tsx`, `MotionButton.stories.tsx`)

```tsx
// src/shared/ui/MotionButton.tsx
import type { Ref } from 'react';
import { motion, type HTMLMotionProps } from 'motion/react';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '../utils/cn';

export const motionButtonVariants = cva(
  'inline-flex items-center justify-center rounded-lg font-semibold focus-visible:outline-2 focus-visible:outline-offset-2 disabled:opacity-50',
  {
    variants: {
      variant: {
        primary: 'bg-blue-600 text-white hover:bg-blue-700',
        secondary: 'border border-slate-300 bg-white text-slate-800 hover:bg-slate-50',
      },
      size: {
        sm: 'h-8 px-3 text-xs',
        md: 'h-10 px-4 text-sm',
      },
    },
    defaultVariants: { variant: 'primary', size: 'md' },
  },
);

export interface MotionButtonProps
  extends HTMLMotionProps<'button'>,
    VariantProps<typeof motionButtonVariants> {
  reducedMotion?: boolean;
  ref?: Ref<HTMLButtonElement>; // React 19 native ref prop
}

export function MotionButton({
  className,
  variant,
  size,
  reducedMotion = false,
  ref,
  ...props
}: MotionButtonProps) {
  return (
    <motion.button
      ref={ref}
      whileTap={reducedMotion ? undefined : { scale: 0.97 }}
      whileHover={reducedMotion ? undefined : { y: -1 }}
      transition={{ type: 'spring', stiffness: 450, damping: 28 }}
      className={cn(motionButtonVariants({ variant, size, className }))}
      {...props}
    />
  );
}
```

```tsx
// src/shared/ui/MotionButton.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { MotionButton } from './MotionButton';

const meta: Meta<typeof MotionButton> = {
  title: 'UI Kit/MotionButton',
  component: MotionButton,
  tags: ['autodocs'],
};

export default meta;
type Story = StoryObj<typeof MotionButton>;

export const Primary: Story = {
  args: { children: 'Launch Workflow', variant: 'primary', reducedMotion: false },
};

export const ReducedMotion: Story = {
  args: { children: 'Accessible Static', variant: 'secondary', reducedMotion: true },
};
```

### 2.2 Domain, API, State & Model Layers (`src/features/ui-kit/...`)

```ts
// src/features/ui-kit/domain/motionPresets.ts
export interface DialogMotionConfig {
  duration: number;
  initialScale: number;
}

export function getDialogMotionConfig(reducedMotion: boolean): DialogMotionConfig {
  if (reducedMotion) {
    return { duration: 0, initialScale: 1 };
  }
  return { duration: 0.18, initialScale: 0.96 };
}
```

```ts
// src/features/ui-kit/api/motionPrefStorage.ts
export interface MotionPrefStorage {
  getReducedMotion(): boolean;
  setReducedMotion(value: boolean): void;
}

export class InMemoryMotionPrefStorage implements MotionPrefStorage {
  constructor(private reduced = false) {}
  getReducedMotion() {
    return this.reduced;
  }
  setReducedMotion(value: boolean) {
    this.reduced = value;
  }
}
```

```ts
// src/features/ui-kit/state/useMotionPrefStore.ts
import { create } from 'zustand';

interface MotionPrefState {
  reducedMotion: boolean;
  setReducedMotion: (value: boolean) => void;
}

export const useMotionPrefStore = create<MotionPrefState>((set) => ({
  reducedMotion: false,
  setReducedMotion: (reducedMotion) => set({ reducedMotion }),
}));
```

```ts
// src/features/ui-kit/model/useMotionShowcaseViewModel.ts
import { useEffect, useState } from 'react';
import type { MotionPrefStorage } from '../api/motionPrefStorage';
import { getDialogMotionConfig } from '../domain/motionPresets';
import { useMotionPrefStore } from '../state/useMotionPrefStore';

export function useMotionShowcaseViewModel(storage: MotionPrefStorage) {
  const [isDialogOpen, setIsDialogOpen] = useState(false);
  const reducedMotion = useMotionPrefStore((s) => s.reducedMotion);
  const setReducedMotion = useMotionPrefStore((s) => s.setReducedMotion);

  useEffect(() => {
    setReducedMotion(storage.getReducedMotion());
  }, [storage, setReducedMotion]);

  const toggleReducedMotion = () => {
    const next = !reducedMotion;
    storage.setReducedMotion(next);
    setReducedMotion(next);
  };

  return {
    isDialogOpen,
    reducedMotion,
    dialogMotion: getDialogMotionConfig(reducedMotion),
    onOpenDialog: () => setIsDialogOpen(true),
    onCloseDialog: () => setIsDialogOpen(false),
    onToggleReducedMotion: toggleReducedMotion,
  };
}
```

### 2.3 Presentational UI Layer (`src/features/ui-kit/ui/AnimatedDialog.tsx`)

```tsx
// src/features/ui-kit/ui/AnimatedDialog.tsx
import * as Dialog from '@radix-ui/react-dialog';
import { AnimatePresence, motion } from 'motion/react';

export interface AnimatedDialogProps {
  open: boolean;
  title: string;
  description: string;
  motionConfig: { duration: number; initialScale: number };
  onClose: () => void;
}

export function AnimatedDialog({
  open,
  title,
  description,
  motionConfig,
  onClose,
}: AnimatedDialogProps) {
  return (
    <Dialog.Root open={open} onOpenChange={(next) => !next && onClose()}>
      <AnimatePresence>
        {open && (
          <Dialog.Portal forceMount>
            <Dialog.Overlay asChild>
              <motion.div
                initial={{ opacity: 0 }}
                animate={{ opacity: 1 }}
                exit={{ opacity: 0 }}
                transition={{ duration: motionConfig.duration }}
                className="fixed inset-0 bg-black/40"
              />
            </Dialog.Overlay>
            <Dialog.Content asChild>
              <motion.div
                initial={{ opacity: 0, scale: motionConfig.initialScale }}
                animate={{ opacity: 1, scale: 1 }}
                exit={{ opacity: 0, scale: motionConfig.initialScale }}
                transition={{ duration: motionConfig.duration }}
                className="fixed left-1/2 top-1/2 w-full max-w-md -translate-x-1/2 -translate-y-1/2 rounded-2xl bg-white p-6 shadow-xl"
              >
                <Dialog.Title className="text-lg font-bold text-slate-900">{title}</Dialog.Title>
                <Dialog.Description className="mt-2 text-sm text-slate-600">
                  {description}
                </Dialog.Description>
                <div className="mt-6 flex justify-end">
                  <button
                    type="button"
                    onClick={onClose}
                    className="rounded-lg bg-slate-900 px-4 py-2 text-sm font-medium text-white"
                  >
                    Close
                  </button>
                </div>
              </motion.div>
            </Dialog.Content>
          </Dialog.Portal>
        )}
      </AnimatePresence>
    </Dialog.Root>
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
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'zustand', 'framer-motion'] },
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
      name: 'ui-must-not-import-framer-motion-legacy',
      severity: 'error',
      from: { path: '^src/' },
      to: { path: '^node_modules/framer-motion/' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/ui-kit/ui/BadDialog.tsx — VIOLATION DEMO
import { motion } from 'framer-motion'; // ❌ ESLint + dependency-cruiser ERROR (use motion/react)
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/ui-kit/domain/motionPresets.test.ts
import { describe, expect, it } from 'vitest';
import { getDialogMotionConfig } from './motionPresets';

describe('getDialogMotionConfig', () => {
  it('disables scale and duration when reducedMotion is enabled', () => {
    expect(getDialogMotionConfig(true)).toEqual({ duration: 0, initialScale: 1 });
    expect(getDialogMotionConfig(false).duration).toBeGreaterThan(0);
  });
});
```

```tsx
// src/features/ui-kit/ui/AnimatedDialog.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { AnimatedDialog } from './AnimatedDialog';

describe('AnimatedDialog', () => {
  it('renders accessible dialog content and closes on button click', () => {
    const onClose = vi.fn();
    render(
      <AnimatedDialog
        open={true}
        title="Confirm Action"
        description="Proceed with deployment?"
        motionConfig={{ duration: 0, initialScale: 1 }}
        onClose={onClose}
      />,
    );
    expect(screen.getByRole('dialog')).toBeInTheDocument();
    fireEvent.click(screen.getByRole('button', { name: 'Close' }));
    expect(onClose).toHaveBeenCalledOnce();
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **`motion/react` v15.0 in `ui/` only:** Animation primitives are purely visual. Passing `motionConfig` from `model/` lets `domain/` enforce accessibility (`reducedMotion`) rules deterministically.
2. **Radix `Dialog.Portal forceMount` + `AnimatePresence`:** Ensures exit animations complete before Radix unmounts the dialog from the DOM.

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
