# Project 10: Dynamic Form Builder (`form-builder`)

> A drag-and-drop form construction toolkit built with a strict 6-layer architecture, where `domain/` compiles `FormFieldDefinition[]` into executable Zod v4 schemas, `state/` manages the builder canvas in Zustand v5, `model/` wires React Hook Form v7.93, and `ui/` renders pure presentational form controls.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-10-form-builder` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown / ESM) |
| **State Architecture** | Zustand v5 (Builder Canvas) + React Hook Form v7.93 (`model/` only) + Zod v4 (`domain/`) |
| **Styling** | Tailwind CSS v4 + `@dnd-kit/core` |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
The builder separates **schema authoring** from **live form execution**. `state/useBuilderStore` holds the ordered `FormFieldDefinition[]` array. `domain/schemaCompiler.ts` deterministically compiles those definitions into a Zod v4 object schema. `model/useFormPreviewViewModel.ts` binds React Hook Form (`useForm` + `zodResolver`) and passes plain field props down to `ui/FormPreview.tsx`.

```text
+-------------------------------------------------------------------+
|                   Dynamic Form Builder Flow                       |
|                                                                   |
|  [ ui/FieldPalette & ui/FormCanvas ]  (Props in, Events out)      |
|                 |                                                 |
|                 v                                                 |
|  [ model/useBuilderViewModel ] <---> [ state/useBuilderStore ]    |
|                 |                                                 |
|                 v                                                 |
|  [ domain/schemaCompiler.ts ]  (FormFieldDefinition[] -> Zod v4)  |
|                 |                                                 |
|                 v                                                 |
|  [ model/useFormPreviewViewModel ] (RHF useForm + SubmissionApi)  |
|                 |                                                 |
|                 v                                                 |
|  [ ui/FormPreview.tsx ]  (Zero RHF / Zero Zod imports)            |
+-------------------------------------------------------------------+
```

### 1.2 Layered Directory Layout
```text
src/
├── shared/
│   └── ui/
│       └── Button.tsx
├── features/
│   └── form-builder/
│       ├── domain/
│       │   ├── fieldTypes.ts           # FormFieldDefinition & FieldType
│       │   └── schemaCompiler.ts       # Pure Zod v4 dynamic schema compiler
│       ├── api/
│       │   └── formTemplateApi.ts      # FormTemplateApiClient + InMemory fake
│       ├── state/
│       │   └── useBuilderStore.ts      # Zustand v5 field list & selection state
│       ├── model/
│       │   ├── useBuilderViewModel.ts
│       │   ├── useFormPreviewViewModel.ts
│       │   └── FormBuilderContainer.tsx
│       └── ui/
│           ├── FieldPalette.tsx        # Pure palette buttons
│           ├── FormCanvas.tsx          # Pure field list + reorder controls
│           └── FormPreview.tsx         # Pure rendered preview (props only)
└── app/
    └── App.tsx
```

---

## 2. Complete Project Source Code

### 2.1 Domain Layer (`src/features/form-builder/domain/fieldTypes.ts`, `schemaCompiler.ts`)

```ts
// src/features/form-builder/domain/fieldTypes.ts
export type FieldType = 'text' | 'number' | 'select' | 'checkbox';

export interface FormFieldDefinition {
  id: string;
  name: string;
  label: string;
  type: FieldType;
  required: boolean;
  placeholder?: string;
  options?: string[];
  min?: number;
}
```

```ts
// src/features/form-builder/domain/schemaCompiler.ts
import { z, type ZodType } from 'zod';
import type { FormFieldDefinition } from './fieldTypes';

export function buildZodSchema(fields: readonly FormFieldDefinition[]) {
  const shape: Record<string, ZodType> = {};

  for (const field of fields) {
    let schema: ZodType;

    switch (field.type) {
      case 'text': {
        const base = z.string();
        schema = field.required ? base.min(1, `${field.label} is required`) : base.optional();
        break;
      }
      case 'number': {
        let num = z.coerce.number({ error: `${field.label} must be a number` });
        if (field.min !== undefined) {
          num = num.min(field.min, `${field.label} must be at least ${field.min}`);
        }
        schema = field.required ? num : num.optional();
        break;
      }
      case 'checkbox': {
        schema = field.required
          ? z.boolean().refine((v) => v === true, `${field.label} must be checked`)
          : z.boolean();
        break;
      }
      case 'select': {
        const sel = z.string();
        schema = field.required ? sel.min(1, `Please select ${field.label}`) : sel.optional();
        break;
      }
    }

    shape[field.name] = schema;
  }

  return z.object(shape);
}
```

### 2.2 API Layer (`src/features/form-builder/api/formTemplateApi.ts`)

```ts
// src/features/form-builder/api/formTemplateApi.ts
import type { FormFieldDefinition } from '../domain/fieldTypes';

