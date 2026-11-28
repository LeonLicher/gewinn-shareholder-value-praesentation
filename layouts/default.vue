<script setup>
import { computed } from 'vue'
import { useSlideContext } from '@slidev/client'
import SlideLayout from '@components/SlideLayout.vue'

const { $frontmatter, $slidev } = useSlideContext()

const props = defineProps({
  frontmatter: { type: Object, default: undefined }
})
const frontmatter = computed(() => props.frontmatter || $frontmatter)
const chapterTitle = computed(() => {
  if (!frontmatter.value?.useChapterHeading) return undefined

  return $slidev.configs?.presentationInfo?.chapters?.find(
    chapter => chapter.number === frontmatter.value.chapter && chapter.showInOutline !== false
  )?.title
})
</script>

<template>
  <SlideLayout
    :title="chapterTitle ?? frontmatter?.title ?? ''"
    :subtitle="frontmatter?.subtitle || (chapterTitle ? frontmatter?.title : undefined)"
    :frontmatter="frontmatter"
  >
    <slot />
  </SlideLayout>
</template>
