---
name: lusion-grade-webgl
description: >-
  Build real-time, interactive 3D web experiences at the level of Lusion
  (lusion.co), Active Theory, and Awwwards SOTD winners — physics-driven
  objects with real weight, custom GLSL shaders (fresnel, matcap,
  transmission), WebGL↔DOM scroll sync, magnetic cursors, postprocessing, and
  the performance tricks that make it run at 60fps on mobile. Use this skill
  whenever the user wants a website "like Lusion", an award-level 3D site,
  interactive WebGL/Three.js animations, objects that react to mouse/scroll
  with physics, shader effects, "premium" or "mind-blowing" web animations,
  a 3D hero that feels alive (not a video), or mentions Three.js, WebGL,
  GLSL, react-three-fiber, Awwwards, or FWA — even if they never say "3D"
  explicitly. For video-loop hero backgrounds use cinematic-3d-websites
  instead; this skill is for REAL-TIME, code-driven, interactive 3D.
---

# Lusion-Grade WebGL

A production system for building the kind of real-time 3D web experiences Lusion is famous for. Lusion's own philosophy, from their case studies: they don't use staged videos — everything renders live, because real-time interactivity is what creates the "how is this a website?!" reaction. This skill encodes their actual techniques (from their published case studies, open-source repos, and community recreations) into a workflow + working code templates you adapt.

**The five pillars of the Lusion look:**

1. **Weight & physics** — objects have mass, inertia, springs, collisions. Nothing snaps; everything eases like it exists in the real world. This single quality separates "crafted" from "templated".
2. **Custom materials** — fresnel rims, matcaps, transmission/glass, baked lighting. Never default `MeshStandardMaterial` with default lights.
3. **DOM↔WebGL fusion** — 3D objects track HTML elements while native scrolling stays intact (Lusion open-sourced exactly this pattern). Text and 3D feel like one document, not a canvas with HTML on top.
4. **Reactive input** — mouse repulsion/attraction with lerp smoothing, magnetic buttons, custom cursor, velocity-aware effects. Raw 1:1 mouse mapping looks robotic; everything gets smoothed with `lerp(current, target, 0.05–0.12)`.
5. **Ruthless performance** — baked textures, minimal draw calls, capped DPR, no real-time shadows unless essential. Lusion bakes entire environments into a single UV texture. 60fps on a mid phone is a hard requirement, not a nice-to-have.

## Workflow

### Step 0 — Pick the archetype

Ask (or infer) which Lusion archetype fits, then start from the matching template in `assets/`:

| User wants | Archetype | Template |
|---|---|---|
| Hero with floating physical objects reacting to mouse (lusion.co homepage look) | Physics cluster | `assets/lusion-physics-hero.html` |
| Organic, shader-driven forms (blobs, tubes, liquid metal) | Shader organism | `assets/lusion-shader-blob.html` |
| Long-scroll site where 3D tracks the content sections | Scroll world | `assets/lusion-scroll-sync.html` |
| A 3D product/model as the star (glTF import, studio lighting) | Hero object | Start from physics hero, swap spheres for the glTF, read `references/techniques.md` § "Hero object" |
| Full game/experience (Choo Choo World style) | Experience | This is a multi-week build — scaffold with npm + Vite path in `references/stack.md`, use baked-texture pipeline from `references/performance.md` |

All three templates are complete single-file HTML (CDN import maps, no build step) — they run by double-clicking. For real projects, port into Vite/Next per `references/stack.md`.

### Step 1 — Scaffold and get pixels on screen

Copy the chosen template, replace copy/colors/fonts, run it. Never build from a blank canvas — the templates already contain the non-negotiables that are easy to get wrong:

- `ACESFilmicToneMapping` + correct color space (this alone is 50% of "why does mine look cheap")
- Environment-based lighting (generated `RoomEnvironment` — no light setup needed, everything gets soft studio reflections)
- DPR capped at 2, resize handling, `prefers-reduced-motion` support
- Time-based animation (delta time, not frame count)
- Lerp-smoothed mouse with velocity tracking

### Step 2 — Make it feel physical

This is where the magic lives. Rules from `references/techniques.md` § "Physics":

- Every animated value has a **target** and a **current**, connected by lerp or spring. Never set positions directly from input.
- Springs: `velocity += (target - current) * stiffness; velocity *= damping; current += velocity` — stiffness 0.02–0.15, damping 0.88–0.96.
- Mouse repulsion: inverse-square falloff with a radius clamp, applied as force, not position.
- Idle motion: every object gets slow sine drift with per-object phase offsets so the scene never freezes.
- For real collisions use Rapier (`@dimforge/rapier3d-compat`); for ≤30 spheres the hand-rolled solver in the physics template is enough and lighter.

