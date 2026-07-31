# TinaCMS content model — draft

Derived from the template reconciliation in `summit-migration-inventory.xlsx`
(Tab 3). This is the input to the TinaCMS schema, not the schema itself.

## Collections

### `page` — default content page
Renders the five SEO landing pages, Now Hiring, Night Market, and anything
without a dedicated layout. Highest-volume template on the site.

Fields: `title`, `slug`, `heroImage`, `body` (rich text), `seo{title,description}`

### `season` — ONE collection, four entries
Replaces the four separate season templates on the live site. This is the
biggest scope reduction available in the whole project.

Fields: `season` (enum: spring|summer|fall|winter — drives `--summit-season`),
`title`, `heroImage`, `intro` (rich text), `sections[]` (repeatable
image + heading + body), `seo{}`

### `event`
Fields: `title`, `slug`, `dateRange{start,end}`, `hours[]` (repeatable
day-range + time), `heroImage`, `body`, `isPast` (bool), `seo{}`

The live site has one-off templates per event (`page.2025-witches-walk.json`).
Those should not survive — one event collection, many entries.

### `singleton: contact`
Hours are the highest-churn content on the site and are currently a rich-text
blob. Model them structurally so they can be edited without touching layout:

`address`, `phone`, `email`, `mapLink`, `hoursSets[]` (label + entries[] of
dayRange + open + close), `closures[]` (note strings), `hiringCallout{}`

### `singleton: faq`
Fields: `items[]` (question + answer rich text)

### `singleton: siteSettings`
Fields: `activeSeason` (enum — the global season switch), `announcementBar
{text, link, enabled}`, `navigation[]`, `footerLinks[]`, `social{}`

## Not modelled
No product, collection, cart, or customer types. No commerce on the new site.
