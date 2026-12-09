# Web Workers and OffscreenCanvas in React

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Vite 8 bundles `new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' })` as a separate chunk automatically; React Compiler 1.0 does not run inside worker files.

---

## 1. Concept Overview

Even with `useTransition` and `scheduler.yield()`, CPU-heavy work—parsing huge CSVs, running image filters, fuzzy-searching 100k rows, or rendering complex 60fps charts—still shares the single browser main thread if it runs inside React or a normal script.

**Web Workers** move pure computation onto a dedicated OS thread with its own event loop and zero DOM access, communicating via structured-cloned or transferred messages (`postMessage`). **`OffscreenCanvas`** (`canvas.transferControlToOffscreen()`) lets a worker own and render a `<canvas>` directly at 60fps even if the main thread is busy reconciling React trees.

```text
Main Thread (React)                         Worker Thread (OS Thread)
────────────────────                        ─────────────────────────
ui/ CanvasView (ref) ──transferControl──▶   OffscreenCanvas 2D/WebGL
model/ useWorker     ──postMessage(job)─▶   Heavy compute / render loop
                     ◀─onmessage(result)─   postMessage(result)
```

In our layered architecture:
- `shared/dom-hooks/useWorker.ts` manages the worker lifecycle (SSR guard, StrictMode termination, request/response correlation).
- `domain/` holds pure message types and worker calculation functions.
- `model/` view-models dispatch jobs and map results to UI state.
- `ui/` components stay pure—rendering either results or a `<canvas ref={canvasRef}>` passed from `model/`.

---

## 2. Key Mechanics & Architecture

- **Vite 8 Module Workers**: Always instantiate workers with `new Worker(new URL('./my.worker.ts', import.meta.url), { type: 'module' })` so Vite's Rolldown bundler splits and hashes the worker bundle cleanly.
- **StrictMode & `transferControlToOffscreen()` Trap**: You can only call `canvas.transferControlToOffscreen()` **once** per `<canvas>` DOM element! In React 19 StrictMode, `useEffect` runs mount -> cleanup -> remount on the *same* DOM `<canvas>` node. Guard with a `WeakSet<HTMLCanvasElement>` or `transferredRef` and send a reset/resize message rather than calling `transferControlToOffscreen()` twice.
- **Transferable Objects**: Pass large `ArrayBuffer`s in the second argument `[buffer]` of `postMessage(msg, [buffer])` for zero-copy O(1) ownership transfer.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Worker spawned in `useEffect` (never during render or SSR) |
| **Batching Semantics** | `onmessage` fires as a macrotask; React 19 batches `setState` calls inside it |
| **StrictMode Behavior** | Double-mount terminates first worker (`worker.terminate()`); `OffscreenCanvas` transfer must be guarded against double-transfer |
| **React Compiler Impact** | Compiler optimizes `model/` callbacks; worker files themselves are plain TS modules |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useWorkerTask.ts`)

```ts
// shared/dom-hooks/useWorkerTask.ts
import { useCallback, useEffect, useRef, useState } from 'react';

export function useWorkerTask<TInput, TOutput>(createWorker: () => Worker) {
  const workerRef = useRef<Worker | null>(null);
  const [result, setResult] = useState<TOutput | null>(null);
  const [error, setError] = useState<string | null>(null);
  const [isRunning, setIsRunning] = useState(false);

  useEffect(() => {
    if (typeof window === 'undefined' || typeof Worker === 'undefined') return;
    const worker = createWorker();
    workerRef.current = worker;

    worker.onmessage = (e: MessageEvent<TOutput>) => {
      setResult(e.data);
      setIsRunning(false);
    };
    worker.onerror = (e: ErrorEvent) => {
      setError(e.message || 'Worker error');
      setIsRunning(false);
    };

    return () => {
      worker.terminate();
      workerRef.current = null;
    };
  }, [createWorker]);

  const run = useCallback((payload: TInput, transfer: Transferable[] = []) => {
    if (!workerRef.current) return;
    setError(null);
    setIsRunning(true);
    workerRef.current.postMessage(payload, transfer);
  }, []);

  return { run, result, error, isRunning };
}
```
Output:
```text
Mount -> spawns module worker
run({ rows: 50000 }) -> isRunning: true
Worker postMessage({ sum: 1250025000 }) -> isRunning: false, result: { sum: 1250025000 }
Unmount -> worker.terminate()
```

### Example 2: Production / Real-World Integration (Worker + `ui/` Pure Component)

```ts
// features/analytics/domain/statsWorker.ts
export interface StatsRequest {
  id: number;
  values: number[];
}
export interface StatsResponse {
  id: number;
  mean: number;
  max: number;
}

