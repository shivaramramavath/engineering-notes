# Geolocation and the Permissions API

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; `watchPosition` cleanup via `navigator.geolocation.clearWatch(id)` and `PermissionStatus` listener cleanup prevent battery drain and StrictMode leaks.

---

## 1. Concept Overview

Store locators, delivery trackers, and weather widgets often need the user's geographic coordinates—**only with explicit consent**.

In plain words:
1. **Geolocation API (`navigator.geolocation`)**: Provides `getCurrentPosition()` (one-shot) and `watchPosition()` (continuous updates as the user moves), returning `{ latitude, longitude, accuracy }`. Requires a **secure context (`https://` or `localhost`)** and user permission.
2. **Permissions API (`navigator.permissions.query({ name: 'geolocation' })`)**: Lets your app check whether permission is `'granted'`, `'prompt'`, or `'denied'` *before* triggering a jarring browser popup, and subscribe to `status.onchange` when the user flips permission in browser settings.

```mermaid
flowchart LR
    PERM["navigator.permissions.query('geolocation')"] -->|"'granted' | 'prompt' | 'denied'"| PH["shared/dom-hooks/usePermission"]
    GEO["navigator.geolocation"] -->|"getCurrentPosition / watchPosition"| GH["shared/dom-hooks/useGeolocation"]
    PH --> VM["model/ ViewModel"]
    GH --> VM
    VM -->|"coords, status, onRequestLocation"| UI["ui/ StoreLocatorPrompt"]
```

---

## 2. Key Mechanics & Architecture

### Never Auto-Prompt on Page Load

Prompting `getCurrentPosition()` immediately on mount without user context causes high `"Block"` rates (and once `'denied'`, the browser will never show the prompt again). Best practice:
- Check `usePermission('geolocation')` first.
- If `'granted'`, fetch coordinates automatically.
- If `'prompt'`, render a friendly button explaining *why* you need location, and call `requestLocation()` on click.
- If `'denied'`, show a manual city/ZIP search fallback.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `permissions.query` and `watchPosition` run in `useEffect` (**Commit Phase**); `getCurrentPosition` runs on user click. |
| **Batching Semantics** | Async callbacks from `getCurrentPosition` / `watchPosition` batch state updates in React 19. |
| **StrictMode Behavior** | `clearWatch(watchId)` and `status.removeEventListener('change', ...)` (plus `cancelled` flag for async `permissions.query`) make dev double-mount safe. |
| **React Compiler Impact** | React Compiler 1.0 memoizes derived UI states; keep `PositionOptions` (`enableHighAccuracy`, `timeout`) primitive in `useEffect` deps. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe `usePermission` (`shared/dom-hooks/usePermission.ts`)

```ts
// src/shared/dom-hooks/usePermission.ts
import { useEffect, useState } from 'react';

export type PermissionQueryState = PermissionState | 'unsupported';

export function usePermission(name: PermissionName): PermissionQueryState {
  const [state, setState] = useState<PermissionQueryState>(() =>
    typeof navigator === 'undefined' || !navigator.permissions ? 'unsupported' : 'prompt',
  );

  useEffect(() => {
    if (typeof navigator === 'undefined' || !navigator.permissions?.query) {
      setState('unsupported');
      return;
    }

    let cancelled = false;
    let statusRef: PermissionStatus | null = null;

    const handleChange = () => {
      if (!cancelled && statusRef) setState(statusRef.state);
    };

    navigator.permissions
      .query({ name })
      .then((status) => {
        if (cancelled) return;
        statusRef = status;
        setState(status.state);
        status.addEventListener('change', handleChange);
      })
      .catch(() => {
        if (!cancelled) setState('unsupported');
      });

    return () => {
      cancelled = true;
      statusRef?.removeEventListener('change', handleChange);
    };
  }, [name]);

  return state;
}
```

### 3.2 `useGeolocation` Hook (`shared/dom-hooks/useGeolocation.ts`)

