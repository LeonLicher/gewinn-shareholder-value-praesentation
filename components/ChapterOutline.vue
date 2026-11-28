<script setup>
import { useSlideContext } from '@slidev/client'
import Outline from './Outline.vue'
import OutlineItem from './OutlineItem.vue'

const props = defineProps({
  chapter: {
    type: Number,
    default: undefined
  },
  size: {
    type: String,
    default: 'sm'
  }
})

const { $slidev } = useSlideContext()
const chapters = ($slidev.configs?.presentationInfo?.chapters ?? []).filter(
  chapterItem => chapterItem.showInOutline !== false
)
</script>

<template>
  <Outline role="list" aria-label="Kapitel" :class="{ 'chapter-outline': props.size === 'md' }">
    <OutlineItem
      v-for="chapterItem in chapters"
      :key="chapterItem.number"
      :number="chapterItem.number"
      :size="props.size"
      :active="chapterItem.number === props.chapter"
      :disabled="props.chapter !== undefined && chapterItem.number > props.chapter"
      role="listitem"
      :aria-current="chapterItem.number === props.chapter ? 'step' : undefined"
    >
      {{ chapterItem.title }}
    </OutlineItem>
  </Outline>
</template>

<style scoped>
.chapter-outline {
  gap: 0.875rem;
}
</style>
