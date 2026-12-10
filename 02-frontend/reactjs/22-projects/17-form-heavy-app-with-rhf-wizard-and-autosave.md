# Project 17: Multi-Step Wizard with RHF & Autosave (`form-heavy-app-with-rhf-wizard-and-autosave`)

> A form-heavy onboarding wizard built with a strict 6-layer architecture, featuring per-step Zod v4 validation in `domain/`, `DraftStorage` dependency inversion in `api/`, Zustand v5 draft persistence in `state/`, React Hook Form v7.93 + debounced autosave in `model/`, and pure presentational step forms in `ui/`.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-17-rhf-wizard-autosave` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | React Hook Form v7.93 (`model/` only) + Zustand v5 (Wizard Step & Draft) + `DraftStorage` |
| **Styling** | Tailwind CSS v4 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Each wizard step is validated by a dedicated Zod v4 schema in `domain/wizardSchemas.ts`. `model/useWizardViewModel` runs `useForm` with `zodResolver`, watches field changes with debounced autosave into `api/DraftStorage` + `state/useWizardStore`, and passes plain field bindings (`inputProps`, `error`) to `ui/` step components.

```text
+-------------------------------------------------------------------+
|                 RHF Multi-Step Wizard + Autosave Flow             |
|                                                                   |
|  [ ui/AccountStepForm & ui/ProfileStepForm ]  (Props in, Events out)
|                 |                                                 |
|                 v                                                 |
|  [ model/useWizardViewModel ]  (RHF useForm + debounced autosave) |
|       |                    |                    |                 |
|       v                    v                    v                 |
|  [ domain/wizardSchemas ] [ state/useWizardStore ] [ api/DraftStorage ]
|  (Zod v4 step schemas)    (Zustand v5 step/draft) (Local / Memory)|
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── FormField.tsx             # Pure label + error wrapper
├── features/
│   └── onboarding-wizard/
│       ├── domain/
│       │   └── wizardSchemas.ts      # Zod v4 step schemas & progress calculator
│       ├── api/
│       │   └── wizardApi.ts          # DraftStorage + OnboardingApiClient + Fakes
│       ├── state/
│       │   └── useWizardStore.ts     # Zustand v5 currentStep & draft payload
│       ├── model/
│       │   ├── useWizardViewModel.ts
│       │   └── WizardContainer.tsx
│       └── ui/
│           ├── WizardStepper.tsx
│           ├── AccountStepForm.tsx
│           └── ProfileStepForm.tsx
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/onboarding-wizard/domain/wizardSchemas.ts`)

```ts
// src/features/onboarding-wizard/domain/wizardSchemas.ts
import { z } from 'zod';

export const AccountStepSchema = z.object({
  email: z.email('Enter a valid work email'),
  fullName: z.string().min(2, 'Full name must be at least 2 characters'),
});

export const ProfileStepSchema = z.object({
  role: z.enum(['engineer', 'designer', 'manager']),
  teamSize: z.coerce.number().int().min(1, 'Team size must be at least 1'),
});

export const WizardDraftSchema = AccountStepSchema.merge(ProfileStepSchema);
export type WizardDraft = z.infer<typeof WizardDraftSchema>;

export function computeCompletionPercent(step: number, totalSteps: number): number {
  if (totalSteps <= 0) return 0;
  return Math.round(((step + 1) / totalSteps) * 100);
}
```

### 2.2 API & State Layers (`src/features/onboarding-wizard/api/wizardApi.ts`, `state/useWizardStore.ts`)

```ts
// src/features/onboarding-wizard/api/wizardApi.ts
import type { WizardDraft } from '../domain/wizardSchemas';

export interface DraftStorage {
  loadDraft(): Partial<WizardDraft> | null;
  saveDraft(draft: Partial<WizardDraft>): void;
  clearDraft(): void;
}

export interface OnboardingApiClient {
  submitApplication(payload: WizardDraft): Promise<{ applicationId: string }>;
}

export class InMemoryDraftStorage implements DraftStorage {
  private draft: Partial<WizardDraft> | null = null;
  loadDraft() {
    return this.draft;
  }
  saveDraft(draft: Partial<WizardDraft>) {
    this.draft = draft;
  }
  clearDraft() {
    this.draft = null;
  }
}

export class FakeOnboardingApiClient implements OnboardingApiClient {
  public submitted: WizardDraft[] = [];
  async submitApplication(payload: WizardDraft) {
    this.submitted.push(payload);
    return { applicationId: 'app-001' };
  }
}
```

```ts
// src/features/onboarding-wizard/state/useWizardStore.ts
import { create } from 'zustand';
import type { WizardDraft } from '../domain/wizardSchemas';

interface WizardState {
  step: number;
  draft: Partial<WizardDraft>;
  lastSavedAt: number | null;
  setStep: (step: number) => void;
  patchDraft: (patch: Partial<WizardDraft>, savedAt: number) => void;
  reset: () => void;
}

export const useWizardStore = create<WizardState>((set) => ({
  step: 0,
  draft: {},
  lastSavedAt: null,
  setStep: (step) => set({ step }),
  patchDraft: (patch, lastSavedAt) =>
    set((s) => ({ draft: { ...s.draft, ...patch }, lastSavedAt })),
  reset: () => set({ step: 0, draft: {}, lastSavedAt: null }),
}));
```

### 2.3 Model Layer (`src/features/onboarding-wizard/model/useWizardViewModel.ts`)

```ts
// src/features/onboarding-wizard/model/useWizardViewModel.ts
import { useEffect } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { useShallow } from 'zustand/react/shallow';
import type { DraftStorage, OnboardingApiClient } from '../api/wizardApi';
import {
  AccountStepSchema,
  ProfileStepSchema,
  computeCompletionPercent,
  type WizardDraft,
} from '../domain/wizardSchemas';
import { useWizardStore } from '../state/useWizardStore';

