<script setup>
defineProps({
  // Small line above the title, e.g. "Option 1".
  kicker: {
    type: String,
    default: ''
  },
  title: {
    type: String,
    required: true
  },
  // [{ label, text }]
  items: {
    type: Array,
    default: () => []
  }
})
</script>

<template>
  <div class="option">
    <span v-if="kicker" class="option-kicker">{{ kicker }}</span>
    <h4 class="option-title">{{ title }}</h4>
    <dl class="option-items">
      <div v-for="item in items" :key="item.label">
        <dt>{{ item.label }}</dt>
        <dd>{{ item.text }}</dd>
      </div>
    </dl>
  </div>
</template>

<style scoped>
.option {
  display: flex;
  flex-direction: column;
  padding-top: 0.65rem;
  border-top: 2px solid var(--c-ink);
}

.option-kicker {
  color: var(--c-slate);
  font-size: 0.76rem;
  font-weight: 600;
  line-height: 1.3;
}

.option-title {
  margin: 0.1rem 0 0;
  color: var(--c-ink);
  font-size: 1.12rem;
  font-weight: 700;
  line-height: 1.25;
}

.option-items {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  margin: 0.8rem 0 0;
}

.option-items dt {
  color: var(--c-slate);
  font-size: 0.76rem;
  font-weight: 600;
  line-height: 1.3;
}

.option-items dd {
  margin: 0.05rem 0 0;
  color: var(--c-text);
  font-size: 0.92rem;
  line-height: 1.4;
}
</style>
