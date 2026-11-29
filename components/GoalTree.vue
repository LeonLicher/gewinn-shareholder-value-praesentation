<script setup>
defineProps({
  // { title, text?, kicker? } – the top goal.
  root: {
    type: Object,
    required: true
  },
  // Metrics of the top goal, shown inside the root box:
  // [{ label, plan?, actual, tone?: 'negative' }]
  rootMetrics: {
    type: Array,
    default: () => []
  },
  // [{ title, kicker?, text?, metrics: [{ label, plan?, actual, tone? }] }]
  goals: {
    type: Array,
    required: true
  },
  // Column headings of the metric rows.
  planLabel: {
    type: String,
    default: 'Plan'
  },
  actualLabel: {
    type: String,
    default: 'Ist P3'
  }
})
</script>

<template>
  <figure class="goal-tree" role="img" :aria-label="`Zielhierarchie: ${root.title}`">
    <div class="node is-root">
      <div class="node-head">
        <span v-if="root.kicker" class="kicker">{{ root.kicker }}</span>
        <span class="node-title">{{ root.title }}</span>
        <span v-if="root.text" class="node-text" v-html="root.text" />
      </div>
      <table v-if="rootMetrics.length" class="metrics is-wide">
        <thead>
          <tr>
            <th>Messgröße</th>
            <th>{{ planLabel }}</th>
            <th>{{ actualLabel }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="m in rootMetrics" :key="m.label">
            <td v-html="m.label" />
            <td class="num" v-html="m.plan ?? '–'" />
            <td class="num is-actual" :class="m.tone && `is-${m.tone}`" v-html="m.actual" />
          </tr>
        </tbody>
      </table>
    </div>

    <div class="connector" :style="{ '--n': goals.length }" aria-hidden="true">
      <span v-for="goal in goals" :key="goal.title" />
    </div>

    <div class="children" :style="{ gridTemplateColumns: `repeat(${goals.length}, 1fr)` }">
      <div v-for="goal in goals" :key="goal.title" class="node">
        <div class="node-head">
          <span v-if="goal.kicker" class="kicker">{{ goal.kicker }}</span>
          <span class="node-title">{{ goal.title }}</span>
          <span v-if="goal.text" class="node-text" v-html="goal.text" />
        </div>
        <table class="metrics">
          <thead>
            <tr>
              <th>Messgröße</th>
              <th>{{ planLabel }}</th>
              <th>{{ actualLabel }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="m in goal.metrics" :key="m.label">
              <td v-html="m.label" />
              <td class="num" v-html="m.plan ?? '–'" />
              <td class="num is-actual" :class="m.tone && `is-${m.tone}`" v-html="m.actual" />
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

.node {
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
  padding: 0.6rem 0.8rem 0.55rem;
  border: 1px solid var(--c-line);
  border-top: 3px solid var(--c-slate);
  border-radius: 6px;
  background: #fff;
}

.node.is-root {
  flex-direction: row;
  align-items: flex-start;
  gap: 2rem;
  border-top-color: var(--c-blue);
  background: var(--c-tint);
}

.node.is-root .node-head {
  flex: 0 0 34%;
}

.node-head {
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.kicker {
  color: var(--c-slate);
  font-size: 0.66rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.node-title {
  color: var(--c-ink);
  font-size: 1rem;
  font-weight: 700;
  line-height: 1.25;
}

.node-text {
  color: var(--c-detail);
  font-size: 0.76rem;
  line-height: 1.35;
}

.metrics {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.74rem;
  line-height: 1.3;
}

.metrics.is-wide {
  flex: 1;
}

.metrics th {
  padding: 0 0 0.2rem;
  border-bottom: 1px solid var(--c-line);
  color: var(--c-slate);
  font-size: 0.66rem;
  font-weight: 600;
  text-align: right;
}

.metrics th:first-child {
  text-align: left;
}

.metrics td {
  padding: 0.22rem 0;
  border-bottom: 1px solid var(--c-line);
  color: var(--c-text);
  vertical-align: top;
}

.metrics tr:last-child td {
  border-bottom: 0;
}

.metrics td.num {
  padding-left: 0.5rem;
  text-align: right;
  white-space: nowrap;
  font-variant-numeric: tabular-nums;
  color: var(--c-detail);
}

.metrics td.is-actual {
  color: var(--c-ink);
  font-weight: 700;
}

.metrics td.is-negative {
  color: var(--c-orange-ink);
}

/* Tree lines from the root to every child. */
.connector {
  position: relative;
  display: grid;
  grid-template-columns: repeat(var(--n), 1fr);
  height: 1.1rem;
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
  gap: 1rem;
}
</style>
