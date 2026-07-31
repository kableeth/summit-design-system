# Open questions — resolve before v1 is frozen

Six conflicts surfaced while reconciling the brand style guide against the live
Shopify site. Each blocks something. None should be resolved by guessing.

---

### 1. The primary teal doesn't match production — BLOCKS WIREFRAME

- Brand guide: **`#005D7D`** (Pantone 7699 CP)
- Live Shopify theme: **`#275B7A`**

Visibly different — the live value is lighter and greyer. Same story on the
light base (`#F4F5F5` guide vs `#F6F8F8` live) and the reds (`#E43C49` guide vs
`#D24A4F` / `#E53544` live).

`tokens/` currently carries the **brand guide** values, on the reasoning that the
guide is the authority and the live drift is accumulated theme-editor error.
That is an assumption, not a decision. If "1:1 parity" means parity with what
users see today, these tokens are wrong and need flipping to the legacy values in
`colors.json`.

**Needs:** Sam's ruling. Guide or production.

---

### 2. Visby CF Regular was specified but not supplied

The guide names **Visby CF Regular** for body text. The bundle contains **Bold**
and **Medium** only, and the live theme deploys the same two. Body text is
therefore rendering in Medium (500), a notch heavier than specified.

**Needs:** either the Regular weight file, or a decision to standardise on
Medium and correct the guide.

---

### 3. Fonts are desktop formats, and licensing is unconfirmed — BLOCKS BUILD

Supplied: `5thAvenue.ttf` (50Fox), `VisbyCF-Bold.ttf` and `VisbyCF-Medium.ttf`
(Connary Fagen). All desktop TTF. None carry embedded license or license-URL
records.

Both are commercial retail fonts. A desktop license does not grant webfont
embedding — that is a separate license tier from each foundry.

Note: the live Shopify theme **already serves these as webfonts**
(`5thAvenue.woff2`, `VisbyCF-Bold.woff`, `VisbyCF-Medium.woff`). So either a
webfont license already exists, or the current site is already out of compliance.
Either way the answer carries to the new domain, and a domain change usually
requires notifying the foundry even under a valid license.

**Needs:** locate the original purchase records. Until then, build against
fallbacks. Do not convert the TTFs to WOFF2.

---

### 4. No vector logos

Every mark is raster PNG. Largest wordmark is 1003×393; seasonal stamps are
336×336. At the live header size (~100px) PNG is fine, but 336px stamps will
soften on retina at any meaningful display size, and there is no clean path to
a favicon set or an SVG-in-JSX logo component.

`brand/logos/UNIDENTIFIED-vector-source.ai` is the one vector file in the bundle
— a small artboard (~1.9×1.6in). It may be a logo source; it needs opening in
Illustrator to identify.

**Needs:** SVG exports from the brand designer, or vector recovery from the .ai.

---

### 5. LouiseWalker Serif is in production and undocumented

`LouiseWalker-Serif.otf` shipped in the font bundle and `LouiseWalker_Serif.woff`
is deployed on the live theme. It appears nowhere in the style guide.

**Needs:** identify what it's used for. Then either document it as a third
brand face or remove it.

---

### 6. Seasonal colors have no production counterpart

The four seasonal colors exist in the guide but only fall orange (`#F99D2A`)
appears in the live theme's color schemes — as a one-off button color. The live
site's seasonal differentiation is done through photography and copy, not the
seasonal palette.

So the seasonal color system is **aspirational**, not current behaviour.
Implementing it properly is an improvement over parity.

**Needs:** decide whether the seasonal token system is in scope for the parity
rebuild or deferred to the later SEO/improvement phase.