```ts
// src/shared/dom-hooks/useGeolocation.ts
import { useCallback, useEffect, useState } from 'react';

export interface GeoCoords {
  latitude: number;
  longitude: number;
  accuracy: number;
}

export interface UseGeolocationOptions {
  watch?: boolean;
  enableHighAccuracy?: boolean;
  timeout?: number;
  maximumAge?: number;
}

export function useGeolocation({
  watch = false,
  enableHighAccuracy = false,
  timeout = 10_000,
  maximumAge = 60_000,
}: UseGeolocationOptions = {}) {
  const [coords, setCoords] = useState<GeoCoords | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(false);

  const requestLocation = useCallback(() => {
    if (typeof navigator === 'undefined' || !navigator.geolocation) {
      setError('Geolocation is not supported in this browser.');
      return;
    }

    setIsLoading(true);
    setError(null);

    navigator.geolocation.getCurrentPosition(
      (pos) => {
        setCoords({
          latitude: pos.coords.latitude,
          longitude: pos.coords.longitude,
          accuracy: pos.coords.accuracy,
        });
        setIsLoading(false);
      },
      (err) => {
        setError(err.message || 'Unable to retrieve location.');
        setIsLoading(false);
      },
      { enableHighAccuracy, timeout, maximumAge },
    );
  }, [enableHighAccuracy, timeout, maximumAge]);

  useEffect(() => {
    if (!watch || typeof navigator === 'undefined' || !navigator.geolocation) return;

    const watchId = navigator.geolocation.watchPosition(
      (pos) => {
        setCoords({
          latitude: pos.coords.latitude,
          longitude: pos.coords.longitude,
          accuracy: pos.coords.accuracy,
        });
        setError(null);
      },
      (err) => setError(err.message),
      { enableHighAccuracy, timeout, maximumAge },
    );

    return () => navigator.geolocation.clearWatch(watchId);
  }, [watch, enableHighAccuracy, timeout, maximumAge]);

  return { coords, error, isLoading, requestLocation };
}
```

### 3.3 Pure `ui/` Location Prompt Component

```tsx
// src/features/stores/ui/LocationPromptCard.tsx
export interface LocationPromptCardProps {
  permission: PermissionState | 'unsupported';
  isLoading: boolean;
  error: string | null;
  onRequestLocation: () => void;
}

export function LocationPromptCard({
  permission,
  isLoading,
  error,
  onRequestLocation,
}: LocationPromptCardProps) {
  return (
    <section aria-label="Store locator" className="rounded-lg border p-4">
      {permission === 'denied' ? (
        <p className="text-sm text-amber-800">
          Location access is blocked. Enter your city or postal code below instead.
        </p>
      ) : (
        <button
          type="button"
          disabled={isLoading}
          onClick={onRequestLocation}
          className="rounded bg-slate-900 px-4 py-2 text-sm font-medium text-white disabled:opacity-50"
        >
          {isLoading ? 'Locating...' : 'Find stores near me'}
        </button>
      )}
      {error ? <p role="alert" className="mt-2 text-xs text-red-700">{error}</p> : null}
    </section>
  );
}
```

### 3.4 Failure Mode & Fix: Uncleaned `watchPosition` Battery Drain

Forgetting `navigator.geolocation.clearWatch(watchId)` in `useEffect` cleanup leaves GPS hardware active after the component unmounts—draining mobile battery and firing `setCoords` on unmounted components. Always return `() => navigator.geolocation.clearWatch(watchId)`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `getCurrentPosition()` automatically on page load | Users reject unexpected permission prompts, permanently locking `'denied'`. | Explain value first and trigger `requestLocation()` from a user click. |
| Assuming `navigator.permissions.query` supports every permission in all browsers | Safari/Firefox differ on certain `PermissionName` values and reject the promise. | Always attach `.catch(() => setState('unsupported'))`. |
| Setting `enableHighAccuracy: true` for city-level store locators | Forces GPS chip wake-up, slow fix, and high battery drain. | Use `enableHighAccuracy: false` with `maximumAge: 60_000` for coarse location. |
| Leaving `watchPosition` active without `clearWatch` | Leaks GPS subscriptions in StrictMode and background views. | Return `() => navigator.geolocation.clearWatch(watchId)` from `useEffect`. |
| Skipping manual fallback when `permission === 'denied'` | Locks users out of the feature completely. | Always provide a manual city/ZIP input fallback in `ui/`. |
| Calling `navigator.geolocation` inside `ui/` directly | Couples presentational component to browser globals. | Compose in `model/` (or `shared/dom-hooks/`) and pass props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

`navigator.permissions.query()` returns a **Promise**—it is asynchronous, unlike `matchMedia` or `navigator.onLine`. Because `useEffect` cleanup can run *before* that Promise resolves (especially in React 19 StrictMode), the `cancelled` boolean flag ensures a stale resolved `PermissionStatus` never attaches a leaked `'change'` listener or calls `setState` after unmount.

