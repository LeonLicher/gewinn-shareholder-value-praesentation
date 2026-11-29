<script setup>
import { computed } from 'vue'

const props = defineProps({
  // [{ label, value, highlight?, total? }]. The first item opens the bridge,
  // every following value is added to the running sum, and an item with
  // `total: true` draws the running sum from zero.
  items: {
    type: Array,
    required: true
  },
  title: {
    type: String,
    default: ''
  },
  decimals: {
    type: Number,
    default: 2
  },
  labelWidth: {
    type: String,
    default: '11rem'
  }
})

const formatter = computed(
  () =>
    new Intl.NumberFormat('de-DE', {
      minimumFractionDigits: props.decimals,
      maximumFractionDigits: props.decimals
    })
)

const format = value => `${value < 0 ? '−' : ''}${formatter.value.format(Math.abs(value))}`

const steps = computed(() => {
  let running = 0
  return props.items.map((item, index) => {
    const from = item.total || index === 0 ? 0 : running
    const to = item.total ? running : running + item.value
    if (!item.total) running = to
    // A total may carry the reported value, so rounding in the steps does not
    // show up as a 0,01 difference to the source.
    const shown = item.total ? (item.value ?? to) : item.value
    let tone = 'neutral'
    if (item.total) tone = to < 0 ? 'accent' : 'primary'
    else if (item.highlight) tone = 'accent'
    else if (index === 0) tone = 'primary'
    return { ...item, from, to, tone, text: format(shown) }
  })
})

const domain = computed(() => {
  const edges = steps.value.flatMap(step => [step.from, step.to])
  const lo = Math.min(0, ...edges)
  const hi = Math.max(0, ...edges)
  return { lo, span: hi - lo || 1 }
})

const rows = computed(() =>
  steps.value.map(step => ({
    ...step,
    barStyle: {
      left: `${((Math.min(step.from, step.to) - domain.value.lo) / domain.value.span) * 100}%`,
      width: `${(Math.abs(step.to - step.from) / domain.value.span) * 100}%`
    }
  }))
)

const zero = computed(() => (-domain.value.lo / domain.value.span) * 100)

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${rows.value.map(row => `${row.label} ${row.text}`).join(', ')}`
)
</script>

<template>
  <figure class="waterfall" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title" class="chart-title">{{ title }}</figcaption>
    <div class="rows">
      <div
        v-for="row in rows"
        :key="row.label"
        class="row"
        :class="{ 'is-total': row.total, 'is-highlight': row.highlight }"
        :style="{ gridTemplateColumns: `${labelWidth} 1fr 3.6rem` }"
      >
        <span class="label">{{ row.label }}</span>
        <div class="track">
          <div class="zero" :style="{ left: `${zero}%` }" />
          <div
            class="bar"
            :class="`is-${row.tone}`"
            :style="row.barStyle"
            :title="`${row.label}: ${row.text}`"
          />
        </div>
        <span class="value">{{ row.text }}</span>
      </div>
    </div>
  </figure>
</template>

<style scoped>
.waterfall {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin: 0;
}

.rows {
  display: flex;
  flex-direction: column;
}

.row {
  display: grid;
  align-items: center;
  column-gap: 0.7rem;
  color: var(--c-text);
  font-size: 0.84rem;
  line-height: 1.25;
}

.row.is-total {
  margin-top: 0.2rem;
  border-top: 1.5px solid var(--c-ink);
  color: var(--c-ink);
  font-weight: 700;
}

.row.is-highlight {
  color: var(--c-ink);
  font-weight: 700;
}

.track {
  position: relative;
  height: 1.6rem;
}

.zero {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 1px;
  background: #9ca3af;
}

.bar {
  position: absolute;
  top: 0.3rem;
  bottom: 0.3rem;
  min-width: 2px;
  border-radius: 2px;
}

.bar.is-primary {
  background: var(--c-blue);
}

.bar.is-neutral {
  background: var(--c-neutral);
}

.bar.is-accent {
  background: var(--c-orange);
}

.value {
  text-align: right;
  font-variant-numeric: tabular-nums;
}
</style>
