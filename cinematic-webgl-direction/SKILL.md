---
name: cinematic-webgl-direction
description: >-
  Direct 3D web experiences like a film — the layer on top of raw WebGL that
  makes sites cinematic, in the style of Active Theory, Unseen Studio
  (Hubtown), Noomo, and Lusion's campaign work. Covers scroll-as-screenplay
  camera choreography (shots, cuts, dolly moves scrubbed by scroll), the
  filmic post pipeline (bloom, grain, vignette, chromatic aberration, color
  grade, letterbox), atmosphere and light (fog, fake god rays, dark
  reflective hero staging, key/rim lighting), and text beats as title cards.
  Use whenever the user wants a site that feels like a film or trailer —
  "cinematic", "dramatic", "atmospheric", "epic" — a scroll-driven story or
  product reveal, camera moves on scroll, a dark premium hero with one
  glowing object, or film-look effects, or references Apple product pages,
  Hubtown, or "scroll film" sites. Pairs with lusion-grade-webgl
  (physics/interaction) and editorial-brand-motion (DOM typography). This
  skill is DIRECTION: camera, light, grade, pacing.
---

# Cinematic WebGL Direction

Interactive 3D (lusion-grade-webgl) answers "how do objects feel?". This skill answers "**how is it filmed?**" — the discipline that separates a tech demo from something that reads like a trailer. The reference class: Unseen Studio's Hubtown (one glowing monolith over a dark reflective landscape), Active Theory's campaign work (scroll-triggered reveals "like movie trailers"), Noomo's 3D storytelling, Apple's product pages (one message per viewport, animation carries the narrative), and Lusion's Mercedes EQS reveal (scroll-driven car reveal with fully custom post passes).

**The five disciplines of the cinematic look:**

1. **The camera is the protagonist.** Scroll doesn't move the page — it scrubs a camera timeline through *shots*: establishing wide → push-in → orbit → detail close-up → pull-back reveal. Each shot has its own easing; cuts between shots are fast eases, not teleports.
2. **One hero, staged like a film set.** One confident centerpiece beats an explorable world (Hubtown proves a "boring" B2B sector can carry a flagship 3D site). Dark ground, fog for depth, a key light, a rim light, and negative space.
3. **The grade sells it.** Raw render → filmic render is: ACES tone mapping, subtle bloom, animated grain, vignette, edge chromatic aberration, and a color grade (lift/gamma/gain). Merged into ONE shader pass, this costs almost nothing and is 80% of "why does it look like a film".
4. **Atmosphere = depth.** Fog (exponential, tinted toward the palette), drifting dust particles, and a fake god-ray cone (additive-blended, no raymarching) give the air presence. Real volumetric raymarching is almost never worth it on the web.
5. **Text as title cards.** Copy appears in beats synced to shots — huge, brief, then gone. Letterbox bars during camera moves signal "you are watching, not reading"; they retract when content needs the frame.

## Workflow

### Step 0 — Pick the archetype

| User wants | Archetype | Template |
|---|---|---|
| Scroll-driven story/product reveal, "like a trailer" | Scroll film | `assets/scroll-film.html` |
| Dark premium hero, one glowing object, atmosphere (Hubtown look) | Hero monolith | `assets/hero-monolith.html` |
| Upgrade an existing Three.js scene to a film look | Post rig | `assets/filmic-post-rig.html` — graft its composer + FilmicPass onto the existing scene |
| Trailer + interactive physics objects | Combine | Camera/grade/atmosphere from here, object behavior from lusion-grade-webgl |

All templates are single-file HTML (CDN import maps), run by double-clicking.

### Step 1 — Write the screenplay before touching code

List 4–7 shots as a table: *shot name, what the viewer sees, camera start → end, what text appears, duration weight*. This 10-minute step is the difference between "directed" and "camera wanders around". Rules in `references/cinematography.md` § "Shot language" — the short version: alternate wide/close, never two identical moves in a row, end on either a pull-back reveal (product) or a close-up (emotion), hold the last shot longest.

### Step 2 — Build the camera rig

Use the shot-timeline pattern from `assets/scroll-film.html`:
- Scroll progress (0–1) → **smoothed** progress (lerp 0.05–0.1) → evaluated against a keyframe timeline of `{ pos, look, fov }` per shot with per-shot easing.
- Camera always moves through **true Z-depth** (dolly), never just sliding on X/Y — depth motion is what reads as cinematic.
- FOV is a storytelling tool: wide (55–70) for establishing, narrow (25–35) for "product photography" compression on detail shots.
- Add a breathing idle (tiny sine drift on position + look target) so held shots never freeze.
- Details, easing curves, and the shot-evaluation math: `references/cinematography.md`.