---

## 6. Performance, Bundling & React Compiler

- **Battery & radio efficiency**: Only enable `watch: true` on active turn-by-turn or live-tracking screens; prefer one-shot `getCurrentPosition()` everywhere else.
- **Caching with `maximumAge`**: Setting `maximumAge: 60_000` lets the browser return a recent cached fix instantly instead of spinning up GPS.

---

## 7. Accessibility (a11y) & Usability

- **Error announcements**: Render location errors with `role="alert"` so screen readers announce timeouts or denied permissions immediately.
- **Clear button state**: Disable the trigger button while `isLoading` is `true` and update its label (`"Locating..."`).

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `navigator.geolocation` & `navigator.permissions` in Vitest

```tsx
// src/shared/dom-hooks/__tests__/useGeolocation.test.tsx
import { act, renderHook } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { useGeolocation } from '../useGeolocation';

afterEach(() => {
  vi.unstubAllGlobals();
});

describe('useGeolocation', () => {
  it('resolves coordinates on requestLocation', () => {
    const getCurrentPosition = vi.fn((success: PositionCallback) => {
      success({
        coords: { latitude: 37.7749, longitude: -122.4194, accuracy: 20 } as GeolocationCoordinates,
        timestamp: Date.now(),
      } as GeolocationPosition);
    });

    vi.stubGlobal('navigator', { geolocation: { getCurrentPosition, clearWatch: vi.fn() } });

    const { result } = renderHook(() => useGeolocation());
    act(() => {
      result.current.requestLocation();
    });

    expect(result.current.coords).toEqual({
      latitude: 37.7749,
      longitude: -122.4194,
      accuracy: 20,
    });
    expect(result.current.isLoading).toBe(false);
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

Playwright natively emulates geolocation and permissions:
- `await context.grantPermissions(['geolocation']);`
- `await context.setGeolocation({ latitude: 51.5074, longitude: -0.1278 });`
- Click `"Find stores near me"` and assert the nearest London stores render!

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `cancelled` guard | Manual batching needed for multiple `setState` calls in callbacks. |
| **React 18** | Automatic batching in async callbacks | `setCoords` + `setIsLoading(false)` inside `getCurrentPosition` batch into one render. |
| **React 19** | Automatic batching + React Compiler 1.0 | Zero breaking changes; works cleanly with `useTransition` for downstream map/store queries. |

---

## 10. Security & Hardening

- **Minimize coordinate precision**: If your backend only needs city-level store lookup, round coordinates in `domain/` (e.g., to 2 decimal places) before sending over the network.
- **HTTPS required**: Geolocation is blocked on insecure `http://` origins.

---

## 11. Real-World Case Study

A food-delivery web app initially called `navigator.geolocation.getCurrentPosition()` on landing, resulting in a 48% permission denial rate. Switching to `usePermission('geolocation')` + `LocationPromptCard` (with a clear `"Use my location for accurate delivery times"` button and manual address fallback) cut denials in half and eliminated StrictMode `watchPosition` leaks.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you check `navigator.permissions.query` before calling `getCurrentPosition`?</summary>

It lets you inspect `'granted' | 'prompt' | 'denied'` without triggering a browser popup, so you can auto-load if already granted, explain value before prompting, or show a manual fallback if denied.

</details>

<details>
<summary>2. Why do you need a `cancelled` flag in `usePermission`'s `useEffect`?</summary>

`navigator.permissions.query()` is async; if the component unmounts (or StrictMode cleans up) before the Promise resolves, `cancelled` prevents attaching a leaked `'change'` listener or calling `setState`.

</details>

<details>
<summary>3. What is the difference between `getCurrentPosition` and `watchPosition`?</summary>

`getCurrentPosition` fetches a single location fix; `watchPosition` continuously streams updates as the device moves and must be stopped with `clearWatch(id)`.

</details>

<details>
<summary>4. When should `enableHighAccuracy` be `false`?</summary>

Whenever coarse/city-level location is enough (store locators, weather). `enableHighAccuracy: true` wakes the GPS hardware, takes longer, and drains battery.

</details>

<details>
<summary>5. How do you test real geolocation in Playwright?</summary>

Use `await context.grantPermissions(['geolocation'])` and `await context.setGeolocation({ latitude, longitude })` on the Playwright `BrowserContext`.

</details>

<details>
<summary>6. Why must `usePermission` handle rejected `permissions.query` promises?</summary>

