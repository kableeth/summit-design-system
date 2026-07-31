# Font licensing — UNRESOLVED, blocks webfont deployment

> **The binaries listed below are not tracked in this repo.** `.gitignore`
> excludes `*.ttf`/`*.otf`/`*.woff`/`*.woff2` because this repository is public
> and these are commercial retail fonts with no license record. Get the files
> from the brand designer (Brands That Impact) and drop them in this directory;
> they will stay untracked. Nothing should be referencing them until the
> question below is answered.

| File | Family | Foundry | Format | Embedded license record |
|---|---|---|---|---|
| `5thAvenue.ttf` | 5th Avenue | 50Fox | Desktop TTF | None |
| `VisbyCF-Bold.ttf` | Visby CF Bold | Connary Fagen | Desktop TTF | None |
| `VisbyCF-Medium.ttf` | Visby CF Medium | Connary Fagen | Desktop TTF | None |
| `LouiseWalker-Serif.otf` | LouiseWalker Serif | Unattributed | Desktop OTF | None |

Both 5th Avenue and Visby CF are commercial retail fonts. **A desktop license
does not include webfont embedding rights** — that is a separate purchase from
each foundry, usually priced by monthly pageviews.

The live Shopify theme already serves these as webfonts (`5thAvenue.woff2`,
`VisbyCF-Bold.woff`, `VisbyCF-Medium.woff` in theme assets). That means either a
webfont license was purchased and the paperwork exists somewhere, or the current
site is already out of compliance. Both possibilities carry to the new domain.
Most webfont licenses are also domain-scoped, so a move from
`thesummitkirkwood.com` on Shopify to the same domain on Vercel is worth
notifying the foundry about regardless.

**Until this is resolved:**
- Do not write `@font-face`.
- Do not convert these TTFs to WOFF2.
- Build against the fallback stacks in `tokens/tokens.css`.

**To resolve:** find the original font purchase receipts. Check with the brand
designer (Brands That Impact) — the fonts likely came bundled with the identity
work, and the license tier will be in that agreement.
