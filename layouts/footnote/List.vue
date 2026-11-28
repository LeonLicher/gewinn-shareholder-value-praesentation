<script setup>
import { inject, computed } from 'vue'
import { useSlideContext } from '@slidev/client'
import Item from './Item.vue'

const { $frontmatter } = useSlideContext()
const footnotes = inject('footnotes', { value: [] })

// Slidev hands the frontmatter over as a plain reactive object, not a ref.
const frontmatter = computed(() => $frontmatter?.value ?? $frontmatter ?? {})

// `source` in the slide frontmatter names where the whole slide's figures come from.
const source = computed(() => frontmatter.value.source || '')

const allFootnotes = computed(() => {
  const staticFootnotes = (frontmatter.value.footnotes || []).map((text, index) => ({
    number: index + 1,
    text
  }))
  const dynamicFootnotes = footnotes.value.map(item => ({
    number: staticFootnotes.length + item.number,
    text: item.text
  }))
  return [...staticFootnotes, ...dynamicFootnotes]
})
</script>

<template>
  <div v-if="source || allFootnotes.length > 0" class="footnote-list">
    <p v-if="source" class="slide-source">Quelle: {{ source }}</p>
    <Item v-for="item in allFootnotes" :key="item.number" :number="item.number" :text="item.text" />
  </div>
</template>

<style scoped>
.footnote-list {
  display: flex;
  flex-direction: column;
  gap: 1px;
}

/* Short rule above the block, as in a printed footnote. */
.footnote-list::before {
  content: '';
  width: 25%;
  margin-bottom: 5px;
  border-top: 1px solid rgb(247 150 70 / 0.5);
}

.slide-source {
  margin: 0;
  color: #4b5563;
  font-size: 9px;
  line-height: 1.3;
}
</style>
