# Performance — the Lusion playbook

Lusion's sites feel expensive precisely because they run at 60fps everywhere. Their published tricks, generalized:

## Budgets (hero scene / full site)

| Metric | Target |
|---|---|
| Draw calls (`renderer.info.render.calls`) | < 50 hero, < 150 site |
| Triangles | < 300k desktop, < 100k mobile |
| Texture memory | < 100 MB desktop, < 50 MB mobile |
| JS payload (three + app) | < 700 KB gz initial |
| Frame time | < 12 ms (leave headroom for browser) |
| DPR | ≤ 2, ≤ 1.5 with postprocessing |

Log `renderer.info` in dev. If calls explode: merge geometry, use `InstancedMesh`.

## Bake everything you can (the Choo Choo World trick)
Lusion baked the entire environment — lighting, AO, day AND night — into a **single UV texture** to keep draw calls minimal on mobile. Apply the principle:

- Static scene? Bake lighting/AO in Blender (Cycles → bake to texture), ship `MeshBasicMaterial({ map })` — zero lights, zero shadow cost, looks like path-traced.
- Day/night or two moods? Bake both into textures and crossfade with a shader `mix(dayTex, nightTex, uMix)`.
- Contact shadows: a plane with a radial-gradient blob texture under each object. Costs nothing, reads as soft AO:
```js
const c = document.createElement('canvas'); c.width = c.height = 128;
const g = c.getContext('2d').createRadialGradient(64,64,0,64,64,64);
g.addColorStop(0,'rgba(0,0,0,.45)'); g.addColorStop(1,'rgba(0,0,0,0)');
const ctx = c.getContext('2d'); ctx.fillStyle = g; ctx.fillRect(0,0,128,128);
const shadowTex = new THREE.CanvasTexture(c);
```

## Texture-packed vertex animation (their Houdini trick)
For complex pre-computed animation (cloth, fluid, destruction) Lusion bakes vertex positions per frame into PNG textures — 16-bit ints with a divider instead of floats, PNG's lossless compression shrinking a full cloth sim to ~1MB desktop / ~250KB mobile. The vertex shader reads position from the texture by vertex-ID + frame. When to use: any animation too expensive to simulate live. Pipeline: Houdini/Blender sim → script writes positions into image rows → `DataTexture` → vertex shader lookup. (Search "VAT vertex animation texture three.js" for ready pipelines.)

## Geometry & draw calls
- `SphereGeometry(r, 32, 32)` max for heroes, 16×16 for small/background.
- Repeated objects → `InstancedMesh` (1 draw call for 1000 objects). Per-instance color via `setColorAt`, per-instance motion via `setMatrixAt` in the loop + `instanceMatrix.needsUpdate = true`.
- Merge static meshes: `BufferGeometryUtils.mergeGeometries`.
- Frustum culling is automatic — but `object.visible = false` for offscreen sections yourself when sections are far.

## Materials & shadows
- Real-time shadow maps: avoid entirely on mobile; on desktop one directional light, `shadow.mapSize` 1024, tight frustum.
- `MeshPhysicalMaterial` (transmission!) is the most expensive standard material — 1–2 objects max.
- Matcap/Basic+baked = fastest premium look.
- Postprocessing: each pass is a fullscreen render. Bloom (`UnrealBloomPass`) alone is fine; stack 3+ passes and mobile dies. Grain/vignette as CSS overlay instead (free).

## Textures
- Power-of-two, ≤2048 (≤1024 mobile), generate mipmaps.
- Big projects: KTX2/Basis (`KTX2Loader`) — GPU-compressed, 4–8× less VRAM.
- glTF: Draco for geometry, or Meshopt via gltfpack: `gltfpack -i in.glb -o out.glb -cc -tc`.

## Loading strategy (never show a broken scene)
1. Preload critical assets with `LoadingManager`; show a minimal counter/logo (DOM, not WebGL).
2. `renderer.compile(scene, camera)` or `renderer.compileAsync()` before reveal — kills the first-interaction shader-compile jank.
3. Fade in the canvas (opacity transition) + intro animation of the objects (scale/position spring from offset) — the reveal IS part of the design.
4. Below-the-fold assets: load after first paint, `requestIdleCallback`.

## Adaptive quality
```js
let quality = 1; // measure avg frame time over 60 frames
if (avgFrame > 20) { quality = 0.75; renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5) * quality); /* also: disable bloom, reduce segment counts */ }
```
Detect mobile up front (`matchMedia('(pointer:coarse)')`) → lower DPR, fewer objects, no postprocessing, smaller textures. Lusion ships different asset resolutions per device class (4096 vs 1024 vertex counts in their cloth demo).

## Accessibility & UX
- `prefers-reduced-motion: reduce` → stop idle animation, disable parallax, keep static composed frame.
- Keep real HTML text (SEO + a11y) — WebGL text only for decoration; or use troika-three-text (SDF, crisp at any size) when text must live in-scene.
- Page must be usable if WebGL fails: `try/catch` around init, CSS fallback background.

## Quick profile checklist
1. Chrome DevTools → Performance → look for long `animate` frames.
2. Spector.js extension → inspect draw calls per frame.
3. `renderer.info` → calls/triangles/textures/programs.
4. Test throttled: DevTools CPU 4× slowdown ≈ mid-range phone.
