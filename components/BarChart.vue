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
        ? { right: `${100 - left}%`, paddingRight: '0.4rem' }
        : { left: `${left + width}%`, paddingLeft: '0.4rem' }
    }
  })
)

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${bars.value.map(bar => `${bar.label} ${bar.text}`).join(', ')}`
)
</script>

<template>
  <figure class="bar-chart" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title" class="bar-title">{{ title }}</figcaption>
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
      <div class="bar-track" :class="{ 'has-negative': hasNegative }">
        <div class="bar-inner">
          <div class="bar-zero" :style="{ left: `${zero}%` }" />
          <div
            class="bar"
            :class="{ 'is-negative': bar.negative, 'is-muted': bar.muted }"
            :style="bar.barStyle"
            :title="`${bar.label}: ${bar.text}`"
          />
          <span class="bar-value" :style="bar.valueStyle">{{ bar.text }}</span>
        </div>
      </div>
    </div>
  </figure>
</template>

<style scoped>
.bar-chart {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  margin: 0;
}

.bar-title {
  margin-bottom: 0.15rem;
  color: #4a6f94;
  font-size: 0.8rem;
  font-weight: 600;
}

.bar-row {
  display: grid;
  align-items: center;
  column-gap: 0.75rem;
}

.bar-label {
  display: flex;
  flex-direction: column;
  color: #10245e;
  font-size: 0.82rem;
  font-weight: 600;
  line-height: 1.2;
  text-align: right;
}

.bar-label.is-muted {
  color: #6b7280;
  font-weight: 500;
}

.bar-sub {
  color: #6b7280;
  font-size: 0.68rem;
  font-weight: 400;
}

.bar-track {
  padding-inline: 0.1rem 4.75rem;
}

.bar-track.has-negative {
  padding-left: 4.75rem;
}

.bar-inner {
  position: relative;
  height: 1.5rem;
}

.bar-zero {
  position: absolute;
  top: -0.2rem;
  bottom: -0.2rem;
  width: 1px;
  background: #9ca3af;
}

.bar {
  position: absolute;
  top: 0.2rem;
  bottom: 0.2rem;
  border-radius: 0 4px 4px 0;
  background: #0066b3;
}

.bar.is-negative {
  border-radius: 4px 0 0 4px;
  background: #f79646;
}

.bar.is-muted {
  background: #c5ccd6;
}

.bar-value {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  color: #10245e;
  font-size: 0.78rem;
  font-weight: 600;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
</style>
