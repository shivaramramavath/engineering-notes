# 3D Graphics & WebGL with React Three Fiber

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `three` (~170 KB gzipped) + `@react-three/fiber` + `@react-three/drei`; lazy-load `<Canvas>` scenes with `React.lazy` + `<Suspense>` so WebGL chunks never block initial route hydration.

---

## 1. Concept Overview

Traditional Three.js code inside React `useEffect` hooks forces manual scene, camera, renderer, and `requestAnimationFrame` lifecycle management—leading to memory leaks and stale closures. **React Three Fiber (R3F)** solves this by acting as a **custom React reconciler** targeting Three.js:

- **Declarative Scene Graph**: Every Three.js class maps to an intrinsic JSX tag (`<mesh>`, `<boxGeometry>`, `<meshStandardMaterial>`).
- **Single `<canvas>` DOM Node**: R3F renders directly to WebGL on one `<canvas>` without creating thousands of DOM elements.
- **Zero-Re-Render 60 fps Animations**: `useFrame` mutates Three.js object matrices directly inside the GPU frame loop, bypassing React state updates.
- **Companion Helpers (`@react-three/drei`)**: Provides `<OrbitControls>`, `<Environment>`, `<Html>` overlays, and Suspense-ready `useGLTF`.

```mermaid
flowchart LR
    Domain["domain/: HotspotSchema, MaterialPreset, SceneBounds"] --> Model["model/: useProductViewerViewModel"]
    API["api/: AssetManifestPort (GLTF/HDRI URLs)"] --> Model
    State["state/: Selected Hotspot & Wireframe Toggle"] --> Model
    Model -->|hotspots, finishColor, callbacks| UI["ui/: ProductCanvasView & HudOverlayView (Props Only)"]
    UI -->|R3F Reconciler| GPU["Single HTML5 <canvas> / WebGL GPU"]
```

In our layered architecture, **scene schemas, hotspot coordinates, and preset catalogs live in `domain/`**, asset manifests live in `api/`, `model/` manages active selection and camera presets, and `ui/` renders the `<Canvas>` and DOM HUD purely from props.

---

## 2. Key Mechanics & Architecture

R3F creates a **separate Fiber root** inside `<Canvas>`. Intrinsic JSX tags (`<mesh>`, `<directionalLight>`) are instantiated as Three.js objects, attached to their parent's `.children` array, and automatically disposed (`geometry.dispose()`, `material.dispose()`) when unmounted.

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 |
| :--- | :--- |
| **Execution Phase** | Scene tree reconciliation runs in R3F's custom Fiber renderer; `useFrame` callbacks execute inside `requestAnimationFrame`. |
| **Batching Semantics** | React 19 batches prop updates across `<Canvas>` and DOM siblings; `useFrame` mutations bypass React scheduling entirely. |
| **StrictMode Behavior** | Double-mount in dev creates and disposes Three.js resources twice; keep `useFrame` side-effect-free and avoid leaking external listeners. |
| **React Compiler Impact** | Compiler 1.0 memoizes `ui/` HUD overlays and vector/color prop arrays passed into `<Canvas>` children. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` — Pure Scene Presets & Hotspot Schemas

```ts
// src/features/viewer-3d/domain/sceneConfig.ts
import { z } from 'zod';

export const HotspotSchema = z.object({
  id: z.string(),
  label: z.string(),
  priceLabel: z.string(),
  position: z.tuple([z.number(), z.number(), z.number()]),
});

