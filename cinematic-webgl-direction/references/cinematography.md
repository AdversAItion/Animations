# Cinematography — directing the camera with scroll

Contents:
1. Shot language & the screenplay table
2. The camera timeline (evaluation math)
3. Easing as film grammar
4. FOV grammar
5. Cuts vs. moves
6. Scroll smoothing & pinning
7. Letterbox & title beats
8. Reduced motion

---

## 1. Shot language & the screenplay table

Before code, write the screenplay. One row per shot:

| # | Shot | Camera | Text beat | Weight |
|---|---|---|---|---|
| 1 | Establishing wide — hero small in frame, lots of negative space | (0, 2, 14) → (0, 1.6, 11), fov 60 | Brand line | 1.0 |
| 2 | Push-in (dolly) toward hero | (0, 1.6, 11) → (0, 1, 5), fov 50 | Claim #1 | 1.2 |
| 3 | Orbit quarter-turn, low angle | orbit θ 0→90°, r 4, y 0.6, fov 40 | Claim #2 | 1.5 |
| 4 | Detail close-up, compressed | (1.2, 0.8, 2.2), fov 28 | Feature | 1.0 |
| 5 | Pull-back reveal + hold | → (0, 3, 16), fov 55 | CTA | 2.0 |

Rules distilled from award-tier scroll films:
- **Alternate scale**: wide → close → medium → close → wide. Two similar shots back-to-back reads as a mistake.
- **Never repeat a move type consecutively** (dolly → orbit → dolly, not dolly → dolly).
- **Low angles = power/monumentality** (Hubtown's monolith), **high angles = overview/map**.
- **The money shot gets 1.5–2× weight** and the calmest move.
- **End state matters**: pull-back reveal for products ("here it is, whole"), slow push to close-up for emotional/brand endings.
- 4–7 shots for a landing page. More than 8 and users lose the thread.

## 2. The camera timeline (evaluation math)

The pattern (implemented in `assets/scroll-film.html`): shots are keyframes; scroll progress selects a shot and a local `t` inside it; per-shot ease shapes `t`; positions/looks/fov lerp between keyframes.

```js
const SHOTS = [
  // pos = camera position, look = lookAt target, fov, w = duration weight, ease
  { pos:[0,2,14],  look:[0,1,0], fov:60, w:1.0, ease:easeInOut2 },
  { pos:[0,1.6,11],look:[0,1,0], fov:55, w:1.2, ease:easeInOut3 },
  { pos:[4,0.6,4], look:[0,1,0], fov:40, w:1.5, ease:easeInOut2 },
  { pos:[1.2,0.8,2.2], look:[0.4,0.9,0], fov:28, w:1.0, ease:easeOut3 },
  { pos:[0,3,16],  look:[0,1.2,0], fov:55, w:2.0, ease:easeInOut3 },
];
// Segments are the transitions BETWEEN consecutive shots (N shots → N-1 segments).
const totalW = SHOTS.slice(1).reduce((s, sh) => s + sh.w, 0);

function evalCamera(p /* smoothed 0–1 */) {
  let acc = 0;
  for (let i = 1; i < SHOTS.length; i++) {
    const segW = SHOTS[i].w / totalW;
    if (p <= acc + segW || i === SHOTS.length - 1) {
      const tRaw = THREE.MathUtils.clamp((p - acc) / segW, 0, 1);
      const t = SHOTS[i].ease(tRaw);
      const a = SHOTS[i - 1], b = SHOTS[i];
      return {
        pos:  a.pos.map((v, k) => v + (b.pos[k]  - v) * t),
        look: a.look.map((v, k) => v + (b.look[k] - v) * t),
        fov:  a.fov + (b.fov - a.fov) * t,
      };
    }
    acc += segW;
  }
}
```

Apply per frame with a **breathing idle** so held shots never freeze:

```js
const c = evalCamera(smoothedProgress);
camera.position.set(
  c.pos[0] + Math.sin(time * 0.35) * 0.06,
  c.pos[1] + Math.sin(time * 0.27 + 2) * 0.05,
  c.pos[2]
);
camera.fov = c.fov; camera.updateProjectionMatrix();
lookTarget.set(c.look[0] + Math.sin(time*0.2)*0.03, c.look[1], c.look[2]);
camera.lookAt(lookTarget);
```

**Orbit shots**: store `{ theta, radius, y }` instead of xyz and convert — lerping xyz through an orbit cuts the corner through the object. Or approximate with 2–3 intermediate keyframes.

**Alternative rigs** (when the hand-rolled timeline isn't enough):
- **GSAP ScrollTrigger** timeline with `scrub: 1` tweening a camera proxy object — the industry standard; Codrops' "Cinematic 3D Scroll" tutorial is the canonical wiring. Use when you want stagger/label tooling.
- **Theatre.js** + (r3f) — a real motion-design GUI for keyframing camera fly-throughs, exported as JSON state and scrubbed by scroll. Use for complex fly-throughs through modeled environments (the "bamboo house tour" pattern).
- **Blender-authored camera**: keyframe one camera action in Blender (one keyframe per shot, evenly spaced), export glTF, scrub `AnimationMixer.setTime(progress * clipDuration)`. Best when the scene is modeled in Blender anyway.

## 3. Easing as film grammar

```js
const easeInOut2 = t => t < .5 ? 2*t*t : 1 - (-2*t+2)**2 / 2;          // standard dolly
const easeInOut3 = t => t < .5 ? 4*t**3 : 1 - (-2*t+2)**3 / 2;         // heavier, statelier
const easeOut3   = t => 1 - (1-t)**3;                                   // settle into a hold
const easeIn3    = t => t**3;                                           // accelerate away (departure)
```

- Long, stately moves: `easeInOut3`. Snappy cut-like transitions: `easeInOut2` over a short segment.
- **Linear is banned for camera position** (reads as CCTV) — with one exception: continuous rotation of the *object* can be linear while the camera eases.
- Per Codrops' cinematic-scroll practice: tiny variations in acceleration dramatically change perceived rhythm — tune eases per shot, don't reuse one globally.

## 4. FOV grammar

| FOV | Reads as | Use for |
|---|---|---|
| 60–70 | Wide/environmental, slight drama in perspective | Establishing shots, reveals |
| 45–55 | Neutral | Transit shots |
| 28–40 | Telephoto compression, "product photography" | Detail/beauty shots |
| animate 60→30 during a push-in | Vertigo/zoom-dolly feel | One (1) dramatic moment max |

Animating FOV while dollying is powerful and nauseating in equal measure — keep the range small (≤ 15°) unless the vertigo effect is the point.

## 5. Cuts vs. moves

Scroll films are mostly continuous moves, but hard cuts are legal and cheap:
- A cut = a segment with weight ~0.05 and `easeInOut2` — visually near-instant, but still scrubbable backwards (never actually teleport; broken back-scrub is the #1 tell of a cheap build).
- Cover cuts with a 100–150ms white/black flash overlay or a 1-frame chromatic-aberration spike (uniform pulse on the FilmicPass).
- Grammar: move–move–cut–move beats move×5. A cut resets attention.

## 6. Scroll smoothing & pinning

```js
let raw = 0, smooth = 0;
addEventListener('scroll', () => {
  const max = document.body.scrollHeight - innerHeight;
  raw = max > 0 ? scrollY / max : 0;
}, { passive: true });
// in rAF:
smooth += (raw - smooth) * 0.07;   // 0.05 syrupy … 0.12 responsive
```

- Never read `scrollY` synchronously in the render loop's hot path from the event — store it, lerp in rAF (the smoothing *is* the cinematic weight; Lenis/ScrollSmoother do the same thing with more features).
- Canvas is `position: fixed; inset: 0` behind the content; the page body provides scroll length: **~120–180vh per shot segment** (total = segments × that). Too short = rushed; too long = tedium.
- Keep native scroll. Hijacked scroll (wheel-event capture) fails accessibility and mobile.

## 7. Letterbox & title beats

Letterbox: two fixed bars, height animated from the same smoothed progress — full height (≈ 9–12vh each) during camera-move segments, 0 during reading/hold segments. Encode per-shot: `letterbox: 1 | 0` in the shot table and lerp. (In-shader variant in `references/filmic-post.md` — use that when bars should get grain/grade too.)

Title beats: each shot may own one `<div class="beat">`. Visibility from local shot time:

```js
// t = local eased time inside the shot
const alpha = smoothstep(0.05, 0.3, t) * (1 - smoothstep(0.8, 0.98, t));
beat.style.opacity = alpha;
beat.style.transform = `translateY(${(1 - alpha) * 24}px)`;
```

Beats are HTML (selectable, SEO-visible), never canvas text. One thought per beat, ≤ 8 words, huge type.

## 8. Reduced motion

`matchMedia('(prefers-reduced-motion: reduce)')`:
- Replace scrub with discrete states: snap camera to each shot's end pose per section (IntersectionObserver), no tweening.
- Freeze grain (static uniform), stop idle breathing, kill letterbox animation.
- Text beats become always-visible section copy.
All three templates implement this — keep it when adapting.
