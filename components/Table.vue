<script setup>
import { nextTick, onMounted, ref } from 'vue'
import { useSlideContext } from '@slidev/client'

let clicks
try {
  const ctx = useSlideContext?.()
  clicks = ctx?.$clicks ?? ref(Infinity)
} catch {
  clicks = ref(Infinity)
}

const props = defineProps({
  headers: {
    type: Array,
    required: true
  },
  rows: {
    type: Array,
    required: true
  },
  caption: {
    type: String,
    default: ''
  },
  columnWidths: {
    type: Array,
    default: () => []
  },
  size: {
    type: String,
    default: 'md',
    validator: v => ['sm', 'md', 'lg'].includes(v)
  },
  // Kept for compatibility; the table has a single neutral look.
  accent: {
    type: String,
    default: 'blue',
    validator: v => ['blue', 'gray'].includes(v)
  },
  highlights: {
    type: Array,
    default: () => []
  },
  // Per-column alignment, or one value for all columns.
  // Default: first column left, all others right (figures).
  align: {
    type: [Array, String],
    default: () => []
  },
  // Index of the column to set apart (our own company, the current period).
  highlightCol: {
    type: Number,
    default: -1
  },
  // Row indices rendered as totals: bold with a rule above.
  emphasis: {
    type: Array,
    default: () => []
  },
  // Vertical cell padding (CSS length) when rows should be airier than `size` gives.
  rowPadding: {
    type: String,
    default: ''
  }
})

const isRowHighlighted = rowIndex => {
  const highlightIndex = props.highlights.indexOf(rowIndex)
  if (highlightIndex === -1) return false
  return clicks.value >= highlightIndex + 1
}

const alignOf = index => {
  if (typeof props.align === 'string') return props.align
  return props.align[index] ?? (index === 0 ? 'left' : 'right')
}

const getHeaderText = header => (typeof header === 'object' ? header.text : header)

const getColumnWidth = (index, header) => {
  if (props.columnWidths && props.columnWidths[index]) return props.columnWidths[index]
  if (typeof header === 'object' && header.width) return header.width
  return 'auto'
}

const isRich = cell => cell !== null && typeof cell === 'object'

// Figure columns are centred under their header, while the figures inside stay
// right-aligned to each other: every value of a column sits in a box as wide as
// the widest value of that column.
// Words in such a column (e.g. "Kooperation") are simply centred.
const isFigureCol = index => index > 0 && alignOf(index) === 'right'
const isFigure = cell =>
  typeof cell === 'string' && /^[\d\s.,:/%€Ø+\-−–]+$/.test(cell.replace(/<[^>]*>/g, ''))
const tableEl = ref(null)

const alignFigureColumns = () => {
  const root = tableEl.value
  if (!root) return
  const boxes = [...root.querySelectorAll('.figure-box')]
  boxes.forEach(box => (box.style.minWidth = ''))
  const widest = {}
  boxes.forEach(box => {
    const col = box.dataset.col
    widest[col] = Math.max(widest[col] ?? 0, box.offsetWidth)
  })
  boxes.forEach(box => (box.style.minWidth = `${widest[box.dataset.col]}px`))
}

onMounted(async () => {
  await nextTick()
  alignFigureColumns()
  await document.fonts?.ready
  alignFigureColumns()
})
const barWidth = cell => `${Math.max(0, Math.min(1, cell.bar)) * 100}%`
</script>

