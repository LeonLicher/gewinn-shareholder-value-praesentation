<script setup>
import { computed } from 'vue'

const props = defineProps({
  // [{ label, value, tone?: 'primary' | 'soft' | 'accent' | 'neutral' }]
  segments: {
    type: Array,
    required: true
  },
  title: {
    type: String,
    default: ''
  },
  // Text on the right of the title row, usually the total.
  total: {
    type: String,
    default: ''
  },
  unit: {
    type: String,
    default: ''
  },
  decimals: {
    type: Number,
    default: 0
  },
  // Domain upper bound; defaults to the sum of the segments (or the marker).
  max: {
    type: Number,
    default: undefined
  },
  // Reference line across the bar: { value, label }.
  marker: {
    type: Object,
    default: undefined
  },
  // Adds each segment's share of the sum to the legend.
  share: {
    type: Boolean,
    default: false
  }
})

const formatter = computed(
  () =>
    new Intl.NumberFormat('de-DE', {
      minimumFractionDigits: props.decimals,
      maximumFractionDigits: props.decimals
    })
)

const sum = computed(() => props.segments.reduce((total, s) => total + s.value, 0))
const domain = computed(() => props.max ?? Math.max(sum.value, props.marker?.value ?? 0, 1))

const parts = computed(() =>
  props.segments.map((segment, index) => ({
    ...segment,
    tone: segment.tone ?? (index === 0 ? 'primary' : 'soft'),
    text: `${formatter.value.format(segment.value)}${props.unit ? ` ${props.unit}` : ''}`,
    share: Math.round((segment.value / (sum.value || 1)) * 100)
  }))
)

const markerLeft = computed(() => (props.marker ? (props.marker.value / domain.value) * 100 : 0))

const ariaLabel = computed(
  () =>
    `${props.title ? `${props.title}: ` : ''}${parts.value.map(p => `${p.label} ${p.text}`).join(', ')}`
)
</script>

<template>
  <figure class="split" role="img" :aria-label="ariaLabel">
    <figcaption v-if="title || total" class="split-head">
      <span class="chart-title">{{ title }}</span>
      <span v-if="total" class="split-total">{{ total }}</span>
    </figcaption>

    <div class="track" :class="{ 'has-marker': marker }">
      <div class="bar" :style="{ width: `${(sum / domain) * 100}%` }">
        <div
          v-for="part in parts"
          :key="part.label"
          class="segment"
          :class="`is-${part.tone}`"
          :style="{ flexGrow: part.value }"
          :title="`${part.label}: ${part.text}`"
        />
      </div>
      <div v-if="marker" class="marker" :style="{ left: `${markerLeft}%` }">
        <span class="marker-label" :class="{ 'is-right': markerLeft > 60 }">{{
          marker.label
        }}</span>
      </div>
    </div>

    <ul class="legend">
      <li v-for="part in parts" :key="part.label">
        <i :class="`is-${part.tone}`" />
        <span class="legend-label">{{ part.label }}</span>
        <b>{{ part.text }}</b>
        <span v-if="share" class="legend-share">{{ part.share }} %</span>
      </li>
    </ul>
  </figure>
</template>

<style scoped>
.split {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin: 0;
}

.split-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 0.75rem;
}

.split-total {
  color: var(--c-muted);
  font-size: 0.76rem;
  white-space: nowrap;
}

.track {
  position: relative;
}

.track.has-marker {
  margin-top: 1.25rem;
}

.bar {
  display: flex;
  gap: 2px;
  height: 1.5rem;
}

.segment {
  flex-basis: 0;
  min-width: 2px;
}

.segment:first-child {
  border-radius: 3px 0 0 3px;
}

.segment:last-child {
  border-radius: 0 3px 3px 0;
}

.is-primary {
  background: var(--c-blue);
}

.is-soft {
  background: var(--c-blue-soft);
}

.is-accent {
  background: var(--c-orange);
}

.is-neutral {
  background: var(--c-neutral);
}

.marker {
  position: absolute;
  top: -0.3rem;
  bottom: -0.3rem;
  width: 2px;
  margin-left: -1px;
  background: var(--c-ink);
  box-shadow: 0 0 0 1.5px #fff;
}

.marker-label {
  position: absolute;
  bottom: 100%;
  left: 0;
  padding-bottom: 0.15rem;
  color: var(--c-ink);
  font-size: 0.74rem;
  font-weight: 600;
  line-height: 1.2;
  white-space: nowrap;
}

.marker-label.is-right {
  right: 0;
  left: auto;
}

.legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.2rem 1.4rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.legend li {
  display: flex;
  align-items: baseline;
  gap: 0.4rem;
  margin: 0;
  color: var(--c-muted);
  font-size: 0.8rem;
  line-height: 1.3;
}

.legend i {
  align-self: center;
  width: 0.6rem;
  height: 0.6rem;
  border-radius: 2px;
}

.legend b {
  color: var(--c-ink);
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}

.legend-share {
  font-variant-numeric: tabular-nums;
}
</style>
