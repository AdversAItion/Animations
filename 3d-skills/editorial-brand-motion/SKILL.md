---
name: editorial-brand-motion
description: >-
  Build editorial, brand-agency-grade website motion in pure DOM/SVG/CSS/JS —
  no WebGL needed. Encodes the signature effects of Kurppa Hosk (spinning
  asterisk "wind turbine" marquee rows, scroll-driven monogram that liquid-fills
  and rotates) and Studio Kiln (editorial scroll system: video-tile project
  grids, newsfeed ticker rows, overlay panels, live clock, big statement
  typography, staggered scroll reveals). Use this skill whenever the user wants
  an agency/portfolio/brand site with premium typographic motion, hover
  marquees, a logo/monogram animation, a footer logo effect, "editorial" or
  "Swiss" style scroll design, project list hover effects, or references sites
  like kurppahosk.com, studio-kiln.com, or similar brand-agency sites — even if
  they never name a specific effect. For 3D/WebGL experiences use
  lusion-grade-webgl instead; this skill is for typography-first, DOM-driven
  motion.
---

# Editorial Brand Motion

Signature effects of top brand agencies, rebuilt as portable, dependency-free templates. Everything here is DOM + SVG + CSS + vanilla JS — it drops into any stack (plain HTML, Next.js, Webflow embeds, WordPress) and weighs almost nothing.

**The design language these effects belong to:** typography does the heavy lifting (one strong grotesque, huge sizes, tight tracking), color is restrained (paper/cream or near-black + one accent), motion is editorial — things slide, reveal, and tick like a living magazine, not a video game. Whitespace is a feature. If an effect fights the typography, cut the effect.

## The three templates

| Effect | Source inspiration | Template |
|---|---|---|
| Spinning-asterisk "wind turbine" marquee work list | Kurppa Hosk work rows | `assets/turbine-marquee-worklist.html` |
| Scroll-driven monogram: liquid-fills, rotates with scroll velocity, bobs | Kurppa Hosk footer "KH" | `assets/monogram-fill-footer.html` |
| Full editorial scroll page: statement hero, hover project grid, news ticker rows, overlay panel, live clock, staggered reveals | Studio Kiln | `assets/editorial-scroll-template.html` |

All are complete single files — open by double-click, then restyle. `references/effects-catalog.md` documents every effect's mechanics, tuning knobs, and how to port each one individually into an existing site.

## Workflow

### 1. Pick and open
Choose the template(s) matching the request. For a full site, start from `editorial-scroll-template.html` and graft the Kurppa effects in (the catalog shows the exact blocks to copy).

### 2. Rebrand ruthlessly
These are recreations of famous agencies' signatures — shipping them unmodified is a design plagiarism problem. Always change: the glyph (asterisk → client's mark, ✦, ●, custom SVG), the monogram letters (KH → client's initials), typeface, palette, and copy. The *mechanics* (marquee, fill, reveal) are common patterns; the *styling* must become the client's.

### 3. Tune the motion
Every template exposes its constants at the top of the script. The feel lives in:
- Marquee speed (px/s, not duration — consistent across row widths)
- Spin rate of the glyphs (slow = elegant, fast = playful)
- Fill easing tied to scroll progress (linear feels mechanical; use eased progress)
- Scroll-velocity → rotation coupling on the monogram (the "it reacts to me" moment)
- Reveal stagger (60–100ms between items; more feels sluggish)

### 4. Integrate
Each effect is self-contained (one wrapper element + one script block). In React/Next: wrap in `useEffect` with cleanup; in Webflow: paste into an Embed element. Details per effect in the catalog.

### 5. Respect the rules
- `prefers-reduced-motion`: all templates already stop marquees/spins and show static states — keep that intact.
- Marquee text must also exist as accessible text (`aria-label` on the row).
- The monogram fill uses `requestAnimationFrame` reading `scrollY` — never attach heavy work to the scroll event itself.
- Ticker/marquee duplication: content is duplicated once for the seamless loop; mark duplicates `aria-hidden="true"`.

## Combining with other skills
- 3D hero on top + these effects below → use `lusion-grade-webgl` for the hero, this skill for the page body.
- AI-video hero → `cinematic-3d-websites`.
- The typography system (clamp sizing, display face rules) is shared across all three skills.
