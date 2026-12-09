# Clipboard and Web Share APIs

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; timer cleanup in `useClipboard` prevents state updates on unmounted components in StrictMode.

---

## 1. Concept Overview

Copying an API key, invite link, or code snippet—and sharing content via the OS share sheet—are everyday UX flows.

In plain words:
1. **Clipboard API (`navigator.clipboard.writeText`)**: Asynchronously writes text to the user's system clipboard (requires a **secure context**: `https://` or `localhost`, and typically a user gesture like a click).
2. **Web Share API (`navigator.share`)**: Opens the native OS share sheet (iOS, Android, macOS, Windows) with `{ title, text, url }`. Always feature-detect `navigator.canShare` / `navigator.share` and fall back to Copy-to-Clipboard on unsupported desktop browsers!

```mermaid
flowchart LR
    CLICK["User Click"] -->|"copy(text)"| CLIP["shared/dom-hooks/useClipboard"]
    CLICK -->|"share(data)"| SHARE["shared/dom-hooks/useWebShare"]
    CLIP -->|"isCopied, error"| UI["ui/ CopyButton"]
    SHARE -->|"canShare, share()"| UI2["ui/ ShareButton (fallback: Copy)"]
```

---

## 2. Key Mechanics & Architecture

### Secure Context & Transient Activation

- Both `navigator.clipboard.writeText()` and `navigator.share()` require **HTTPS** (or `http://localhost`).
- `navigator.share()` strictly requires **transient user activation** (must be called inside a `click` or `keydown` handler—never inside a `useEffect` on mount!).
- `useClipboard` typically resets `status: 'copied'` back to `'idle'` after `2000ms`; always clear that `setTimeout` on unmount or consecutive clicks.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Async promises triggered from user event handlers; timer cleanup runs in `useEffect` (**Commit Phase**). |
| **Batching Semantics** | State updates after `await navigator.clipboard.writeText()` batch in React 19 automatically. |
| **StrictMode Behavior** | Cleaning up reset timers in `useEffect` prevents leaked timeouts in dev StrictMode. |
| **React Compiler Impact** | `copy` and `share` callbacks are automatically memoized or stabilized; no manual `useCallback` required when Compiler is active. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe & StrictMode-Safe `useClipboard` (`shared/dom-hooks/useClipboard.ts`)

```ts
// src/shared/dom-hooks/useClipboard.ts
import { useCallback, useEffect, useRef, useState } from 'react';

export type ClipboardStatus = 'idle' | 'copied' | 'error';

export function useClipboard(resetDelayMs = 2000) {
  const [status, setStatus] = useState<ClipboardStatus>('idle');
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  useEffect(() => {
    return () => {
      if (timerRef.current) clearTimeout(timerRef.current);
    };
  }, []);

  const copy = useCallback(
    async (text: string): Promise<boolean> => {
      if (typeof navigator === 'undefined' || !navigator.clipboard?.writeText) {
        setStatus('error');
        return false;
      }
      try {
        await navigator.clipboard.writeText(text);
        setStatus('copied');
        if (timerRef.current) clearTimeout(timerRef.current);
        timerRef.current = setTimeout(() => setStatus('idle'), resetDelayMs);
        return true;
      } catch {
        setStatus('error');
        return false;
      }
    },
    [resetDelayMs],
  );

  return { status, isCopied: status === 'copied', copy };
}
```

### 3.2 `useWebShare` with Feature Detection (`shared/dom-hooks/useWebShare.ts`)

```ts
// src/shared/dom-hooks/useWebShare.ts
import { useCallback, useState } from 'react';

export interface SharePayload {
  title?: string;
  text?: string;
  url?: string;
}

export function useWebShare() {
  const [error, setError] = useState<string | null>(null);
  const isSupported = typeof navigator !== 'undefined' && typeof navigator.share === 'function';

  const share = useCallback(
    async (payload: SharePayload): Promise<boolean> => {
      if (!isSupported) return false;
      setError(null);
      try {
        await navigator.share(payload);
        return true;
      } catch (err) {
        // User cancelling the share sheet throws AbortError — not an app failure
        if (err instanceof DOMException && err.name === 'AbortError') {
          return false;
        }
        setError('Unable to open share sheet');
        return false;
      }
    },
    [isSupported],
  );

  return { isSupported, error, share };
}
```

### 3.3 Pure `ui/` Copy & Share Buttons

```tsx
// src/shared/ui/CopyButton.tsx
export interface CopyButtonProps {
  isCopied: boolean;
  label?: string;
  onCopy: () => void;
}

export function CopyButton({ isCopied, label = 'Copy link', onCopy }: CopyButtonProps) {
  return (
    <button
      type="button"
      onClick={onCopy}
      aria-live="polite"
      className="rounded border px-3 py-1.5 text-sm font-medium"
    >
      {isCopied ? 'Copied!' : label}
    </button>
  );
}
```

### 3.4 Failure Mode & Fix: Treating `AbortError` in `navigator.share()` as a Crash

