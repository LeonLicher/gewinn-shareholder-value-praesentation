<script setup>
import { computed, ref } from 'vue'
import { useSlideContext } from '@slidev/client'

let clicks
try {
  const ctx = useSlideContext?.()
  clicks = ctx?.$clicks ?? ref(Infinity)
} catch {
  clicks = ref(Infinity)
}

const paddingMap = {
  sm: 'px-1.5 py-0.5',
  md: 'px-2 py-1.5',
  lg: 'px-2.5 py-2'
}

const accentMap = {
  blue: 'bg-blue-50',
  gray: 'bg-gray-50'
}

const borderMap = {
  blue: 'border-fh-dark-blue',
  gray: 'border-gray-300'
}

const fontSizeMap = {
  sm: 'text-[0.8rem] leading-[1.3]',
  md: 'text-[0.88rem] leading-[1.38]',
  lg: 'text-[0.94rem] leading-[1.4]'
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
  accent: {
    type: String,
    default: 'blue',
    validator: v => ['blue', 'gray'].includes(v)
  },
  highlights: {
    type: Array,
    default: () => []
  }
})

const isRowHighlighted = rowIndex => {
  const highlightIndex = props.highlights.indexOf(rowIndex)
  if (highlightIndex === -1) return false
  return clicks.value >= highlightIndex + 1
}

const cellPadding = computed(() => paddingMap[props.size])
const accentBg = computed(() => accentMap[props.accent])
const accentBorder = computed(() => borderMap[props.accent])
const fontSize = computed(() => fontSizeMap[props.size])

const getHeaderText = header => {
  return typeof header === 'object' ? header.text : header
}

const getColumnWidth = (index, header) => {
  if (props.columnWidths && props.columnWidths[index]) {
    return props.columnWidths[index]
  }
  if (typeof header === 'object' && header.width) {
    return header.width
  }
  return 'auto'
}
</script>

<template>
  <figure class="table-figure">
    <table :class="['w-full border-collapse text-gray-800', fontSize]">
      <colgroup>
        <col
          v-for="(header, index) in headers"
          :key="'col-' + index"
          :style="{ width: getColumnWidth(index, header) }"
        />
      </colgroup>
      <thead>
        <tr :class="['border-b', accentBg, accentBorder]">
          <th
            v-for="(header, index) in headers"
            :key="index"
            scope="col"
            :class="[
              cellPadding,
              'border-r border-gray-300 text-left text-[0.8rem] font-semibold tracking-[0.01em] text-fh-dark-blue last:border-r-0'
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
          :class="[
            rowIndex % 2 === 0 ? 'bg-gray-50' : 'bg-white',
            'highlight-row',
            isRowHighlighted(rowIndex) && 'highlighted'
          ]"
        >
          <td
            v-for="(cell, cellIndex) in row"
            :key="cellIndex"
            :class="[cellPadding, 'border-r border-gray-300 align-top last:border-r-0']"
            v-html="cell"
          ></td>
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

.table-caption {
  margin-top: 0.5rem;
  font-size: 0.74rem;
  line-height: 1.3;
  color: #6b7280;
  font-style: italic;
}

.highlight-row {
  position: relative;
  transition:
    background-color 0.3s ease,
    outline 0.3s ease;
}

.highlight-row.highlighted {
  z-index: 2;
}

.highlight-row.highlighted td {
  background-color: #fff7ed !important;
}

:deep(sup) {
  font-size: 0.7em;
  vertical-align: super;
}

:deep(em) {
  font-style: italic;
}
</style>
