---
name: gastro-menu-boards
description: >-
  Design digital menu boards and printed menus for restaurants, kebab/burger
  shops, cafés, and food brands in the bold-editorial style of modern German
  fast-casual brands: ultra-condensed uppercase display type, one background
  color per category panel, red signature-star price markers, two-line
  attitude taglines, and hyperreal AI-generated character photography
  (unexpected, characterful people holding the product on a seamless colored
  studio backdrop). Use whenever the user wants a Speisekarte, menu board,
  digital signage screen, price board, or menu redesign — especially with
  words like "clean", "minimalistisch", "modern", "mit Charakteren", or for
  kebab shops, burger restaurants, halal food, cafés. Covers the 16:9 signage
  grid, category color coding, German price typography, copy voice, AI
  character prompt recipes for consistent brand personas, and a config-driven
  HTML template rendering pixel-perfect 1920×1080 boards exportable as PNG.
---

# Gastro Menu Boards — bold editorial signage

The style this skill encodes (reverse-engineered from BULLIT-class boards and the broader German fast-casual wave): menu boards that work like posters. One glance = category, prices, and brand attitude. The three pillars:

1. **Typography IS the design.** One ultra-condensed heavy uppercase display face at poster scale. No decoration, no icons, no food-court clip art.
2. **Color codes the category.** Each screen owns one background color (meat = dark navy/black + red title, veggie = deep teal + white title, drinks = black + red). The color does the wayfinding.
3. **Characters carry the brand.** Not food porn on every screen — *people*. Hyperreal, editorial, unexpected (stylish grandmothers with the dürüm, an old man stirring çay). Shot/generated on a seamless studio background in the panel color. This is what makes the brand feel human and meme-able.

## Workflow

### Step 1 — Intake (ask or infer)

Collect: brand name + logo, categories + items + prices (which items are signatures?), brand claim (the "Für alle" line), tagline per category, language(s), palette (or derive one), character concept, screen setup (how many boards, size, orientation).

### Step 2 — Read the design system

`references/design-system.md` — the full spec: 1920×1080 grid, safe areas, type scale (title ≈ 170–220px condensed), price-table rules (German comma format, right-aligned figures, star = signature), tagline block anatomy (red rule + two lines, second line in accent), logo & claim placement, category color tables, print adaptation (A1/A2). Follow it exactly; the system's discipline is the look.

### Step 3 — Generate the characters

`references/character-prompts.md` — prompt recipes for hyperreal editorial personas (Midjourney/Flux/Grok/Imagen): casting logic (contrast between person and product = charm), lighting/lens spec, seamless background matched to the panel color, product-in-hand direction, and the consistency toolkit (character reference images, fixed seeds, persona sheets) so the same "cast" appears across all boards and social content. Includes the legal/ethical guardrails (no real/celebrity likenesses, disclose AI where required).

### Step 4 — Build the boards

Adapt `assets/menu-board.html`:
- Config-driven: edit the `BOARDS` array (title, theme, items, prices, stars, tagline, footnote, character image) — the template renders each as a pixel-perfect 1920×1080 stage, auto-scaled to the browser window.
- Keys ←/→ switch boards, `E` toggles export mode (hides UI chrome). Screenshot at device size 1920×1080 → production-ready PNG for any signage player. (Or print the DOM via headless Chrome for print PDFs.)
- Themes ship for meat/veggie/drinks/dessert; add more by copying a `--theme-*` block.
- Character images: drop in the generated PNG/JPG full-bleed right, or transparent-background PNG floating on the panel color. The template's image slot handles both.

### Step 5 — Copy voice

`references/copy-voice.md` — the writing system: category names (bilingual German/English mix is the genre convention), two-line taglines ("SLOW GRILLED. / FULL FLAVOUR."), the brand claim, footnote conventions (`*extra Fleisch 3,-`), and what NOT to write (no paragraphs, no adjúnica soup — max 4 words per line).

### Step 6 — QA gate

- Legibility test: every price readable at 4–6 m (≥ 34px at 1080p for item lines, ≥ 44px for prices).
- German price format: `8,90` — comma, no € on item lines (€ once per board max, or omitted entirely as the genre does).
- Allergen/Zusatzstoffe footnote where legally required (German gastronomy: Zusatzstoff-Kennzeichnung) — small, bottom edge, never omitted for print menus.
- Contrast: title/panel ≥ 4.5:1; the accent red must survive on every panel color.
- One signature star per 3–4 items max — stars everywhere = stars nowhere.

## Bundled resources

- `references/design-system.md` — grid, type scale, color system, price rules, print specs
- `references/character-prompts.md` — AI persona casting + prompt recipes + consistency + legal
- `references/copy-voice.md` — naming, taglines, claims, footnotes
- `assets/menu-board.html` — config-driven 1920×1080 board renderer with 4 themes + export mode

The bundled palette/typeface choices are genre defaults, not deliverables — rebuild them from the client's brand (logo color, existing signage, interior). The *system* (condensed type, color coding, stars, characters, taglines) is the transferable craft.
