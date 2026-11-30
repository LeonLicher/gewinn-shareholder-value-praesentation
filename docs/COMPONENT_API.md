# Component API

Compact reference for AI agents and developers working on the Slidev deck.

Use these existing layouts and components before considering new design primitives. `slides.md` should be enough for content work; open Vue sources only when this API reference is insufficient.

## Layouts

### `cover`
- Uses `presentationInfo` from global frontmatter.
- Shows title, subtitle, and semester with `CoverLogo` and `CoverBackdrop`.
- Matches the FH/FEP presentation design. Authors appear on the separate `team` slide.

### `team`
- Uses `presentationInfo.authors` without changing the frontmatter schema.
- Shows names and initials in blue cards, centered and wrapping for any number of authors.

### `chapter-intro`
- Expects per-slide `chapter` in frontmatter.
- Renders chapter progress with `ChapterOutline`.
- Optional `outlineSize: 'sm' | 'md'` controls the size of the text and badges.
- Optional `outlineTitle` overrides the heading on the chapter overview.

### `section`
- Uses per-slide `title`, `chapter` and optional `lead`.
- Shows the chapter name in the header and the section title in large type.

### `default`
- Uses per-slide `title`, `subtitle`, `chapter`.
- Wraps content in `SlideLayout` (header, divider, footer, footnotes).
- With `useChapterHeading: true`, displays the chapter name as the main heading and the slide topic as the subtitle. Chapters hidden from the outline keep their own headings.

### `narrow`
- Uses the same header and footer as `default`, with a narrower body for text and outlines.

### `closing`
- Shows “Vielen Dank” and “Gibt es noch Fragen?” with `CoverLogo` and `CoverBackdrop`.

### `appendix-desktop`
- Default layout with centered single desktop-style visual.

### `appendix-mobile`
- Default layout with 3-column grid for mobile screenshots.

### `appendix-screenshots`
- Default layout with 2 columns (`Columns`).

## Components

### `BarChart`
- Horizontal bar chart with a zero line; negative values extend left in orange.
- Props: `items: Array<{ label, value, sub?, highlight? }>` (required), `title?`, `unit?`, `decimals?` (default 2), `signed?` (prefix `+`), `max?` (domain upper bound), `labelWidth?` (default `7.5rem`), `size?: 'md' | 'lg'` (`lg` for a chart that carries the slide).
- When any item has `highlight`, all other bars are greyed out. Values are formatted `de-DE`.

### `TrendChart`
- Development over periods. `type="column"` (default, zero-based columns) or `type="line"` (cut axis, for showing change).
- Props: `points: Array<{ label, value, sub?, target?, highlight? }>` (required, chronological), `title?`, `decimals?` (default 2), `signed?`, `height?` (plot height, default `9rem`), `min?`, `max?`, `targetLabel?` (legend for the `target` tick, e.g. `Plan`), `note?` (HTML line below the chart).
- The last point is highlighted unless a point sets `highlight`. `sub` is a second line under the axis label (price, plan value, rank).
- Columns do not support negative values.

### `SplitBar`
- One stacked bar for a part-to-whole split, with a legend carrying the values.
- Props: `segments: Array<{ label, value, tone?: 'primary' | 'soft' | 'accent' | 'neutral' }>` (required), `title?`, `total?` (text at the right of the title row), `unit?`, `decimals?` (default 0), `max?`, `marker?: { value, label }` (reference line, e.g. plant capacity), `share?` (adds percentages to the legend).
- Use `accent` (orange) only for the part that is the problem.

### `Waterfall`
- Horizontal bridge from a start value to a result.
- Props: `items: Array<{ label, value, highlight?, total? }>` (required), `title?`, `decimals?` (default 2), `labelWidth?` (default `11rem`).
- The first item opens the bridge, each further `value` is added to the running sum, and an item with `total: true` draws the running sum from zero. `highlight` marks the step the slide is about.

### `KpiTile`
- Headline figure without frame or rule. Props: `label`, `value` (preformatted string), `unit?`, `note?` (HTML allowed), `tone?: 'default' | 'positive' | 'negative'` (negative = orange value).
- Use 2–4 tiles in `<div class="grid grid-cols-4 gap-6">`.

### `Callout`
- Tinted box for the one conclusion of a slide. Props: `title?`. Slot: text.
- At most one per slide; `class="mt-auto"` pins it to the bottom of the body.

### `OptionCard`
- One alternative in a comparison of options. Props: `title` (required), `kicker?` (e.g. `Option 1`), `items?: Array<{ label, text }>`.
- Place 2–3 cards in `Columns`.

### `SupplyFlow`
- SVG flow diagram: one source box → several target boxes, link width proportional to `volume`.
- Props: `source: { title, lines: string[] }` (last line rendered bold as total), `targets: Array<{ title, value, note?, link, linkSub?, volume }>`, `crossLinks?: Array<{ from, to, label }>` (vertical arrow between target indices).

