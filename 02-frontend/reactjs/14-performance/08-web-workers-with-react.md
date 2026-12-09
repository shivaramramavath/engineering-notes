# Web Workers with React

- **Topic**: `14-performance`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Comlink, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 natively bundles module workers (`new Worker(new URL(..., import.meta.url), { type: "module" })`) into separate hashed chunks.

---

## 1. Concept Overview

Browser JavaScript is single-threaded: React rendering, event handling, layout, and paint all share the **Main Thread**. Any synchronous computation taking longer than **50 ms** (CSV parsing, cryptography, fuzzy search over 50,000 items, image pixel loops) creates a **Long Task**, freezing typing/scrolling and degrading **INP** (> 200 ms).

```mermaid
sequenceDiagram
    participant UI as ui/ (Main Thread)
    participant VM as model/ Hook
    participant Worker as api/ Web Worker (Background Thread)

    UI->>VM: onProcessFile(buffer)
    VM->>Worker: postMessage / Comlink transfer(buffer, [buffer])
    Note over UI: Main thread stays free (< 16ms frames)
    Worker-->>VM: Resolves parsed result
    VM-->>UI: Passes plain `result` & `isProcessing` props
```

In our layered architecture:
- **`domain/`** defines input/output types and pure worker algorithms (testable directly in Vitest without a worker!).
- **`api/`** (or `shared/`) wraps `new Worker(...)` / Comlink behind a replaceable `ComputeClient` interface.
- **`model/`** manages worker lifecycle (`useEffect` + `terminate()`), loading/error state, and exposes `{ result, isRunning, run }` to `ui/`.
- **`ui/`** stays 100% presentational—never instantiating `new Worker()` inside a UI component.

---

## 2. Key Mechanics & Architecture

1. **Isolated Thread**: Workers run in `DedicatedWorkerGlobalScope` with no access to `window`, `document`, or React state, but full access to `fetch`, `crypto`, `IndexedDB`, and `TextEncoder`.
2. **Structured Clone vs. Transferable Objects**:
   - **Default (`postMessage(obj)`)**: Deep-copies the object graph. Copying a huge JSON object on the main thread can itself block for > 50 ms!
   - **Transferables (`ArrayBuffer`, `ImageBitmap`, `MessagePort`)**: Transfers memory ownership in $O(1)$ zero-copy time and detaches the buffer from the sender.
3. **Comlink**: ~1.5 KB `Proxy` wrapper turning `postMessage` into typed `async` RPC calls (`wrap` / `expose` / `transfer`).

### Technical Characteristics Table

| Characteristic | Details |
| :--- | :--- |
| **Execution Phase** | Worker executes asynchronously off the main thread; responses arrive via `onmessage` / Promise microtask and schedule a normal React state update. |
| **Batching Semantics** | Multiple state updates inside a worker `onmessage` handler (`setResult`, `setIsRunning(false)`) batch into a single React 19 commit. |
| **StrictMode Behavior** | Dev `<StrictMode>` mounts, unmounts (`worker.terminate()`), and remounts `useEffect`; always terminate cleanly in cleanup to avoid leaked threads. |
| **React Compiler Impact** | React Compiler 1.0 stabilizes callbacks in `model/` hooks; worker files themselves are plain JS/TS modules outside React's render tree. |

---

## 3. Real-World Code Examples

### Layered Worker Architecture (`domain/` → `api/` → `model/` → `ui/`)

```ts
// src/features/hasher/domain/hashText.ts (Pure domain logic — testable without Worker)
export async function sha256Hex(text: string): Promise<string> {
  const data = new TextEncoder().encode(text);
  const hashBuffer = await crypto.subtle.digest("SHA-256", data);
  return Array.from(new Uint8Array(hashBuffer))
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}
```

```ts
// src/features/hasher/api/hash.worker.ts (Worker entrypoint)
import { expose } from "comlink";
import { sha256Hex } from "../domain/hashText";

export interface HashWorkerApi {
  hash(text: string): Promise<string>;
}

const api: HashWorkerApi = {
  hash: sha256Hex,
};

expose(api);
```

