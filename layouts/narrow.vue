<script setup>
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'
import SlideLayout from '@components/SlideLayout.vue'

const { $frontmatter } = useSlideContext()

const props = defineProps({
  frontmatter: { type: Object, default: undefined }
})
const frontmatter = computed(() => props.frontmatter || $frontmatter)
</script>

<template>
  <SlideLayout
    :title="frontmatter?.title || ''"
    :subtitle="frontmatter?.subtitle"
    :frontmatter="frontmatter"
    narrow
  >
    <slot />
  </SlideLayout>
</template>
