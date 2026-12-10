<script setup lang="ts">
import type { SectionOption } from '../types/resources'

defineProps<{ sections: SectionOption[]; tags: string[]; activeFiltersCount: number }>()
const searchTerm = defineModel<string>('searchTerm', { required: true })
const selectedSection = defineModel<string>('selectedSection', { required: true })
const selectedTag = defineModel<string>('selectedTag', { required: true })
const emit = defineEmits<{ reset: [] }>()
</script>

<template>
  <div class="filters" role="search" aria-label="Filter resources">
    <label class="filter-field search-field">
      <span>Search resources</span>
      <span class="search-box">
        <span class="magnifier" aria-hidden="true"></span>
        <input v-model="searchTerm" type="search" placeholder="Name, topic, or website" />
      </span>
    </label>
    <label class="filter-field section-filter">
      <span>Section</span>
      <span class="select-box">
        <select v-model="selectedSection" aria-label="Section">
          <option value="all">All sections</option>
          <option v-for="section in sections" :key="section.id" :value="section.id">{{ section.title }}</option>
        </select>
      </span>
    </label>
    <label class="filter-field">
      <span>Tag</span>
      <span class="select-box">
        <select v-model="selectedTag" aria-label="Tag">
          <option value="all">All tags</option>
          <option v-for="tag in tags" :key="tag" :value="tag">{{ tag }}</option>
        </select>
      </span>
    </label>
    <button v-if="activeFiltersCount" class="clear-button" @click="emit('reset')">Clear filters</button>
  </div>
</template>
