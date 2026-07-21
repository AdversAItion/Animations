# Techniques — the Lusion toolbox

Table of contents:
1. Physics & motion
2. Materials & shaders (GLSL chunks)
3. DOM↔WebGL scroll sync
4. Hero object (glTF) pipeline
5. Input: cursor, magnetic elements
6. Look debugging

---

## 1. Physics & motion

### The golden rule
Never write `object.position.x = input`. Always: input → **target** → force/lerp → **current**. Every polished motion on lusion.co follows this.

### Spring (use this for 90% of motion)
```js
// per animated value
let current = 0, target = 0, velocity = 0;
const stiffness = 0.06;   // 0.02 sluggish/heavy … 0.15 snappy
const damping   = 0.92;   // 0.88 bouncy … 0.97 syrupy

function update() {
  velocity += (target - current) * stiffness;
  velocity *= damping;
  current  += velocity;
}
```
Vector version: run per component. Heavier objects = lower stiffness. Overshoot (bounce) comes from high stiffness + low damping.

### Mouse repulsion (the lusion.co homepage feel)
```js
// mouse in world space at object's z-plane; obj has .position and .vel (Vector3)
const diff = obj.position.clone().sub(mouseWorld);
const dist = Math.max(diff.length(), 0.001);
const radius = 2.5;                       // influence radius, world units
if (dist < radius) {
  const force = (1 - dist / radius) ** 2; // smooth falloff
  diff.normalize().multiplyScalar(force * strength); // strength ~0.02–0.08
  obj.vel.add(diff);
}
```
Combine with: center attraction `vel += (home - pos) * 0.004`, drag `vel *= 0.95`, and sphere-sphere separation for clusters (see physics template — pairwise push-apart is O(n²), fine to ~40 spheres).

### Idle drift — a scene must never be dead-still
```js
// per object: random phase φ and frequency f at init
pos.y = home.y + Math.sin(t * f + φ) * amp;      // amp 0.05–0.2
rot.z = Math.sin(t * f * 0.7 + φ) * 0.1;
```
Per-object φ and f offsets are what make it read as organic instead of choreographed.

