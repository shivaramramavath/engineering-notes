# TypeScript 7 with React 19 Cheatsheet

> **Version baseline:** TypeScript 7.0 (`tsgo`) | React 19.3 | **Layer:** `domain/` (pure TS), `ui/` (prop contracts), `model/` (VM contracts)

---

## 1. Common Prop Types

```tsx
import type { CSSProperties, Dispatch, ReactElement, ReactNode, Ref, SetStateAction } from 'react';

interface PanelProps {
  title: string;
  count: number;
  isActive: boolean;
  children: ReactNode;                    // Anything renderable (JSX, string, number, null)
  icon?: ReactElement;                    // Strictly a single JSX element
  style?: CSSProperties;
  ref?: Ref<HTMLDivElement>;              // React 19: ref as a regular prop
  onSelect: (id: string) => void;
  onSave: (payload: Record<string, string>) => Promise<void>;
  setCount: Dispatch<SetStateAction<number>>;
}
```

---

## 2. Event Handler Types

| Event | TypeScript Type | Common Property |
| :--- | :--- | :--- |
| Click / Mouse | `React.MouseEvent<HTMLButtonElement>` | `e.currentTarget`, `e.clientX` |
| Form Submit | `React.FormEvent<HTMLFormElement>` | `e.preventDefault()` |
| Input Change | `React.ChangeEvent<HTMLInputElement>` | `e.target.value`, `e.target.checked` |
| Select / Textarea | `React.ChangeEvent<HTMLSelectElement \| HTMLTextAreaElement>` | `e.target.value` |
| Keyboard | `React.KeyboardEvent<HTMLInputElement>` | `e.key === 'Enter'`, `e.metaKey` |
| Focus / Blur | `React.FocusEvent<HTMLInputElement>` | `e.relatedTarget` |

---

## 3. Extending Native Elements (`ComponentProps`)

```tsx
import type { ComponentProps } from 'react';

interface ButtonProps extends ComponentProps<'button'> {
  isLoading?: boolean;
  variant?: 'primary' | 'ghost';
}

export function Button({ isLoading = false, variant = 'primary', disabled, children, ref, ...props }: ButtonProps) {
  return (
    <button ref={ref} disabled={disabled || isLoading} data-variant={variant} {...props}>
      {isLoading ? 'Loading...' : children}
    </button>
  );
}
```

---

## 4. Discriminated Union Props & Generic Components

Use discriminated unions to make impossible prop combinations unrepresentable at compile time:

```tsx
// Discriminated union: either link or button action, never both
type ActionProps =
  | { kind: 'link'; href: string; label: string }
  | { kind: 'button'; onClick: () => void; label: string };

// Generic list component
interface DataListProps<T extends { id: string }> {
  items: readonly T[];
  renderItem: (item: T) => React.ReactNode;
}

export function DataList<T extends { id: string }>({ items, renderItem }: DataListProps<T>) {
  return <ul>{items.map((item) => <li key={item.id}>{renderItem(item)}</li>)}</ul>;
}
```

---

## 5. Hook & View-Model Contracts (`model/` -> `ui/`)

```ts
// domain/task.ts (pure TS — zero React imports)
export interface Task {
  readonly id: string;
  readonly title: string;
  readonly completed: boolean;
}

// model/useTasksViewModel.ts contract
export interface TasksViewProps {
  tasks: readonly Task[];
  isLoading: boolean;
  errorMessage: string | null;
  onToggleTask: (id: string) => void;
  onRetry: () => void;
}
```

```tsx
// Hook typings
const [user, setUser] = useState<User | null>(null);
const inputRef = useRef<HTMLInputElement>(null);     // DOM ref (readonly .current in React 19 types)
const timerRef = useRef<number | null>(null);        // Mutable value ref
```

> **React 19 Type Change:** `useRef<T>(null)` now requires an initial argument (`useRef<number | null>(null)` instead of `useRef<number>()`), and `JSX.Element` is scoped under `React.JSX.Element`.

---

**Navigation:** [← Previous: React Hooks](./01-hooks.md) | [Module Index](./README.md) | [Next: React Router v8 & TanStack Router →](./03-react-router.md)
