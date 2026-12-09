# Deslopify UI: whole site

Scope: every page (home, about, projects, contact, 404 and the 15 project pages). They share one stylesheet, so most fixes are in `css/styles.css`.

**Result: 9 of 21 patterns found, 8 fixed, 1 kept on purpose.**

## Found and fixed

| # | Pattern | Where | What changed |
|---|---|---|---|
| 5 | Dots that mean nothing | A coloured dot before every section title (`.section-title::before`, home and others), before every case-study heading (`.case-section > h2::before`), and in each filter chip (`.filter::before`) | Removed all three. The green dot beside "open to opportunities" stays, because it is a real status. |
| 6 | Monospace labels | 36 rules: nav, buttons, tags, filters, captions, meta rows, menu, timeline | Everything is now in the main font. Mono stays only on the email address, local time, footer links and copy button, which people copy or read as data. |
| 14 | Glass cards | Blur plus a translucent fill on outlined buttons, filters, back links and tabs, on every tag, on `.note` cards, on case-study tiles and on the contact form | Solid backgrounds from the `--ink` and accent tokens. Blur remains on the sticky header after scrolling and on the lightbox, which sit over moving content. |
| 2 | Borders around every block | Every tag had its own outline | Tags are now a filled chip with no border. Borders stay on buttons, filters and form fields, which the user acts on. |
| 18 | Heavy appear animations | 196 `up`, 14 `clip` and 26 `words` reveals, each 1 to 1.3 s with a 48 px slide and staggered delays | Text blocks and cards show right away. Headlines (`words`) and images (`clip`) still animate, in 0.3 s with a shorter stagger. `.no-motion` and reduced motion still apply. |
| 7 | Numbers as words | `project-km-icons.html` (meta, lead, notes, alt text) and `js/data/projects.js` | "six" and "nineteen" became 6 and 19, in the headings "6 clusters" and "19 sub icons" too. |

## Fixed in the previous pass (621d0bd)

- Pattern 4: the all-caps and eyebrow labels above headlines are gone.
- Pattern 15: all corners are 8 px, so the pill shape no longer sits on everything.
- Pattern 17: the pulsing status dot is removed and the hover easing no longer overshoots.
- The font is now Bricolage Grotesque instead of Inter Tight.

## Found and kept

- **17, the yellow marquee band on the home page.** It is `aria-hidden`, text only, moves with scrolling and is static under reduced motion. It is one of the site's few memorable moments and repeats the home page's own four disciplines.

## Not present

1 (stripes), 3 (italic accent), 8 (noun-chain titles), 9 (emoji icons), 10 (placeholders: the freezer-sticker card looked empty in a full-page screenshot only because its image loads lazily), 11 (overstuffed), 12, 13, 16 (muted text #8f8e88 on #050505 is about 6:1), 19 (fake proof), 20 (purple gradients), 21 (glow and grid). The only shadows are on thumbnails that float on hover.

## Files changed

`css/styles.css`, `project-km-icons.html`, `js/data/projects.js`

## Only you can provide

Nothing is blocking. There are no testimonials or client logos on the site. If you want proof, add real quotes with names and a source link.

## Checks

Pages rendered at 1280 px (`before.png` and `after.png` show projects, a case study, about and contact side by side) and a case study at 375 px with no horizontal overflow. Computed styles on the live pane confirm no blur outside the header, and mono only in the footer. The console has no errors.