### Time
Always delta-time based: `const dt = Math.min(clock.getDelta(), 1/30)` (clamped so tab-switch doesn't explode the physics). Scale velocities by `dt * 60` if tuned at 60fps.

### Real physics engine
For stacking, ropes, ragdolls, accurate collisions → Rapier:
```js
import RAPIER from '@dimforge/rapier3d-compat'; // CDN: https://cdn.skypack.dev/@dimforge/rapier3d-compat
await RAPIER.init();
```
In react-three-fiber use `@react-three/rapier` (`<Physics>`, `<RigidBody>`); the pmndrs examples tagged "lusion" and "rapier, physics" are direct references for the cluster look.

---

## 2. Materials & shaders

### Setup non-negotiables (why yours looks flat and theirs doesn't)
```js
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;                  // tune 0.8–1.4
renderer.outputColorSpace = THREE.SRGBColorSpace;

// Studio lighting with ZERO light objects:
import { RoomEnvironment } from 'three/addons/environments/RoomEnvironment.js';
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;
```
With `scene.environment` set, `MeshStandardMaterial`/`MeshPhysicalMaterial` get soft studio reflections everywhere. This is the single biggest "cheap → premium" switch.

### Fresnel rim (GLSL chunk — cheapest premium effect)
```glsl
// vertex
varying vec3 vNormal; varying vec3 vView;
void main() {
  vNormal = normalize(normalMatrix * normal);
  vec4 mv = modelViewMatrix * vec4(position, 1.0);
  vView = normalize(-mv.xyz);
  gl_Position = projectionMatrix * mv;
}
// fragment
varying vec3 vNormal; varying vec3 vView;
uniform vec3 uColor; uniform vec3 uRimColor;
void main() {
  float fres = pow(1.0 - max(dot(vNormal, vView), 0.0), 3.0); // exponent 2–5
  vec3 col = mix(uColor, uRimColor, fres);
  gl_FragColor = vec4(col, 1.0);
}
```
Also available without custom shaders: `material.onBeforeCompile` to inject, or just add an emissive tint + high `envMapIntensity`.

### Matcap — Lusion's workhorse
Entire studio lighting baked into one small image. Zero lights, runs everywhere:
```js
const matcap = new THREE.TextureLoader().load(url);
matcap.colorSpace = THREE.SRGBColorSpace;
const mat = new THREE.MeshMatcapMaterial({ matcap });
```
GLSL version (to combine with fresnel/noise in one ShaderMaterial):
```glsl
// fragment, needs vNormal (view space) and vView
vec3 n = normalize(vNormal);
vec2 muv = n.xy * 0.5 + 0.5;                 // matcap lookup
vec3 base = texture2D(uMatcap, muv).rgb;
```
Free matcap library: github.com/nidorx/matcaps (600+, MIT). Lusion goes further: they pre-render normal/AO/thickness maps of a model and blend **two matcaps** for dynamic translucent states — steal that idea for "two moods" (hover/idle) by mixing two matcap lookups with a uniform.

### Glass / transmission (1 hero object max — expensive)
```js
new THREE.MeshPhysicalMaterial({
  transmission: 1, thickness: 1.2, roughness: 0.12,
  ior: 1.45, envMapIntensity: 1.2, clearcoat: 1
});
```

### Simplex noise (copy-paste GLSL, no texture needed)
Use Ashima/webgl-noise `snoise(vec3)` — it's embedded in `assets/lusion-shader-blob.html`; copy the chunk from there. FBM on top:
```glsl
float fbm(vec3 p){ float v=0., a=.5; for(int i=0;i<4;i++){ v+=a*snoise(p); p*=2.; a*=.5;} return v; }
```

### Vertex displacement blob (the organic Lusion form)
```glsl
// vertex shader core
float n = snoise(position * uFreq + uTime * uSpeed);
vec3 displaced = position + normal * n * uAmp;
```
Recompute normals cheaply in-shader via neighbor sampling (see blob template) or accept matcap forgiving-ness. Drive `uAmp` from mouse speed or audio for reactivity — lerp the uniform, never set it raw.

### Curl noise tubes (the famous lusion.co v1 hero)
Recipe (full walkthrough: Codrops "Curly Tubes from the Lusion Website with Three.js"):
1. Generate curves by integrating curl of a noise field: `p += curl(p * scale) * step`.
2. `THREE.TubeGeometry` per curve (or instanced tube segments).
3. Fake light scattering in fragment: distance-to-light along tube → exponential falloff, additive blending.

---

## 3. DOM↔WebGL scroll sync

Lusion open-sourced their approach (github.com/lusionltd — WebGL scroll sync demo). Core idea: **keep native scrolling**, move WebGL to match the DOM. Never scroll-jack unless the whole page is a canvas experience.

### Screen rect → world position (camera looking down -z at z=0 plane)
```js
function rectToWorld(el, camera) {
  const r = el.getBoundingClientRect();
  const cx = (r.left + r.width / 2) / innerWidth * 2 - 1;   // NDC x
  const cy = -((r.top + r.height / 2) / innerHeight * 2 - 1); // NDC y
  // world size of viewport at z=0:
  const dist = camera.position.z;
  const vh = 2 * Math.tan(THREE.MathUtils.degToRad(camera.fov / 2)) * dist;
  const vw = vh * camera.aspect;
  return new THREE.Vector3(cx * vw / 2, cy * vh / 2, 0);
}
```
Each frame: compute target from the "active" section's anchor element, spring the object toward it. Morph scale/rotation/material uniforms per section too — that's what makes the object feel like it's *telling the story* of the page.

### Scroll progress driving a timeline
```js
const progress = scrollY / (document.body.scrollHeight - innerHeight); // 0..1
// smooth it:
smooth += (progress - smooth) * 0.08;
```
Map `smooth` to camera position along a `CatmullRomCurve3` for fly-through sections. GSAP ScrollTrigger is the batteries-included alternative (`scrub: true` + `onUpdate`), great when many DOM animations must sync with WebGL.

### Lenis smooth scroll (optional)
```js
import Lenis from 'lenis'; const lenis = new Lenis();
function raf(t){ lenis.raf(t); requestAnimationFrame(raf); } requestAnimationFrame(raf);
```
Gives buttery scroll that WebGL lerping matches perfectly. Skip on content-heavy/accessibility-critical sites.

---

## 4. Hero object (glTF) pipeline

1. Model in Blender → export .glb (Draco compression on).
2. Load:
```js
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';
import { DRACOLoader } from 'three/addons/loaders/DRACOLoader.js';
const draco = new DRACOLoader().setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.7/');
new GLTFLoader().setDRACOLoader(draco).load('model.glb', ({ scene: model }) => { ... });
```
3. Replace materials with your matcap/fresnel set — imported materials rarely match the site look.
4. Motion: slow idle rotation + spring toward mouse-tilt (`targetRotY = mouseX * 0.3`) + scroll-driven orientation per section.
5. Ground it: fake contact shadow = radial-gradient texture on a plane under it (see performance.md), not real shadows.

In react-three-fiber: `npx gltfjsx model.glb` generates a typed component; pair with `@react-three/drei` (`<Environment>`, `<ContactShadows>`, `<Float>` = idle drift for free).

---

## 5. Input: cursor & magnetic elements

### Smoothed mouse with velocity
```js
const mouse = { x:0, y:0, sx:0, sy:0, vx:0, vy:0 };
addEventListener('pointermove', e => {
  mouse.x = e.clientX / innerWidth * 2 - 1;
  mouse.y = -(e.clientY / innerHeight * 2 - 1);
});
// per frame:
mouse.vx = (mouse.x - mouse.sx); mouse.vy = (mouse.y - mouse.sy);
mouse.sx += mouse.vx * 0.08; mouse.sy += mouse.vy * 0.08;
const speed = Math.hypot(mouse.vx, mouse.vy); // drive shader uniforms with this
```

### Magnetic button
```js
btn.addEventListener('pointermove', e => {
  const r = btn.getBoundingClientRect();
  const dx = e.clientX - (r.left + r.width/2), dy = e.clientY - (r.top + r.height/2);
  btn.style.transform = `translate(${dx*0.3}px, ${dy*0.3}px)`;
});
btn.addEventListener('pointerleave', () =>
  btn.animate([{ transform: btn.style.transform }, { transform:'translate(0,0)' }],
              { duration:500, easing:'cubic-bezier(.2,.9,.3,1.4)' }).onfinish =
              () => btn.style.transform = '');
```
Custom cursor: fixed div, spring-follows pointer (stiffness ~0.15), scales up over interactive elements. Hide via `cursor: none` only on fine pointers (`@media (pointer:fine)`).

Touch: all mouse effects need a fallback — use device orientation subtly, or scroll position, or just idle drift. Never leave mobile with a dead scene.

---

## 6. Look debugging

| Symptom | Cause | Fix |
|---|---|---|
| Washed out / gray | No tone mapping | ACESFilmic + sRGB output |
| Flat plastic | Default lights | `scene.environment` (RoomEnvironment) or matcap |
| Cheap motion | Direct input mapping | Springs/lerp on every value |
| Dead scene | No idle motion | Sine drift, per-object phase |
| "CGI 2005" | Real-time shadows, harsh point lights | Baked/fake shadows, env lighting |
| Kirmes (fairground) look | Too many effects/colors | 1–2 materials, 1–2 hues, subtle bloom |
| Janky scroll | Reading layout in rAF for many elements | Cache rects, update on scroll/resize only; or Lenis |
| Blurry on retina / melts phone | DPR uncapped or capped at 1 | `setPixelRatio(Math.min(devicePixelRatio, 2))` |