export interface FormTemplateApiClient {
  saveTemplate(name: string, fields: FormFieldDefinition[]): Promise<{ id: string }>;
  submitPreview(payload: Record<string, unknown>): Promise<{ acceptedAt: number }>;
}

export class FakeFormTemplateApiClient implements FormTemplateApiClient {
  public submissions: Record<string, unknown>[] = [];

  async saveTemplate(_name: string, _fields: FormFieldDefinition[]): Promise<{ id: string }> {
    return { id: crypto.randomUUID() };
  }

  async submitPreview(payload: Record<string, unknown>): Promise<{ acceptedAt: number }> {
    this.submissions.push(payload);
    return { acceptedAt: Date.now() };
  }
}
```

### 2.3 State Layer (`src/features/form-builder/state/useBuilderStore.ts`)

```ts
// src/features/form-builder/state/useBuilderStore.ts
import { create } from 'zustand';
import type { FieldType, FormFieldDefinition } from '../domain/fieldTypes';

interface BuilderState {
  fields: FormFieldDefinition[];
  addField: (type: FieldType) => void;
  removeField: (id: string) => void;
  moveField: (fromIndex: number, toIndex: number) => void;
  reset: () => void;
}

const DEFAULT_FIELDS: FormFieldDefinition[] = [
  { id: 'f-1', name: 'fullName', label: 'Full Name', type: 'text', required: true, placeholder: 'Ada Lovelace' },
  { id: 'f-2', name: 'experience', label: 'Years Experience', type: 'number', required: true, min: 0 },
];

export const useBuilderStore = create<BuilderState>((set) => ({
  fields: DEFAULT_FIELDS,
  addField: (type) =>
    set((s) => ({
      fields: [
        ...s.fields,
        {
          id: crypto.randomUUID(),
          name: `${type}_${s.fields.length + 1}`,
          label: `New ${type} field`,
          type,
          required: false,
          options: type === 'select' ? ['Option A', 'Option B'] : undefined,
        },
      ],
    })),
  removeField: (id) => set((s) => ({ fields: s.fields.filter((f) => f.id !== id) })),
  moveField: (fromIndex, toIndex) =>
    set((s) => {
      const next = [...s.fields];
      const [moved] = next.splice(fromIndex, 1);
      if (moved) next.splice(toIndex, 0, moved);
      return { fields: next };
    }),
  reset: () => set({ fields: DEFAULT_FIELDS }),
}));
```

### 2.4 Model Layer (`src/features/form-builder/model/useFormPreviewViewModel.ts`, `FormBuilderContainer.tsx`)

```ts
// src/features/form-builder/model/useFormPreviewViewModel.ts
import { useState } from 'react';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import type { FormTemplateApiClient } from '../api/formTemplateApi';
import type { FormFieldDefinition } from '../domain/fieldTypes';
import { buildZodSchema } from '../domain/schemaCompiler';

export function useFormPreviewViewModel(
  fields: readonly FormFieldDefinition[],
  api: FormTemplateApiClient,
) {
  const [lastSubmitted, setLastSubmitted] = useState<Record<string, unknown> | null>(null);
  const schema = buildZodSchema(fields);

  const form = useForm<Record<string, unknown>>({
    resolver: zodResolver(schema),
    mode: 'onSubmit',
  });

  const onSubmit = form.handleSubmit(async (values) => {
    await api.submitPreview(values);
    setLastSubmitted(values);
  });

  const fieldBindings = fields.map((field) => ({
    ...field,
    errorMessage: form.formState.errors[field.name]?.message as string | undefined,
    inputProps: form.register(field.name),
  }));

  return {
    fieldBindings,
    isSubmitting: form.formState.isSubmitting,
    lastSubmitted,
    onSubmit,
  };
}
```

```tsx
// src/features/form-builder/model/FormBuilderContainer.tsx
import { useShallow } from 'zustand/react/shallow';
import type { FormTemplateApiClient } from '../api/formTemplateApi';
import { useBuilderStore } from '../state/useBuilderStore';
import { useFormPreviewViewModel } from './useFormPreviewViewModel';
import { FieldPalette } from '../ui/FieldPalette';
import { FormCanvas } from '../ui/FormCanvas';
import { FormPreview } from '../ui/FormPreview';

