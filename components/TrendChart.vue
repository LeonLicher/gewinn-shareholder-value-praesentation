<script setup>
import { computed } from 'vue'

const props = defineProps({
  // [{ label, value, sub?, target?, highlight? }] in chronological order.
  points: {
    type: Array,
    required: true
  },
  type: {
    type: String,
    default: 'column',
    validator: v => ['column', 'line'].includes(v)
  },
  title: {
    type: String,
    default: ''
  },
  decimals: {
    type: Number,
    default: 2
  },
  signed: {
    type: Boolean,
    default: false
  },
  // Height of the plot area.
  height: {
    type: String,
    default: '9rem'
  },
  min: {
    type: Number,
    default: undefined
  },
  max: {
    type: Number,
    default: undefined
  },
  // Legend text for the target tick; only shown when points carry `target`.
  targetLabel: {
    type: String,
    default: ''
  },
  note: {
    type: String,
    default: ''
  }
})

const formatter = computed(
  () =>
    new Intl.NumberFormat('de-DE', {
      minimumFractionDigits: props.decimals,
      maximumFractionDigits: props.decimals
    })
)

const format = value => {
  const text = formatter.value.format(Math.abs(value))
  if (value < 0) return `−${text}`
  if (props.signed && value > 0) return `+${text}`
  return text
}

// Columns always start at zero. Lines show change, so they get a cut axis
// that keeps the series in the upper part of the plot.
const scale = computed(() => {
  const values = props.points.flatMap(p => [p.value, p.target].filter(v => v != null))
  const dMin = Math.min(...values)
  const dMax = Math.max(...values)
  const spread = dMax - dMin || Math.abs(dMax) || 1
  const lo = props.min ?? (props.type === 'line' ? dMin - spread * 0.8 : 0)
  const hi = props.max ?? (props.type === 'line' ? dMax + spread * 0.1 : dMax)
  return { lo, span: hi - lo || 1 }
})

const position = value =>
  Math.max(0, Math.min(100, ((value - scale.value.lo) / scale.value.span) * 100))

const hasHighlight = computed(() => props.points.some(p => p.highlight))

// A line label goes below its point when the neighbours sit higher, so it
// never lands on the segment leading into or out of the point.
const labelBelow = index => {
  if (props.type !== 'line') return false
  const neighbours = [props.points[index - 1], props.points[index + 1]].filter(Boolean)
  if (!neighbours.length) return false
  const mean = neighbours.reduce((total, p) => total + p.value, 0) / neighbours.length
  return mean > props.points[index].value
}

// Sideways nudge away from the segment that would otherwise run through the label.
const labelShift = (index, below) => {
  if (props.type !== 'line') return ''
  const value = props.points[index].value
  const prev = props.points[index - 1]?.value
  const next = props.points[index + 1]?.value
  if (below) {
    if (next != null && next < value) return 'left'
    if (prev != null && prev < value) return 'right'
  } else {
    if (next != null && next > value) return 'left'
    if (prev != null && prev > value) return 'right'
  }
  return ''
}

const items = computed(() => {
  const count = props.points.length
  return props.points.map((point, index) => ({
    ...point,
    below: labelBelow(index),
    shift: labelShift(index, labelBelow(index)),
    x: ((index + 0.5) / count) * 100,
    y: position(point.value),
    targetY: point.target != null ? position(point.target) : null,
    active: hasHighlight.value ? !!point.highlight : index === count - 1,
    text: format(point.value)
  }))
})

