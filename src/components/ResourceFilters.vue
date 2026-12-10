<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'
import type { SectionOption } from '../types/resources'

defineProps<{ sections: SectionOption[]; tags: string[]; activeFiltersCount: number }>()
const searchTerm = defineModel<string>('searchTerm', { required: true })
const selectedSection = defineModel<string>('selectedSection', { required: true })
const selectedTags = defineModel<string[]>('selectedTags', { required: true })
const emit = defineEmits<{ reset: [] }>()
const tagPicker = ref<HTMLDetailsElement | null>(null)

function closeTagsOutside(event: PointerEvent | FocusEvent) {
  const picker = tagPicker.value
  if (picker?.open && event.target instanceof Node && !picker.contains(event.target)) {
    picker.open = false
  }
}

function dismissTags() {
  if (tagPicker.value?.open) {
    tagPicker.value.open = false
    tagPicker.value.querySelector('summary')?.focus()
  }
}

onMounted(() => {
  document.addEventListener('pointerdown', closeTagsOutside)
  document.addEventListener('focusin', closeTagsOutside)
})
onBeforeUnmount(() => {
  document.removeEventListener('pointerdown', closeTagsOutside)
  document.removeEventListener('focusin', closeTagsOutside)
})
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
    <div class="filter-field">
      <span id="tag-label">Tags</span>
      <details ref="tagPicker" class="tag-picker" @keydown.esc="dismissTags">
        <summary class="select-box" aria-labelledby="tag-label tag-summary">
          <span id="tag-summary">{{ selectedTags.length > 1 ? selectedTags.length + ' selected' : selectedTags[0] || 'All tags' }}</span>
        </summary>
        <fieldset class="tag-options">
          <legend class="sr-only">Match all selected tags</legend>
          <p aria-hidden="true">Match all selected tags</p>
          <label v-for="tag in tags" :key="tag">
            <input v-model="selectedTags" type="checkbox" :value="tag" />
            {{ tag }}
          </label>
        </fieldset>
      </details>
    </div>
    <button v-if="activeFiltersCount" class="clear-button" @click="emit('reset')">Clear filters</button>
  </div>
</template>
