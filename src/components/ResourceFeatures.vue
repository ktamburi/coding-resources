<script setup lang="ts">
import { computed } from 'vue'
import type { ResourceItem } from '../types/resources'

const props = defineProps<{ resources: ResourceItem[] }>()
const picks = [
  { id: 'three-js', art: 'orb', topic: 'Creative coding', title: 'Build a world in 3D' },
  { id: 'learn-git-branching', art: 'branches', topic: 'Interactive lessons', title: 'Untangle a Git branch' },
  { id: 'algorithm-visualizer', art: 'queens', topic: 'Backtracking', title: 'Solve the N Queens puzzle' },
]
const features = computed(() => picks.flatMap(pick => {
  const resource = props.resources.find(item => item.id === pick.id)
  if (!resource) return []
  const example = pick.art === 'queens' && resource.suggestedLinks?.find(link => link.title === 'N Queens problem')
  return [{ ...pick, url: example ? example.url : resource.url, source: resource.title }]
}))
</script>

<template>
  <section class="feature-spread" aria-label="Featured resources">
    <a v-for="feature in features" :key="feature.id" :class="['feature', feature.art]" :href="feature.url" target="_blank" rel="noreferrer">
      <div v-if="feature.art === 'orb'" class="orb-art" aria-hidden="true">
        <i v-for="angle in [0, 30, 60, 90, 120, 150]" :key="angle" :style="{ transform: 'rotateY(' + angle + 'deg)' }"></i>
      </div>
      <div v-if="feature.art === 'branches'" class="branch-art" aria-hidden="true"><i></i><i></i><i></i></div>
      <div v-if="feature.art === 'queens'" class="chess-art" aria-hidden="true">♛</div>
      <span class="feature-topic">{{ feature.topic }}</span>
      <h2>{{ feature.title }}</h2>
      <span class="feature-source">{{ feature.source }} <span aria-hidden="true">↗</span></span>
    </a>
  </section>
</template>
