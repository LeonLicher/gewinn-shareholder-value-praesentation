<script setup>
import { computed, getCurrentInstance, provide } from 'vue'
import { useSlideContext } from '@slidev/client'
import Title from '@layouts/Title.vue'
import Logo from '@layouts/Logo.vue'
import Footer from '@layouts/Footer.vue'
import FootnoteList from '@layouts/footnote/List.vue'
import { provideFootnotes } from '@composables/useFootnotes'

const props = defineProps({
  title: {
    type: String,
    default: ''
  },
  subtitle: {
    type: String,
    default: undefined
  },
  frontmatter: {
    type: Object,
    default: undefined
  },
  // Limits the body to the width left of the FH logo, for text-heavy slides.
  narrow: {
    type: Boolean,
    default: false
  }
})

const { $frontmatter, $slidev } = useSlideContext()
const frontmatter = computed(() => props.frontmatter || $frontmatter)

const instance = getCurrentInstance()
const { register, footnotes } = provideFootnotes(instance)
provide('registerFootnote', register)
provide('footnotes', footnotes)
</script>

<template>
  <div class="slide-padding-x h-full flex flex-col pt-3 pb-4 bg-white relative">
    <div class="flex justify-between items-start mb-2">
      <Title :title="props.title" :subtitle="props.subtitle" />
      <Logo />
    </div>

    <Divider :length="100" color="border-fh-orange" thickness="border-t-2" class="mb-3" />

    <div
      class="flex-1 py-3.5 flex flex-col gap-4 overflow-hidden"
      :class="{
        'max-w-[79%]': props.narrow,
        'slide-body-centered': frontmatter?.centerContent === true
      }"
    >
      <slot />
    </div>

    <FootnoteList :divider-length="25" />

    <Footer
      :presentation="frontmatter?.presentation"
      :chapter="frontmatter?.chapter ? String(frontmatter.chapter) : undefined"
      :section="frontmatter?.section"
      :current-page="$slidev?.nav.currentPage"
    />
  </div>
</template>

<style scoped>
.slide-body-centered {
  justify-content: safe center;
}
</style>