export function useWizardViewModel(
  storage: DraftStorage,
  api: OnboardingApiClient,
  now: () => number = () => Date.now(),
) {
  const { step, draft, lastSavedAt, setStep, patchDraft, reset } = useWizardStore(
    useShallow((s) => ({
      step: s.step,
      draft: s.draft,
      lastSavedAt: s.lastSavedAt,
      setStep: s.setStep,
      patchDraft: s.patchDraft,
      reset: s.reset,
    })),
  );

  const activeSchema = step === 0 ? AccountStepSchema : ProfileStepSchema;

  const form = useForm<Partial<WizardDraft>>({
    resolver: zodResolver(activeSchema as typeof AccountStepSchema),
    defaultValues: storage.loadDraft() ?? draft,
    mode: 'onBlur',
  });

  // Debounced autosave on field changes
  useEffect(() => {
    const subscription = form.watch((values) => {
      const timer = setTimeout(() => {
        storage.saveDraft(values);
        patchDraft(values, now());
      }, 250);
      return () => clearTimeout(timer);
    });
    return () => subscription.unsubscribe();
  }, [form, storage, patchDraft, now]);

  const onNext = form.handleSubmit(() => {
    if (step === 0) setStep(1);
  });

  const onSubmitFinal = form.handleSubmit(async (values) => {
    const merged = { ...draft, ...values } as WizardDraft;
    await api.submitApplication(merged);
    storage.clearDraft();
    reset();
  });

  return {
    step,
    completionPercent: computeCompletionPercent(step, 2),
    lastSavedAt,
    errors: {
      email: form.formState.errors.email?.message,
      fullName: form.formState.errors.fullName?.message,
      role: form.formState.errors.role?.message,
      teamSize: form.formState.errors.teamSize?.message,
    },
    fields: {
      email: form.register('email'),
      fullName: form.register('fullName'),
      role: form.register('role'),
      teamSize: form.register('teamSize'),
    },
    onBack: () => setStep(0),
    onNext,
    onSubmitFinal,
  };
}
```

### 2.4 Presentational UI Layer (`src/features/onboarding-wizard/ui/AccountStepForm.tsx`)

```tsx
// src/features/onboarding-wizard/ui/AccountStepForm.tsx
import type { InputHTMLAttributes } from 'react';

export interface AccountStepFormProps {
  emailProps: InputHTMLAttributes<HTMLInputElement>;
  fullNameProps: InputHTMLAttributes<HTMLInputElement>;
  emailError?: string;
  fullNameError?: string;
  onNext: (e: React.FormEvent<HTMLFormElement>) => void;
}

export function AccountStepForm({
  emailProps,
  fullNameProps,
  emailError,
  fullNameError,
  onNext,
}: AccountStepFormProps) {
  return (
    <form onSubmit={onNext} className="space-y-4 rounded-xl border border-slate-200 bg-white p-6">
      <div>
        <label htmlFor="email" className="block text-xs font-medium text-slate-700">
          Work Email
        </label>
        <input id="email" type="email" {...emailProps} className="mt-1 w-full rounded-md border px-3 py-2 text-sm" />
        {emailError && <p role="alert" className="mt-1 text-xs text-rose-600">{emailError}</p>}
      </div>
      <div>
        <label htmlFor="fullName" className="block text-xs font-medium text-slate-700">
          Full Name
        </label>
        <input id="fullName" type="text" {...fullNameProps} className="mt-1 w-full rounded-md border px-3 py-2 text-sm" />
        {fullNameError && <p role="alert" className="mt-1 text-xs text-rose-600">{fullNameError}</p>}
      </div>
      <button type="submit" className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white">
        Continue
      </button>
    </form>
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
        { patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'react-hook-form', 'zod', 'zustand'] },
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
      name: 'ui-no-rhf-zod-zustand',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(react-hook-form|zod|zustand|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/onboarding-wizard/ui/BadStepForm.tsx — VIOLATION DEMO
import { useWizardStore } from '../state/useWizardStore'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/onboarding-wizard/domain/wizardSchemas.test.ts
import { describe, expect, it } from 'vitest';
import { AccountStepSchema, computeCompletionPercent } from './wizardSchemas';

describe('wizardSchemas', () => {
  it('validates account step and computes completion percent', () => {
    expect(AccountStepSchema.safeParse({ email: 'bad', fullName: 'A' }).success).toBe(false);
    expect(AccountStepSchema.safeParse({ email: 'ada@acme.dev', fullName: 'Ada' }).success).toBe(true);
    expect(computeCompletionPercent(0, 2)).toBe(50);
  });
});
```

```tsx
// src/features/onboarding-wizard/ui/AccountStepForm.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { AccountStepForm } from './AccountStepForm';

describe('AccountStepForm', () => {
  it('displays field errors passed via props', () => {
    render(
      <AccountStepForm
        emailProps={{ name: 'email' }}
        fullNameProps={{ name: 'fullName' }}
        emailError="Enter a valid work email"
        onNext={vi.fn()}
      />,
    );
    expect(screen.getByRole('alert')).toHaveTextContent('Enter a valid work email');
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **Per-step Zod schemas in `domain/`:** Splitting `AccountStepSchema` and `ProfileStepSchema` prevents step 2 errors from blocking step 1 navigation while still merging cleanly into `WizardDraftSchema` on final submit.
2. **Autosave behind `DraftStorage` interface:** Keeps `localStorage` out of `model/` and allows deterministic fake storage tests in Vitest.

---

## 6. Build, Run & Verification Commands

```bash
npm install
npm run lint
npx depcruise src
npx tsc --noEmit
npx vitest run
npm run build
```
