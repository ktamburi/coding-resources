<script setup lang="ts">
import type { SectionOption } from '../types/resources'

defineProps<{
  sections: SectionOption[]
  selectedSection: string
  totalResources: number
}>()

const emit = defineEmits<{
  'update:selectedSection': [value: string]
}>()
</script>

<template>
  <aside class="section-nav hidden lg:block" aria-label="Sections">
    <h2>Sections</h2>
    <button :aria-pressed="selectedSection === 'all'" @click="emit('update:selectedSection', 'all')">
      All resources <span>{{ totalResources }}</span>
    </button>
    <button v-for="section in sections" :key="section.id" :aria-pressed="selectedSection === section.id"
      @click="emit('update:selectedSection', section.id)">
      {{ section.title }} <span>{{ section.filtered }}</span>
    </button>
  </aside>
</template>
