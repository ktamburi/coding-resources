<script setup lang="ts">
import ThemeSwitch from './ThemeSwitch.vue'

defineProps<{ resources: number; sections: number }>()
</script>

<template>
  <header class="masthead">
    <div class="masthead-top">
      <span class="library-mark" aria-hidden="true">&lt;/&gt;</span>
      <ThemeSwitch />
    </div>
    <h1>Coding <em>Resources</em></h1>
    <p class="masthead-meta">{{ resources }} resources <span aria-hidden="true">/</span> {{ sections }} sections</p>
    <div class="bookcase" aria-hidden="true">
      <i class="book violet"></i><i class="book ruled"></i><i class="book apricot"></i>
      <i class="book orchid"></i><i class="book sage"></i>
    </div>
  </header>
</template>
