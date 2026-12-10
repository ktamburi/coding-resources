<script setup lang="ts">
import ResourceCard from './ResourceCard.vue'
import type { ResourceSection } from '../types/resources'

defineProps<{
  section: ResourceSection
}>()
</script>

<template>
  <section class="resource-section">
    <div class="section-heading">
      <div>
        <span class="section-count">{{ section.resources.length }} {{ section.resources.length === 1 ? 'resource' : 'resources' }}</span>
        <h2>{{ section.title }}</h2>
      </div>
      <p class="section-description">{{ section.description }}</p>
    </div>
    <div class="resource-grid">
      <ResourceCard v-for="resource in section.resources" :key="resource.id" :resource="resource" />
    </div>
  </section>
</template>