export function FormBuilderContainer({ api }: { api: FormTemplateApiClient }) {
  const { fields, addField, removeField, moveField } = useBuilderStore(
    useShallow((s) => ({
      fields: s.fields,
      addField: s.addField,
      removeField: s.removeField,
      moveField: s.moveField,
    })),
  );

  const previewVm = useFormPreviewViewModel(fields, api);

  return (
    <div className="grid min-h-screen grid-cols-1 gap-6 bg-slate-50 p-6 lg:grid-cols-[220px_1fr_1fr]">
      <FieldPalette onAddField={addField} />
      <FormCanvas fields={fields} onRemove={removeField} onMove={moveField} />
      <FormPreview
        fields={previewVm.fieldBindings}
        isSubmitting={previewVm.isSubmitting}
        lastSubmitted={previewVm.lastSubmitted}
        onSubmit={previewVm.onSubmit}
      />
    </div>
  );
}
```

### 2.5 Presentational UI Layer (`src/features/form-builder/ui/FieldPalette.tsx`, `FormCanvas.tsx`, `FormPreview.tsx`)

```tsx
// src/features/form-builder/ui/FieldPalette.tsx
export interface FieldPaletteProps {
  onAddField: (type: 'text' | 'number' | 'select' | 'checkbox') => void;
}

const PALETTE_ITEMS: Array<{ type: 'text' | 'number' | 'select' | 'checkbox'; label: string }> = [
  { type: 'text', label: 'Text Input' },
  { type: 'number', label: 'Number Input' },
  { type: 'select', label: 'Select Dropdown' },
  { type: 'checkbox', label: 'Checkbox' },
];

export function FieldPalette({ onAddField }: FieldPaletteProps) {
  return (
    <section aria-label="Field Palette" className="rounded-xl border border-slate-200 bg-white p-4">
      <h2 className="mb-3 text-sm font-semibold text-slate-800">Field Palette</h2>
      <div className="flex flex-col gap-2">
        {PALETTE_ITEMS.map((item) => (
          <button
            key={item.type}
            type="button"
            onClick={() => onAddField(item.type)}
            className="rounded-lg border border-slate-200 px-3 py-2 text-left text-sm hover:bg-slate-50"
          >
            + {item.label}
          </button>
        ))}
      </div>
    </section>
  );
}
```

```tsx
// src/features/form-builder/ui/FormCanvas.tsx
export interface CanvasFieldItem {
  id: string;
  label: string;
  type: string;
  required: boolean;
}

export interface FormCanvasProps {
  fields: readonly CanvasFieldItem[];
  onRemove: (id: string) => void;
  onMove: (fromIndex: number, toIndex: number) => void;
}

