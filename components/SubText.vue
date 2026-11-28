<template>
  <span class="subtext">
    <slot />
  </span>
</template>

<style scoped>
.subtext {
  display: block;
  width: 100%;
  margin-top: 0.18rem;
  color: var(--c-detail);
  font-size: 0.84rem;
  font-weight: 400;
  line-height: 1.42;
  text-wrap: pretty;
}
</style>
