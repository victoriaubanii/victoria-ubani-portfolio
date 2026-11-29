# Design system

## World

A black bulletin. One page, set like a printed sheet at night: nameplate, a lead, a halftone portrait, an index of pieces, a colophon. No cards, no controls beyond links.

## Colour

| Token | Value | Use |
| --- | --- | --- |
| `--paper` | `#0e0d0b` | Ground |
| `--ink` | `#e9e3d3` | Type, rules, borders |
| `--spot` | `#b9a0ee` | One violet: rules, dates, sources, link underlines |

Secondary values derive from ink: `--ink-soft` `#cdc6b5` for body, `--muted` `#948c7b` for meta, `--hair` and `--rule` for separators.

The spot marks structure only, never emphasis inside a sentence. Body and meta text keep at least 6:1 against the ground.

## Type

| Role | Face | Size | Notes |
| --- | --- | --- | --- |
| Nameplate | Bodoni Moda 700 | `clamp(52px, 10.4vw, 132px)` | Line height `.82`, tracking `-.015em`, 1.6px violet offset as mis-registration |
| Headline | Bodoni Moda 600 | `clamp(34px, 4.4vw, 62px)` | Line height `1.0` |
| Department head | Bodoni Moda 700 | `clamp(26px, 3vw, 38px)` | Uppercase |
| Body | Spectral 400 | `16.5px` | Line height `1.58` |
| Meta and labels | Spectral 400 | `11px` | Uppercase, tracking `.11em`; never below 11px |
| Dates | Spectral 400 | `11px` | Tabular figures |

Two families, three sizes of voice.

## Grid

- Sheet `min(1180px, 100% - 44px)`, `100% - 18px` under 620px.
- Lead: headline left, deck and count right, split by a hairline column rule; one column under 860px.
- Index: two CSS columns with a column rule; one column under 860px.
- Rules: `3px` ink above a department, `1px` spot under its head, `1px` ink under the masthead and band, dotted hair between entries.

## Components

- **Issue band.** Sticky, full width, 11px uppercase, two links. Stacks under 620px.
- **Nameplate.** The name at viewport scale, with a violet rule that registers into place over 800ms.
- **Halftone plate.** The colour photograph, 4:5, `object-position: center 8%`, inside a light hairline border, with a dark dot screen at 45% multiply. No caption.
- **Readings.** Date, Bodoni title, subtitle, spot source label. The whole row is the link. Hover underlines the title and turns it violet.
- **Colophon.** Copyright left, Substack and Medium right.

## Motion

One moment: the masthead rule slides 4px and fades in. Nothing else moves except link colour and underline on hover. Reduced motion disables it.

## Rules

- One image only: the halftone portrait. No cards, no shadows, no icons, no pills.
- No marketing copy, availability, contact details, location or CV.
- The page ends at the writing.
