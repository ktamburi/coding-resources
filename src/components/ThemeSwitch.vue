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
    {{ selectedTheme === 'dark' ? 'Light mode' : 'Dark mode' }}
  </button>
</template>