<template>
  <figure class="table-figure">
    <table
      ref="tableEl"
      class="data-table"
      :class="`is-${size}`"
      :style="rowPadding ? { '--cell-y': rowPadding } : undefined"
    >
      <colgroup>
        <col
          v-for="(header, index) in headers"
          :key="'col-' + index"
          :style="{ width: getColumnWidth(index, header) }"
        />
      </colgroup>
      <thead>
        <tr>
          <th
            v-for="(header, index) in headers"
            :key="index"
            scope="col"
            :class="[
              isFigureCol(index) ? 'is-center' : `is-${alignOf(index)}`,
              { 'is-own': index === highlightCol }
            ]"
          >
            {{ getHeaderText(header) }}
          </th>
        </tr>
      </thead>
      <tbody>
        <tr
          v-for="(row, rowIndex) in rows"
          :key="rowIndex"
          :class="{
            'is-total': emphasis.includes(rowIndex),
            highlighted: isRowHighlighted(rowIndex)
          }"
        >
          <td
            v-for="(cell, cellIndex) in row"
            :key="cellIndex"
            :class="[
              isFigureCol(cellIndex) && !isRich(cell) ? 'is-center' : `is-${alignOf(cellIndex)}`,
              { 'is-own': cellIndex === highlightCol }
            ]"
          >
            <span v-if="isRich(cell)" class="rich">
              <span v-if="cell.dots != null" class="dots" aria-hidden="true">
                <i v-for="n in cell.of ?? 5" :key="n" :class="{ on: n <= cell.dots }" />
              </span>
              <span v-if="cell.bar != null" class="mini-bar" aria-hidden="true">
                <i :style="{ width: barWidth(cell) }" />
              </span>
              <span v-if="cell.text" v-html="cell.text" />
            </span>
            <span
              v-else-if="isFigureCol(cellIndex) && isFigure(cell)"
              class="figure-box"
              :data-col="cellIndex"
              v-html="cell"
            />
            <span v-else v-html="cell" />
          </td>
        </tr>
      </tbody>
    </table>

    <figcaption v-if="caption" class="table-caption" v-html="caption" />
  </figure>
</template>

<style scoped>
.table-figure {
  margin: 0;
}

.data-table {
  width: 100%;
  border-collapse: collapse;
  color: var(--c-text);
  font-variant-numeric: tabular-nums;
}

.data-table.is-sm {
  font-size: 0.8rem;
  line-height: 1.3;
  --cell-y: 0.28rem;
  --cell-x: 0.55rem;
}

.data-table.is-md {
  font-size: 0.88rem;
  line-height: 1.35;
  --cell-y: 0.42rem;
  --cell-x: 0.65rem;
}

.data-table.is-lg {
  font-size: 0.94rem;
  line-height: 1.4;
  --cell-y: 0.55rem;
  --cell-x: 0.75rem;
}

th,
td {
  padding: var(--cell-y) var(--cell-x);
  vertical-align: top;
  text-align: left;
}

:is(th, td).is-right {
  text-align: right;
}

:is(th, td).is-center {
  text-align: center;
}

:is(th, td):first-child {
  padding-left: 0.1rem;
}

thead th {
  border-bottom: 1.5px solid var(--c-ink);
  color: var(--c-slate);
  font-size: 0.92em;
  font-weight: 600;
  vertical-align: bottom;
}

tbody tr + tr td {
  border-top: 1px solid var(--c-line);
}

:is(th, td).is-own {
  background: var(--c-tint);
  color: var(--c-ink);
  font-weight: 700;
}

tbody tr.is-total td {
  border-top: 1.5px solid var(--c-ink);
  color: var(--c-ink);
  font-weight: 700;
}

tbody tr.highlighted td {
  background: #fff7ed;
}

.figure-box {
  display: inline-block;
  text-align: right;
  white-space: nowrap;
}

.rich {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  white-space: nowrap;
}

.is-right .rich {
  justify-content: flex-end;
}

.dots {
  display: inline-flex;
  gap: 2px;
}

.dots i {
  width: 0.46rem;
  height: 0.46rem;
  border-radius: 50%;
  background: var(--c-line);
}

.dots i.on {
  background: var(--c-blue);
}

.mini-bar {
  width: 3rem;
  height: 0.5rem;
  border-radius: 2px;
  background: var(--c-line);
}

.mini-bar i {
  display: block;
  height: 100%;
  border-radius: 2px;
  background: var(--c-blue);
}

.table-caption {
  margin-top: 0.5rem;
  color: var(--c-muted);
  font-size: 0.74rem;
  line-height: 1.3;
}

:deep(sup) {
  font-size: 0.7em;
  vertical-align: super;
}

:deep(em) {
  font-style: italic;
}

:deep(small) {
  color: var(--c-muted);
  font-size: 0.9em;
  font-weight: 400;
}
</style>
