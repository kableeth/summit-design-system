# The Summit All Seasons Market — Design System

A family-run open-air market at the Kirkwood Farmers' Market, Kirkwood MO, trading
since 1978. The brand's organising idea is **seasonality**: the same market,
four distinct moods. Warm, local, generous, unpretentious. Not rustic-twee,
not corporate-clean.

**Status:** v1, parity baseline. Derived from the official brand style guide,
reconciled against the live Shopify site (thesummitkirkwood.com) as of
2026-07-31. Open conflicts are listed in `OPEN-QUESTIONS.md` — read that first.

---

## 1. Color

### Brand

| Token | Hex | Pantone | Use |
|---|---|---|---|
| `--summit-teal` | `#005D7D` | 7699 CP | Primary. Dark surfaces, headings on light, the logo. |
| `--summit-light-base` | `#F4F5F5` | — | Default page background. |
| `--summit-cta` | `#E43C49` | — | Call to action **only**. Never decorative. |

> The style guide prints `#F4F5F5` as the CTA red's hex. That is a copy-paste
> error — it repeats the light-base value. `#E43C49` was sampled from the
> swatch artwork. Confirm with the brand designer before v1 is frozen.

### Seasonal

| Token | Hex | Pantone | Season |
|---|---|---|---|
| `--summit-spring` | `#78952C` | 7495 C | Spring — green |
| `--summit-summer` | `#FDBA12` | 7408 C | Summer — yellow |
| `--summit-fall` | `#F99D2A` | 1375 CP | Fall — orange |
| `--summit-winter` | `#005356` | 323 CP | Winter — teal |

**The seasonal color is the only thing that changes between seasons.** It drives
the accent, the active seasonal stamp, and section highlights. It does not
replace the primary teal and it does not replace the CTA red. This is the single
most important rule in the system: it is what makes four seasonal skins one brand
rather than four brands.

### Contrast

`#005D7D` on `#F4F5F5` is roughly 6.4:1 — passes AA for body text. `#FDBA12`
(summer yellow) and `#F99D2A` (fall orange) are **not** legible as text on light
backgrounds; use them as fills, rules, and accents behind dark text only.

---

## 2. Typography

| Role | Face | Case | Notes |
|---|---|---|---|
| Headline | 5th Avenue Regular | Title Case | High-contrast display serif. Headlines only — it has no small-size legibility. |
| Subtitle | Visby CF Bold | ALL CAPS | Letter tracking 0.2em. Short lines only. |
| Body | Visby CF | Sentence case | 16px mobile and desktop. |

Pairing logic: an ornate display serif carrying all the personality, against a
geometric sans doing all the work. Do not let the sans get decorative and do not
set 5th Avenue below ~24px.

**Licensing is unresolved.** See `brand/fonts/LICENSING.md` before writing any
`@font-face` rule.

---

## 3. Logo

| File | Use |
|---|---|
| `brand/logos/logo-teal.png` | Primary, on light backgrounds |
| `brand/logos/logo-white.png` | Primary, on teal / dark / photography |
| `brand/logos/stamp-all-seasons.png` | The illustrated seal — **white backgrounds only** |
| `brand/logos/stamp-teal.png` | Monogram seal, single colour |
| `brand/logos/seasonal/*` | Wordmark seal, one per season |

Rules from the guide: the all-seasons stamp is restricted to white backgrounds.
The seasonal stamps take the active season's color and nothing else. The primary
wordmark is the default in the site header; stamps are secondary marks for
social, packaging, and section seals.

Only raster PNG is supplied. Header use is small (~100px wide on the live site)
so PNG is survivable at 1x/2x, but see `OPEN-QUESTIONS.md` item 3.

---

## 4. Photography

Warm, close, saturated, natural light. Produce and flowers shot near-macro;
people shot candidly, mid-action, never posed to camera. Autumn palette
dominates the reference set — that reflects the fall season, not the brand
year-round.

`reference/photography/` holds the six style references from the brand guide.
They are Unsplash stock, not owned photography — they show the *target look*.
Real Summit photography lives on the current Shopify CDN and should be pulled
during the asset pass.

---

## 5. Voice

Warm and plain. Family business, three generations, no corporate register.
"Bringing the best of every season since 1978" is the established line. Seasonal
excitement is the emotional register — each season is an event, not an inventory
change.

---

## 6. Layout

Mobile-first, without qualification: roughly 75% of site traffic is mobile.
Any layout reviewed on desktop first has been reviewed in the wrong order.

Sections are full-width bands alternating light base and teal, with photography
running edge-to-edge. Generous vertical rhythm.

---

## 7. Don'ts

- **Don't swap the primary teal for the seasonal color.** The season is an accent.
- **Don't use the CTA red decoratively.** If it isn't clickable, it isn't red.
- **Don't put the all-seasons stamp on a colored or photographic background.**
- **Don't set 5th Avenue small.** It is a display face.
- **Don't build four season layouts.** The live Shopify site has four
  near-identical season templates. That is technical debt being carried forward,
  not a design decision. One parameterised season layout, four color values.
- **Don't design a contact form.** The current contact page has none — it's
  email, phone, and hours as text. Adding one is new scope, not parity.