```ts
// src/features/hasher/api/hashWorkerClient.ts (Interface + Vite Worker adapter)
import { releaseProxy, wrap } from "comlink";
import type { HashWorkerApi } from "./hash.worker";

export interface HashClient {
  hash(text: string): Promise<string>;
  dispose(): void;
}

export function createHashWorkerClient(): HashClient {
  const worker = new Worker(new URL("./hash.worker.ts", import.meta.url), {
    type: "module",
  });
  const proxy = wrap<HashWorkerApi>(worker);

  return {
    hash: (text) => proxy.hash(text),
    dispose: () => {
      proxy[releaseProxy]();
      worker.terminate();
    },
  };
}
```

```tsx
// src/features/hasher/model/useHashViewModel.ts
import { useEffect, useRef, useState } from "react";
import { createHashWorkerClient, type HashClient } from "../api/hashWorkerClient";

export function useHashViewModel(createClient: () => HashClient = createHashWorkerClient) {
  const clientRef = useRef<HashClient | null>(null);
  const [digest, setDigest] = useState<string | null>(null);
  const [isHashing, setIsHashing] = useState(false);

  useEffect(() => {
    const client = createClient();
    clientRef.current = client;
    return () => {
      client.dispose();
      clientRef.current = null;
    };
  }, [createClient]);

  const computeHash = async (text: string) => {
    if (!clientRef.current) return;
    setIsHashing(true);
    try {
      setDigest(await clientRef.current.hash(text));
    } finally {
      setIsHashing(false);
    }
  };

  return { digest, isHashing, computeHash };
}
```

```tsx
// src/features/hasher/ui/HashPanel.tsx (UI ONLY: props in, events out)
export interface HashPanelProps {
  digest: string | null;
  isHashing: boolean;
  onCompute: (text: string) => void;
}

export function HashPanel({ digest, isHashing, onCompute }: HashPanelProps) {
  return (
    <section className="p-4 border rounded space-y-3">
      <button type="button" disabled={isHashing} onClick={() => onCompute("sample-payload")}>
        {isHashing ? "Hashing in Worker..." : "Compute SHA-256"}
      </button>
      {digest && <output className="block font-mono text-xs">{digest}</output>}
    </section>
  );
}
```

```text
Output (Execution Flow):
1. Clicking button triggers computeHash in model/ -> runs on background Worker thread.
2. Main thread remains unblocked for typing/animations.
3. Worker resolves hex digest -> HashPanel renders <output>.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Spawning `new Worker()` on every click/keystroke** | Thread creation allocates memory and takes ~10–30 ms each time. | Instantiate once in `useEffect` and reuse via `postMessage` / Comlink. |
| **Forgetting `worker.terminate()` on unmount** | Leaves background OS threads and memory alive indefinitely. | Always call `worker.terminate()` in `useEffect` cleanup. |
| **Sending huge objects via Structured Clone** | Serialization blocks the main thread just like the computation did. | Pass `ArrayBuffer` via `transfer(buf, [buf])` (zero-copy). |
| **Instantiating `new Worker()` inside `ui/` components** | Couples presentational JSX to threading/Vite asset URLs and breaks unit tests. | Wrap workers behind an `api/` interface and inject into `model/`. |
| **Offloading trivial (< 5 ms) math to a worker** | Message-passing round-trip overhead outweighs computation savings. | Reserve workers for tasks exceeding ~16–50 ms. |
| **Ignoring `worker.onerror`** | Uncaught worker errors leave loading spinners stuck forever. | Handle `onerror` or `try/finally` around Comlink async calls. |

---

## 5. React Internals: Beneath the Abstraction

- **Detached Buffers**: When transferring `transfer(uint8Array, [uint8Array.buffer])`, `uint8Array.byteLength` becomes `0` on the sender thread immediately. Never read a transferred buffer on the main thread after sending it.
- **Worker Pools**: For parallel batch jobs, cap worker count at `navigator.hardwareConcurrency || 4` using a pool so you don't thrash OS threads.

---

## 6. Performance, Bundling & React Compiler

- **Vite 8.4 Worker Bundling**: `new Worker(new URL('./x.worker.ts', import.meta.url), { type: 'module' })` automatically code-splits the worker and its dependencies into a dedicated chunk—nothing inside the worker bloats your main entry bundle.
- **Third-Party Scripts**: Tools like Partytown can run heavy analytics/tag-manager scripts inside Web Workers to protect INP.

---

## 7. Accessibility (a11y) & Usability

- **Status Announcements**: Use `<output>` or `aria-live="polite"` with `aria-busy={isHashing}` so screen-reader users hear when background processing finishes.
- **Cancelation UX**: For multi-second tasks (e.g., 50 MB CSV import), expose an `onCancel` button in `ui/` that terminates/restarts the worker or checks an abort flag.

---

## 8. Testing & Verification Patterns

```ts
// src/features/hasher/model/useHashViewModel.test.ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { HashClient } from "../api/hashWorkerClient";
import { useHashViewModel } from "./useHashViewModel";