Different browsers support different `PermissionName` strings; unsupported names reject the promise, so `.catch(() => setState('unsupported'))` prevents unhandled rejections.

</details>

<details>
<summary>7. How does `maximumAge` improve geolocation UX?</summary>

Passing `maximumAge: 60_000` allows the browser to return a cached position up to 60 seconds old immediately instead of waiting seconds for a fresh fix.

</details>

<details>
<summary>8. What happens if `navigator.geolocation` is called on an insecure `http://` origin?</summary>

The browser blocks the request and invokes the error callback (`PERMISSION_DENIED` / insecure origin error).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Format coordinates in `domain/`</summary>

Write a pure `domain/` helper rounding `{ latitude, longitude }` to 2 decimal places for privacy-preserving city lookup.

```ts
export function coarsenCoords(coords: { latitude: number; longitude: number }) {
  return {
    latitude: Number(coords.latitude.toFixed(2)),
    longitude: Number(coords.longitude.toFixed(2)),
  };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a pure `ui/` `CoordinatesDisplay`</summary>

Render formatted latitude/longitude or `"Location not set"` from props.

```tsx
export function CoordinatesDisplay({ coords }: { coords: { latitude: number; longitude: number } | null }) {
  if (!coords) return <p className="text-sm text-slate-500">Location not set</p>;
  return <p className="text-sm font-mono">{coords.latitude.toFixed(4)}, {coords.longitude.toFixed(4)}</p>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Auto-fetch location when `permission === 'granted'`</summary>

Compose `usePermission('geolocation')` and `useGeolocation()` in `model/` so already-authorized users get coordinates automatically without clicking.

```ts
import { useEffect } from 'react';
import { useGeolocation } from '../../../shared/dom-hooks/useGeolocation';
import { usePermission } from '../../../shared/dom-hooks/usePermission';

export function useStoreLocatorModel() {
  const permission = usePermission('geolocation');
  const geo = useGeolocation();

  useEffect(() => {
    if (permission === 'granted' && !geo.coords && !geo.isLoading) {
      geo.requestLocation();
    }
  }, [permission, geo]);

  return { permission, ...geo };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Test `usePermission` reactive `'change'` event in Vitest</summary>

Mock `navigator.permissions.query` returning an `EventTarget`-like `PermissionStatus`, change `.state` to `'denied'`, dispatch `'change'`, and assert the hook updates.

```tsx
import { act, renderHook, waitFor } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { usePermission } from '../usePermission';

afterEach(() => vi.unstubAllGlobals());

describe('usePermission', () => {
  it('updates when PermissionStatus emits change', async () => {
    const status = Object.assign(new EventTarget(), { state: 'prompt' as PermissionState });
    vi.stubGlobal('navigator', { permissions: { query: vi.fn().mockResolvedValue(status) } });

    const { result } = renderHook(() => usePermission('geolocation'));
    await waitFor(() => expect(result.current).toBe('prompt'));

    act(() => {
      status.state = 'denied';
      status.dispatchEvent(new Event('change'));
    });
    expect(result.current).toBe('denied');
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Playwright geolocation test</summary>

Grant geolocation permission, set Tokyo coordinates (`35.6762, 139.6503`), click `"Find stores near me"`, and assert coordinates display.

```ts
import { expect, test } from '@playwright/test';

test('finds stores using emulated geolocation', async ({ context, page }) => {
  await context.grantPermissions(['geolocation']);
  await context.setGeolocation({ latitude: 35.6762, longitude: 139.6503 });
  await page.goto('/stores');
  await page.getByRole('button', { name: /find stores near me/i }).click();
  await expect(page.getByText(/35\.67/)).toBeVisible();
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Clear `watchPosition` when tab becomes hidden</summary>

Combine `usePageVisibility()` with `useGeolocation({ watch: isVisible })` so live GPS tracking pauses when the user switches away from the tab.

```ts
import { useGeolocation } from '../../../shared/dom-hooks/useGeolocation';
import { usePageVisibility } from '../../../shared/dom-hooks/usePageVisibility';

export function useBatteryAwareTracking() {
  const isVisible = usePageVisibility();
  return useGeolocation({ watch: isVisible, enableHighAccuracy: true });
}
```

</details>

---

**Navigation:** [← Previous: Clipboard & Web Share](./10-clipboard-and-web-share.md) | [Module Index](./README.md) | [Next: Notifications & Push Overview →](./12-notifications-and-push-overview.md)
