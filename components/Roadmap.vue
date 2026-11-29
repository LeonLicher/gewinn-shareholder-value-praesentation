<script setup>
import { computed } from 'vue'

const props = defineProps({
  // Column labels, e.g. ['P0', 'P1', 'P2', 'P3'].
  periods: {
    type: Array,
    required: true
  },
  // [{ label, sub?, items: [{ from, to?, text, sub?, tone?: 'primary' | 'soft' | 'accent' | 'neutral' }] }]
  // `from`/`to` are period indices (inclusive); `to` defaults to `from`.
  rows: {
    type: Array,
    required: true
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

const columns = computed(() => `${props.labelWidth} repeat(${props.periods.length}, 1fr)`)

const placed = computed(() =>
  props.rows.map((row, r) => ({
    ...row,
    line: r + 2,
    items: row.items.map(item => ({
      ...item,
      tone: item.tone ?? 'primary',
      style: {
        gridRow: r + 2,
        gridColumn: `${item.from + 2} / ${(item.to ?? item.from) + 3}`
      }
    }))
  }))
)
</script>

<template>
  <figure class="roadmap" role="img" :aria-label="title || 'Zeitstrahl'">
    <figcaption v-if="title" class="chart-title">{{ title }}</figcaption>
    <div class="grid" :style="{ gridTemplateColumns: columns }">
      <span
        v-for="(period, p) in periods"
        :key="period"
        class="period"
        :style="{ gridRow: 1, gridColumn: p + 2 }"
        >{{ period }}</span
      >
      <template v-for="row in placed" :key="row.label">
        <div class="row-label" :style="{ gridRow: row.line, gridColumn: 1 }">
          <b>{{ row.label }}</b>
          <span v-if="row.sub" class="row-sub">{{ row.sub }}</span>
        </div>
        <div class="row-rule" :style="{ gridRow: row.line, gridColumn: `2 / -1` }" />
        <div
          v-for="item in row.items"
          :key="item.text"
          class="item"
          :class="`is-${item.tone}`"
          :style="item.style"
        >
          <span class="item-text" v-html="item.text" />
          <span v-if="item.sub" class="item-sub" v-html="item.sub" />
        </div>
      </template>
    </div>
  </figure>
</template>

<style scoped>
.roadmap {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  margin: 0;
}

.grid {
  display: grid;
  column-gap: 0.3rem;
  row-gap: 0.45rem;
  align-items: stretch;
}

.period {
  padding-bottom: 0.2rem;
  border-bottom: 1px solid var(--c-ink);
  color: var(--c-slate);
  font-size: 0.78rem;
  font-weight: 700;
  text-align: center;
}

.row-label {
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding-right: 0.5rem;
  line-height: 1.2;
}

.row-label b {
  color: var(--c-ink);
  font-size: 0.84rem;
  font-weight: 700;
}

.row-sub {
  color: var(--c-muted);
  font-size: 0.68rem;
}

.row-rule {
  align-self: center;
  height: 1px;
  background: var(--c-line);
}

.item {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 0.3rem 0.5rem;
  border-radius: 4px;
  line-height: 1.22;
}

.item.is-primary {
  background: var(--c-blue);
  color: #fff;
}

.item.is-soft {
  background: var(--c-blue-soft);
  color: var(--c-ink);
}

.item.is-accent {
  background: var(--c-orange);
  color: var(--c-ink);
}

.item.is-neutral {
  background: var(--c-line);
  color: var(--c-ink);
}

.item-text {
  font-size: 0.74rem;
  font-weight: 700;
}

.item-sub {
  font-size: 0.66rem;
  opacity: 0.9;
}
</style>
