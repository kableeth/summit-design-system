# Provenance — where every value came from

Two sources, reconciled 2026-07-31.

**A. Brand style guide** — `brand/style-guide/the-summit-brand-style-guide.png`,
produced by Brands That Impact. Supplied by the client. Treated as the brand
authority.

**B. Live Shopify theme** — "Summer 2026" (theme id 176526295204, role MAIN) on
`kirkwood-summit-produce.myshopify.com`, read via the Shopify Admin API. Treated
as the record of what users actually see.

---

## Colors

| Token | Value | Source | Verification |
|---|---|---|---|
| `--summit-teal` | `#005D7D` | A | Stated hex; swatch sampled at `#075D7E`. Agrees. |
| `--summit-light-base` | `#F4F5F5` | A | Stated hex. |
| `--summit-cta` | `#E43C49` | A (recovered) | **Guide's printed hex is wrong** — it repeats `#F4F5F5`. Value sampled from the swatch artwork. |
| `--summit-spring` | `#78952C` | A | Sampled `#79962C`. Agrees. |
| `--summit-summer` | `#FDBA12` | A | Sampled `#FEB913`. Agrees. |
| `--summit-fall` | `#F99D2A` | A | Sampled `#F89D2A`. Agrees. Also present in the live theme — the only exact cross-source match. |
| `--summit-winter` | `#005356` | A | Sampled `#005357`. Agrees. |
| `legacy_shopify.*` | various | B | `config/settings_data.json`, color schemes 1–5. Recorded for parity checking only. |

Sampling method: dominant flat colors extracted from the brand-colors and
seasonal bands of the style guide image (2409×8000 PNG), discarding near-white,
near-black, and antialiasing intermediates.

## Typography

| Claim | Source |
|---|---|
| 5th Avenue Regular — headlines, Title Case | A |
| Visby CF Bold — subtitles, ALL CAPS, 200pt tracking | A |
| Visby CF Regular — body, sentence case | A (file not supplied — see OPEN-QUESTIONS 2) |
| Body 16px mobile and desktop | B |
| Foundries: 50Fox (5th Avenue), Connary Fagen (Visby CF) | Embedded font name records |
| Fonts served as webfonts in production | B — `assets/5thAvenue.woff2`, `assets/VisbyCF-*.woff` |
| LouiseWalker Serif in production, undocumented | Both — file in bundle, `.woff` in theme assets |

## Assets

| Item | Source | Note |
|---|---|---|
| 9 logo PNGs | Client upload | Renamed to kebab-case; originals in the Logos archive |
| 4 font files | Client upload | Unmodified |
| 6 photography references | Client upload | Unsplash stock. `anna-bratiychuk-raakZHcgWWw` is in live use on `/pages/contact`. |
| `UNIDENTIFIED-vector-source.ai` | Client upload | PDF-compatible Illustrator, 1 page, ~1.9×1.6in artboard. Contents unidentified. |

## Not yet captured

`reference/screenshots/` is empty. Populate it before the Claude Design upload —
see the README in that folder.
