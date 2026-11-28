<script setup>
import SectionTitle from '@components/SectionTitle.vue'

defineProps({
  title: {
    type: String,
    default: ''
  },
  // Kept for existing slides; both sizes render the same.
  size: {
    type: String,
    default: 'sm',
    validator: value => ['sm', 'md'].includes(value)
  },
  start: {
    type: Number,
    default: 1
  }
})
</script>

<template>
  <div>
    <SectionTitle v-if="title" :text="title" />

    <ol class="clean-list is-numbered" :style="{ counterReset: `clean-item ${start - 1}` }">
      <slot />
    </ol>
  </div>
</template>
