<script setup>
import { computed } from 'vue'

const props = defineProps({
  items: {
    type: Array,
    required: true
  },
  unit: {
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
  max: {
    type: Number,
    default: undefined
  },
  title: {
    type: String,
    default: ''
  },
  labelWidth: {
    type: String,
    default: '7.5rem'
  },
  size: {
    type: String,
    default: 'md',
    validator: v => ['md', 'lg'].includes(v)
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

const domain = computed(() => {
  const values = props.items.map(item => item.value)
  const lo = Math.min(0, ...values)
  const hi = Math.max(0, props.max ?? -Infinity, ...values)
  return { lo, span: hi - lo || 1 }
})

const zero = computed(() => (-domain.value.lo / domain.value.span) * 100)
const hasHighlight = computed(() => props.items.some(item => item.highlight))
const hasNegative = computed(() => props.items.some(item => item.value < 0))

const bars = computed(() =>
  props.items.map(item => {
    const width = (Math.abs(item.value) / domain.value.span) * 100
    const negative = item.value < 0
    const left = negative ? zero.value - width : zero.value
    return {
      ...item,
      negative,
      muted: hasHighlight.value && !item.highlight,
      text: `${format(item.value)}${props.unit ? ` ${props.unit}` : ''}`,
      barStyle: { left: `${left}%`, width: `${width}%` },
      valueStyle: negative
        ? { right: `${100 - left}%`, paddingRight: '0.45rem' }
        : { left: `${left + width}%`, paddingLeft: '0.45rem' }
    }
  })
)

// Room for the value label next to the longest bar.
const valueRoom = computed(() => {
  const longest = Math.max(...bars.value.map(bar => bar.text.length))
  return `${(longest * (props.size === 'lg' ? 0.56 : 0.5) + 0.7).toFixed(2)}rem`
})

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${bars.value.map(bar => `${bar.label} ${bar.text}`).join(', ')}`
)
</script>

<template>
  <figure class="bar-chart" :class="`is-${size}`" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title" class="chart-title">{{ title }}</figcaption>
    <div class="bar-rows">
      <div
        v-for="bar in bars"
        :key="bar.label"
        class="bar-row"
        :style="{ gridTemplateColumns: `${labelWidth} 1fr` }"
      >
        <div class="bar-label" :class="{ 'is-muted': bar.muted }">
          {{ bar.label }}
          <span v-if="bar.sub" class="bar-sub">{{ bar.sub }}</span>
        </div>
        <div
          class="bar-track"
          :style="{ paddingRight: valueRoom, paddingLeft: hasNegative ? valueRoom : '0' }"
        >
          <div class="bar-inner">
            <div class="bar-zero" :style="{ left: `${zero}%` }" />
            <div
              class="bar"
              :class="{ 'is-negative': bar.negative, 'is-muted': bar.muted }"
              :style="bar.barStyle"
              :title="`${bar.label}: ${bar.text}`"
            />
            <span class="bar-value" :class="{ 'is-muted': bar.muted }" :style="bar.valueStyle">{{
              bar.text
            }}</span>
          </div>
        </div>
      </div>
    </div>
  </figure>
</template>

<style scoped>
.bar-chart {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin: 0;
  --bar-height: 1.15rem;
  --row-gap: 0.5rem;
  --label-size: 0.84rem;
  --value-size: 0.82rem;
}

.bar-chart.is-lg {
  --bar-height: 1.9rem;
  --row-gap: 0.85rem;
  --label-size: 0.95rem;
  --value-size: 0.95rem;
}

.bar-rows {
  display: flex;
  flex-direction: column;
}

.bar-row {
  display: grid;
  align-items: center;
  column-gap: 0.7rem;
}

.bar-label {
  display: flex;
  flex-direction: column;
  color: var(--c-ink);
  font-size: var(--label-size);
  font-weight: 600;
  line-height: 1.2;
}

.bar-label.is-muted {
  color: var(--c-muted);
  font-weight: 500;
}

.bar-sub {
  color: var(--c-muted);
  font-size: 0.82em;
  font-weight: 400;
}

.bar-inner {
  position: relative;
  height: calc(var(--bar-height) + var(--row-gap));
}

.bar-zero {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 1px;
  background: #9ca3af;
}

.bar {
  position: absolute;
  top: calc(var(--row-gap) / 2);
  bottom: calc(var(--row-gap) / 2);
  border-radius: 0 3px 3px 0;
  background: var(--c-blue);
}

.bar.is-negative {
  border-radius: 3px 0 0 3px;
  background: var(--c-orange);
}

.bar.is-muted {
  background: var(--c-neutral);
}

.bar-value {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  color: var(--c-ink);
  font-size: var(--value-size);
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}

.bar-value.is-muted {
  color: #4b5563;
  font-weight: 500;
}
</style>
