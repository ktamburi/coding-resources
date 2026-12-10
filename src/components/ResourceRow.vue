<script setup lang="ts">
import type { ResourceItem } from '../types/resources'
import { getHostname } from '../utils/url'

defineProps<{
  resource: ResourceItem
}>()
</script>

<template>
  <article class="resource-row">
    <div>
      <h3><a :href="resource.url" target="_blank" rel="noreferrer">{{ resource.title }} <span aria-hidden="true">↗</span></a></h3>
      <span class="source-name">{{ getHostname(resource.url) }}</span>
    </div>
    <div class="resource-details">
      <p>{{ resource.description }}</p>
      <div v-if="resource.suggestedLinks?.length" class="related-links" aria-label="Suggested links">
        <a v-for="link in resource.suggestedLinks" :key="link.url" :href="link.url" target="_blank" rel="noreferrer">{{ link.title }} ↗</a>
      </div>
    </div>
    <ul class="row-tags" aria-label="Tags"><li v-for="tag in resource.tags" :key="tag">{{ tag }}</li></ul>
  </article>
</template>
