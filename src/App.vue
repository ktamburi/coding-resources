<script setup lang="ts">
import { computed, ref } from 'vue'
import AppHeader from './components/AppHeader.vue'
import ResourceFeatures from './components/ResourceFeatures.vue'
import ResourceFilters from './components/ResourceFilters.vue'
import ResourceSection from './components/ResourceSection.vue'
import SectionSidebar from './components/SectionSidebar.vue'
import SiteFooter from './components/SiteFooter.vue'
import resourceCatalog from './data/resources.json'
import type { ResourceCatalog, ResourceItem } from './types/resources'
import { getHostname } from './utils/url'

const catalog = resourceCatalog as ResourceCatalog

const selectedSection = ref('all')
const selectedTags = ref<string[]>([])
const searchTerm = ref('')

const allResources = computed(() => catalog.sections.flatMap((section) => section.resources))

const allTags = computed(() => {
  const tags = new Set<string>()

  for (const resource of allResources.value) {
    for (const tag of resource.tags) {
      tags.add(tag)
    }
  }

  return [...tags].sort((left, right) => left.localeCompare(right))
})

const totalResources = computed(() => allResources.value.length)

const filteredSections = computed(() =>
  catalog.sections
    .filter((section) => selectedSection.value === 'all' || section.id === selectedSection.value)
    .map((section) => ({
      ...section,
      resources: section.resources.filter(matchesFilters),
    }))
    .filter((section) => section.resources.length > 0),
)

const sectionOptions = computed(() =>
  catalog.sections.map((section) => ({
    id: section.id,
    title: section.title,
    total: section.resources.length,
    filtered: section.resources.filter(matchesFilters).length,
  })),
)

const activeFiltersCount = computed(
  () =>
    Number(selectedSection.value !== 'all') +
    selectedTags.value.length +
    Number(searchTerm.value.trim().length > 0),
)

function matchesFilters(resource: ResourceItem) {
  const query = searchTerm.value.trim().toLowerCase()
  const suggestedLinkText =
    resource.suggestedLinks?.flatMap((link) => [link.title, link.url, getHostname(link.url)]) ?? []
  const haystack = [
    resource.title,
    resource.description,
    getHostname(resource.url),
    ...resource.tags,
    ...suggestedLinkText,
  ]
    .join(' ')
    .toLowerCase()

  return (
    (selectedTags.value.length === 0 || selectedTags.value.some(tag => resource.tags.includes(tag))) &&
    (query.length === 0 || haystack.includes(query))
  )
}

function resetFilters() {
  selectedSection.value = 'all'
  selectedTags.value = []
  searchTerm.value = ''
}
</script>

<template>
  <div class="page-frame">
    <AppHeader :resources="totalResources" :sections="catalog.sections.length" />
    <main class="catalog-layout">
      <SectionSidebar
        v-model:selected-section="selectedSection"
        :sections="sectionOptions"
        :total-resources="totalResources"
      />
      <section class="min-w-0" aria-label="Resource catalog">
        <ResourceFilters
          v-model:selected-section="selectedSection"
          v-model:search-term="searchTerm"
          v-model:selected-tags="selectedTags"
          :sections="sectionOptions"
          :tags="allTags"
          :active-filters-count="activeFiltersCount"
          @reset="resetFilters"
        />
        <ResourceFeatures v-if="!searchTerm.trim() && !selectedTags.length"
          :resources="allResources" :section-id="selectedSection" />
        <p v-if="activeFiltersCount" class="result-count" role="status">
          {{ filteredSections.reduce((sum, section) => sum + section.resources.length, 0) }} resources found
        </p>
        <div v-if="!filteredSections.length" class="empty-state">
          <h2>No matching resources</h2>
          <button class="clear-button" @click="resetFilters">Clear filters</button>
        </div>
        <ResourceSection v-for="section in filteredSections" :key="section.id" :section="section" :preview="!activeFiltersCount" />
      </section>
    </main>
    <SiteFooter />
  </div>
</template>
