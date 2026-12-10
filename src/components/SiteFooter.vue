<script setup lang="ts">
const year = new Date().getFullYear()
const baseUrl = import.meta.env.BASE_URL
</script>

<template>
  <footer class="catalog-footer">
    <a class="portfolio-mark" href="https://klaudiatamburi.web.app/" target="_blank" rel="noopener noreferrer" aria-label="Klaudia Tamburi’s portfolio">KT</a>
    <div class="footer-credit">
      <p>© {{ year }} Klaudia Tamburi</p>
      <p>A personal collection of learning resources. Rights belong to their respective authors.</p>
    </div>
    <nav class="footer-socials" aria-label="Social links">
      <a
        class="footer-social"
        href="https://www.linkedin.com/in/klaudiatamburi/"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="LinkedIn"
      >
        <img
          class="block size-4 hover:opacity-80 sm:size-[22px]"
          :src="`${baseUrl}icons/social-linkedin.svg`"
          alt=""
          decoding="async"
        />
      </a>
      <a
        class="footer-social"
        href="https://github.com/ktamburi/coding-resources"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="GitHub"
      >
        <img
          class="block size-4 hover:opacity-80 sm:size-[22px]"
          :src="`${baseUrl}icons/social-github.svg`"
          alt=""
          decoding="async"
        />
      </a>
      <a
        class="footer-social"
        href="https://www.instagram.com/prettybluesoul/"
        target="_blank"
        rel="noopener noreferrer"
        aria-label="Instagram"
      >
        <img
          class="block size-4 hover:opacity-80 sm:size-[22px]"
          :src="`${baseUrl}icons/social-instagram.svg`"
          alt=""
          decoding="async"
        />
      </a>
    </nav>
  </footer>
</template>