export const FinishPresetSchema = z.object({
  id: z.string(),
  name: z.string(),
  hex: z.string().regex(/^#[0-9a-fA-F]{6}$/),
  metalness: z.number().min(0).max(1),
  roughness: z.number().min(0).max(1),
});

export type Hotspot = z.infer<typeof HotspotSchema>;
export type FinishPreset = z.infer<typeof FinishPresetSchema>;

export const DEFAULT_FINISHES: readonly FinishPreset[] = [
  { id: 'cobalt', name: 'Cobalt Blue', hex: '#3b82f6', metalness: 0.4, roughness: 0.3 },
  { id: 'amber', name: 'Brushed Gold', hex: '#f59e0b', metalness: 0.9, roughness: 0.15 },
];
```

### Layer 2: `model/` — View-Model Hook for 3D Selection & Controls

```ts
// src/features/viewer-3d/model/useProductViewerViewModel.ts
import { useState } from 'react';
import { DEFAULT_FINISHES, type Hotspot } from '../domain/sceneConfig';

const INITIAL_HOTSPOTS: readonly Hotspot[] = [
  { id: 'chassis', label: 'Carbon Chassis', priceLabel: '$1,200', position: [0.75, 0.5, 0.5] },
];

export function useProductViewerViewModel() {
  const [selectedHotspotId, setSelectedHotspotId] = useState<string | null>(null);
  const [finishId, setFinishId] = useState<string>(DEFAULT_FINISHES[0].id);
  const [wireframe, setWireframe] = useState(false);

  const activeFinish = DEFAULT_FINISHES.find((f) => f.id === finishId) ?? DEFAULT_FINISHES[0];

  return {
    hotspots: INITIAL_HOTSPOTS,
    selectedHotspotId,
    finishes: DEFAULT_FINISHES,
    activeFinish,
    wireframe,
    selectHotspot: (id: string | null) => setSelectedHotspotId((prev) => (prev === id ? null : id)),
    selectFinish: setFinishId,
    toggleWireframe: () => setWireframe((w) => !w),
  };
}
```

### Layer 3: `ui/` — Strictly Presentational `<Canvas>` & HUD Views

```tsx
// src/features/viewer-3d/ui/ProductCanvasView.tsx
import { Suspense, useRef } from 'react';
import { Canvas, useFrame } from '@react-three/fiber';
import { Html, OrbitControls } from '@react-three/drei';
import type { Mesh } from 'three';

export interface CanvasHotspot {
  id: string;
  label: string;
  priceLabel: string;
  position: readonly [number, number, number];
}

export interface ProductCanvasViewProps {
  colorHex: string;
  metalness: number;
  roughness: number;
  wireframe: boolean;
  hotspots: readonly CanvasHotspot[];
  selectedHotspotId: string | null;
  onSelectHotspot: (id: string) => void;
}

function SpinningChassis({
  colorHex,
  metalness,
  roughness,
  wireframe,
}: Pick<ProductCanvasViewProps, 'colorHex' | 'metalness' | 'roughness' | 'wireframe'>) {
  const meshRef = useRef<Mesh>(null);

  useFrame((_state, delta) => {
    if (meshRef.current) meshRef.current.rotation.y += delta * 0.4;
  });

  return (
    <mesh ref={meshRef}>
      <boxGeometry args={[1.5, 1, 1]} />
      <meshStandardMaterial color={colorHex} metalness={metalness} roughness={roughness} wireframe={wireframe} />
    </mesh>
  );
}

export function ProductCanvasView(props: ProductCanvasViewProps) {
  return (
    <div className="h-96 w-full overflow-hidden rounded-xl border bg-slate-950">
      <Canvas camera={{ position: [0, 0.8, 3.2] }} dpr={[1, 2]}>
        <Suspense fallback={null}>
          <ambientLight intensity={0.6} />
          <directionalLight position={[5, 8, 5]} intensity={1.4} />
          <SpinningChassis
            colorHex={props.colorHex}
            metalness={props.metalness}
            roughness={props.roughness}
            wireframe={props.wireframe}
          />
          {props.hotspots.map((spot) => (
            <group key={spot.id} position={[spot.position[0], spot.position[1], spot.position[2]]}>
              <mesh onClick={() => props.onSelectHotspot(spot.id)}>
                <sphereGeometry args={[0.08, 16, 16]} />
                <meshBasicMaterial color="#ef4444" />
              </mesh>
              {props.selectedHotspotId === spot.id && (
                <Html distanceFactor={8} position={[0, 0.18, 0]} center>
                  <div className="w-36 rounded border bg-white/95 p-2 text-xs shadow">
                    <p className="font-bold text-slate-900">{spot.label}</p>
                    <p className="font-semibold text-emerald-700">{spot.priceLabel}</p>
                  </div>
                </Html>
              )}
            </group>
          ))}
          <OrbitControls makeDefault enableDamping dampingFactor={0.05} />
        </Suspense>
      </Canvas>
    </div>
  );
}
```

### High-Performance `<instancedMesh>` (Single Draw Call for 2,000 Objects)

```tsx
// src/features/viewer-3d/ui/InstancedAsteroidsView.tsx
import { useEffect, useRef } from 'react';
import { useFrame } from '@react-three/fiber';
import * as THREE from 'three';

const COUNT = 2000;

export function InstancedAsteroidsView() {
  const ref = useRef<THREE.InstancedMesh>(null);

  useEffect(() => {
    const mesh = ref.current;
    if (!mesh) return;
    const dummy = new THREE.Object3D();
    for (let i = 0; i < COUNT; i++) {
      dummy.position.set((Math.random() - 0.5) * 40, (Math.random() - 0.5) * 40, (Math.random() - 0.5) * 40);
      dummy.scale.setScalar(0.15 + Math.random() * 0.25);
      dummy.updateMatrix();
      mesh.setMatrixAt(i, dummy.matrix);
    }
    mesh.instanceMatrix.needsUpdate = true;
  }, []);

  useFrame((_state, delta) => {
    if (ref.current) ref.current.rotation.y += delta * 0.05;
  });

  return (
    <instancedMesh ref={ref} args={[undefined, undefined, COUNT]}>
      <dodecahedronGeometry args={[1, 0]} />
      <meshStandardMaterial color="#94a3b8" roughness={0.8} />
    </instancedMesh>
  );
}
```

```text
Output:
- ProductCanvasView mounts a single <canvas> with 60 fps GPU rotation via useFrame.
- Clicking a hotspot sphere toggles the projected <Html> tooltip without re-mounting the scene.
- InstancedAsteroidsView renders 2,000 meshes in 1 GPU draw call.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useState` inside `useFrame`** | Triggers 60 React re-renders/sec, saturating CPU and dropping frames. | Mutate `meshRef.current` properties directly inside `useFrame`. |
| **Rendering 2,000 individual `<mesh>` nodes** | Each mesh issues a separate CPU-to-GPU draw call. | Batch identical geometries with `<instancedMesh>`. |
| **Omitting `<Suspense>` around `useGLTF`** | Asset loaders suspend via thrown Promises; missing boundaries crash the tree. | Wrap 3D loaders in `<Suspense fallback={...}>`. |
| **Mounting `<Canvas>` inside a 0 px flex parent** | WebGL buffer initializes at `0x0`, leaving an invisible scene. | Give the wrapper an explicit height (`h-96` or `min-h-[400px]`). |
| **Loading uncompressed 4K PNG textures** | Exhausts mobile GPU VRAM and triggers `webglcontextlost`. | Compress with KTX2 / Basis Universal and cap `dpr={[1, 2]}`. |
| **Importing Zustand/Query inside `ui/` meshes** | Couples 3D scene primitives to app state and breaks isolated testing. | Keep state in `model/` and pass primitives/callbacks as props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

`<Canvas>` invokes `createRoot` from R3F's `react-reconciler` host config, creating an **independent Fiber tree** separate from `react-dom`:
- **Context Boundary**: Standard React Contexts provided above `<Canvas>` do not automatically cross into the R3F root; pass props directly or bridge via `useContextBridge` from `@react-three/drei`.
- **Frame Loop Bypass**: `useFrame` registers callbacks in R3F's priority-ordered `requestAnimationFrame` pipeline, mutating Three.js `Matrix4` buffers directly without scheduling Fiber work.
- **Automatic Disposal**: Unmounting an R3F Fiber node calls `.dispose()` on geometries/materials unless `dispose={null}` is set for shared caches.

---

## 6. Performance, Bundling & React Compiler

- **On-Demand Rendering**: Set `<Canvas frameloop="demand">` for product configurators that only change on pointer drag or prop updates—cutting idle GPU/battery usage by >90%.
- **Lazy-Load the 3D Chunk**: Wrap the `<Canvas>` route or tab in `React.lazy(() => import('./ProductCanvasView'))` so `three` (~170 KB gzipped) does not delay First Contentful Paint.
- **Instancing & Texture Compression**: Combine `<instancedMesh>` with `dpr={[1, 2]}` and KTX2 textures.
- **React Compiler 1.0**: Auto-memoizes DOM HUD overlays and callback props passed into `<Canvas>`.

---

## 7. Accessibility (a11y) & Usability

- **Canvas Is Opaque to Screen Readers**: Provide a descriptive `aria-label` on the container and mirror key actions (hotspot selection, finish picker, zoom reset) in a keyboard-accessible DOM HUD outside `<Canvas>`.
- **Reduced Motion**: Respect `prefers-reduced-motion: reduce` by disabling auto-rotation in `useFrame` when `reducedMotion` is true.
- **Keyboard Focus Safety**: Ensure `<OrbitControls>` never traps Tab navigation so keyboard users can move cleanly between the canvas and HUD controls.

---

## 8. Testing & Verification Patterns

1. **`domain/` Unit Test**: Validate `FinishPresetSchema.safeParse(...)` rejects invalid hex colors and out-of-range metalness (`> 1`).
2. **`model/` `renderHook` Test**: Verify `useProductViewerViewModel` toggles `selectedHotspotId` and updates `activeFinish` cleanly.
3. **`ui/` Props-Only Test**: Test DOM HUD controls (`FinishPickerHudView`) with `@testing-library/react` using plain props, and run Playwright WebGL smoke checks in Chromium for `<canvas>` initialization.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | R3F v7 targeted React 17's legacy reconciler. | Upgrade to R3F v8/v9 when moving to React 18+. |
| **React 18** | R3F v8 added React 18 concurrent reconciler & `<Suspense>` streaming support. | Ensure `useGLTF` / `useTexture` sit inside `<Suspense>`. |
| **React 19.x** | R3F v9 aligns with React 19.3 internals; `ref` is a regular prop on wrapper components (no `forwardRef`). | Pause `frameloop="never"` when hiding 3D tabs inside React 19.2 `<Activity>`. |

---

## 10. Security & Hardening

- **Validate Asset URLs**: Allowlist trusted CDN origins for `.glb`/`.gltf` models and `.hdr` environments; reject untrusted user-supplied URLs.
- **Handle `webglcontextlost`**: Attach a `webglcontextlost` listener on `gl.domElement` in `onCreated` to show a clean recovery banner instead of a black box.
- **CSP Headers**: Permit `blob:` / `data:` only if needed for Draco/KTX2 WebAssembly decoders, and lock `connect-src` to your asset CDN.

---

## 11. Real-World Case Study

An e-commerce 3D sneaker configurator separates responsibilities across layers:
- **`domain/`**: `SneakerFinishSchema`, `HotspotSchema`, and SKU-to-material mappers.
- **`api/`**: `AssetManifestPort` fetching signed `.glb` URLs and KTX2 textures.
- **`state/`**: Zustand store holding active finish ID and camera preset.
- **`model/`**: `useConfiguratorViewModel` combining manifest data, store state, and `prefersReducedMotion`.
- **`ui/`**: `ConfiguratorCanvasView` (R3F `<Canvas>` + `frameloop="demand"`) and `FinishPickerHudView` (accessible DOM buttons), both strictly props-only.

---

## 12. Interview Q&A

<details>
<summary>1. What is React Three Fiber and how does it relate to Three.js?</summary>

R3F is a custom **React reconciler** targeting Three.js—not a thin wrapper. It turns Three.js classes (`THREE.Mesh`, `THREE.BoxGeometry`) into declarative JSX primitives (`<mesh>`, `<boxGeometry>`) rendered onto a single WebGL `<canvas>`.

</details>

<details>
<summary>2. Why should 60 fps animations use `useFrame` instead of `useState`?</summary>

Updating `useState` 60 times/sec forces React to re-run component functions and diff Fiber trees. `useFrame` runs inside `requestAnimationFrame` and mutates Three.js object transforms directly in memory, bypassing React re-renders.

</details>

<details>
<summary>3. How does R3F handle asynchronous `.glb` model loading?</summary>

Loaders like `useGLTF('/model.glb')` integrate with React `<Suspense>`, suspending until the binary geometry and textures finish decoding, then mounting the scene cleanly.

</details>

<details>
<summary>4. When and why do you use `<instancedMesh>`?</summary>

Each individual `<mesh>` issues a separate GPU draw call. `<instancedMesh>` batches thousands of identical geometries (particles, foliage, asteroids) into **1 draw call** using per-instance transformation matrices.

</details>

<details>
<summary>5. Why does React Context outside `<Canvas>` not work inside `<Canvas>` by default?</summary>

`<Canvas>` creates a separate React reconciler root. Context values do not cross root boundaries automatically unless you pass props explicitly or use `useContextBridge` from `@react-three/drei`.

</details>

<details>
<summary>6. How does `frameloop="demand"` save battery in 3D apps?</summary>

It stops the continuous 60 fps render loop and only renders a new frame when props change or user controls invalidate the scene, cutting idle CPU/GPU usage by over 90%.

</details>

<details>
<summary>7. How does R3F prevent WebGL memory leaks on unmount?</summary>

R3F traverses unmounted subtrees and automatically calls `.dispose()` on geometries, materials, and textures unless `dispose={null}` is explicitly specified.

</details>

<details>
<summary>8. How do you make a WebGL `<Canvas>` scene accessible?</summary>

Provide `aria-label` on the canvas container, mirror all interactive actions (finish selection, hotspot inspection, camera reset) in a keyboard-accessible DOM HUD, and honor `prefers-reduced-motion`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Hotspot Schema Validator in `domain/`</summary>

Write a pure function `parseHotspots(raw: unknown[])` using `HotspotSchema.safeParse` that drops malformed hotspot records.

```ts
import { HotspotSchema, type Hotspot } from './sceneConfig';

export function parseHotspots(raw: readonly unknown[]): Hotspot[] {
  return raw.flatMap((item) => {
    const parsed = HotspotSchema.safeParse(item);
    return parsed.success ? [parsed.data] : [];
  });
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Reduced-Motion Rotation Guard</summary>

Update `SpinningChassis` in `ui/` to accept `autoRotate: boolean` and skip `useFrame` rotation when `autoRotate` is `false`.

```tsx
useFrame((_state, delta) => {
  if (autoRotate && meshRef.current) {
    meshRef.current.rotation.y += delta * 0.4;
  }
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Cursor-Following Point Light</summary>

Create a `FollowCursorLight` component that maps normalized `pointer` coordinates (`-1..1`) to viewport world coordinates inside `useFrame`.

```tsx
import { useRef } from 'react';
import { useFrame } from '@react-three/fiber';
import type { PointLight } from 'three';

export function FollowCursorLight() {
  const lightRef = useRef<PointLight>(null);

  useFrame(({ pointer, viewport }) => {
    if (!lightRef.current) return;
    lightRef.current.position.set((pointer.x * viewport.width) / 2, (pointer.y * viewport.height) / 2, 2);
  });

  return <pointLight ref={lightRef} intensity={2} color="#60a5fa" />;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Accessible Finish Picker HUD (`ui/`)</summary>

Build a props-only `FinishPickerHudView` with `aria-pressed` state for each material finish.

```tsx
export function FinishPickerHudView({
  finishes,
  activeId,
  onSelect,
}: {
  finishes: readonly { id: string; name: string; hex: string }[];
  activeId: string;
  onSelect: (id: string) => void;
}) {
  return (
    <div role="group" aria-label="Material finishes" className="flex gap-2">
      {finishes.map((f) => (
        <button
          key={f.id}
          type="button"
          aria-pressed={f.id === activeId}
          onClick={() => onSelect(f.id)}
          className="rounded border px-3 py-1 text-xs"
        >
          {f.name}
        </button>
      ))}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): WebGL Context-Loss Recovery Handler</summary>

Attach `webglcontextlost` and `webglcontextrestored` listeners in `<Canvas onCreated={...}>` and notify `onContextLostChange(boolean)`.

```tsx
<Canvas
  onCreated={({ gl }) => {
    const canvas = gl.domElement;
    canvas.addEventListener('webglcontextlost', (e) => {
      e.preventDefault();
      onContextLostChange(true);
    });
    canvas.addEventListener('webglcontextrestored', () => onContextLostChange(false));
  }}
/>
```

</details>

<details>
<summary>Exercise 6 (Hard): Vitest `renderHook` View-Model Test</summary>

Test `useProductViewerViewModel` to verify clicking the same hotspot twice deselects it and `toggleWireframe` flips `wireframe`.

```ts
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useProductViewerViewModel } from './model/useProductViewerViewModel';

describe('useProductViewerViewModel', () => {
  it('toggles hotspot selection and wireframe mode', () => {
    const { result } = renderHook(() => useProductViewerViewModel());
    act(() => result.current.selectHotspot('chassis'));
    expect(result.current.selectedHotspotId).toBe('chassis');
    act(() => result.current.selectHotspot('chassis'));
    expect(result.current.selectedHotspotId).toBeNull();
    act(() => result.current.toggleWireframe());
    expect(result.current.wireframe).toBe(true);
  });
});
```

</details>

---

**Navigation:** [← Previous: 10 — Generative AI Chat UIs & Streaming](./10-ai-chat-uis-streaming.md) | [Module Index](./README.md) | [Next: — →](./README.md)
