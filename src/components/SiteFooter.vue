<script setup lang="ts">
const year = new Date().getFullYear()
const baseUrl = import.meta.env.BASE_URL
</script>

<template>
  <footer class="catalog-footer">
    <div class="footer-credit">
      <p>© {{ year }} <a href="https://klaudiatamburi.web.app/" target="_blank" rel="noopener noreferrer" aria-label="Klaudia Tamburi’s portfolio">Klaudia Tamburi</a></p>
      <p>Resources belong to their authors.</p>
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
          class="block size-5"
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
          class="block size-5"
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
          class="block size-5"
          :src="`${baseUrl}icons/social-instagram.svg`"
          alt=""
          decoding="async"
        />
      </a>
    </nav>
  </footer>
</template>