### Step 3 — Material pass

Read `references/techniques.md` § "Materials & shaders" and pick 1–2 signature materials, not five:

- **Fresnel rim** — the cheapest "expensive" look; works on everything.
- **Matcap** — Lusion's workhorse: full studio lighting baked into one 512px image, zero lights needed, runs on a potato.
- **Transmission/glass** — `MeshPhysicalMaterial` with `transmission`, `thickness`, `roughness`; gorgeous but expensive, one hero object max.
- **Custom GLSL** — templates show the `ShaderMaterial` pattern with simplex/curl noise included as copyable chunks.

### Step 4 — Fuse with the DOM

For anything that's a *website* (not a fullscreen toy): native scroll stays, WebGL syncs to it. The pattern (Lusion's own open-sourced approach, implemented in `assets/lusion-scroll-sync.html`):

1. Measure DOM element rects each frame (or on scroll + resize).
2. Convert screen-space rect → world-space position at z=0 plane.
3. Lerp the 3D object toward that position.
4. Camera stays fixed; the *content* moves — or invert it for camera-fly-through sections.

Add smooth scrolling with Lenis only if the design needs it; it makes WebGL sync trivially smooth but adds a dependency.

### Step 5 — Post & polish

- Postprocessing via `EffectComposer`: subtle bloom (strength 0.15–0.4, threshold 0.8+) and optionally chromatic aberration at screen edges. Grain/vignette are cheaper as a CSS overlay. If it's obviously "an effect", dial it back 50%.
- Magnetic buttons + custom cursor (in all templates) — tune, don't remove; they carry a lot of the premium feel.
- Loader: never show a half-loaded scene. Minimal counter → fade, and warm up shaders (`renderer.compile`) before revealing.
- Typography: one display face, huge, tight tracking (see cinematic-3d-websites skill for the typography system — it applies 1:1 here).

### Step 6 — Performance gate (mandatory before "done")

Run the checklist in `references/performance.md`. Highlights:

- DPR ≤ 2 (≤1.5 if postprocessing), check `renderer.info.render.calls` (< 50 for a hero, < 150 for a full site)
- Geometry: spheres ≤ 32×32 segments; instancing (`InstancedMesh`) for repeated objects
- No `MeshPhysicalMaterial` on more than 1–2 objects; no real-time shadows on mobile — bake or fake with gradient blob planes
- Textures: power-of-two, ≤ 2048px (≤ 1024 mobile), compressed (KTX2/basis for big projects)
- Test on a real phone. Then test on a worse phone.

## Debugging the look

"It runs but looks cheap" — diagnose in this order (details in `references/techniques.md` § "Look debugging"):

1. Tone mapping missing → washed-out or clipped colors
2. Default lighting → flat plastic look; switch to environment/matcap
3. Movement snaps or is 1:1 with mouse → add springs/lerp everywhere
4. Everything is static until interaction → add idle drift
5. All objects move in sync → add per-object phase/frequency offsets
6. Colors: Lusion-style palettes are 1–2 hues + neutrals, high value contrast, never rainbow

## Bundled resources

- `references/techniques.md` — deep dive: physics recipes, GLSL shader chunks (fresnel, matcap, curl noise, vertex displacement), scroll-sync math, hero-object/glTF pipeline, look debugging
- `references/performance.md` — the Lusion performance playbook: baking, draw calls, instancing, texture-packed vertex animation (their Houdini→PNG trick), mobile budgets, loading strategy
- `references/stack.md` — library choices (vanilla Three vs react-three-fiber), CDN vs Vite/npm setup, the asset pipeline (Blender → glTF → gltfjsx), where to steal legally (three.js examples, Codrops, pmndrs ecosystem, ShaderToy→CineShader)
- `assets/lusion-physics-hero.html` — complete physics-cluster hero: soft-body-feel sphere cluster, mouse repulsion, env lighting, fresnel accents, magnetic CTA, custom cursor
- `assets/lusion-shader-blob.html` — organic shader showcase: vertex-displaced blob with simplex noise, matcap + fresnel GLSL, mouse-reactive amplitude
- `assets/lusion-scroll-sync.html` — long-scroll page where a 3D object glides between DOM sections while native scrolling stays intact

Templates are the starting point, never the deliverable — always restyle (colors, fonts, geometry, copy) so no two outputs look alike.
