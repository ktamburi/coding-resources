<script setup lang="ts">
import ThemeSwitch from './ThemeSwitch.vue'

const baseUrl = import.meta.env.BASE_URL

defineProps<{ resources: number; sections: number }>()
</script>

<template>
  <header class="masthead">
    <div class="masthead-top">
      <img class="library-mark" :src="baseUrl + 'favicon.svg'" alt="" width="38" height="38" />
      <ThemeSwitch />
    </div>
    <h1>Coding <em>Resources</em></h1>
    <p class="masthead-meta">{{ resources }} resources <span aria-hidden="true">/</span> {{ sections }} sections</p>
    <div class="keyboard-art" aria-hidden="true">
      <div class="key-row">
        <span class="keycap key-braces">{ }</span>
        <span class="keycap key-code">&lt;/&gt;</span>
        <span class="keycap key-return">↵</span>
      </div>
    </div>
  </header>
</template>
