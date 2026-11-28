<script setup>
import SectionTitle from '@components/SectionTitle.vue'

defineProps({
  title: {
    type: String,
    default: ''
  }
})
</script>

<template>
  <div class="text-content">
    <SectionTitle v-if="title" :text="title" />

    <div class="text-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.text-body {
  color: var(--c-text);
  font-size: 0.98rem;
  line-height: 1.45;
}

.text-body :deep(:is(b, strong)) {
  color: var(--c-text);
  font-weight: 600;
}
</style>
