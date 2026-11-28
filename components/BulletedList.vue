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
  <div>
    <SectionTitle v-if="title" :text="title" />

    <ul class="clean-list">
      <slot />
    </ul>
  </div>
</template>
