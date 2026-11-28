<script setup>
import { useSlideContext } from '@slidev/client'
import SlideLayout from '@components/SlideLayout.vue'

const { $frontmatter, $slidev } = useSlideContext()
const { title, chapter, lead } = $frontmatter
const chapterTitle = $slidev.configs?.presentationInfo?.chapters?.find(
  chapterItem => chapterItem.number === chapter
)?.title
</script>

<template>
  <SlideLayout :title="chapterTitle">
    <div class="flex flex-1 flex-col justify-center">
      <div class="mb-5 h-1 w-16 bg-fh-orange" />
      <h2 class="text-[3.4rem] leading-[1.02] font-black text-fh-navy tracking-tight m-0">
        {{ title }}
      </h2>
      <p v-if="lead" class="text-xl text-gray-600 mt-3 mb-0">
        {{ lead }}
      </p>
    </div>
  </SlideLayout>
</template>