self.onmessage = (e: MessageEvent<StatsRequest>) => {
  const { id, values } = e.data;
  let sum = 0;
  let max = -Infinity;
  for (const v of values) {
    sum += v;
    if (v > max) max = v;
  }
  const response: StatsResponse = {
    id,
    mean: values.length ? sum / values.length : 0,
    max: values.length ? max : 0,
  };
  self.postMessage(response);
};
```

```tsx
// features/analytics/ui/StatsSummaryCard.tsx — Pure UI (props in, events out)
interface StatsSummaryCardProps {
  mean: number | null;
  max: number | null;
  isRunning: boolean;
  onCompute: () => void;
}

export function StatsSummaryCard({
  mean,
  max,
  isRunning,
  onCompute,
}: StatsSummaryCardProps) {
  return (
    <section className="rounded border p-4">
      <button type="button" onClick={onCompute} disabled={isRunning}>
        {isRunning ? 'Computing...' : 'Run Worker Analysis'}
      </button>
      {mean !== null && max !== null && (
        <p className="mt-2 text-sm">
          Mean: {mean.toFixed(2)} | Max: {max}
        </p>
      )}
    </section>
  );
}
```
Output:
```html
<section class="rounded border p-4">
  <button type="button">Run Worker Analysis</button>
  <p class="mt-2 text-sm">Mean: 50.00 | Max: 100</p>
</section>
```

### Example 3: Edge Case / Complex Scenario (`OffscreenCanvas` with StrictMode Guard)

```ts
// shared/dom-hooks/useOffscreenCanvas.ts
import { useEffect, useRef, type RefObject } from 'react';

const transferredCanvases = new WeakSet<HTMLCanvasElement>();

export function useOffscreenCanvas(
  canvasRef: RefObject<HTMLCanvasElement | null>,
  createWorker: () => Worker,
) {
  const workerRef = useRef<Worker | null>(null);

  useEffect(() => {
    const canvas = canvasRef.current;
    if (!canvas || typeof Worker === 'undefined') return;
    if (typeof canvas.transferControlToOffscreen !== 'function') return;

    // StrictMode mounts twice on the same <canvas>; only transfer once per DOM node
    if (transferredCanvases.has(canvas)) return;
    transferredCanvases.add(canvas);

    const offscreen = canvas.transferControlToOffscreen();
    const worker = createWorker();
    workerRef.current = worker;
    worker.postMessage({ type: 'INIT', canvas: offscreen }, [offscreen]);

    return () => {
      worker.terminate();
      workerRef.current = null;
    };
  }, [canvasRef, createWorker]);

  return workerRef;
}
```
Output:
```text
First mount: transfers OffscreenCanvas -> worker receives { type: 'INIT', canvas }
StrictMode cleanup: terminates worker; WeakSet prevents InvalidStateError on remount
```

### Example 4: Failure Mode / Pitfall & Remediation

Calling `canvas.transferControlToOffscreen()` unconditionally inside `useEffect` throws `DOMException: Failed to execute 'transferControlToOffscreen' on 'HTMLCanvasElement': Cannot transfer control from a canvas for more than one time` in React 19 StrictMode:

```tsx
// BAD: Throws InvalidStateError in React 19 StrictMode double-mount
useEffect(() => {
  const offscreen = canvasRef.current!.transferControlToOffscreen();
  worker.postMessage({ offscreen }, [offscreen]);
}, []);

