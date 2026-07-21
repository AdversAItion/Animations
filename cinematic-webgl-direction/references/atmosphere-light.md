# Atmosphere & Light — staging the set

Contents:
1. Lighting for dark scenes (the 3-light film rig)
2. Fog rules
3. Dust particles
4. Fake god rays (the ones that ship)
5. Real volumetrics (when & how)
6. Floors: reflective vs. matte staging
7. Cinematic palettes
8. The mouse-reveal light (Hubtown move)

---

## 1. Lighting for dark scenes (the 3-light film rig)

Cinematic ≈ dark: 50%+ of the frame near-black, light *sculpts* instead of illuminates. The rig:

```js
// FILL — barely there, tinted toward palette. Never white ambient.
scene.add(new THREE.HemisphereLight(0x2a2f45, 0x0a0a12, 0.35));

// KEY — one directional or spot, colored, from 30–60° off-axis, slightly above
const key = new THREE.DirectionalLight(0xffe0b8, 2.2);
key.position.set(4, 6, 3);
scene.add(key);

// RIM — from BEHIND the hero, opposite-ish the key, often the accent color.
// The rim is what separates silhouette from darkness. Non-negotiable.
const rim = new THREE.DirectionalLight(0x6C8CFF, 3.0);
rim.position.set(-3, 2, -6);
scene.add(rim);
```

Rules:
- Key and rim in **different colors** (warm key / cool rim or inverted) = instant production value.
- Intensity ratio ≈ fill 0.2–0.4 : key 1 : rim 1–1.5. If the scene looks "evenly lit", halve the fill first.
- Shadows: on the web, prefer **no real-time shadows** + a fake contact shadow (dark radial-gradient plane under the hero, or a baked blob). One `castShadow` spot max, desktop only.
- Emissive accents on the hero (edges, seams, logo) at `emissiveIntensity` 2–6 — they feed bloom and read as "the object is alive".

## 2. Fog rules

```js
scene.fog = new THREE.FogExp2(0x0b0e18, 0.055);
renderer.setClearColor(0x0b0e18);   // fog color === clear color, always
```

- **FogExp2** (exponential) over linear `Fog` — falloff reads photographic.
- Density 0.03 (airy) … 0.09 (heavy). Tune so the floor's far edge fully dissolves — visible geometry edges break the "endless set" illusion.
- Fog color is **never pure black**: tint toward the palette (deep blue, wine, ink-green). Black fog = objects fade to nothing; tinted fog = atmosphere.
- Fog is the cheapest depth cue that exists — apply before considering DOF.

## 3. Dust particles

150–400 points, additive, drifting up — gives the air presence and catches the "light":

```js
const N = 250, pos = new Float32Array(N * 3), speed = new Float32Array(N);
for (let i = 0; i < N; i++) {
  pos.set([(Math.random()-.5)*24, Math.random()*10, (Math.random()-.5)*24], i*3);
  speed[i] = 0.1 + Math.random() * 0.3;
}
const g = new THREE.BufferGeometry();
g.setAttribute('position', new THREE.BufferAttribute(pos, 3));
const dust = new THREE.Points(g, new THREE.PointsMaterial({
  color: 0x8fa3ff, size: 0.035, transparent: true, opacity: 0.5,
  blending: THREE.AdditiveBlending, depthWrite: false, sizeAttenuation: true,
}));
scene.add(dust);
// per frame:
for (let i = 0; i < N; i++) {
  pos[i*3+1] += speed[i] * dt;
  if (pos[i*3+1] > 10) pos[i*3+1] = 0;
  pos[i*3] += Math.sin(t * 0.3 + i) * 0.0015;   // lateral waft
}
g.attributes.position.needsUpdate = true;
```

`depthWrite: false` on all additive/transparent atmosphere — otherwise sorting artifacts.

## 4. Fake god rays (the ones that ship)

True volumetric raymarching is heavy; the fakes below are what production sites actually use.

**A. Additive cone (the workhorse)** — an open cone from the light source, additive, near-transparent:

