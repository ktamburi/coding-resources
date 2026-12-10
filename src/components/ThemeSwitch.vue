<script setup lang="ts">
import { onMounted, ref } from 'vue'

type Theme = 'light' | 'dark'

const storageKey = 'codingResourcesTheme'
const selectedTheme = ref<Theme>('light')

function systemTheme(): Theme {
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light'
}

function readStoredTheme(): Theme {
  try {
    const stored = localStorage.getItem(storageKey)
    if (stored === 'light' || stored === 'dark') {
      return stored
    }
  } catch {
    // Ignore storage failures; the UI can still use the system preference.
  }

  return systemTheme()
}

function displayTheme(theme: Theme) {
  selectedTheme.value = theme
  document.documentElement.setAttribute('data-theme', theme)

  const icon = document.querySelector<HTMLLinkElement>('link[rel="icon"]')
  if (icon) icon.href = `${import.meta.env.BASE_URL}favicon.svg#${theme}`
}

function applyTheme(theme: Theme) {
  displayTheme(theme)
  try {
    localStorage.setItem(storageKey, theme)
  } catch {
    // Ignore storage failures.
  }
}

onMounted(() => {
  displayTheme(readStoredTheme())
})
</script>

<template>
  <button
    type="button"
    class="theme-toggle"
    :title="selectedTheme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode'"
    @click="applyTheme(selectedTheme === 'dark' ? 'light' : 'dark')"
  >
    <span class="sr-only">{{ selectedTheme === 'dark' ? 'Switch to light mode' : 'Switch to dark mode' }}</span>
    <svg viewBox="0 0 24 24" width="21" height="21" fill="none" stroke="currentColor"
      stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <template v-if="selectedTheme === 'dark'">
        <circle cx="12" cy="12" r="4" />
        <path d="M12 2v2m0 16v2M2 12h2m16 0h2M5 5l1.5 1.5m11 11L19 19M5 19l1.5-1.5m11-11L19 5" />
      </template>
      <path v-else d="M20 14.5A8.8 8.8 0 0 1 9.5 4a8.6 8.6 0 1 0 10.5 10.5Z" />
    </svg>
  </button>
</template>
