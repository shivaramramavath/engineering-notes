# React Hooks Cheatsheet

> **Version baseline:** React 19.3 | `eslint-plugin-react-hooks` v7.1.1 (Compiler rules built-in) | **Layer:** `model/` (view-models) & `ui/` (visual-only local state)

---

## 1. Core State, Ref & Effect Hooks

| Hook | Signature | Primary Use Case |
| :--- | :--- | :--- |
| `useState` | `const [val, setVal] = useState(init)` | Local state (`ui/`: `isOpen` only; `model/`: VM state) |
| `useReducer` | `const [state, dispatch] = useReducer(reducer, init)` | Multi-branch state transitions in `model/` |
| `useEffect` | `useEffect(() => { sub(); return unsub; }, [deps])` | External DOM/subscription sync (NOT data fetching—use TanStack Query) |
| `useLayoutEffect` | `useLayoutEffect(() => { measure(); }, [deps])` | Synchronous DOM measurement before browser paint |
| `useRef` | `const ref = useRef<HTMLDivElement>(null)` | DOM node handle or mutable non-render value |
| `useId` | `const id = useId()` | SSR-safe unique IDs for `htmlFor` / `aria-describedby` |

---

## 2. React 19.2+ `useEffectEvent`

`useEffectEvent` extracts non-reactive reads from `useEffect` so changing a callback or theme does **not** tear down and re-create a subscription.

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useChatRoom(roomId: string, theme: 'light' | 'dark', onConnect: (msg: string) => void) {
  // Always reads latest `theme` and `onConnect` without being an effect dependency
  const handleConnected = useEffectEvent(() => {
    onConnect(`Joined ${roomId} (${theme})`);
  });

  useEffect(() => {
    const conn = connectRoom(roomId);
    conn.on('connected', handleConnected);
    return () => conn.disconnect();
  }, [roomId]); // Only reconnects when `roomId` changes!
}
```

---

## 3. React 19 Data, Action & Optimistic Hooks

### `use(Promise | Context)`
```tsx
import { use } from 'react';

// Unwraps a Promise (suspends until resolved) or reads Context conditionally
function UserSummary({ userPromise, showDetails }: { userPromise: Promise<User>; showDetails: boolean }) {
  const user = use(userPromise);
  if (showDetails) {
    const theme = use(ThemeContext); // Conditional `use()` is valid!
    return <p data-theme={theme}>{user.name}</p>;
  }
  return <p>{user.name}</p>;
}
```

### `useActionState` & `useFormStatus`
```tsx
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus(); // Must be inside a child of <form>
  return <button disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}

export function ProfileActionForm({ saveProfile }: { saveProfile: (name: string) => Promise<string | null> }) {
  const [error, formAction, isPending] = useActionState(
    async (_prevError: string | null, formData: FormData) => {
      const name = String(formData.get('name') ?? '');
      return await saveProfile(name);
    },
    null
  );

  return (
    <form action={formAction}>
      <input name="name" required />
      <SubmitButton />
      {error && <p role="alert">{error}</p>}
      {isPending && <span className="sr-only">Submitting</span>}
    </form>
  );
}
```

### `useOptimistic`
```tsx
import { useOptimistic, useTransition } from 'react';

export function useOptimisticLike(serverLikes: number, sendLike: () => Promise<void>) {
  const [isPending, startTransition] = useTransition();
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    serverLikes,
    (current, delta: number) => current + delta
  );

  const toggleLike = () => {
    startTransition(async () => {
      addOptimisticLike(1); // Instant UI feedback; auto-reverts if promise rejects
      await sendLike();
    });
  };

  return { optimisticLikes, isPending, toggleLike };
}
```

---

## 4. Concurrency & External Store Hooks

```tsx
// 1. Non-blocking state update
const [isPending, startTransition] = useTransition();
startTransition(() => setFilter(nextFilter));

// 2. Defer expensive derived rendering (2nd arg = initial value during mount)
const deferredQuery = useDeferredValue(query, '');

// 3. Subscribe safely to external mutable stores (browser APIs, custom stores)
const isOnline = useSyncExternalStore(subscribeOnline, getOnlineSnapshot, () => true);
```

---

## 5. React Compiler 1.0 & Layer Rules

- **Auto-memoization:** With React Compiler 1.0 enabled, `useMemo` and `useCallback` are emitted automatically during build. Remove redundant manual wrappers unless a third-party non-compiled library requires referential stability.
- **Rules of Hooks (`eslint-plugin-react-hooks` v7.1+):** Never mutate props/state in place, never call hooks conditionally (except `use()`), and keep `useEffect` out of `ui/` unless encapsulated in `shared/dom-hooks/`.
- **Layer placement:** Business hooks (`useCheckoutViewModel`) live in `model/`; neutral DOM hooks (`useInView`) live in `shared/dom-hooks/`; `ui/` only uses local visual state (`isOpen`, `isHovered`).

---

**Navigation:** [← Previous: React 19.3](./00-react.md) | [Module Index](./README.md) | [Next: TypeScript with React →](./02-typescript-react.md)