describe("useHashViewModel", () => {
  it("computes digest via injected HashClient fake and disposes on unmount", async () => {
    const dispose = vi.fn();
    const fakeFactory = (): HashClient => ({
      hash: vi.fn().mockResolvedValue("abc123"),
      dispose,
    });

    const { result, unmount } = renderHook(() => useHashViewModel(fakeFactory));
    await act(async () => {
      await result.current.computeHash("hello");
    });

    expect(result.current.digest).toBe("abc123");
    expect(result.current.isHashing).toBe(false);

    unmount();
    expect(dispose).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Tooling Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Webpack 4 / CRA (React 17)** | Required `worker-loader` or ejecting | Migrate to standard `new URL(..., import.meta.url)` module workers. |
| **Vite 4–6 (React 18)** | Native `?worker` and `new URL(..., import.meta.url)` | Pair with Comlink + `useTransition` for smooth state updates. |
| **Vite 8.4 (React 19.3)** | Rolldown worker chunking + React Compiler 1.0 | Keep workers behind `api/` interfaces so `model/` & `ui/` test cleanly in Vitest. |

---

## 10. Security & Hardening

- **Same-Origin Worker Policy**: Web Workers must load from the same origin (or a Blob URL). Never pass untrusted user strings into a dynamic worker `Blob` or `eval` inside a worker.
- **Validate Worker Inputs/Outputs**: Treat messages from workers (especially if parsing untrusted files like CSV/JSON) with Zod validation in `domain/` before rendering.

---

## 11. Real-World Case Study

**Scenario**: A data-import tool parsed 40 MB CSV files on the main thread, freezing the browser for > 2 seconds and failing INP.
- **Fix**: Moved CSV tokenization to `api/csvParser.worker.ts` using Comlink + Transferable `ArrayBuffer`, wrapped it behind a `CsvParserClient` interface tested with a fake in Vitest, and rendered progress in a pure `ui/ImportProgress` component.
- **Outcome**: Main thread stayed responsive throughout parsing (no > 50 ms Long Tasks during import).

---

## 12. Interview Q&A

<details>
<summary>1. Why do Web Workers improve Interaction to Next Paint (INP)?</summary>

INP measures latency from user interaction to the next painted frame. By moving > 50 ms CPU tasks off the main thread onto a background OS thread, the main thread stays free to process clicks, typing, and paint frames within 16 ms.
</details>

<details>
<summary>2. What APIs are unavailable inside a Web Worker?</summary>

Workers have no access to `window`, `document`, DOM nodes, or React state/context. They *do* have access to `self`, `fetch`, `crypto`, `IndexedDB`, `WebSocket`, and `performance`.
</details>

<details>
<summary>3. What is the difference between Structured Clone and Transferable Objects?</summary>

Structured Clone deep-copies data across threads, which can block the main thread for large payloads. Transferable Objects (`ArrayBuffer`, `ImageBitmap`, `MessagePort`) transfer ownership in $O(1)$ zero-copy time and detach the buffer on the sender side.
</details>

<details>
<summary>4. How does Comlink simplify Web Workers in TypeScript?</summary>

Comlink wraps `postMessage`/`onmessage` in a `Proxy` (`wrap` / `expose`), allowing the main thread to call worker methods as typed `async` functions instead of writing manual message-type switch statements.
</details>

<details>
<summary>5. Why must you call `worker.terminate()` in `useEffect` cleanup?</summary>

Each worker holds OS thread resources and memory. Without termination on unmount (and during `<StrictMode>` double-mounts), orphaned workers leak memory and CPU.
</details>

<details>
<summary>6. When should you *not* use a Web Worker?</summary>

For small calculations under ~10–15 ms, where `postMessage` serialization and thread context-switching overhead exceeds the computation cost.
</details>

<details>
<summary>7. How does Vite 8.4 bundle module workers?</summary>

Using `new Worker(new URL('./foo.worker.ts', import.meta.url), { type: 'module' })`, Vite/Rolldown automatically compiles the worker and its imports into a separate hashed chunk.
</details>

<details>
<summary>8. How do you unit-test a `model/` hook that uses a Web Worker in Vitest?</summary>

Hide `new Worker(...)` behind an `api/` interface (like `HashClient`) and inject a lightweight fake implementation in `renderHook`, avoiding jsdom worker shims.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a Pure `domain/` Worker Function</summary>

Write a pure prime-counting function in `domain/` that can be unit-tested in Vitest and exposed by a worker.

```ts
// Solution
export function countPrimesUpTo(limit: number): number {
  let count = 0;
  for (let n = 2; n <= limit; n++) {
    let isPrime = true;
    for (let d = 2; d * d <= n; d++) {
      if (n % d === 0) { isPrime = false; break; }
    }
    if (isPrime) count++;
  }
  return count;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `worker.terminate()` Cleanup</summary>

Fix a `useEffect` hook that leaks a Web Worker on unmount.

```ts
// Solution
useEffect(() => {
  const worker = new Worker(new URL("./calc.worker.ts", import.meta.url), { type: "module" });
  return () => worker.terminate();
}, []);
```
</details>

<details>
<summary>Exercise 3 (Medium): Zero-Copy `ArrayBuffer` Transfer with Comlink</summary>

Pass a `Uint8Array` to a Comlink worker without copying bytes.

```ts
// Solution
import { transfer } from "comlink";

const bytes = new Uint8Array(1024 * 1024);
await workerApi.processBytes(transfer(bytes, [bytes.buffer]));
```
</details>

<details>
<summary>Exercise 4 (Medium): Handle Worker Errors in `model/`</summary>

Extend `useHashViewModel` to capture `error` state if the worker rejects.

```ts
// Solution
const [error, setError] = useState<string | null>(null);
const compute = async (text: string) => {
  setError(null);
  try {
    setDigest(await client.hash(text));
  } catch (err) {
    setError(err instanceof Error ? err.message : "Worker failed");
  }
};
```
</details>

<details>
<summary>Exercise 5 (Hard): Progress Reporting via `MessageEvent`</summary>

Design a typed worker message protocol emitting `{ type: "PROGRESS"; percent: number }` and `{ type: "DONE"; result: number }`.

```ts
// Solution
export type WorkerReply =
  | { type: "PROGRESS"; percent: number }
  | { type: "DONE"; result: number };

export function handleWorkerReply(
  reply: WorkerReply,
  setProgress: (p: number) => void,
  setResult: (r: number) => void
) {
  if (reply.type === "PROGRESS") setProgress(reply.percent);
  else { setProgress(100); setResult(reply.result); }
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `domain/` + `model/` Without Browser Workers</summary>

Write a Vitest test for `countPrimesUpTo` to prove heavy worker logic is tested independently of threading.

```ts
// Solution
import { expect, it } from "vitest";
import { countPrimesUpTo } from "./countPrimes";

it("counts primes up to 10", () => {
  expect(countPrimesUpTo(10)).toBe(4);
});
```
</details>

---

**Navigation:** [← Previous: 07 — React Compiler in Practice](./07-react-compiler-in-practice.md) | [Module Index](./README.md) | Next: —
