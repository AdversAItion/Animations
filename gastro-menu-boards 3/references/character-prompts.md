# AI Character Prompts — hyperreal brand personas

Contents:
1. Casting logic (why grandmas sell kebab)
2. The master prompt recipe
3. Per-category prompt examples
4. Consistency toolkit (same cast everywhere)
5. Technical output specs
6. Legal & ethical guardrails

---

## 1. Casting logic (why grandmas sell kebab)

The genre's trick is **contrast casting**: the person you least expect with the product, styled like a fashion editorial. Stylish 80-year-old women in leopard print holding dürüms; a dignified grandfather in a sports beanie stirring çay. Why it works:

- Contrast = attention (old + streetwear, elegant + fast food).
- Dignity, not mockery: the personas are styled *up* (fashion glasses, jewelry, great garments) and lit like a Vogue cover. They're in on the joke.
- Cultural authenticity: for a kebab brand, personas that read as Turkish/Kurdish/Middle-Eastern elders holding çay signal "we're from this culture" — warm, not costume. Cast respectfully, style contemporarily.
- "Für alle" casting: across the board set, vary age/gender/culture — the cast IS the inclusivity claim.

Define 3–5 personas as a **cast sheet** before generating (name, age, look, signature accessory, which board they own). One persona per board; they recur on social, packaging, posters.

## 2. The master prompt recipe

Structure every generation prompt in this order (works across Midjourney, Flux, Imagen, Grok):

```
[SHOT] editorial studio portrait, waist-up / three-quarter,
[SUBJECT] <persona: age, gender, cultural cues, face character — wrinkles,
  expression "deadpan confident" / "sly smile">,
[WARDROBE] <fashion-forward styling: leopard coat, silk headscarf, oversized
  black sunglasses, chunky gold jewelry / navy quilted jacket + knit beanie>,
[ACTION+PRODUCT] holding a wrapped döner dürüm in both hands toward camera /
  stirring a glass of Turkish çay on a saucer,
[BACKDROP] seamless studio background, solid <PANEL COLOR hex/name>, no props,
[LIGHT] soft key light slightly above, gentle fill, subtle rim, even background,
[LENS/LOOK] shot on medium format, 80mm, f/5.6, crisp focus on face and product,
  fashion editorial color grade, hyperrealistic skin texture,
[NEGATIVE/AVOID] no text, no logos, no watermark, no distorted hands,
  no caricature, no exaggerated features
```

Rules:
- **The product must be held correctly** — hands are the #1 failure point. Ask for "both hands clearly visible, natural grip"; regenerate until hands are clean; or generate product-less and composite a photographed product.
- **Backdrop = the board's panel color** (give the hex). This single detail makes the composite look native.
- Expression direction matters: "deadpan", "unimpressed", "sly", "proud" — never "laughing/cheesy".
- Keep ONE grade across all personas: same light, same lens language, same saturation.

## 3. Per-category prompt examples

**Veggie board (teal `#0e5c4f`)** — the two grandmothers:
> Editorial studio portrait, waist-up, two elderly women in their 80s standing side by side, deadpan confident expressions; left: silver curly hair, oversized amber-tinted round glasses, leopard-print coat, red silk scarf; right: patterned silk headscarf, black cat-eye sunglasses, ornate blue floral blouse; each holding a wrapped veggie dürüm in paper toward camera with both hands; seamless solid deep-teal studio background (#0e5c4f); soft key light from above, subtle rim light; medium format look, 80mm, hyperrealistic skin texture, fashion editorial grade; no text, no logos, clean natural hands.

**Drinks board (black `#0a0a0c`)** — the çay grandfather:
> Editorial studio portrait, three-quarter, dignified man in his late 70s, Turkish elder, white short beard, glasses, navy quilted jacket over knit sweater, navy sports beanie; calmly stirring a traditional tulip glass of Turkish tea on a saucer with a tiny spoon, looking at camera, slight knowing smile; seamless solid near-black studio background (#0a0a0c), moody but soft single key light; medium format, 80mm, hyperrealistic, fashion editorial grade; hands natural and sharp, no text, no logos.

**Meat board (navy `#101423`)** — either the food hero (real photo of the spit — AI food often reads fake at signage scale) or a third persona:
> Editorial studio portrait, waist-up, broad-shouldered man in his 60s with grey moustache, butcher-turned-fashion look: black chef apron over crisp white tee, gold chain; holding a signature beef kebab in paper toward camera; seamless solid dark-navy studio background (#101423); soft key + rim; medium format, hyperrealistic; no text.

**Dessert/extras** — young counterpart (a kid with baklava, deadpan) — the cast spans generations.

## 4. Consistency toolkit (same cast everywhere)

- **Character reference**: Midjourney `--cref <persona image URL> --cw 80–100`; Flux/ComfyUI: IP-Adapter/InstantID with the persona portrait; Grok/Imagen: attach the persona image + "same person, same styling".
- **Persona sheet first**: generate one clean neutral portrait per persona → that image becomes the reference for every subsequent scene (board, poster, story format).
- Fix what you can: same seed where supported, identical light/lens phrases, identical grade words.
- Batch per persona, pick by: hands ✓, eyes symmetric ✓, product intact ✓, skin real (not waxy) ✓, backdrop even ✓.
- Upscale to ≥ 2000px on the short side before layout (signage crops tight).

## 5. Technical output specs

- Generate at max native resolution, upscale 2×. Board slot needs ~900×1080px after crop.
- Two delivery modes: (a) full-bleed with the colored backdrop baked in — easiest, matches panel; (b) background-removed PNG floating on the CSS panel color — flexible, but rim light must match or it reads cut-out.
- Keep master PSDs/PNGs of each persona; the cast is a brand asset (social, packaging, OOH reuse).

## 6. Legal & ethical guardrails

- **Never generate real, identifiable people** — no celebrities, no "make it look like X", no client's actual customers without written consent. Personas must be fully synthetic.
- If a generated face accidentally resembles a known person, regenerate.
- Respect in cultural casting: elders as style icons, never as punchline costumes; have someone from the culture sanity-check.
- Disclosure: some platforms/jurisdictions require labeling AI-generated imagery in advertising (rules evolving, incl. EU AI Act transparency duties) — verify current requirements before campaigns; a small "AI-generated visuals" note in the imprint is cheap insurance.
- Model/platform license: confirm the image tool's commercial-use terms cover client advertising work.
