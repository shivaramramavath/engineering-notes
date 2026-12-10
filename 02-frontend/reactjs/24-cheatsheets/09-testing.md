# Testing with Vitest 5.1, RTL v16 & Playwright Cheatsheet

> **Version baseline:** `vitest` v5.1.2 | `@testing-library/react` v16.x | `msw` v2 | `@playwright/test` | **Layer:** Per-layer test pyramid

---

## 1. Per-Layer Testing Matrix (`RR_ARCHITECTURE_RULES.md`)

| Layer | Tooling | Setup Required |
| :--- | :--- | :--- |
| **`domain/`** | Vitest plain unit tests | Zero React, zero DOM, zero mocks |
| **`api/`** | Vitest + MSW or in-memory fake | Contract tests against `ApiClient` interface |
| **`state/`** | Vitest | Direct `store.getState()` / `reset()` tests |
| **`model/`** | Vitest + `renderHook` | Inject fake `ApiClient` / `Storage` / `Clock` via deps |
| **`ui/`** | Vitest + RTL + `axe` | **Props only — zero providers, zero QueryClient, zero Router** |
| **Container / E2E** | Vitest + RTL or Playwright | Integration / real-browser smoke test with MSW or live server |

---

## 2. RTL Query Priority Cheat Sheet

| Query | Use For | Screen-Reader Accessible? |
| :--- | :--- | :--- |
| `getByRole('button', { name: /save/i })` | Buttons, links, headings, checkboxes, alerts | Yes (Primary Choice) |
| `getByLabelText(/email/i)` | Form controls with `<label>` | Yes |
| `getByPlaceholderText(/search/i)` | Inputs without visible labels | Partial |
| `getByText(/no results/i)` | Static non-interactive text | Yes |
| `getByTestId('chart-canvas')` | Canvas, SVG, non-semantic containers | Fallback only |

---

## 3. Pure `ui/` Component Test (Zero Providers)

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { TodoItemView } from '../ui/TodoItemView';

describe('TodoItemView', () => {
  it('calls onToggle with id when checkbox is clicked', async () => {
    const user = userEvent.setup();
    const onToggle = vi.fn();

    render(<TodoItemView id="t1" title="Ship React 19" completed={false} onToggle={onToggle} />);

    await user.click(screen.getByRole('checkbox', { name: /ship react 19/i }));
    expect(onToggle).toHaveBeenCalledWith('t1');
  });
});
```

---

## 4. `model/` View-Model `renderHook` Test (Fake `ApiClient`)

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { createFakeTodoApi } from '../api/fakeTodoApi';
import { useTodosViewModel } from '../model/useTodosViewModel';

describe('useTodosViewModel', () => {
  it('loads todos from injected ApiClient fake', async () => {
    const queryClient = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const fakeApi = createFakeTodoApi([{ id: '1', title: 'Test', completed: false }]);

    const { result } = renderHook(() => useTodosViewModel({ client: fakeApi }), {
      wrapper: ({ children }) => <QueryClientProvider client={queryClient}>{children}</QueryClientProvider>,
    });

    await waitFor(() => expect(result.current.isPending).toBe(false));
    expect(result.current.todos).toHaveLength(1);
  });
});
```

---

## 5. Async Waiters, MSW v2 & Vitest 5.1 Rules

- **Vitest 5.1 strictness:** Always `await` async assertions (`await expect(locator).rejects.toThrow()`, `await user.click(...)`, `await screen.findByRole('alert')`). Un-awaited async assertions fail in Vitest 5.1.
- **Disappearance:** `await waitFor(() => expect(screen.queryByRole('status')).not.toBeInTheDocument());`

```ts
// MSW v2 handler
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/todos', () => HttpResponse.json([{ id: '1', title: 'Write tests', completed: true }])),
];
```

---

**Navigation:** [← Previous: shadcn/ui & Radix UI](./08-shadcn-ui.md) | [Module Index](./README.md) | [Next: Layered Architecture & ViewModels →](./10-layered-architecture-and-viewmodels.md)