// GOOD: Track transferred canvas with WeakSet or key-remount, and guard feature support
if (!transferredCanvases.has(canvas)) {
  transferredCanvases.add(canvas);
  const offscreen = canvas.transferControlToOffscreen();
  worker.postMessage({ offscreen }, [offscreen]);
}
```
Output:
```text
BAD: InvalidStateError: Cannot transfer control from a canvas for more than one time.
GOOD: Transfers cleanly once; zero StrictMode errors.
```

### Example 5: Idiomatic Modern React 19 Pattern (Request-ID Correlation + `useTransition`)

When rapid user input dispatches multiple worker jobs, tag each message with an incrementing `requestId` so out-of-order responses are ignored:

```ts
// features/search/model/useWorkerSearchViewModel.ts
const nextIdRef = useRef(0);
// On dispatch: const id = ++nextIdRef.current; worker.postMessage({ id, query });
// On message: if (e.data.id === nextIdRef.current) startTransition(() => setHits(e.data.hits));
```
Output:
```text
Fast typing "re" (id:1) -> "rea" (id:2): id:1 arrives late -> discarded; id:2 updates hits cleanly.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Creating `new Worker(...)` inside render | Spawns a new OS thread on every re-render | Spawn in `useEffect` and terminate in cleanup |
| Calling `transferControlToOffscreen()` without StrictMode guard | Second StrictMode mount throws `InvalidStateError` | Guard with `WeakSet<HTMLCanvasElement>` or `transferredRef` |
| Forgetting `worker.terminate()` on unmount | Background thread and memory leak after route navigation | Always call `worker.terminate()` in `useEffect` cleanup |
| Cloning huge `Uint8Array`s via `postMessage(data)` | Structured clone copies megabytes synchronously on main thread | Pass `[data.buffer]` in the `transfer` list for O(1) transfer |
| Spawning a worker inside a `ui/` component | Couples presentational view to Vite worker bundling & `window.Worker` | Keep worker orchestration in `shared/dom-hooks/` & `model/`; pass props to `ui/` |
| Ignoring `createWorker` stability in `useEffect` deps | Inline `() => new Worker(...)` recreates worker every render | Define `createWorker` at module scope or wrap in a stable factory |

---

## 5. React Internals: Beneath the Abstraction

React's reconciler is single-threaded and cannot run inside a Web Worker directly (though experimental off-thread React renderers exist). Instead, workers act as **external async compute engines**: React commits the `<canvas>` or result container in the Commit phase, `useEffect` runs in the Passive Effect phase to spawn the worker, and `onmessage` dispatches state updates back into React's scheduler as normal async transitions.

---

## 6. Performance, Bundling & React Compiler

- **Vite 8 Rolldown bundling**: `new URL('./worker.ts', import.meta.url)` ensures Vite compiles TypeScript, resolves imports, and outputs a dedicated hashed asset.
- **Structured clone overhead**: Sending 100k small objects across `postMessage` can cost 20–40ms; prefer typed arrays (`Float64Array`) with transferables for numeric workloads.
- **React Compiler 1.0**: Automatically memoizes `run` and view-model props; keep `createWorker` at module scope so `useEffect` does not restart the worker.

---

## 7. Accessibility (a11y) & Usability

- **Canvas fallback content**: Always provide accessible fallback text or an `aria-label` + `role="img"` on `<canvas>` elements rendered by `OffscreenCanvas`.
- **Progress & cancellation**: Expose `isRunning` and a Cancel button (which terminates and recreates the worker) for long-running jobs, announcing completion with `aria-live="polite"`.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { StatsSummaryCard } from './StatsSummaryCard';

describe('StatsSummaryCard', () => {
  it('disables trigger while worker is running', () => {
    render(<StatsSummaryCard mean={null} max={null} isRunning={true} onCompute={vi.fn()} />);
    expect(screen.getByRole('button', { name: /computing/i })).toBeDisabled();
  });
});
```

### Hook Test in Vitest (Mocked `Worker` Class)

```ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { useWorkerTask } from './useWorkerTask';

class MockWorker {
  onmessage: ((e: MessageEvent) => void) | null = null;
  onerror: ((e: ErrorEvent) => void) | null = null;
  postMessage = vi.fn((data: number) => {
    this.onmessage?.({ data: data * 2 } as MessageEvent);
  });
  terminate = vi.fn();
}

