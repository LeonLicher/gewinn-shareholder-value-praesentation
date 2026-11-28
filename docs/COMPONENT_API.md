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
- Props: `items: Array<{ label, value, sub?, highlight? }>` (required), `title?`, `unit?`, `decimals?` (default 2), `signed?` (prefix `+`), `max?` (domain upper bound), `labelWidth?` (default `7.5rem`).
- When any item has `highlight`, all other bars are greyed out. Values are formatted `de-DE`.

### `KpiTile`
- Headline number tile. Props: `label`, `value` (preformatted string), `unit?`, `note?` (HTML allowed), `tone?: 'default' | 'positive' | 'negative'` (negative = orange accent).
- Use 3–4 tiles in `<div class="grid grid-cols-4 gap-3">`.

### `SupplyFlow`
- SVG flow diagram: one source box → several target boxes, link width proportional to `volume`.
- Props: `source: { title, lines: string[] }` (last line rendered bold as total), `targets: Array<{ title, value, note?, link, linkSub?, volume }>`, `crossLinks?: Array<{ from, to, label }>` (vertical arrow between target indices).

### `BulletedList`
- Props: `title?: string`
- Slot: list items (`<li>` expected)

### `NumberedList`
- Props: `title?: string`, `size?: 'sm' | 'md'`, `start?: number`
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

### `Footnote`
- Props: `text: string` (required)
- Inline footnote marker; rendered in footer area by layout.

### `Table`
- Props:
  - `headers: any[]` (required)
  - `rows: any[]` (required)
  - `caption?: string`
  - `columnWidths?: string[]`
  - `size?: 'sm' | 'md' | 'lg'`
  - `accent?: 'blue' | 'gray'`
  - `highlights?: number[]`
- Supports `v-html` in cells.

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
