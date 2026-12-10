<script setup lang="ts">
import ThemeSwitch from './ThemeSwitch.vue'

const baseUrl = import.meta.env.BASE_URL

defineProps<{ resources: number; sections: number }>()
</script>

<template>
  <header class="masthead">
    <img :src="baseUrl + 'favicon.svg#header'" alt="" width="40" height="40" />
    <h1>Coding <em>Resources</em></h1>
    <p class="masthead-meta">{{ resources }} resources · {{ sections }} sections</p>
    <ThemeSwitch />
  </header>
</template>