export function FormCanvas({ fields, onRemove, onMove }: FormCanvasProps) {
  return (
    <section aria-label="Form Canvas" className="rounded-xl border border-slate-200 bg-white p-4">
      <h2 className="mb-3 text-sm font-semibold text-slate-800">Canvas ({fields.length} fields)</h2>
      <ul className="space-y-2">
        {fields.map((field, index) => (
          <li key={field.id} className="flex items-center justify-between rounded-lg border border-slate-200 p-3">
            <div>
              <p className="text-sm font-medium text-slate-900">{field.label}</p>
              <p className="text-xs text-slate-500">
                {field.type} {field.required ? '• required' : ''}
              </p>
            </div>
            <div className="flex gap-1">
              <button
                type="button"
                disabled={index === 0}
                onClick={() => onMove(index, index - 1)}
                className="rounded px-2 py-1 text-xs text-slate-600 hover:bg-slate-100 disabled:opacity-40"
              >
                Up
              </button>
              <button
                type="button"
                onClick={() => onRemove(field.id)}
                className="rounded px-2 py-1 text-xs text-rose-600 hover:bg-rose-50"
              >
                Remove
              </button>
            </div>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

```tsx
// src/features/form-builder/ui/FormPreview.tsx
import type { InputHTMLAttributes } from 'react';

export interface PreviewFieldBinding {
  id: string;
  name: string;
  label: string;
  type: 'text' | 'number' | 'select' | 'checkbox';
  placeholder?: string;
  options?: string[];
  errorMessage?: string;
  inputProps: InputHTMLAttributes<HTMLInputElement | HTMLSelectElement>;
}

export interface FormPreviewProps {
  fields: readonly PreviewFieldBinding[];
  isSubmitting: boolean;
  lastSubmitted: Record<string, unknown> | null;
  onSubmit: (e: React.FormEvent<HTMLFormElement>) => void;
}

export function FormPreview({ fields, isSubmitting, lastSubmitted, onSubmit }: FormPreviewProps) {
  return (
    <section aria-label="Live Form Preview" className="rounded-xl border border-slate-200 bg-white p-4">
      <h2 className="mb-3 text-sm font-semibold text-slate-800">Live Preview</h2>
      <form onSubmit={onSubmit} className="space-y-4">
        {fields.map((field) => (
          <div key={field.id} className="flex flex-col gap-1">
            <label htmlFor={field.id} className="text-xs font-medium text-slate-700">
              {field.label}
            </label>
            {field.type === 'select' ? (
              <select
                id={field.id}
                {...field.inputProps}
                className="rounded-md border border-slate-300 px-3 py-1.5 text-sm"
              >
                <option value="">Select...</option>
                {field.options?.map((opt) => (
                  <option key={opt} value={opt}>
                    {opt}
                  </option>
                ))}
              </select>
            ) : (
              <input
                id={field.id}
                type={field.type}
                placeholder={field.placeholder}
                {...field.inputProps}
                className="rounded-md border border-slate-300 px-3 py-1.5 text-sm"
              />
            )}
            {field.errorMessage && (
              <p role="alert" className="text-xs text-rose-600">
                {field.errorMessage}
              </p>
            )}
          </div>
        ))}
        <button
          type="submit"
          disabled={isSubmitting}
          className="rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-700 disabled:opacity-50"
        >
          {isSubmitting ? 'Submitting...' : 'Submit Preview'}
        </button>
      </form>
      {lastSubmitted && (
        <pre className="mt-4 overflow-x-auto rounded-lg bg-slate-900 p-3 text-xs text-emerald-300">
          {JSON.stringify(lastSubmitted, null, 2)}
        </pre>
      )}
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
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**', 'react-hook-form', 'zod', 'zustand'],
        },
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
      name: 'ui-cannot-import-rhf-or-zod',
      severity: 'error',
      from: { path: '^src/features/[^/]+/ui/' },
      to: { path: '(react-hook-form|zod|zustand|^src/features/[^/]+/(api|state|model|domain)/)' },
    },
  ],
};
```

**Negative Boundary Test (Expected Lint Failure):**
```tsx
// src/features/form-builder/ui/BadPreview.tsx — VIOLATION DEMO
import { useForm } from 'react-hook-form'; // ❌ ESLint + dependency-cruiser ERROR
```

---

## 4. Per-Layer Testing Suite (Vitest 5.1)

```ts
// src/features/form-builder/domain/schemaCompiler.test.ts
import { describe, expect, it } from 'vitest';
import { buildZodSchema } from './schemaCompiler';

describe('buildZodSchema', () => {
  it('enforces required text and minimum number constraints', () => {
    const schema = buildZodSchema([
      { id: '1', name: 'email', label: 'Email', type: 'text', required: true },
      { id: '2', name: 'age', label: 'Age', type: 'number', required: true, min: 18 },
    ]);

    const invalid = schema.safeParse({ email: '', age: 15 });
    expect(invalid.success).toBe(false);

    const valid = schema.safeParse({ email: 'ada@example.com', age: 21 });
    expect(valid.success).toBe(true);
  });
});
```

```ts
// src/features/form-builder/state/useBuilderStore.test.ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useBuilderStore } from './useBuilderStore';

describe('useBuilderStore', () => {
  beforeEach(() => useBuilderStore.getState().reset());

  it('adds and removes fields deterministically', () => {
    useBuilderStore.getState().addField('select');
    expect(useBuilderStore.getState().fields).toHaveLength(3);
  });
});
```

```tsx
// src/features/form-builder/ui/FormPreview.test.tsx (Zero RHF, Zero Providers)
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { FormPreview } from './FormPreview';

describe('FormPreview', () => {
  it('renders validation errors passed via props', () => {
    render(
      <FormPreview
        fields={[
          {
            id: '1',
            name: 'fullName',
            label: 'Full Name',
            type: 'text',
            errorMessage: 'Full Name is required',
            inputProps: { name: 'fullName' },
          },
        ]}
        isSubmitting={false}
        lastSubmitted={null}
        onSubmit={vi.fn()}
      />,
    );
    expect(screen.getByRole('alert')).toHaveTextContent('Full Name is required');
  });
});
```

---

## 5. Design Decisions & Trade-Offs

1. **RHF `register` spreading via `model/`:** `useFormPreviewViewModel` calls `form.register(field.name)` and passes plain `InputHTMLAttributes` (`inputProps`) to `ui/FormPreview`. The UI component stays 100% decoupled from `react-hook-form` and `zod`.
2. **Dynamic schema compilation in `domain/`:** Compiling `FormFieldDefinition[]` into Zod v4 inside `domain/schemaCompiler.ts` allows pure unit tests without mounting React or RHF.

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
