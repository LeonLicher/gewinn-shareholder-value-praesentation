<script setup>
import { computed } from 'vue'

const props = defineProps({
  // Each quadrant: [{ label, text? }] – `label` is the statement, `text` the evidence (HTML).
  strengths: { type: Array, default: () => [] },
  weaknesses: { type: Array, default: () => [] },
  opportunities: { type: Array, default: () => [] },
  threats: { type: Array, default: () => [] },
  // Optional subtitles under the quadrant names, e.g. the scope of the analysis.
  internalLabel: { type: String, default: 'intern' },
  externalLabel: { type: String, default: 'extern' }
})

const quadrants = computed(() => [
  {
    key: 'S',
    name: 'Stärken',
    scope: props.internalLabel,
    items: props.strengths,
    tone: 'positive'
  },
  {
    key: 'W',
    name: 'Schwächen',
    scope: props.internalLabel,
    items: props.weaknesses,
    tone: 'negative'
  },
  {
    key: 'O',
    name: 'Chancen',
    scope: props.externalLabel,
    items: props.opportunities,
    tone: 'positive'
  },
  { key: 'T', name: 'Risiken', scope: props.externalLabel, items: props.threats, tone: 'negative' }
])
</script>

<template>
  <div class="swot">
    <section v-for="q in quadrants" :key="q.key" class="quadrant" :class="`is-${q.tone}`">
      <header class="q-head">
        <span class="q-badge">{{ q.key }}</span>
        <span class="q-name">{{ q.name }}</span>
        <span class="q-scope">{{ q.scope }}</span>
      </header>
      <ul class="q-list">
        <li v-for="item in q.items" :key="item.label">
          <b v-html="item.label" />
          <span v-if="item.text" class="q-text" v-html="item.text" />
        </li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
.swot {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.6rem;
}

.quadrant {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  padding: 0.42rem 0.8rem 0.48rem;
  border-radius: 6px;
  border-left: 3px solid var(--c-blue);
  background: var(--c-tint);
}

.quadrant.is-negative {
  border-left-color: var(--c-orange);
  background: #fdf3ea;
}

.q-head {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.q-badge {
  display: grid;
  place-items: center;
  width: 1.3rem;
  height: 1.3rem;
  border-radius: 4px;
  background: var(--c-blue);
  color: #fff;
  font-size: 0.72rem;
  font-weight: 800;
}

.is-negative .q-badge {
  background: var(--c-orange-ink);
}

.q-name {
  color: var(--c-ink);
  font-size: 0.95rem;
  font-weight: 700;
}

.q-scope {
  margin-left: auto;
  color: var(--c-muted);
  font-size: 0.66rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.q-list {
  display: flex;
  flex-direction: column;
  gap: 0.22rem;
  margin: 0;
  padding: 0;
  list-style: none;
}

.q-list li {
  display: flex;
  flex-direction: column;
  margin: 0;
  padding: 0;
  line-height: 1.3;
}

.q-list b {
  color: var(--c-text);
  font-size: 0.8rem;
  font-weight: 600;
}

.q-text {
  color: var(--c-detail);
  font-size: 0.72rem;
}
</style>
