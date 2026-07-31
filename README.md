# summit-design-system

Visual identity for **The Summit All Seasons Market** (Kirkwood, MO) — the source
of truth for the thesummitkirkwood.com rebuild.

Two consumers read from this repo so they cannot drift:

- **Claude Design** — attach at the organization level, publish once, and every
  project in the org builds on-brand.
- **Claude Code** — reads `CLAUDE.md` and `tokens/` when building the
  Next.js/Vercel site.

## Start here

| File | What it is |
|---|---|
| `DESIGN.md` | The canonical design system. Read this first. |
| `OPEN-QUESTIONS.md` | Six unresolved conflicts. Two block work. |
| `CLAUDE.md` | Build rules for Claude Code. |
| `tokens/` | Colors and type as CSS custom properties + JSON. |
| `reference/provenance.md` | Where every value came from. |

## Layout

```
tokens/          tokens.css, colors.json, typography.json
brand/           logos/, fonts/ (+ LICENSING.md), style-guide/
reference/       photography/, screenshots/, provenance.md
content-model/   tina-draft.md
```

## Loading into Claude Design

1. Open Claude Design, switch to the org that owns the Summit work.
2. In org settings, add a design system and attach this repo — plus the
   style-guide PNG and the screenshots as direct uploads. Real rendered examples
   carry more signal than tokens alone.
3. Review the extracted system against `DESIGN.md`. Remix until they agree.
4. Turn **Published** on. Projects created in the org then inherit it — which is
   how Tessa gets it without any setup on her side.

## Versioning

Tag `v1` once `OPEN-QUESTIONS.md` items 1 and 3 are resolved. v1 is the **parity
baseline** — the later SEO/improvement phase diffs against it deliberately
rather than relitigating what the site used to look like.