describe('useWorkerTask', () => {
  it('posts message and terminates on unmount', () => {
    const worker = new MockWorker();
    const { result, unmount } = renderHook(() =>
      useWorkerTask<number, number>(() => worker as unknown as Worker),
    );
    act(() => result.current.run(21));
    expect(result.current.result).toBe(42);
    unmount();
    expect(worker.terminate).toHaveBeenCalledOnce();
  });
});
```

### Playwright Chromium Verification

In Playwright, test the real Vite-bundled module worker and `OffscreenCanvas`: click `Run Worker Analysis`, assert the computed summary appears, and verify zero console errors or `InvalidStateError` exceptions under StrictMode.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` worker setup; blocking `setState` on `onmessage` | Wrap `onmessage` updates carefully; upgrade bundler for module workers |
| **React 18** | Automatic batching in `onmessage` + `useTransition` for heavy result renders | Combine `onmessage` with `startTransition` for large table updates |
| **React 19 (19.3)** | Native `ref` prop simplifies `<canvas ref={...}>` wrappers; Vite 8 native TS module workers | Pass `canvasRef` directly as a prop; guard `OffscreenCanvas` against StrictMode double-mount |

---

## 10. Security & Hardening

- **Same-origin & CSP**: Web Workers obey same-origin policy and `worker-src` Content Security Policy directives. Never construct workers from unsanitized user strings via `Blob` + `eval`.
- **Input validation**: Treat `onmessage` payloads in both directions as untrusted boundaries—validate shapes with Zod (`domain/`) if workers process external files.

---

## 11. Real-World Case Study

A financial spreadsheet app suffered 1.8s UI freezes when recalculating 50,000 formula cells. Moving the formula engine into a Vite module worker (`domain/calc.worker.ts`) with `Float64Array` transferable buffers and `useWorkerTask` (`shared/dom-hooks/`) kept main-thread interaction under 12ms while `StatsSummaryCard` (`ui/`) remained a 20-line pure component.

---

## 12. Interview Q&A

<details>
<summary>1. Why do Web Workers improve React app responsiveness even when using <code>useTransition</code>?</summary>
<code>useTransition</code> only makes React's own rendering interruptible on the main thread. CPU-bound JavaScript like CSV parsing or cryptography still blocks the main thread unless moved to a Web Worker OS thread.
</details>

<details>
<summary>2. Why does <code>canvas.transferControlToOffscreen()</code> fail in React 19 StrictMode if unguarded?</summary>
A canvas can only be transferred once. StrictMode mounts, unmounts, and remounts the effect on the same DOM <code>&lt;canvas&gt;</code> element, throwing <code>InvalidStateError</code> on the second call unless guarded.
</details>