const polyline = computed(() => items.value.map(p => `${p.x},${100 - p.y}`).join(' '))

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${items.value.map(p => `${p.label} ${p.text}`).join(', ')}`
)
</script>

<template>
  <figure class="trend" :class="`is-${type}`" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title || targetLabel" class="trend-head">
      <span class="chart-title">{{ title }}</span>
      <span v-if="targetLabel" class="trend-legend"><i />{{ targetLabel }}</span>
    </figcaption>

    <div class="plot" :style="{ height }">
      <div class="plot-inner">
        <svg
          v-if="type === 'line'"
          class="line"
          viewBox="0 0 100 100"
          preserveAspectRatio="none"
          aria-hidden="true"
        >
          <polyline :points="polyline" vector-effect="non-scaling-stroke" />
        </svg>
        <div
          v-for="point in items"
          :key="point.label"
          class="slot"
          :style="{ left: `${point.x}%` }"
          :title="`${point.label}: ${point.text}`"
        >
          <div
            v-if="type === 'column'"
            class="column"
            :class="{ 'is-active': point.active }"
            :style="{ height: `${point.y}%` }"
          />
          <div
            v-else
            class="dot"
            :class="{ 'is-active': point.active }"
            :style="{ bottom: `${point.y}%` }"
          />
          <div
            v-if="point.targetY != null"
            class="target"
            :style="{ bottom: `${point.targetY}%` }"
          />
          <span
            class="value"
            :class="[
              { 'is-active': point.active, 'is-below': point.below },
              point.shift && `is-shift-${point.shift}`
            ]"
            :style="point.below ? { top: `${100 - point.y}%` } : { bottom: `${point.y}%` }"
            >{{ point.text }}</span
          >
        </div>
      </div>
    </div>

    <div class="axis" :style="{ gridTemplateColumns: `repeat(${items.length}, 1fr)` }">
      <div
        v-for="point in items"
        :key="point.label"
        class="axis-label"
        :class="{ 'is-active': point.active }"
      >
        {{ point.label }}
        <span v-if="point.sub" class="axis-sub">{{ point.sub }}</span>
      </div>
    </div>

    <p v-if="note" class="chart-note" v-html="note" />
  </figure>
</template>

<style scoped>
.trend {
  display: flex;
  flex-direction: column;
  margin: 0;
}

.trend-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.75rem;
}

.trend-legend {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  color: var(--c-muted);
  font-size: 0.72rem;
  white-space: nowrap;
}

.trend-legend i {
  width: 0.9rem;
  height: 2px;
  background: var(--c-ink);
}

.plot {
  position: relative;
  border-bottom: 1px solid #9ca3af;
}

/* The top band is reserved for the value label of the tallest mark. */
.plot-inner {
  position: absolute;
  inset: 1.6rem 0 0 0;
}

.line {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}

.line polyline {
  fill: none;
  stroke: var(--c-blue);
  stroke-width: 2;
  stroke-linejoin: round;
  stroke-linecap: round;
}

.slot {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 0;
}

.column {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 2.4rem;
  transform: translateX(-50%);
  border-radius: 3px 3px 0 0;
  background: var(--c-neutral);
}

.column.is-active {
  background: var(--c-blue);
}

.dot {
  position: absolute;
  left: 0;
  width: 0.6rem;
  height: 0.6rem;
  transform: translate(-50%, 50%);
  border: 2px solid var(--c-blue);
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 0 2px #fff;
}

.dot.is-active {
  background: var(--c-blue);
}

.target {
  position: absolute;
  left: 0;
  width: 3.1rem;
  height: 2px;
  transform: translate(-50%, 50%);
  background: var(--c-ink);
  box-shadow: 0 0 0 1.5px #fff;
}

.value {
  position: absolute;
  left: 0;
  transform: translateX(-50%);
  padding-bottom: 0.2rem;
  color: #4b5563;
  font-size: 0.8rem;
  font-weight: 500;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.is-line .value {
  padding-bottom: 0.5rem;
}

.value.is-below {
  padding: 0.5rem 0 0;
}

.value.is-shift-left {
  transform: translateX(-88%);
}

.value.is-shift-right {
  transform: translateX(-12%);
}

.value.is-active {
  color: var(--c-ink);
  font-weight: 700;
}

.axis {
  display: grid;
  padding-top: 0.3rem;
}

.axis-label {
  display: flex;
  flex-direction: column;
  align-items: center;
  color: var(--c-muted);
  font-size: 0.8rem;
  font-weight: 500;
  line-height: 1.25;
}

.axis-label.is-active {
  color: var(--c-ink);
  font-weight: 700;
}

.axis-sub {
  color: var(--c-muted);
  font-size: 0.86em;
  font-weight: 400;
  white-space: nowrap;
}

.chart-note {
  margin-top: 0.55rem;
}
</style>
