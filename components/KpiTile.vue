<script setup>
defineProps({
  label: {
    type: String,
    required: true
  },
  value: {
    type: String,
    required: true
  },
  unit: {
    type: String,
    default: ''
  },
  note: {
    type: String,
    default: ''
  },
  tone: {
    type: String,
    default: 'default',
    validator: v => ['default', 'positive', 'negative'].includes(v)
  }
})
</script>

<template>
  <div class="kpi-tile" :class="`is-${tone}`">
    <span class="kpi-label">{{ label }}</span>
    <span class="kpi-value"
      >{{ value }}<span v-if="unit" class="kpi-unit">{{ unit }}</span></span
    >
    <span v-if="note" class="kpi-note" v-html="note" />
  </div>
</template>

<style scoped>
.kpi-tile {
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
  padding-top: 0.5rem;
  border-top: 1px solid var(--c-neutral);
}

.kpi-label {
  color: var(--c-slate);
  font-size: 0.76rem;
  font-weight: 600;
  line-height: 1.25;
}

.kpi-value {
  color: var(--c-ink);
  font-size: 1.7rem;
  font-weight: 800;
  line-height: 1.15;
  letter-spacing: -0.01em;
  font-variant-numeric: tabular-nums;
}

.kpi-tile.is-negative .kpi-value {
  color: var(--c-orange-ink);
}

.kpi-unit {
  margin-left: 0.3rem;
  font-size: 0.9rem;
  font-weight: 600;
  letter-spacing: 0;
}

.kpi-note {
  color: var(--c-muted);
  font-size: 0.76rem;
  line-height: 1.3;
}
</style>