When a user taps "Share" and then dismisses the native OS share sheet without picking an app, the browser rejects `navigator.share()` with `DOMException('AbortError')`. Always ignore `AbortError` so users don't see a false red error banner when they simply changed their mind.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using legacy `document.execCommand('copy')` as primary path | Deprecated, synchronous, and requires injecting temporary `<textarea>` elements. | Use `navigator.clipboard.writeText()` with clean feature detection. |
| Calling `navigator.share()` without checking `typeof navigator.share === 'function'` | Throws `TypeError` on desktop Firefox or non-HTTPS origins. | Feature-detect `isSupported` and fall back to `useClipboard().copy(url)`. |
| Showing an error toast when `navigator.share` rejects with `AbortError` | User dismissing the share sheet is normal cancellation, not an error. | Check `err instanceof DOMException && err.name === 'AbortError'` and ignore it. |
| Leaving `setTimeout` uncancelled on unmount | Fires `setStatus('idle')` after component unmounts. | Clear `timerRef.current` in `useEffect` cleanup. |
| Reading `navigator.clipboard.readText()` silently on mount | Triggers intrusive browser permission prompt and fails without user gesture. | Only read clipboard on explicit user action (e.g., "Paste" button). |
| Hardcoding business URLs inside `ui/CopyButton.tsx` | Couples `ui/` to routing/domain logic. | Pass `onCopy` callback from `model/` into pure `ui/CopyButton`. |

---

## 5. React Internals: Beneath the Abstraction

`useClipboard` stores the timeout ID in a `useRef` rather than `useState` because changing the timer handle does not affect rendered output. Calling `clearTimeout` before starting a new timer ensures rapid double-clicks reset the 2-second countdown cleanly.

---

## 6. Performance, Bundling & React Compiler

- **Zero bundle cost**: Both hooks are pure TypeScript wrappers around native browser APIs (~50 lines total).
- **No unnecessary re-renders**: Only `status` / `error` transitions trigger renders.

---

## 7. Accessibility (a11y) & Usability

- **Screen-reader feedback**: Adding `aria-live="polite"` on `<CopyButton />` (or a dedicated status region) ensures screen readers announce `"Copied!"` when the button label changes.
- **Keyboard support**: Always use a native `<button type="button">` so `Enter` and `Space` both trigger transient user activation for `navigator.share()` and `navigator.clipboard`.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `navigator.clipboard` & `navigator.share` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useClipboard.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useClipboard } from '../useClipboard';

beforeEach(() => {
  vi.useFakeTimers();
  vi.stubGlobal('navigator', {
    clipboard: { writeText: vi.fn().mockResolvedValue(undefined) },
  });
});

afterEach(() => {
  vi.useRealTimers();
  vi.unstubAllGlobals();
});

