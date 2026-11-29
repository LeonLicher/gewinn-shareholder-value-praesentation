<script setup>
import { computed } from 'vue'

// Connected scatter: two measures of one object over time on a single plot
// (x and y each with their own scale, but no second y-axis). Points are joined
// in the order given, so the path reads as the development P0 → P3.
const props = defineProps({
  // [{ label, x, y, sub?, pos?: 'right' | 'left' | 'above' | 'below' }]
  points: {
    type: Array,
    required: true
  },
  title: {
    type: String,
    default: ''
  },
  xTitle: {
    type: String,
    default: ''
  },
  yTitle: {
    type: String,
    default: ''
  },
  xDomain: {
    type: Array,
    required: true
  },
  yDomain: {
    type: Array,
    required: true
  },
  xTicks: {
    type: Array,
    default: () => []
  },
  yTicks: {
    type: Array,
    default: () => []
  },
  xDecimals: {
    type: Number,
    default: 2
  },
  yDecimals: {
    type: Number,
    default: 2
  },
  xUnit: {
    type: String,
    default: ''
  },
  yUnit: {
    type: String,
    default: ''
  },
  height: {
    type: String,
    default: '16rem'
  },
  note: {
    type: String,
    default: ''
  }
})

const fmt = decimals =>
  new Intl.NumberFormat('de-DE', {
    minimumFractionDigits: decimals,
    maximumFractionDigits: decimals
  })

const px = x => ((x - props.xDomain[0]) / (props.xDomain[1] - props.xDomain[0])) * 100
const py = y => ((y - props.yDomain[0]) / (props.yDomain[1] - props.yDomain[0])) * 100

const items = computed(() =>
  props.points.map((p, i) => ({
    ...p,
    left: px(p.x),
    bottom: py(p.y),
    pos: p.pos ?? 'right',
    active: i === props.points.length - 1,
    xText: `${fmt(props.xDecimals).format(p.x)}${props.xUnit ? ` ${props.xUnit}` : ''}`,
    yText: `${fmt(props.yDecimals).format(p.y)}${props.yUnit ? ` ${props.yUnit}` : ''}`
  }))
)

const path = computed(() => items.value.map(p => `${p.left},${100 - p.bottom}`).join(' '))

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${items.value
      .map(p => `${p.label} ${p.xText}, ${p.yText}`)
      .join('; ')}`
)
</script>

<template>
  <figure class="scatter" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title" class="chart-title">{{ title }}</figcaption>
    <div class="frame">
      <span class="y-title">{{ yTitle }}</span>
      <div class="body">
        <div class="plot" :style="{ height }">
          <div v-for="t in yTicks" :key="`y${t}`" class="grid-y" :style="{ bottom: `${py(t)}%` }">
            <span>{{ fmt(0).format(t) }}</span>
          </div>
          <div v-for="t in xTicks" :key="`x${t}`" class="grid-x" :style="{ left: `${px(t)}%` }">
            <span>{{ fmt(0).format(t) }}</span>
          </div>
          <svg class="path" viewBox="0 0 100 100" preserveAspectRatio="none" aria-hidden="true">
            <polyline :points="path" vector-effect="non-scaling-stroke" />
          </svg>
          <div
            v-for="p in items"
            :key="p.label"
            class="point"
            :class="{ 'is-active': p.active }"
            :style="{ left: `${p.left}%`, bottom: `${p.bottom}%` }"
            :title="`${p.label}: ${p.xText} · ${p.yText}`"
          >
            <i />
            <span class="label" :class="`is-${p.pos}`">
              <b>{{ p.label }}</b>
              <span>{{ p.yText }} · {{ p.xText }}</span>
              <span v-if="p.sub" class="sub" v-html="p.sub" />
            </span>
          </div>
        </div>
        <span class="x-title">{{ xTitle }}</span>
      </div>
    </div>
    <p v-if="note" class="chart-note" v-html="note" />
  </figure>
</template>

<style scoped>
.scatter {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin: 0;
}

.frame {
  display: flex;
  gap: 0.3rem;
}

.y-title {
  writing-mode: vertical-rl;
  transform: rotate(180deg);
  color: var(--c-muted);
  font-size: 0.72rem;
  text-align: center;
}

.body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 1.3rem;
  padding-left: 1.9rem;
}

.plot {
  position: relative;
  border-left: 1px solid #9ca3af;
  border-bottom: 1px solid #9ca3af;
}

.grid-y,
.grid-x {
  position: absolute;
  pointer-events: none;
}

.grid-y {
  left: 0;
  right: 0;
  height: 0;
  border-top: 1px dashed var(--c-line);
}

.grid-y span {
  position: absolute;
  right: calc(100% + 0.4rem);
  transform: translateY(-50%);
  color: var(--c-muted);
  font-size: 0.68rem;
  font-variant-numeric: tabular-nums;
}

.grid-x {
  top: 0;
  bottom: 0;
  width: 0;
  border-left: 1px dashed var(--c-line);
}

.grid-x span {
  position: absolute;
  top: calc(100% + 0.3rem);
  transform: translateX(-50%);
  color: var(--c-muted);
  font-size: 0.68rem;
  font-variant-numeric: tabular-nums;
}

.x-title {
  color: var(--c-muted);
  font-size: 0.72rem;
  text-align: center;
}

.path {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
}

.path polyline {
  fill: none;
  stroke: var(--c-blue-soft);
  stroke-width: 2;
  stroke-linejoin: round;
}

.point {
  position: absolute;
  width: 0;
  height: 0;
}

.point i {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0.7rem;
  height: 0.7rem;
  transform: translate(-50%, 50%);
  border: 2px solid var(--c-blue);
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 0 2px #fff;
}

.point.is-active i {
  background: var(--c-blue);
}

.label {
  position: absolute;
  display: flex;
  flex-direction: column;
  color: var(--c-detail);
  font-size: 0.7rem;
  line-height: 1.25;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
}

.label b {
  color: var(--c-ink);
  font-size: 0.78rem;
}

.point.is-active .label {
  color: var(--c-ink);
  font-weight: 600;
}

.label .sub {
  color: var(--c-muted);
  font-weight: 400;
}

.label.is-right {
  left: 0.7rem;
}

.label.is-right,
.label.is-left {
  bottom: 0;
  transform: translateY(50%);
}

.label.is-left {
  right: 0.7rem;
  align-items: flex-end;
}

.label.is-above {
  bottom: 0.7rem;
  transform: translateX(-50%);
  align-items: center;
}

.label.is-below {
  top: 0.7rem;
  transform: translateX(-50%);
  align-items: center;
}
</style>