<details>
<summary>3. What is the difference between structured cloning and transferring an <code>ArrayBuffer</code>?</summary>
Structured cloning copies bytes across threads, which is slow for megabytes of data. Passing <code>[buffer]</code> in <code>postMessage(msg, [buffer])</code> transfers ownership in O(1) time (the sender's buffer becomes detached/empty).
</details>

<details>
<summary>4. How should you instantiate a TypeScript Web Worker in Vite 8?</summary>
Use <code>new Worker(new URL('./my.worker.ts', import.meta.url), { type: 'module' })</code> so Vite bundles and hashes the worker chunk automatically.
</details>

<details>
<summary>5. Can a Web Worker directly update React state or touch the DOM?</summary>
No. Workers have no access to <code>window</code>, <code>document</code>, or React's fiber tree (except drawing to an <code>OffscreenCanvas</code>). They must send data back via <code>postMessage</code>.
</details>

<details>
<summary>6. How do you prevent race conditions when multiple worker requests are in flight?</summary>
Attach a monotonically increasing <code>requestId</code> to every <code>postMessage</code> and ignore responses whose <code>id</code> does not match the latest ref value.
</details>

<details>
<summary>7. Why must <code>createWorker</code> be stable or module-scoped in <code>useWorkerTask</code>?</summary>
If <code>createWorker</code> is an inline arrow function passed to <code>useEffect</code> dependencies, every parent re-render will terminate and respawn the worker.
</details>

<details>
<summary>8. How do you test a Web Worker hook in Vitest without a real browser?</summary>
Mock <code>globalThis.Worker</code> (or inject a <code>createWorker</code> factory returning a <code>MockWorker</code>) to verify <code>postMessage</code>, <code>onmessage</code> state updates, and <code>terminate()</code> on unmount, then verify the real bundle in Playwright.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a SSR-Safe Worker Support Detector</summary>

Write a pure helper `isWorkerSupported()` that safely returns `false` during SSR and `true` in browsers with `Worker`.

```ts
export function isWorkerSupported(): boolean {
  return typeof window !== 'undefined' && typeof Worker !== 'undefined';
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Create a Pure <code>WorkerErrorBanner</code> Component</summary>

Create a pure `ui/` alert component accepting `error: string | null` and `onRetry: () => void`.

```tsx
export function WorkerErrorBanner({
  error,
  onRetry,
}: {
  error: string | null;
  onRetry: () => void;
}) {
  if (!error) return null;
  return (
    <div role="alert" className="rounded border border-red-300 bg-red-50 p-3 text-sm">
      <span>{error}</span>
      <button type="button" onClick={onRetry} className="ml-3 underline">
        Retry
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Add Request-ID Deduplication to <code>useWorkerTask</code></summary>

Modify `useWorkerTask` so stale worker replies from earlier `run()` calls are discarded.

```ts
const reqIdRef = useRef(0);
// Inside run: const id = ++reqIdRef.current; workerRef.current.postMessage({ id, payload });
// Inside onmessage: if (e.data.id !== reqIdRef.current) return;
```
</details>

<details>
<summary>Exercise 4 (Medium): Transfer a <code>Float32Array</code> Buffer Zero-Copy</summary>

Write a caller snippet that creates a `Float32Array(1000)` and transfers its underlying `buffer` to the worker.

```ts
const samples = new Float32Array(1000);
samples.fill(1.5);
run(samples, [samples.buffer]);
// samples.byteLength is now 0 on main thread (ownership transferred)
```
</details>

<details>
<summary>Exercise 5 (Hard): Implement a Promisified Worker RPC Client</summary>

Build a `WorkerRpcClient` in `api/` or `shared/utils/` that maps `id -> { resolve, reject }` promises and rejects all pending promises when `dispose()` terminates the worker.

```ts
export class WorkerRpcClient<TReq, TRes> {
  private nextId = 1;
  private pending = new Map<number, { resolve: (v: TRes) => void; reject: (e: Error) => void }>();

  constructor(private worker: Worker) {
    this.worker.onmessage = (e: MessageEvent<{ id: number; result: TRes }>) => {
      const entry = this.pending.get(e.data.id);
      if (!entry) return;
      this.pending.delete(e.data.id);
      entry.resolve(e.data.result);
    };
  }

  call(payload: TReq): Promise<TRes> {
    const id = this.nextId++;
    return new Promise((resolve, reject) => {
      this.pending.set(id, { resolve, reject });
      this.worker.postMessage({ id, payload });
    });
  }

  dispose() {
    for (const { reject } of this.pending.values()) reject(new Error('Worker disposed'));
    this.pending.clear();
    this.worker.terminate();
  }
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Test for Worker Computation & No Console Errors</summary>

Write a Playwright test that listens for `pageerror`, clicks the worker trigger button, and verifies the computed output renders cleanly.

```ts
test('runs real module worker without page errors', async ({ page }) => {
  const errors: string[] = [];
  page.on('pageerror', (err) => errors.push(err.message));
  await page.goto('/analytics');
  await page.getByRole('button', { name: /run worker analysis/i }).click();
  await expect(page.getByText(/mean:/i)).toBeVisible();
  expect(errors).toEqual([]);
});
```
</details>

---

**Navigation:** [← Previous: Idle Callbacks and Scheduler APIs](./14-idle-callbacks-and-scheduler-apis.md) | [Module Index](./README.md) | [Next: File API, Drag-and-Drop, and react-dropzone →](./16-file-api-drag-and-drop-and-react-dropzone.md)