### `GoalTree`
- Goal hierarchy: top goal with its metrics, tree lines, sub-goals side by side. No frames or colored edges.
- Props: `root: { title, kicker?, text? }` (required), `rootMetrics?: Array<{ label, start?, target }>`, `goals: Array<{ title, kicker?, text?, metrics: Array<{ label, start?, target }> }>` (required), `startLabel?` (default `Ist P0`), `targetLabel?` (default `Ziel`).
- `start` and `target` are optional; columns without values are hidden, so label-only metrics render as a plain list. Plan and actual values belong in the results and summary chapters.

### `BulletedList`
- Props: `title?: string`
- Slot: list items (`<li>` expected)
- Start an item with `<b>` for the lead statement and add the detail as `<SubText>`. The look is shared with
  `NumberedList` (`.clean-list` in `style.css`).

### `NumberedList`
- Props: `title?: string`, `size?: 'sm' | 'md'` (kept for compatibility, no visual effect), `start?: number`
- Slot: list items (`<li>` expected)

### `Text`
- Props: `title?: string`
- Slot: rich text content

### `SubText`
- Slot: secondary text line

### `HighlightedText`
- Props: `color?: string`, `weight?: string`
- Slot: inline highlighted content

### `DefinitionBox`
- Props: `title: string`, `source?: string`
- Slot: box content

### `ExampleBox`
- Props: `title: string`, `source?: string`
- Slot: box content

### `Quotebox`
- Props: `source?: string`
- Slot: quote text

### `Divider`
- Props: `length?: string | number`, `color?: string`, `thickness?: string`

### `Columns`
- Props: `columns?: string`, `gap?: string`
- Slot: column content

### `Image`
- Props:
  - `src: string` (required)
  - `title?: string`, `alt?: string`, `caption?: string`, `source?: string`
  - `width?: string`, `maxWidth?: string`, `height?: string`
  - `figureId?: string`
  - `captionAlign?: 'left' | 'center' | 'right'` (default `center`)
- Registers figure numbering when `caption` or `source` is set.

### `FigureList`
- Props: `title?: string` (default `Abbildungsverzeichnis`)
- Uses figures registered by `Image`.

### Slide source (`source` in frontmatter)
- `source: 'TOPSIM-Sammelbericht P3, Unternehmen 1, TNB01 und TNB03'` in a slide's frontmatter renders a quiet "Quelle …" line above the footer.
- Use this for the origin of a slide's figures instead of a numbered footnote on one bullet.

### `Footnote`
- Props: `text: string` (required)
- Inline marker for a remark on one specific statement; listed in the same line style as the source. Not for slide sources.

### `Table`
- Props:
  - `headers: any[]` (required)
  - `rows: any[]` (required)
  - `caption?: string`
  - `columnWidths?: string[]`
  - `size?: 'sm' | 'md' | 'lg'`
  - `align?: string[] | string` – per column or one value for all; default is first column left, all others right
  - `highlightCol?: number` – tints one column (our company, the current period); use this instead of `<b>` in every cell
  - `emphasis?: number[]` – row indices rendered as totals (bold, rule above)
  - `rowPadding?: string` – vertical cell padding when rows should be airier than `size` gives
  - `highlights?: number[]` – rows revealed click by click
  - `accent?` – accepted for compatibility, no visual effect
- Cells are HTML strings or objects: `{ dots: 3, of?: 5, text? }` draws a level scale, `{ bar: 0.34, text? }` draws a small bar (`bar` is a ratio 0–1).
- No zebra stripes and no vertical rules; keep tables to the rows the slide talks about and move the rest to speaker notes or the appendix.

### `CitationTable`
- Props: `title?: string`, `citations?: Array<{ id: string; text: string }>`, `idWidth?: string`
- Optional slot below table.

### `ChapterOutline`
- Reads `number` and `title` from `presentationInfo.chapters`.
- Props: `chapter?: number` for the active chapter and `size?: 'sm' | 'md'` (default `sm`).
- Chapters with `showInOutline: false` are omitted from the outline.

### `Outline`
- Slot: outline item components

### `OutlineItem`
- Props: `number: number | string`, `active?: boolean`, `disabled?: boolean`, `size?: 'sm' | 'md'`
- Slot: label text

### `NumberBadge`
- Props: `number: number | string`, `active?: boolean`, `disabled?: boolean`, `size?: 'sm' | 'md'`

### `SectionTitle`
- Props: `text?: string`
- Slot: title override

### `SlideLayout`
- Props: `title?: string`, `subtitle?: string`, `frontmatter?: object`, `narrow?: boolean`
- `centerContent: true` in frontmatter centers the body vertically when it fits.
- Slot: slide body

### `Todo`
- Props: `text?: string`

## Composables

### `useFigures`
- `registerFigure(uniqueId, figure)`
- `getFigures()`
- `clearFigures()`
- `hasFigure(uniqueId)`

### `provideFootnotes(slideContext)`
- Returns `{ register, footnotes }` for per-slide footnote handling.
