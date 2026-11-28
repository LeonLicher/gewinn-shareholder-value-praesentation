<script setup>
import OutlineBadge from './NumberBadge.vue'

defineProps({
  number: {
    type: [Number, String],
    required: true
  },
  size: {
    type: String,
    default: 'sm',
    validator: value => ['sm', 'md'].includes(value)
  },
  active: {
    type: Boolean,
    default: false
  },
  disabled: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div class="flex items-center gap-2.5">
    <OutlineBadge
      :number="number"
      :active="active"
      :disabled="disabled"
      :size="size"
      :class="{ 'outline-badge': size === 'md' }"
    />
    <span
      class="font-medium"
      :class="[
        size === 'md' ? 'text-[1.1875rem] leading-7' : 'text-lg',
        {
          'text-fh-orange': active,
          'text-gray-400': disabled,
          'text-fh-dark-blue': !active && !disabled
        }
      ]"
    >
      <slot />
    </span>
  </div>
</template>

<style scoped>
.outline-badge {
  width: 1.1875rem;
  height: 1.1875rem;
  font-size: 0.8rem;
  line-height: 1.1875rem;
}
</style>
