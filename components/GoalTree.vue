<script setup>
import { computed } from 'vue'

const props = defineProps({
  // { title, text?, kicker? } – the top goal.
  root: {
    type: Object,
    required: true
  },
  // Metrics of the top goal: [{ label, start?, target? }]. Columns without values are hidden.
  rootMetrics: {
    type: Array,
    default: () => []
  },
  // [{ title, kicker?, text?, metrics: [{ label, start?, target? }] }]
  goals: {
    type: Array,
    required: true
  },
  // Column headings of the metric rows.
  startLabel: {
    type: String,
    default: 'Ist P0'
  },
  targetLabel: {
    type: String,
    default: 'Ziel'
  }
})

const allMetrics = computed(() => [
  ...props.rootMetrics,
  ...props.goals.flatMap(g => g.metrics ?? [])
])
const showStart = computed(() => allMetrics.value.some(m => m.start != null))
const showTarget = computed(() => allMetrics.value.some(m => m.target != null))
const metricHeading = computed(() =>
  showStart.value || showTarget.value ? 'Messgröße' : 'Messgrößen'
)
</script>

<template>
  <figure class="goal-tree" role="img" :aria-label="`Zielhierarchie: ${root.title}`">
    <div class="root">
      <div class="head">
        <span v-if="root.kicker" class="kicker">{{ root.kicker }}</span>
        <span class="title is-root">{{ root.title }}</span>
        <span v-if="root.text" class="text" v-html="root.text" />
      </div>
      <table v-if="rootMetrics.length" class="metrics">
        <thead>
          <tr>
            <th>{{ metricHeading }}</th>
            <th v-if="showStart">{{ startLabel }}</th>
            <th v-if="showTarget">{{ targetLabel }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="m in rootMetrics" :key="m.label">
            <td v-html="m.label" />
            <td v-if="showStart" class="num" v-html="m.start ?? ''" />
            <td v-if="showTarget" class="target" v-html="m.target ?? ''" />
          </tr>
        </tbody>
      </table>
    </div>

    <div class="connector" :style="{ '--n': goals.length }" aria-hidden="true">
      <span v-for="goal in goals" :key="goal.title" />
    </div>

    <div class="children" :style="{ gridTemplateColumns: `repeat(${goals.length}, 1fr)` }">
      <div v-for="goal in goals" :key="goal.title" class="child">
        <div class="head is-centered">
          <span v-if="goal.kicker" class="kicker">{{ goal.kicker }}</span>
          <span class="title">{{ goal.title }}</span>
          <span v-if="goal.text" class="text" v-html="goal.text" />
        </div>
        <table class="metrics">
          <thead>
            <tr>
              <th>{{ metricHeading }}</th>
              <th v-if="showStart">{{ startLabel }}</th>
              <th v-if="showTarget">{{ targetLabel }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="m in goal.metrics" :key="m.label">
              <td v-html="m.label" />
              <td v-if="showStart" class="num" v-html="m.start ?? ''" />
              <td v-if="showTarget" class="target" v-html="m.target ?? ''" />
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </figure>
</template>

<style scoped>
.goal-tree {
  display: flex;
  flex-direction: column;
  margin: 0;
}

/* Top goal: text on the left, its metrics on the right, no frame. */
.root {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  align-items: end;
  gap: 2.5rem;
  width: 82%;
  margin: 0 auto;
  padding-bottom: 0.55rem;
  border-bottom: 2px solid var(--c-neutral);
}

.head {
  display: flex;
  flex-direction: column;
  gap: 0.12rem;
}

.head.is-centered {
  align-items: center;
  text-align: center;
  min-height: 4.1rem;
}

.kicker {
  color: var(--c-slate);
  font-size: 0.66rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

.title {
  color: var(--c-ink);
  font-size: 1.02rem;
  font-weight: 700;
  line-height: 1.25;
}

.title.is-root {
  color: var(--c-blue);
  font-size: 1.35rem;
}

.text {
  color: var(--c-detail);
  font-size: 0.78rem;
  line-height: 1.35;
}

.metrics {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.76rem;
  line-height: 1.3;
}

.metrics th {
  padding: 0 0 0.22rem;
  border-bottom: 1px solid var(--c-line);
  color: var(--c-slate);
  font-size: 0.64rem;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-align: right;
  text-transform: uppercase;
}

.metrics th:first-child {
  text-align: left;
}

.metrics td {
  padding: 0.26rem 0;
  border-bottom: 1px solid var(--c-line);
  color: var(--c-text);
  vertical-align: top;
}

.metrics tr:last-child td {
  border-bottom: 0;
}

.metrics td.num {
  padding-left: 0.6rem;
  text-align: right;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
  color: var(--c-detail);
}

.metrics td.target {
  padding-left: 0.6rem;
  text-align: right;
  white-space: nowrap;
  color: var(--c-blue);
  font-weight: 700;
}

/* Tree lines from the top goal to every sub-goal. */
.connector {
  position: relative;
  display: grid;
  grid-template-columns: repeat(var(--n), 1fr);
  height: 1.3rem;
}

.connector::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  width: 2px;
  height: 50%;
  background: var(--c-neutral);
  transform: translateX(-50%);
}

.connector::after {
  content: '';
  position: absolute;
  top: 50%;
  left: calc(50% / var(--n));
  right: calc(50% / var(--n));
  height: 2px;
  background: var(--c-neutral);
}

.connector span {
  position: relative;
}

.connector span::before {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  width: 2px;
  height: 50%;
  background: var(--c-neutral);
  transform: translateX(-50%);
}

.children {
  display: grid;
  gap: 2.25rem;
}

.child {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  padding-top: 0.3rem;
}
</style>
