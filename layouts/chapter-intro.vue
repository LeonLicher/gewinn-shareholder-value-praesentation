<script setup>
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'
import SlideLayout from '@components/SlideLayout.vue'
import ChapterOutline from '@components/ChapterOutline.vue'

const { $frontmatter, $slidev } = useSlideContext()

const props = defineProps({
  frontmatter: { type: Object, default: undefined }
})
const frontmatter = computed(() => props.frontmatter || $frontmatter)
const currentChapter = computed(() => frontmatter.value.chapter || 1)

const info = $slidev.configs?.presentationInfo || {}
const title = computed(() => frontmatter.value.outlineTitle ?? info.title ?? '')
const subtitle = info.subtitle
</script>

<template>
  <SlideLayout :title="title" :subtitle="subtitle" :frontmatter="frontmatter">
    <ChapterOutline :chapter="currentChapter" :size="frontmatter.outlineSize" />
  </SlideLayout>
</template>
