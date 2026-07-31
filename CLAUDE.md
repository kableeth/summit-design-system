# CLAUDE.md — build rules for this design system

This repo is the source of truth for The Summit All Seasons Market's visual
identity. It feeds two consumers: **Claude Design** (org-level design system)
and **Claude Code** (the Next.js/Vercel build). Both read from here so they
cannot drift.

## Read first
1. `DESIGN.md` — the canonical system.
2. `OPEN-QUESTIONS.md` — unresolved conflicts. Do not silently resolve one.
3. `reference/provenance.md` — where every value came from.

## Hard rules
- **Never hardcode a color.** Use the custom properties in `tokens/tokens.css`.
- **Never declare `@font-face` until `brand/fonts/LICENSING.md` is resolved.**
  Until then build against the declared fallback stacks.
- **The seasonal token is the only per-season variable.** If a change requires
  a second per-season value, that is a design decision — raise it, don't invent it.
- **Mobile-first.** Author the mobile rule; desktop is the media query.
- This is a **parity rebuild**. Where the brand guide and the live site disagree,
  do not average them. Check `OPEN-QUESTIONS.md` for the ruling.

## Project context
- Migrating thesummitkirkwood.com off Shopify to Next.js on Vercel.
- **No commerce.** No products, cart, checkout, or accounts.
- TinaCMS is the content layer, in from the start — not retrofitted.
- Page and template inventory lives in `summit-migration-inventory.xlsx`.
  Tab 3 (Templates) is the authoritative build scope.

## Definition of done for any component
- Uses tokens, no literals.
- Works at 360px before it works at 1440px.
- Meets AA contrast against both light base and teal surfaces.
- Renders acceptably in the fallback font stack.
