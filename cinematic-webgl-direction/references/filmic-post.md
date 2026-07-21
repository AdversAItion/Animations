# Filmic Post — the grade pipeline

Contents:
1. Pipeline order & wiring
2. The FilmicPass (full GLSL, one pass)
3. Grade recipes
4. Bloom
5. Depth of field — real vs. faked
6. Performance & mobile strategy
7. WebGPU / RenderPipeline note

---

## 1. Pipeline order & wiring

The chain that makes "render" read as "film":

```
RenderPass → UnrealBloomPass → FilmicPass (custom, merged) → OutputPass
```

Golden rule (Matt DesLauriers' filmic-WebGL lesson, still true): **merge all cheap screen effects into one shader pass**. Grain, vignette, chromatic aberration, grade, letterbox — each as its own ShaderPass multiplies fullscreen fills and kills mid hardware. Blur-family passes (bloom, bokeh, SSAO) are the genuinely expensive ones; budget them individually.

```js
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass }     from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass }from 'three/addons/postprocessing/UnrealBloomPass.js';
import { ShaderPass }     from 'three/addons/postprocessing/ShaderPass.js';
import { OutputPass }     from 'three/addons/postprocessing/OutputPass.js';

renderer.toneMapping = THREE.ACESFilmicToneMapping;   // non-negotiable baseline
const composer = new EffectComposer(renderer);
composer.setPixelRatio(Math.min(devicePixelRatio, 1.5)); // cap DPR w/ post
composer.addPass(new RenderPass(scene, camera));
const bloom = new UnrealBloomPass(new THREE.Vector2(innerWidth, innerHeight), 0.35, 0.6, 0.8);
composer.addPass(bloom);
const filmic = new ShaderPass(FilmicShader);           // § 2
composer.addPass(filmic);
composer.addPass(new OutputPass());
// loop: filmic.uniforms.uTime.value = t; composer.render();  (NOT renderer.render)
```

Resize: `composer.setSize(innerWidth, innerHeight)` alongside renderer/camera.

## 2. The FilmicPass (full GLSL, one pass)

Complete, copyable (also live in `assets/filmic-post-rig.html`). Every ingredient has an intensity uniform → 0 disables it.

```js
const FilmicShader = {
  uniforms: {
    tDiffuse:   { value: null },
    uTime:      { value: 0 },
    uGrain:     { value: 0.06 },  // 0.03 subtle … 0.10 gritty
    uVignette:  { value: 0.35 },  // 0.2 … 0.5
    uCA:        { value: 1.2 },   // px of edge fringe, 0.5 … 2.5
    uLetterbox: { value: 0.0 },   // 0 … 0.12 (fraction of height per bar)
    uSat:       { value: 0.92 },  // film ≈ slightly desaturated
    uContrast:  { value: 1.06 },
    uLift:      { value: new THREE.Vector3(0.012, 0.010, 0.018) }, // tint blacks
    uGain:      { value: new THREE.Vector3(1.00, 0.99, 0.96) },    // tint whites
    uResolution:{ value: new THREE.Vector2(1, 1) },
  },
  vertexShader: /* glsl */`
    varying vec2 vUv;
    void main(){ vUv = uv; gl_Position = projectionMatrix * modelViewMatrix * vec4(position,1.0); }`,
  fragmentShader: /* glsl */`
    uniform sampler2D tDiffuse;
    uniform float uTime, uGrain, uVignette, uCA, uLetterbox, uSat, uContrast;
    uniform vec3 uLift, uGain;
    uniform vec2 uResolution;
    varying vec2 vUv;

    float hash(vec2 p){ return fract(sin(dot(p, vec2(127.1, 311.7)) + uTime * 43.7) * 43758.5453); }

    void main(){
      vec2 uv = vUv;
      vec2 fromCenter = uv - 0.5;
      float dist = length(fromCenter);

      // chromatic aberration — grows toward edges only
      vec2 caOff = fromCenter * dist * uCA / uResolution;
      vec3 col;
      col.r = texture2D(tDiffuse, uv + caOff).r;
      col.g = texture2D(tDiffuse, uv).g;
      col.b = texture2D(tDiffuse, uv - caOff).b;

      // grade: lift/gain, contrast around mid-gray, saturation
      col = col * (uGain - uLift) + uLift;
      col = (col - 0.5) * uContrast + 0.5;
      float luma = dot(col, vec3(0.2126, 0.7152, 0.0722));
      col = mix(vec3(luma), col, uSat);

      // vignette — smooth, not a hard circle
      col *= 1.0 - uVignette * smoothstep(0.35, 0.85, dist);

      // animated grain — luminance-weighted (film grain lives in mids, not blacks)
      float g = (hash(uv * uResolution.xy * 0.5) - 0.5) * uGrain;
      col += g * (0.35 + 0.65 * luma);

      // letterbox
      float lb = step(uLetterbox, uv.y) * step(uv.y, 1.0 - uLetterbox);
      col *= lb;

      gl_FragColor = vec4(col, 1.0);
    }`
};
// set uResolution on init/resize: filmic.uniforms.uResolution.value.set(w, h)
```

Notes:
- CA divides by resolution so `uCA` is in pixel-ish units — consistent across screens.
- Grain must be **animated** (uTime in the hash) or it reads as a dirty screen; freeze it under `prefers-reduced-motion`.
- The `uLetterbox` uniform lets bars share the grade/grain; drive it per-shot (see cinematography.md § 7). Set 0 and use DOM bars if you want bars above HTML UI.
- A pulse of `uCA` (e.g. spike to 6 for 120ms) sells hard cuts and impacts.

## 3. Grade recipes

Set on the uniforms above. Lift tints shadows, gain tints highlights — complementary tints = the classic film look.

| Recipe | uLift (shadows) | uGain (highlights) | uSat | uContrast | Mood |
|---|---|---|---|---|---|
| Kodak warm | (0.015, 0.010, 0.006) | (1.00, 0.98, 0.93) | 0.95 | 1.05 | nostalgic, human |
| Cold thriller | (0.008, 0.012, 0.022) | (0.97, 0.99, 1.02) | 0.85 | 1.10 | tech, tension |
| Neon night | (0.020, 0.006, 0.028) | (1.00, 0.97, 1.02) | 1.05 | 1.12 | club, gaming, crypto |
| Bleach bypass | (0.010, 0.010, 0.010) | (1.0, 1.0, 1.0) | 0.55 | 1.20 | gritty, documentary |
| Clean premium | (0.006, 0.006, 0.010) | (1.0, 1.0, 0.99) | 0.92 | 1.04 | luxury, Apple-adjacent |

Always sanity-check on the darkest and brightest shot — a grade tuned on one frame often crushes another. For exact client-brand grades, a 3D LUT pass (threejsfundamentals' 3DLUT lesson) reproduces any Photoshop/Resolve grade 1:1, at the cost of a texture lookup — worth it for brand-critical work.

## 4. Bloom

`UnrealBloomPass(resolution, strength, radius, threshold)`:
- **threshold 0.75–0.9**: only genuinely bright things bloom (emissives, speculars). Threshold < 0.5 = everything glows = 2010 flash-site look.
- **strength 0.15–0.5** for film; above 0.7 only for neon/sci-fi subjects.
- Design *for* bloom: give the hero emissive accents (`emissiveIntensity` 2–6) instead of raising strength globally.
- Selective bloom (layers + double render) exists but is rarely worth the complexity on the web — a high threshold + controlled emissives achieves 95% of it.

## 5. Depth of field — real vs. faked

Real (`BokehPass`) needs a depth texture + heavy blur: budget-breaking on mobile. Decision table:

| Situation | Do |
|---|---|
| Mobile or mid-range target | Fake it: FogExp2 + pre-blurred far-background sprites + slight vignette. Reads as DOF, costs ~0 |
| Desktop-only hero shot, static-ish camera | `BokehPass`, aperture small (0.00005–0.0002), focus animated with the shot |
| Detail close-up shot | Narrow FOV (28–35) already compresses; add fake DOF, skip Bokeh |

Animating focus with the camera timeline (rack focus) is a luxury move — only with real BokehPass, only desktop.

## 6. Performance & mobile strategy

- Composer at DPR ≤ 1.5 (bloom renders multiple mip targets — DPR 2 with bloom ≈ 4× the fill of DPR 1.5 without).
- Mobile tier: drop bloom, keep FilmicPass (single fullscreen pass ≈ free), raise fog to hide the missing glow-depth.
- `renderer.info.render.calls` budget stays < 100; post doesn't excuse a heavy scene.
- Half-resolution trick for heavy scenes: render scene to a 0.7× target, let the FilmicPass upscale — grain masks the softness (this is a film trick too).

## 7. WebGPU / RenderPipeline note

Three r183+ ships a node-based `RenderPipeline` (WebGPU-first, WebGL2 fallback) that replaces EffectComposer: passes share depth/normals via MRT, effects compose as TSL nodes, tone mapping is automatic. For npm/Vite production builds in 2026 targeting modern browsers, prefer it (`three/webgpu` + `three/tsl`, `pass(scene, camera)` + bloom/dof nodes). The single-file CDN templates here stay on EffectComposer for maximum compatibility; the concepts (merge cheap effects, budget blurs, grade last) transfer 1:1.
