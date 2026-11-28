<script setup>
defineProps({
  text: {
    type: String,
    default: ''
  }
})
</script>

<template>
  <h3 class="section-title">
    <slot>{{ text }}</slot>
  </h3>
</template>

<style scoped>
/* The larger sibling of .chart-title: same ink, same weight, one step up in size. */
.section-title {
  margin: 0 0 0.65rem;
  color: var(--c-ink);
  font-size: 1.06rem;
  font-weight: 700;
  line-height: 1.25;
  letter-spacing: -0.005em;
}
</style>
