# Stack & tooling

## What Lusion actually uses (from their case studies)
- **Three.js** for every WebGL scene (occasionally OGL for tiny embeds)
- **Houdini FX / Blender / Cinema 4D** for asset creation and pre-baked vertex animations
- **Angular** app shell on Choo Choo World (framework is irrelevant — the canvas doesn't care), **Lottie** for 2D UI animation, shipped as PWA
- Custom everything else. Lesson: the stack is boring; the craft is in assets, shaders, and motion.

## Choose your path

### Path A — Vanilla Three.js, single file (the templates)
Best for: heroes, landing pages, fast iteration, dropping into any existing site.
```html
<script type="importmap">
{ "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/"
} }
</script>
<script type="module">
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
</script>
```
No build step, runs from disk, deploys to any static host.

### Path B — Vite + npm (real projects)
```bash
npm create vite@latest my-site -- --template vanilla
npm i three lenis gsap
npm i -D vite-plugin-glsl        # import .glsl files
```
Structure shaders as separate `.vert`/`.frag` files. Deploy: Vercel/Netlify.

### Path C — react-three-fiber (React/Next.js projects, fastest to "wow")
```bash
npm i three @react-three/fiber @react-three/drei @react-three/postprocessing @react-three/rapier
```
Why it's a cheat code: **drei** ships Lusion-grade building blocks as one-liners — `<Environment>`, `<ContactShadows>`, `<Float>` (idle drift), `<MeshTransmissionMaterial>` (better glass than stock), `<Text>` (SDF), `<ScrollControls>`. **rapier** gives real physics declaratively. The official r3f examples page has a demo literally tagged "lusion" (ball cluster + n8ao ambient occlusion) — read its source as the reference implementation of the physics-cluster look.
- glTF → component: `npx gltfjsx model.glb --transform`
- In Next.js: dynamic-import the canvas component with `ssr: false`.

## Animation libraries
- **GSAP + ScrollTrigger** — DOM+WebGL timeline sync, scrubbed scroll animations. Free (incl. formerly-paid plugins since the Webflow acquisition).
- **Lenis** — smooth scroll, pairs perfectly with WebGL lerping.
- **Theatre.js** — visual keyframe editor for camera/object choreography in the browser; when a section needs *directed* motion, not procedural.

## Asset pipeline
1. **Model**: Blender (free). Keep quads clean, UV-unwrap everything.
2. **Bake**: Cycles → bake Combined/AO into textures (see performance.md).
3. **Export**: .glb, Draco or Meshopt compressed (`gltfpack -i in.glb -o out.glb -cc -tc`).
4. **Matcaps**: github.com/nidorx/matcaps (600+ free) or render your own sphere in Blender.
5. **HDRIs**: polyhaven.com (CC0) — 1k resolution is enough for `scene.environment`.
6. **No 3D skills?** Start with primitives + great materials (the physics-hero template proves spheres are enough), Sketchfab CC-licensed models, or AI meshes (Meshy, Tripo) cleaned in Blender.

## Where to learn/steal (legally)
- **threejs.org/examples** — every effect has a minimal official demo; read source
- **Codrops (tympanus.net)** — step-by-step recreations of famous sites, including the Lusion curly-tubes tutorial
- **r3f examples (docs.pmnd.rs)** — incl. the "lusion" demo; all open source
- **Lusion's own open source**: github.com/lusionltd (WebGL scroll sync), cineshader.com (their shader visualizer), labs.lusion.co (R&D showcase for reference)
- **ShaderToy** — shader ideas; port by replacing `iTime/iResolution` with uniforms; check each shader's license
- **Bruno Simon's Three.js Journey** — the canonical course if the user wants to actually learn this

## Anti Gravity / Claude Code usage note
This skill is self-contained: templates run without npm. In an agentic IDE, the fast loop is: copy template → open in browser with live-server/Vite → iterate on shader uniforms and spring constants with hot reload. Tuning constants (stiffness, damping, amplitudes, bloom strength) by eye is 50% of the craft — expose them via lil-gui during dev:
```js
import { GUI } from 'three/addons/libs/lil-gui.module.min.js';
const gui = new GUI(); gui.add(params, 'stiffness', 0.01, 0.2);
```
Remove the GUI before shipping.
