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
  padding: 0.55rem 0.8rem 0.6rem;
  border-left: 3px solid #0066b3;
  background: #f3f5f8;
}

.kpi-tile.is-negative {
  border-left-color: #f79646;
}

.kpi-label {
  color: #4a6f94;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-transform: uppercase;
}

.kpi-value {
  color: #10245e;
  font-size: 1.65rem;
  font-weight: 800;
  line-height: 1.15;
  font-variant-numeric: tabular-nums;
}

.kpi-unit {
  margin-left: 0.25rem;
  font-size: 0.95rem;
  font-weight: 600;
}

.kpi-note {
  color: #6b7280;
  font-size: 0.72rem;
  line-height: 1.3;
}
</style>
