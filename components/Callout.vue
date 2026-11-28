<script setup>
defineProps({
  title: {
    type: String,
    default: ''
  }
})
</script>

<template>
  <div class="callout">
    <span v-if="title" class="callout-title">{{ title }}</span>
    <div class="callout-body"><slot /></div>
  </div>
</template>

<style scoped>
.callout {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
  padding: 0.65rem 0.95rem 0.7rem;
  border-radius: 6px;
  background: var(--c-tint);
}

.callout-title {
  color: var(--c-blue);
  font-size: 0.78rem;
  font-weight: 700;
  line-height: 1.3;
}

.callout-body {
  color: var(--c-ink);
  font-size: 0.98rem;
  line-height: 1.42;
}
</style>
