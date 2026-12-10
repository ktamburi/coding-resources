<script setup lang="ts">
import { computed, ref } from 'vue'
import ResourceRow from './ResourceRow.vue'
import type { ResourceSection } from '../types/resources'

const props = defineProps<{
  preview: boolean
  section: ResourceSection
}>()
const previewSize = 5
const expanded = ref(false)
const visibleResources = computed(() => props.preview && !expanded.value
  ? props.section.resources.slice(0, previewSize)
  : props.section.resources)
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
    <div :id="section.id + '-index'" class="resource-index">
      <ResourceRow v-for="resource in visibleResources" :key="resource.id" :resource="resource" />
    </div>
    <button v-if="preview && section.resources.length > previewSize" class="index-toggle"
      :aria-expanded="expanded" :aria-controls="section.id + '-index'" @click="expanded = !expanded">
      {{ expanded ? 'Show fewer' : 'Show all ' + section.resources.length + ' resources' }}
    </button>
  </section>
</template>
