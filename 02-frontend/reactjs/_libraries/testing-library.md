# React Testing Library (`@testing-library/react`, `@testing-library/user-event`)

- **Category**: Testing
- **Package**: `@testing-library/react`, `@testing-library/user-event`, `@testing-library/jest-dom`
- **Version tested**: `@testing-library/react@16.3.x`, `@testing-library/user-event@14.6+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` tests (props-only, zero providers) + `model/` (`renderHook`) + container integration tests

---

## 1. Purpose & When to Use (and Not Use)

`@testing-library/react` v16.3 tests React 19 components through user-observable DOM and ARIA semantics (`getByRole`, `getByLabelText`, `findByRole`) rather than internal component state or class names. v16.3 includes full async `act()` support for React 19 Transitions, Actions (`useActionState`), and `use()`.

**Use `@testing-library/react` when:**
- Testing `ui/` components in isolation with **plain props and zero providers** (`QueryClient`, Router, or Zustand are never needed for `ui/` tests).
- Testing `model/` hooks via `renderHook` with injected fake `ApiClient` / `Storage` dependencies.
- Writing one container integration test per feature wiring MSW + providers.

**Do NOT use `@testing-library/react` when:**
- Testing pure `domain/` business rules, Zod schemas, or mappers — plain Vitest unit tests run faster with zero DOM (`jsdom`/`happy-dom`).
- Testing real browser layout, CSS, ResizeObserver, or multi-page E2E flows — use **Playwright** or Vitest Browser Mode.

---

## 2. Installation & Setup

```bash
npm install -D @testing-library/react @testing-library/user-event @testing-library/jest-dom
```

Import `@testing-library/jest-dom/vitest` once in `src/test/setupTests.ts` so matchers like `toBeInTheDocument()` and `toHaveAccessibleName()` are globally typed.

---

## 3. Minimal Layered Example

### A. Props-Only `ui/` Component Test (Zero Providers)

```tsx
// features/users/ui/UsersListView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { UsersListView } from './UsersListView';

describe('UsersListView', () => {
  it('renders users and emits onCreateUser when clicked', async () => {
    const user = userEvent.setup();
    const onCreateUser = vi.fn();

    render(
      <UsersListView
        users={[{ id: '1', name: 'Alice' }]}
        isLoading={false}
        errorMessage={null}
        isCreating={false}
        onCreateUser={onCreateUser}
      />,
    );

    expect(screen.getByText('Alice')).toBeInTheDocument();

    await user.click(screen.getByRole('button', { name: /add member/i }));
    expect(onCreateUser).toHaveBeenCalledWith('New Member');
  });

  it('renders loading status without throwing', () => {
    render(
      <UsersListView
        users={[]}
        isLoading={true}
        errorMessage={null}
        isCreating={false}
        onCreateUser={vi.fn()}
      />,
    );
    expect(screen.getByRole('status')).toHaveTextContent(/loading users/i);
  });
});
```

### B. `model/` Hook Test with In-Memory Fake `ApiClient`

```tsx
// features/users/model/useUsersViewModel.test.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it } from 'vitest';
import type { UserApiClient } from '../api/userQueries';
import { useUsersViewModel } from './useUsersViewModel';

function createWrapper() {
  const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>
  );
}

describe('useUsersViewModel', () => {
  it('loads users from injected ApiClient', async () => {
    const fakeApi: UserApiClient = {
      listUsers: async () => [{ id: '1', name: 'Alice' }],
      createUser: async ({ name }) => ({ id: '2', name }),
    };

    const { result } = renderHook(() => useUsersViewModel(fakeApi), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.isLoading).toBe(false));
    expect(result.current.users).toEqual([{ id: '1', name: 'Alice' }]);
  });
});
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `render(ui, options?)` | Mounts React tree into test DOM | `ui/` + integration tests | `ui/` tests pass props directly with no `wrapper` |
| `renderHook(fn, { wrapper })` | Tests custom hooks in isolation | `model/` tests | Inject fake `ApiClient` / `Storage` dependencies |
| `screen.getByRole(role, opts)` | Queries by ARIA role & accessible name | All DOM tests | Highest-priority query; catches missing labels/roles |
| `screen.findBy*(...)` | Async polling query (returns Promise) | Async tests | Prefer over wrapping `getBy*` in `waitFor` |
| `screen.queryBy*(...)` | Returns `null` when absent | All DOM tests | Use only for asserting non-existence (`not.toBeInTheDocument()`) |
| `userEvent.setup()` | Realistic pointer/keyboard simulator | All DOM tests | Always `await user.click()` / `await user.type()` |

---

## 5. Gotchas & Common Mistakes

- **Using `fireEvent` instead of `userEvent.setup()`:** `fireEvent.click()` skips focus, hover, and keyboard sequences, missing real accessibility bugs.
- **Wrapping `findBy*` inside `waitFor()`:** `findBy*` already polls with `waitFor()` internally; nesting them hides errors and slows tests.
- **Overusing `data-testid`:** Masks missing `<label>` associations and inaccessible `<div onClick>` elements. Always reach for `getByRole` / `getByLabelText` first.
- **Requiring `QueryClientProvider` + `MemoryRouter` in `ui/` tests:** Indicates a fat component; split logic into `model/` so `ui/` tests stay pure and fast.

---

## 6. Layer Fit & Replaceability

Testing Library enforces our 6-layer architecture: **`ui/`** tests run with plain props and zero providers; **`model/`** tests use `renderHook` with fake interfaces; **`domain/`** uses plain Vitest without RTL at all; and **MSW** handles `api/` contract tests + one container integration test per feature.

---

## 7. Official Links & Further Reading

- [Official Docs (testing-library.com)](https://testing-library.com/docs/react-testing-library/intro/)
- Deep dive in this track: [Testing & Debugging](../18-testing-and-debugging/README.md) & [Accessibility](../08-accessibility/README.md)
