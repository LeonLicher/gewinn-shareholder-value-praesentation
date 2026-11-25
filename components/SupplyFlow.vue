<script setup>
import { computed } from 'vue'

const props = defineProps({
  source: {
    type: Object,
    required: true
  },
  targets: {
    type: Array,
    required: true
  },
  crossLinks: {
    type: Array,
    default: () => []
  }
})

const WIDTH = 640
const HEIGHT = 270
const SOURCE = { x: 8, y: 62, w: 178, h: 146 }
const TARGET = { x: 448, w: 184, h: 66 }

const maxVolume = computed(() => Math.max(...props.targets.map(t => t.volume || 0), 1))

const nodes = computed(() => {
  const count = props.targets.length
  const gap = count > 1 ? (HEIGHT - 8 - TARGET.h * count) / (count - 1) : 0
  return props.targets.map((target, index) => {
    const y = 4 + index * (TARGET.h + gap)
    const ty = y + TARGET.h / 2
    const sy = SOURCE.y + (SOURCE.h / (count + 1)) * (index + 1)
    const x1 = SOURCE.x + SOURCE.w
    const x2 = TARGET.x
    const mx = (x1 + x2) / 2
    return {
      ...target,
      y,
      ty,
      path: `M${x1} ${sy} C ${mx} ${sy}, ${mx} ${ty}, ${x2 - 4} ${ty}`,
      stroke: Math.max(2, ((target.volume || 0) / maxVolume.value) * 22),
      labelX: x2 - 12,
      labelY: ty,
      below: ty > sy + 1
    }
  })
})

const cross = computed(() =>
  props.crossLinks.map(link => {
    const from = nodes.value[link.from]
    const to = nodes.value[link.to]
    const x = TARGET.x + TARGET.w - 14
    return {
      ...link,
      x,
      y1: from.y + TARGET.h,
      y2: to.y - 3,
      labelY: (from.y + TARGET.h + to.y) / 2 + 4
    }
  })
)
</script>

<template>
  <svg
    class="supply-flow"
    :viewBox="`0 0 ${WIDTH} ${HEIGHT}`"
    role="img"
    :aria-label="`${source.title}: ${targets.map(t => `${t.title} ${t.value}`).join(', ')}`"
  >
    <defs>
      <marker
        id="supply-arrow"
        viewBox="0 0 10 10"
        refX="8"
        refY="5"
        markerWidth="5"
        markerHeight="5"
        orient="auto-start-reverse"
      >
        <path d="M0 0 L10 5 L0 10 z" fill="#4a6f94" />
      </marker>
    </defs>

    <g v-for="node in nodes" :key="`link-${node.title}`">
      <path :d="node.path" class="link" :stroke-width="node.stroke" />
      <text
        :x="node.labelX"
        :y="node.below ? node.labelY + node.stroke / 2 + 15 : node.labelY - node.stroke / 2 - 6"
        class="link-label"
      >
        {{ node.link }}
      </text>
      <text
        v-if="node.linkSub"
        :x="node.labelX"
        :y="node.below ? node.labelY + node.stroke / 2 + 29 : node.labelY + node.stroke / 2 + 13"
        class="link-sub"
      >
        {{ node.linkSub }}
      </text>
    </g>

    <rect :x="SOURCE.x" :y="SOURCE.y" :width="SOURCE.w" :height="SOURCE.h" rx="6" class="source" />
    <text :x="SOURCE.x + 14" :y="SOURCE.y + 30" class="source-title">{{ source.title }}</text>
    <text
      v-for="(line, index) in source.lines"
      :key="line"
      :x="SOURCE.x + 14"
      :y="SOURCE.y + 64 + index * 24"
      class="source-line"
      :class="{ 'is-total': index === source.lines.length - 1 }"
    >
      {{ line }}
    </text>

    <g v-for="node in nodes" :key="node.title">
      <rect :x="TARGET.x" :y="node.y" :width="TARGET.w" :height="TARGET.h" rx="6" class="target" />
      <text :x="TARGET.x + 12" :y="node.y + 20" class="target-title">{{ node.title }}</text>
      <text :x="TARGET.x + 12" :y="node.y + 42" class="target-value">{{ node.value }}</text>
      <text v-if="node.note" :x="TARGET.x + 12" :y="node.y + 58" class="target-note">
        {{ node.note }}
      </text>
    </g>

    <g v-for="link in cross" :key="`cross-${link.from}-${link.to}`">
      <line
        :x1="link.x"
        :y1="link.y1"
        :x2="link.x"
        :y2="link.y2"
        class="cross"
        marker-end="url(#supply-arrow)"
      />
      <text :x="link.x - 6" :y="link.labelY" class="cross-label">{{ link.label }}</text>
    </g>
  </svg>
</template>

<style scoped>
.supply-flow {
  width: 100%;
  height: auto;
  font-family: inherit;
}

.link {
  fill: none;
  stroke: #0066b3;
  stroke-opacity: 0.28;
}

.link-label {
  fill: #10245e;
  font-size: 12px;
  font-weight: 700;
  text-anchor: end;
}

.link-sub {
  fill: #6b7280;
  font-size: 10.5px;
  text-anchor: end;
}

.source {
  fill: #10245e;
}

.source-title {
  fill: #ffffff;
  font-size: 14px;
  font-weight: 800;
}

.source-line {
  fill: #dbe7f3;
  font-size: 12px;
}

.source-line.is-total {
  fill: #ffffff;
  font-weight: 700;
}

.target {
  fill: #f3f5f8;
  stroke: #dfe3ea;
}

.target-title {
  fill: #4a6f94;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

.target-value {
  fill: #10245e;
  font-size: 16px;
  font-weight: 800;
}

.target-note {
  fill: #6b7280;
  font-size: 10px;
}

.cross {
  stroke: #4a6f94;
  stroke-width: 1.5;
}

.cross-label {
  fill: #4a6f94;
  font-size: 10.5px;
  font-weight: 600;
  text-anchor: end;
}
</style>
