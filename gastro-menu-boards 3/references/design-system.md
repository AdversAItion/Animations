# Design System — bold editorial menu boards

Contents:
1. Canvas & grid (16:9 signage)
2. Typography
3. Color system & category coding
4. The price table
5. Tagline block, claim, logo
6. Character/photo slot
7. Multi-board choreography
8. Print adaptation
9. Legal footnotes (DE)

---

## 1. Canvas & grid (16:9 signage)

Base canvas **1920×1080** (design at 1× — signage players scale). Safe area: 60px inset on all sides (TV overscan + bezel tolerance). The grid:

```
|<-- 60 -->|                                          |<-- 60 -->|
|  logo (top-left, ~90px height zone)                            |
|                                                                |
|  TITLE — full width of text zone, top ~180–300px               |
|                                                                |
|  [ price columns: 1 or 2 ]           [ character / food img ]  |
|  left ~55–60% width                   right ~40–45% width      |
|                                                                |
|  tagline block (bottom-left)        claim (bottom-right)       |
```

- Text zone left, image zone right is the default. Mirror per board for rhythm across a row of screens (see § 7).
- Vertical rhythm: title baseline ≈ 300px from top; price table starts ≈ 380–420px; tagline block bottom-anchored at 1080−60−(block height).

## 2. Typography

- **Display**: one ultra-condensed, very heavy, uppercase grotesque. Genre references: Druk Wide/Condensed, Tungsten, Trade Gothic Condensed Bold, Anton, Archivo Black narrow-tracked. Free stand-ins that ship in the template: **Anton** (titles) + **Archivo Condensed/Oswald** (items). Replace with the client's licensed face for production.
- Scale (at 1920×1080):
  - Category title: **170–220px**, uppercase, tracking −1% to −3%, line-height 0.9. May break to two lines; never shrink below 150px — shorten the word instead.
  - Item name: **36–44px**, uppercase, semibold/bold.
  - Price: same size as item or +2px, **tabular figures**, right-aligned.
  - Sub-note under item (e.g. "Fresh & Homemade"): 26–30px, 60–70% opacity, or set inline after an en-dash.
  - Tagline lines: 40–52px. Claim: 30–36px. Footnotes: 24–28px.
- Everything uppercase except footnotes. No italics. Bold or nothing.

## 3. Color system & category coding

One background per category; title in white **or** the accent red; accent red is constant across the whole system (stars, rules, second tagline line).

| Category | Background | Title | Notes |
|---|---|---|---|
| Meat / signature | deep navy-black `#101423` → subtle radial to `#1a2138` | accent red | food hero image allowed here |
| Veggie / fresh | deep teal `#0e5c4f` (range `#0a4f44`–`#127a63`) | white/off-white | characters pop hard on teal |
| Drinks | true black `#0a0a0c` | accent red | most minimal board of the set |
| Dessert / extras | deep aubergine `#3a1030` or burnt orange `#8a3512` | white | pick ONE, don't add more hues per board |

- Accent red: `#ff2a1f`–`#e8231a` family. Test it on every panel color.
- Backgrounds are near-flat: a *very* subtle radial or vertical gradient (±6% lightness) adds screen depth without reading as a gradient.
- Character studio backdrop = the panel color (or 1 step lighter) → person floats in the brand world, not pasted on.

## 4. The price table

The rules that make it look engineered:

- Layout: item name left, dotted/blank gap, price right-aligned on a shared column. **No leader dots** in this genre — clean gap.
- German format: `8,90` `12,90` `18,90` — comma decimal, no trailing €. If € must appear, once in the table header or omit entirely.
- **Signature star** (★, accent red) directly before or after the price of hero items. Max 1 star per 3–4 items.
- Two-column tables (like Chicken | Beef): equal column widths, 60–80px gutter, each column its own right-aligned price stack.
- Variant pricing (`Kebab / Dürüm / Bowl`) reads best as three separate rows, not slashes.
- Footnote line (`*extra Fleisch 3,- / nur Fleisch 2,-`) directly under the table, 24–28px, 70% opacity.
- Sauce/options line: label + comma list, all caps: `SAUCE: BULLIT, KNOBI, KRÄUTER, SCHARF`.

## 5. Tagline block, claim, logo

- **Tagline block** (bottom-left): a 60–90px accent-red rule (3–4px thick) above two short uppercase lines. Line 1 white, line 2 accent red. Pattern: `[PROCESS/QUALITY]. / [PAYOFF].` → "SLOW GRILLED. / FULL FLAVOUR." — see copy-voice.md.
- **Brand claim** (bottom-right, 30–36px): the constant across all boards ("BULLITPROOF. FÜR ALLE." pattern → `[BRANDWORD]. [INCLUSIVE PAYOFF].`). Never moves, never restyles.
- **Logo**: small (70–100px), top-left, monochrome white or the roundel version. The type is the brand on these boards; the logo is a signature, not a header.

## 6. Character/photo slot

Right zone, two modes:

- **Character mode** (the brand-defining one): AI-generated persona on seamless panel-colored backdrop, cropped mid-thigh or waist-up, holding/using the product, looking at camera. Bleeds to the right and bottom edge. Prompts: `references/character-prompts.md`.
- **Food-hero mode**: one product shot (the kebab spit, the burger stack), hard-cut or softly knocked out, right-anchored. Use on max 1 board per set — people > product is the genre's trick.
- Never both on one board. Never stock photos. Never more than 2 people per board.

## 7. Multi-board choreography

Boards hang side by side — design the row, not just the tile:

- Alternate title colors (red / white / red) and image sides (right / right / left...) for rhythm.
- The claim (bottom-right) aligns across all boards at identical position/size — the row's throughline.
- Category order = order of the counter journey: Meat → Veggie/Snacks → Drinks → Desserts.
- Shared baseline: title baseline and table start at identical Y on every board.

## 8. Print adaptation

Same system, new canvas:
- A1 portrait (594×841mm, 300dpi ≈ 7016×9933px) or A2. Title 130–170pt, items 16–20pt, prices tabular.
- Portrait grid: title top → full-width character image middle **or** right-column strip → table below.
- CMYK: the accent red ≈ `0/95/90/0`; deep navy ≈ `95/80/40/50`; teal ≈ `90/30/60/30` — proof before print run.
- Paper menus need the full Zusatzstoffe legend (§ 9); screens can carry the short pointer.

## 9. Legal footnotes (DE)

German gastronomy requirements (verify current rules per Bundesland/EU before final delivery):
- **Zusatzstoffe** (additives) marked with superscript numbers + legend (Konservierungsstoffe, Farbstoffe, Süßungsmittel, Phosphat, koffeinhaltig, chininhaltig, ...).
- **Allergene** (14 EU-Allergene) marked with letters + legend, or "Fragen Sie unser Personal" pointer where verbal info is permitted for loose goods.
- Prices are **Endpreise** (incl. MwSt).
- Place the legend at the print menu's foot at ≥ 8pt; on screens a pointer line at bottom edge, 24px, 60% opacity: `Zusatzstoffe & Allergene: siehe Aushang / fragt unser Team.`
