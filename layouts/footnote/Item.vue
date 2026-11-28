<script setup>
defineProps({
  number: {
    type: Number,
    required: true
  },
  text: {
    type: String,
    default: ''
  }
})
</script>

<template>
  <p class="footnote-item">
    <span class="footnote-number">{{ number }}</span>
    <span>
      <slot>{{ text }}</slot>
    </span>
  </p>
</template>

<style scoped>
.footnote-item {
  display: flex;
  gap: 0.375rem;
  margin: 0;
  color: #4b5563;
  font-size: 9px;
  line-height: 1.3;
}

.footnote-number {
  color: var(--c-blue);
  font-variant-numeric: tabular-nums;
}
</style>
