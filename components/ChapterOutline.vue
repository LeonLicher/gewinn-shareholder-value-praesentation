<script setup>
import { useSlideContext } from '@slidev/client'
import Outline from './Outline.vue'
import OutlineItem from './OutlineItem.vue'

const props = defineProps({
  chapter: {
    type: Number,
    default: undefined
  }
})

const { $slidev } = useSlideContext()
const chapters = ($slidev.configs?.presentationInfo?.chapters ?? []).filter(
  chapterItem => chapterItem.showInOutline !== false
)
</script>

<template>
  <Outline role="list" aria-label="Kapitel">
    <OutlineItem
      v-for="chapterItem in chapters"
      :key="chapterItem.number"
      :number="chapterItem.number"
      :active="chapterItem.number === props.chapter"
      :disabled="props.chapter !== undefined && chapterItem.number > props.chapter"
      role="listitem"
      :aria-current="chapterItem.number === props.chapter ? 'step' : undefined"
    >
      {{ chapterItem.title }}
    </OutlineItem>
  </Outline>
</template>
