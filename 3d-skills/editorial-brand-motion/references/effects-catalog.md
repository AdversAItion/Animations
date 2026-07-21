# Effects catalog — mechanics, tuning, porting

Every effect here is dependency-free DOM/SVG/CSS/JS. Each section: how it works, which knobs matter, and how to lift it into an existing site.

---

## 1. Turbine marquee work list (Kurppa Hosk work rows)

**What it is:** A list of project rows. At rest: project name + meta. On hover, an inverted band slides up containing an endless marquee of `✳ Name ✳ ✳ Name …` where every asterisk spins continuously — the spinning 4–8-blade glyph reads like a wind-turbine rotor. Rotors speed up on hover.

**Mechanics:**
- Band reveal: absolutely-positioned layer, `transform: translateY(101%) → 0` with `cubic-bezier(.65,0,.35,1)`. Transform-only = GPU-cheap.
- Marquee: content duplicated until `scrollWidth ≥ 2× viewport`, then translated at **constant px/s** in rAF (never CSS `animation-duration` per row — rows with longer names would move slower). Wrap seamlessly at half-width.
- Rotor: inline SVG of rotated rounded rects, `animation: spin linear infinite`. Hover shortens the duration → rotors accelerate.
- Runs only while hovered/focused (pointer + focus events start/stop the rAF) — free CPU when idle.

**Knobs:** `--spin-speed` (2.4s elegant / 1s playful), `SPEED` px/s (70–120), band easing, glyph SVG (swap for the client's mark — the *spin* is the effect, the glyph is branding).

**Port:** copy one `.row` block + the `.band/.track/.turbine` CSS + the marquee engine script. React: run the fill/rAF logic in `useEffect`, cancel on unmount.

---

## 2. Monogram liquid-fill footer (Kurppa Hosk "KH")

**What it is:** An oversized outlined monogram at the page bottom. As it scrolls into view it fills from below with a waving liquid surface; it tilts with scroll velocity (spring-damped) and gently bobs when idle.

**Mechanics — three layered systems on one SVG:**
1. **Liquid fill:** two `<text>` copies — outline (stroke, always visible) and solid fill clipped by a `<clipPath>` whose path is regenerated每 frame: a horizontal sine wave at `surfaceY = height − easedProgress × height`. Progress = how far the footer has entered the viewport, eased with easeOutCubic (linear fill feels mechanical).
2. **Velocity tilt:** accumulate `scrollY` delta into `scrollVel`; spring the rotation toward `clamp(vel × 0.25, ±10°)` with stiffness 0.08 / damping 0.90; decay `scrollVel ×= 0.85` per frame so it settles. This is the "it reacts to me" moment.
3. **Idle bob:** `translateY(sin(t × 0.7π) × 8px)` — never dead-still.

**Knobs:** `waveAmp/waveLen/waveSpeed` (liquid character), `rotMax/rotStiff/rotDamp` (tilt feel), `fillEase`, letters + `font-size` in the SVG (2 letters at 400; 3 letters ≈ 280).

**Variants:** fill with a gradient or image via `fill="url(#…)"`; trigger fill on hover instead of scroll; use the brand accent as fill and ink as outline (highest contrast).

**Port:** copy the `<footer>` SVG block + the script. The only page coupling is `fillProgress()` reading the footer's rect — retarget the selector.

---

## 3. Editorial scroll system (Studio Kiln)

Six patterns, independently liftable from `editorial-scroll-template.html`:

**a. Statement hero** — no imagery, one huge sentence bottom-aligned in the viewport, one accent word. `clamp(34px,5.6vw,86px)`, `letter-spacing:-.03em`, `text-wrap:balance` on long statements.

**b. Live clock + LIVE dot** — top bar shows local time with a blinking green dot ("the studio is alive"). Kiln pairs it with a webcam; a clock alone carries the idea. `mix-blend-mode: difference` on the fixed bar keeps it legible over any section.

**c. Hover-play project tiles** — grid of media cards; motion only on hover. Template stands in with a paused conic-gradient animation (`animation-play-state: running` on hover). Production: `<video muted loop playsinline preload="none">`, `video.play()` on `pointerenter`, `pause()` on leave — `preload="none"` keeps the grid light; Kiln streams Vimeo progressive MP4s exactly this way.

**d. Newsfeed ticker rows** — dense bordered rows, 3-column grid (title / category / date). Hover: `padding-left` nudge + title→accent. Cheap, scales to 50 rows, feels like a living feed.

**e. Overlay panels** — Contact/About slide over the page (`translateY(102%) → 0`, `cubic-bezier(.7,0,.25,1)`), page keeps its scroll position. Esc closes. Kiln's whole nav works like this — content as layered cards rather than page loads.

**f. Staggered reveals + footer marquee** — IntersectionObserver adds `.in`; `transitionDelay = (i % 4) × 80ms` staggers siblings. Footer marquee reuses the constant-px/s engine from effect 1 with giant type.

**Design rules that make it "Kiln":** cream paper background, near-black ink, ONE accent; hairline borders (`rgba(0,0,0,.14)`) as the grid's skeleton; uppercase micro-labels with `.28em` tracking everywhere; motion is quiet by default and lively on interaction.

---

## Shared engineering rules

- **Marquees:** constant px/s via rAF; duplicate content once; wrap at half `scrollWidth`; `aria-hidden` on duplicates; original label available as accessible text.
- **Scroll effects:** listeners only accumulate values (`{ passive:true }`); all work happens in one rAF loop.
- **`prefers-reduced-motion`:** stop marquees/spins/bobs, show final states (fill = 100%). Already wired in all three templates — keep it.
- **Transforms only** for anything animated per-frame (no top/left/width). `will-change: transform` on the moving element only.
- **Webflow/WordPress:** each effect = one HTML block + one `<style>` + one `<script>` → paste into an Embed/HTML block.
- **React/Next:** effect scripts → `useEffect(() => { …init…; return cleanup }, [])`; refs instead of `getElementById`.