describe('useClipboard', () => {
  it('copies text and resets status after delay', async () => {
    const { result } = renderHook(() => useClipboard(2000));

    await act(async () => {
      const ok = await result.current.copy('https://example.com');
      expect(ok).toBe(true);
    });

    expect(result.current.isCopied).toBe(true);

    act(() => {
      vi.advanceTimersByTime(2000);
    });
    expect(result.current.isCopied).toBe(false);
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Grant clipboard permissions via `await context.grantPermissions(['clipboard-read', 'clipboard-write']);`
- Click `<CopyButton />`, then assert `await page.evaluate(() => navigator.clipboard.readText())` equals the expected URL!

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `setTimeout` + async promise callbacks | Updates inside `setTimeout` were not batched; manual cleanup required. |
| **React 18** | Automatic batching in promises & timeouts | State updates after `await navigator.clipboard.writeText()` batch automatically. |
| **React 19** | `useTransition` / Actions + React Compiler 1.0 | Works seamlessly inside React 19 event handlers and transitions. |

---

## 10. Security & Hardening

- **Sanitize shared URLs**: Before passing a URL to `navigator.share({ url })` or `copy(url)`, ensure it is a valid `https:` URL in `domain/`—never copy/share `javascript:` URIs.
- **No secret leakage in share sheets**: Never include bearer tokens or private query params in shareable URLs.

---

## 11. Real-World Case Study

A developer portal added a "Share Snippet" button on mobile and desktop. On iOS/Android, `useWebShare` opens the native OS share sheet; on desktop browsers where `navigator.share` is unavailable, `model/useShareViewModel.ts` automatically falls back to `useClipboard().copy(url)` and displays `"Link copied!"` in the pure `ui/ShareButton`.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `navigator.clipboard.writeText()` fail on `http://` (non-localhost) sites?</summary>

The Async Clipboard API is restricted to **Secure Contexts** (`https://` or `http://localhost`) to prevent man-in-the-middle scripts from hijacking the user's clipboard.

</details>

<details>
<summary>2. How should you handle `AbortError` from `navigator.share()`?</summary>

Ignore `AbortError` (`err instanceof DOMException && err.name === 'AbortError'`) because it means the user simply closed the native share sheet without selecting a target.

</details>

<details>
<summary>3. Why must `navigator.share()` be called inside a click/key handler?</summary>

Browsers require **transient user activation** (a recent user gesture) to prevent pages from spamming native OS share dialogs on load.

</details>

<details>
<summary>4. How do you prevent memory leaks in `useClipboard` when resetting `isCopied`?</summary>

Store the `setTimeout` ID in a `useRef` and clear it both before scheduling a new timeout and in `useEffect` unmount cleanup.

</details>

<details>
<summary>5. How do you test real clipboard writes in Playwright?</summary>

Call `await context.grantPermissions(['clipboard-read', 'clipboard-write'])`, click the copy button, and read back `await page.evaluate(() => navigator.clipboard.readText())`.

</details>

<details>
<summary>6. What fallback should you provide when `navigator.share` is unsupported?</summary>

Fall back to `useClipboard().copy(url)` so desktop users still get a working one-click copy experience.

</details>

<details>
<summary>7. Why add `aria-live="polite"` on `<CopyButton />`?</summary>

When the button text changes from `"Copy link"` to `"Copied!"`, `aria-live="polite"` ensures screen readers announce the confirmation.

</details>

<details>
<summary>8. How do you test `useClipboard` in Vitest/jsdom?</summary>

Stub `navigator.clipboard.writeText` with `vi.stubGlobal` and use `vi.useFakeTimers()` to verify the `isCopied` reset delay.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `ShareOrCopyButton` combining `useWebShare` and `useClipboard`</summary>

Use `useWebShare` when `isSupported` is true, falling back to `useClipboard` otherwise.

```tsx
import { useClipboard } from '../../../shared/dom-hooks/useClipboard';
import { useWebShare } from '../../../shared/dom-hooks/useWebShare';

export function ShareOrCopyButton({ title, url }: { title: string; url: string }) {
  const { isSupported, share } = useWebShare();
  const { isCopied, copy } = useClipboard();

  const handleClick = () => {
    if (isSupported) void share({ title, url });
    else void copy(url);
  };

  return (
    <button type="button" onClick={handleClick}>
      {isSupported ? 'Share' : isCopied ? 'Copied!' : 'Copy link'}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Validate shareable URLs in `domain/`</summary>

Write a pure `domain/` helper rejecting `javascript:` URLs.

```ts
export function isSafeShareUrl(raw: string): boolean {
  try {
    const parsed = new URL(raw);
    return parsed.protocol === 'https:' || parsed.protocol === 'http:';
  } catch {
    return false;
  }
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Test `useWebShare` ignoring `AbortError`</summary>

Mock `navigator.share` rejecting with `new DOMException('Cancelled', 'AbortError')` and assert `error` remains `null`.

```tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { useWebShare } from '../useWebShare';

afterEach(() => vi.unstubAllGlobals());

describe('useWebShare', () => {
  it('ignores AbortError when user cancels share sheet', async () => {
    vi.stubGlobal('navigator', {
      share: vi.fn().mockRejectedValue(new DOMException('Cancelled', 'AbortError')),
    });
    const { result } = renderHook(() => useWebShare());

    await act(async () => {
      const ok = await result.current.share({ url: 'https://example.com' });
      expect(ok).toBe(false);
    });
    expect(result.current.error).toBeNull();
  });
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Support `navigator.canShare` for file sharing</summary>

Extend `useWebShare` to check `navigator.canShare?.(payload) ?? true` before calling `navigator.share(payload)`.

```ts
export function canSharePayload(payload: ShareData): boolean {
  if (typeof navigator === 'undefined' || typeof navigator.share !== 'function') return false;
  return typeof navigator.canShare === 'function' ? navigator.canShare(payload) : true;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Playwright clipboard verification test</summary>

Grant clipboard permissions, click `<CopyButton />`, and verify `navigator.clipboard.readText()`.

```ts
import { expect, test } from '@playwright/test';

test('copies invite link to real clipboard', async ({ context, page }) => {
  await context.grantPermissions(['clipboard-read', 'clipboard-write']);
  await page.goto('/invite');
  await page.getByRole('button', { name: /copy link/i }).click();
  await expect(page.getByRole('button')).toHaveText('Copied!');
  const text = await page.evaluate(() => navigator.clipboard.readText());
  expect(text).toContain('https://');
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a `CodeBlockWithCopy` pure `ui/` component</summary>

Accept `code: string`, `isCopied: boolean`, and `onCopy: () => void` props so `CodeBlockWithCopy` has zero direct `navigator` imports.

```tsx
export function CodeBlockWithCopy({
  code,
  isCopied,
  onCopy,
}: {
  code: string;
  isCopied: boolean;
  onCopy: () => void;
}) {
  return (
    <div className="relative rounded bg-slate-900 p-4 text-slate-100">
      <button type="button" onClick={onCopy} className="absolute right-2 top-2 text-xs">
        {isCopied ? 'Copied' : 'Copy'}
      </button>
      <pre><code>{code}</code></pre>
    </div>
  );
}
```

</details>

---

**Navigation:** [← Previous: `BroadcastChannel` & Multi-Tab Sync](./09-broadcastchannel-and-multi-tab-sync.md) | [Module Index](./README.md) | [Next: Geolocation & Permissions API →](./11-geolocation-and-the-permissions-api.md)