### Step 3 — Stage the set

From `references/atmosphere-light.md`:
- Ground the hero: dark reflective or matte floor, hero floats slightly above it.
- Three lights max: dim ambient/hemisphere fill, one colored key, one rim from behind (the rim is what makes silhouettes pop against dark).
- `scene.fog = new THREE.FogExp2(bgColor, 0.04–0.09)` — fog color ≈ background color, always tinted toward the palette, never pure black.
- Dust: 150–400 `Points` with additive blending, slow upward drift, size attenuation.
- God rays: additive open cone from the light source, opacity 0.03–0.1 — the fake that ships. (Raymarched volumetrics: only for a single hero moment, desktop only, see the reference.)

### Step 4 — The grade (mandatory)

Graft the pipeline from `assets/filmic-post-rig.html`:
- `EffectComposer` → `RenderPass` → `UnrealBloomPass` (strength 0.15–0.5, threshold 0.75+) → **FilmicPass** (single custom shader: grade + grain + vignette + chromatic aberration + letterbox) → `OutputPass`.
- One merged shader pass, not five separate ones — per Matt DesLauriers' rule, separate passes for grain/vignette/sepia/etc. tank performance; blur-based passes (bloom, DOF, SSAO) are the expensive ones, use with care.
- DOF: real `BokehPass` is expensive — prefer faking it (fog + scaled blur sprites in far background) unless it's a desktop-only hero moment.
- All uniforms + recipes ("Kodak warm", "cold thriller", "neon night"): `references/filmic-post.md`.

### Step 5 — Text beats & letterbox

- Each shot gets at most one text beat: fade/slide in during the first 30% of the shot, out during the last 20%. Implementation in the scroll-film template.
- Letterbox bars (fixed top/bottom divs or in-shader): present during camera moves, retract for reading sections. ~10% of viewport height each; animate with the same smoothed progress.
- Typography: one display face, `clamp()` sizing, tight tracking — same system as the sibling skills.

### Step 6 — Performance & accessibility gate

- Budgets inherit from lusion-grade-webgl's `references/performance.md`: DPR ≤ 1.5 with postprocessing, draw calls < 100, test on a real phone.
- Composer render targets at capped DPR; on mobile consider dropping bloom and keeping only the FilmicPass (it's nearly free).
- `prefers-reduced-motion`: disable scroll-scrub camera (jump-cut between shots instead), stop grain animation, keep content readable — patterns are in the templates.
- Scroll-film pages: the copy must exist as real HTML (SEO + a11y), the canvas is decoration.

## Debugging the look

"It moves but doesn't feel cinematic" — diagnose in this order:

1. Camera moves linearly → every shot needs an ease (power2/power3 InOut); linear camera = surveillance footage.
2. No Z-depth in the move → convert pans into dollies (move through the scene).
3. Scene is evenly lit → kill the fill, add a rim light, embrace darkness (50%+ of a cinematic frame is near-black).
4. No atmosphere → fog + dust before anything else.
5. Colors look "video" not "film" → grade is missing: lift blacks slightly toward the palette color, gently roll off highlights, desaturate 5–10%.
6. Everything happens at the same speed → vary duration weights; hold the money shot 2× longer.
7. Text fights the picture → fewer words, bigger type, timed to shots.

## Bundled resources

- `references/cinematography.md` — shot language, screenplay table method, the camera-timeline evaluation math, easing library, FOV grammar, cuts vs. moves, letterbox mechanics, scroll-smoothing
- `references/filmic-post.md` — the full FilmicPass GLSL (grade/grain/vignette/CA/letterbox in one pass), bloom + DOF guidance, grade recipes, EffectComposer wiring, mobile strategy, note on the WebGPU node-based RenderPipeline path
- `references/atmosphere-light.md` — three-point lighting for dark scenes, fog rules, dust particles, fake god rays (additive cone + radial-blur variants), reflective floor staging, cinematic palettes
- `assets/scroll-film.html` — complete scroll-film page: pinned canvas, 5-shot camera screenplay scrubbed by smoothed scroll, letterbox, text beats, progress bar, reduced-motion fallback
- `assets/hero-monolith.html` — Hubtown-style hero: glowing monolith over dark fogged set, rim + key lighting, dust, additive god-ray cone, mouse-reveal light, title overlay
- `assets/filmic-post-rig.html` — drop-in film-look pipeline: bloom + single-pass FilmicPass with live keyboard toggles (1–6) to demo each ingredient's contribution

Templates are starting points, never deliverables — restyle palette, geometry, type, and copy per client. The mechanics (shot timeline, FilmicPass, staging) are common craft; the styling must become the client's.
