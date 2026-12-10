# Sonner (`sonner`)

- **Category**: UI Primitives / Notifications
- **Package**: `sonner`
- **Version tested**: `2.0.8` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` (`<Toaster />`) | `shared/` (`Notifier` adapter)

---

## 1. Purpose & When to Use (and Not Use)

Sonner is an opinionated, accessible toast notification library for React with swipe-to-dismiss, stacking, promise-tracking toasts (`toast.promise`), and zero-config styling or Tailwind integration.

**Use it when:**
- Showing transient, non-blocking feedback after mutations ("Saved", "Link copied", "Failed to sync — Retry").
- Wrapping async mutations with automatic loading/success/error transitions via `toast.promise()`.

**Do NOT use it when:**
- Communicating critical validation errors or destructive confirmations — use inline form errors or an accessible `<Dialog role="alertdialog">`.
- Importing `toast` directly inside `ui/` components or `domain/` functions — inject a `Notifier` interface into `model/` instead.

---

## 2. Installation & Setup

```bash
npm install sonner
```

Render `<Toaster />` once at the `app/` shell root (`position="bottom-right"`, `richColors`, `closeButton`).

---

## 3. Minimal Layered Example

Define a `Notifier` port in `shared/utils/notifier.ts`, implement it with `sonner` in `app/sonnerNotifier.ts`, and inject it into `model/` so `ui/` and `domain/` remain decoupled.

```ts
// src/shared/utils/notifier.ts
export interface Notifier {
  success(message: string): void;
  error(message: string): void;
}
```

```ts
// src/app/sonnerNotifier.ts
import { toast } from 'sonner';
import type { Notifier } from '@/shared/utils/notifier';

export const sonnerNotifier: Notifier = {
  success: (message) => {
    toast.success(message);
  },
  error: (message) => {
    toast.error(message);
  },
};
```

```ts
// src/features/profile/model/useSaveProfileViewModel.ts
import type { Notifier } from '@/shared/utils/notifier';

export function useSaveProfileViewModel(notifier: Notifier) {
  const handleSave = async (saveFn: () => Promise<void>) => {
    try {
      await saveFn();
      notifier.success('Profile updated');
    } catch {
      notifier.error('Could not save profile');
    }
  };

  return { handleSave };
}
```

```tsx
// src/app/AppShell.tsx
import { Toaster } from 'sonner';
import type { ReactNode } from 'react';

export function AppShell({ children }: { children: ReactNode }) {
  return (
    <>
      {children}
      <Toaster position="bottom-right" richColors closeButton />
    </>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Toaster />` | Portal container rendering active toasts | `app/` / `ui/` | Mount once at root; supports `theme`, `richColors`, `expand` |
| `toast.success(msg, opts)` | Triggers success toast | `app/` adapter | Returns toast `id` for programmatic dismissal |
| `toast.error(msg, opts)` | Triggers error toast | `app/` adapter | Supports `action: { label, onClick }` |
| `toast.promise(p, msgs)` | Tracks async promise lifecycle | `app/` adapter | Transitions `loading` → `success` or `error` |
| `toast.dismiss(id?)` | Dismisses one or all toasts | `app/` adapter | Omit `id` to clear all visible toasts |
| `useSonner()` | Reads currently active toasts | `ui/` | Useful for custom notification indicators or tests |

---

## 5. Gotchas & Common Mistakes

- **Calling `toast()` directly inside `ui/` or `domain/`:** Hardcodes a global singleton and forces toast DOM side effects during unit tests. Always wrap behind a `Notifier` interface.
- **Mounting multiple `<Toaster />` instances:** Causes duplicate stacked toasts on every trigger. Mount `<Toaster />` once at the application root.
- **Using toasts for form field errors:** Toasts auto-dismiss and are hard for screen-reader users to associate with a specific `<input>`. Keep validation feedback inline.

---

## 6. Layer Fit & Replaceability

`<Toaster />` is a `ui/`/`app/` mount point, while `toast.*` calls are side effects triggered from `model/` through an injected `Notifier` interface (`RR_ARCHITECTURE_RULES.md` §3). In Vitest unit tests for `model/`, pass `{ success: vi.fn(), error: vi.fn() }` without mounting `<Toaster />` or JSDOM portals.

---

## 7. Official Links & Further Reading

- [Official Docs (Sonner)](https://sonner.emilkowal.ski/)
- Deep dive in this track: [Toasts & Notifications](../09-ui-components/08-toasts-and-notifications.md)
