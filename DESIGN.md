# Design system

## World

A two ink parish bulletin printed on newsprint. The page behaves like a sheet someone set with care: a nameplate, a lead, departments, notices, correspondence, and a colophon. The world carries the structure, not a skin over a template.

## Colour

Three tokens, no more.

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | `#e6e0cf` | Ground everywhere, including sticky band |
| `--ink` | `#17150f` | Text, rules, borders, halftone screen |
| `--spot` | `#4a2a72` | One liturgical violet: rules, labels, links, section marks |

Secondary values derive from ink: `--ink-soft` `#37332a` for body, `--muted` `#5d5749` for meta, `--hair` for dotted rules, `--rule` for stronger rules.

The spot is never used for body text. It marks structure: the masthead rule, department underlines, dates, source labels, link underlines.

## Type

| Role | Face | Size | Notes |
| --- | --- | --- | --- |
| Nameplate | Bodoni Moda 700 | `clamp(52px, 10.4vw, 132px)` | Line height `.82`, tracking `-.015em`, 1.6px violet offset as mis-registration |
| Headlines | Bodoni Moda 600 | `clamp(34px, 4.1vw, 58px)` | Line height `1.0` |
| Department heads | Bodoni Moda 700 | `clamp(26px, 3vw, 38px)` | Uppercase, tracking `.005em` |
| Body | Spectral 400 | `16.5px` | Line height `1.58`, measure 56 to 68ch |
| Meta, labels | Spectral 400 | `11px` | Uppercase, tracking `.1em` to `.12em`; never below 11px |
| Dates, counts | Spectral 400 | `11px` | `font-variant-numeric: tabular-nums` |

Two families only. No third face for labels or numbers.

## Grid

- Sheet: `min(1180px, 100% - 44px)` at desktop, `100% - 18px` under 620px.
- Lead: `1.62fr / 1fr` with a hairline column rule on the rail. Collapses to one column at 860px.
- Departments: full width, `3px` ink rule above, `1px` spot rule under the head.
- Readings: two CSS columns with a hairline column rule; one column under 860px.
- Rules: `3px` ink for department tops, `1px` spot under department heads, `1px` ink for the masthead and band, dotted `1px` hair for row separators.

## Components

- **Issue band.** Sticky, full width, 11px uppercase, section links with spot underline on hover. Two rows under 620px; the CV link hides there.
- **Halftone plate.** The colour photograph with a `3px` dot screen (`radial-gradient` at 50% multiply) inside a 1px ink border. Aspect `4/5`, `object-position: center 8%` so the full face and chin sit in frame.
- **Glance box.** 1px ink border, three definition rows, dotted separators, spot keys.
- **This week strip.** Bordered strip inside the lead column, aligned to the bottom of the grid row.
- **Readings list.** Date, Bodoni title, subtitle, spot source label, dotted separator. Whole row is the link.
- **Notice box.** 1px ink border with a 5px spot top bar. Used for the case study and credentials. No radius, no shadow.
- **Correspondence.** Large Bodoni heading opposite an italic email at display size.

## Motion

One authored moment: the masthead's violet rule registers into place over 800ms with an exponential ease out. Everything else is instant or a colour and underline transition on hover. Reduced motion disables the registration.

## Browser surfaces

Selection is spot on paper. Focus rings are 2px spot with 3px offset. Link underlines are 1px spot with 4px offset. Print styles drop the band and render black on white.

## Rules

- No cards with radii or shadows; boxes are printed notices with square corners and rules.
- No kickers, no section numbers, no pills, no icons.
- The spot colour marks structure, never emphasis inside a sentence.
- Meta text never falls below 11px, including the footer.
- Colour photographs stay in colour; the halftone is the print treatment, not a filter.