```js
const cone = new THREE.Mesh(
  new THREE.ConeGeometry(3.2, 9, 48, 1, true),          // open-ended
  new THREE.MeshBasicMaterial({
    color: 0xbfd0ff, transparent: true, opacity: 0.05,
    blending: THREE.AdditiveBlending, depthWrite: false, side: THREE.DoubleSide,
  })
);
cone.position.copy(lightPos); cone.lookAt(heroPos); cone.rotateX(Math.PI / 2);
scene.add(cone);
```

- Opacity 0.03–0.1. Stack 2–3 cones at slightly different scales/opacities for soft falloff.
- Slow opacity pulse (`0.05 + Math.sin(t*0.4)*0.015`) = the air "breathes".
- Vertex-alpha refinement: a small ShaderMaterial fading alpha along the cone's length and toward its rim removes the visible cone edges (template `hero-monolith.html` includes it).

**B. Screen-space radial blur (Kato/Despoulain-style)** — render emissive source + occluders black to a small offscreen target, radial-blur from the light's screen position (uniforms: exposure, decay ~0.95, density, weight, ~40–60 samples), additively composite. Genuine occlusion shafts (objects cut the beams), still cheap because the target can be ¼ res. Use when objects must visibly slice the light.

**C. `postprocessing` lib GodRaysEffect** — if the project already uses vanruesc/postprocessing (npm), its GodRays effect is B pre-built.

## 5. Real volumetrics (when & how)

Raymarched volumetric light (Maxime Heckel's technique: post-pass raymarch through the light frustum, sample the shadow map for occlusion, FBM noise for fog texture, depth-based early stop, blue-noise dithering to lower step counts) is spectacular and expensive. Use only when: single hero moment, desktop tier, and the beam IS the design (à la ava-digital). Ship a cone fallback for mobile. Three's `webgpu_volume_lighting` example is the modern reference on the WebGPU path.

## 6. Floors: reflective vs. matte staging

The dark reflective floor under a glowing hero (Hubtown's signature staging):

- **Real reflection**: `Reflector` from three/addons — mirror plane, then kill its clarity: dark tinted color (`color: 0x080810`), and cover with a large soft radial-gradient plane (transparent PNG or canvas texture) so only a *hint* of reflection survives near the hero. Full-sharp mirrors read as CGI.
- **Cheap variant (mobile)**: no Reflector — a flipped clone of the hero, scaled Y −1, opacity 0.08–0.15, plus the gradient plane. From typical camera angles it's indistinguishable.
- **Matte variant**: `MeshStandardMaterial` floor, roughness 0.9, plus the fake contact-shadow blob. For warmer/editorial moods.
- The floor plane should be huge (200×200) and dissolve into fog before its edges — see § 2.

## 7. Cinematic palettes

1–2 hues + tinted neutrals, high value contrast (same law as lusion-grade-webgl, pushed darker):

| Mood | BG/fog | Key | Rim/accent |
|---|---|---|---|
| Tech monolith | #0b0e18 | #ffe0b8 warm | #6c8cff blue |
| Luxury noir | #0d0a0a | #fff2e0 | #d4af6a gold |
| Bio/organic | #071010 | #e8ffe0 | #38e0a0 |
| Cyber | #0e0716 | #e0d0ff | #ff3ea5 |

Test every palette **through the grade** (filmic-post.md § 3) — lift/gain shift these noticeably.

## 8. The mouse-reveal light (Hubtown move)

A light that follows the smoothed cursor and *uncovers* detail in geometry — turns a static hero into "it responds to me":

```js
const reveal = new THREE.PointLight(0x88aaff, 0, 8, 2);   // intensity 0 at rest
scene.add(reveal);
// per frame (mouseWorld = cursor unprojected to hero's z-plane, lerped 0.06–0.1):
reveal.position.set(mouseWorld.x, mouseWorld.y, heroPos.z + 1.5);
reveal.intensity += ((mouseActive ? 14 : 0) - reveal.intensity) * 0.08;
```

- The light must **fade in/out** (never pop) and its position must be lerp-smoothed — raw mouse = robotic (same law as all input in these skills).
- Works best on geometry with normal/roughness variation (bevels, panel lines, displacement) — on a smooth primitive there's nothing to reveal, so add surface detail first.
- Touch devices: drive the same light from scroll or a slow autonomous orbit instead.
