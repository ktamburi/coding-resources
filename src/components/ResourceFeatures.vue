<script setup lang="ts">
import { computed } from 'vue'
import type { ResourceItem } from '../types/resources'

const props = defineProps<{ resources: ResourceItem[]; sectionId: string }>()
interface FeaturePick {
  id: string
  art: string
  topic: string
  title: string
  symbol?: string
}

const sections: Record<string, FeaturePick[]> = {
  all: [
    { id: 'three-js', art: 'orb', topic: 'Creative coding', title: 'Build a world in 3D' },
    { id: 'learn-git-branching', art: 'branches', topic: 'Interactive lessons', title: 'Untangle a Git branch' },
    { id: 'algorithm-visualizer', art: 'queens', topic: 'Backtracking', title: 'Solve the N Queens puzzle' },
  ],
  'learning-coding': [
    { id: 'three-js', art: 'orb', topic: 'Creative coding', title: 'Build a world in 3D' },
    { id: 'react-bits', art: 'print', symbol: '✳', topic: 'Animation', title: 'Try a React effect' },
    { id: 'codedex', art: 'print', symbol: '>_', topic: 'Coding practice', title: 'Play through a coding lesson' },
  ],
  'github-resources': [
    { id: 'the-algorithms', art: 'print', symbol: '{ }', topic: 'Source code', title: 'Read an algorithm' },
    { id: 'developer-roadmap', art: 'branches', topic: 'Roadmaps', title: 'Plan a learning path' },
    { id: 'awesome-cheatsheets', art: 'print', symbol: '#', topic: 'Reference', title: 'Find a cheat sheet' },
  ],
  'science-updates': [
    { id: 'phys-org', art: 'orb', topic: 'Science news', title: 'Read the latest research news' },
    { id: 'hackaday', art: 'print', symbol: 'Ω', topic: 'Electronics', title: 'Explore hardware projects' },
    { id: 'hackster', art: 'print', symbol: '±', topic: 'Robotics', title: 'See what makers are building' },
  ],
  certifications: [
    { id: 'google-cybersecurity-certificate', art: 'print', symbol: '✓', topic: 'Cybersecurity', title: 'Start a security certificate' },
    { id: 'devops-institute', art: 'print', symbol: '∞', topic: 'DevOps', title: 'Explore DevOps certifications' },
    { id: 'edx-certificates', art: 'print', symbol: '≡', topic: 'Courses', title: 'Browse certificate programs' },
  ],
  'papers-books': [
    { id: 'acm-digital-library', art: 'print', symbol: '¶', topic: 'Research papers', title: 'Read computing research' },
    { id: 'free-programming-books', art: 'print', symbol: 'Aa', topic: 'Books', title: 'Find a free programming book' },
  ],
  'yt-channels-playlists': [
    { id: 'networkchuck', art: 'print', symbol: '▶', topic: 'Video tutorials', title: 'Try a networking project' },
    { id: 'david-bombal', art: 'branches', topic: 'Networking', title: 'Watch a network demo' },
    { id: 'youtube-playlist-pl3vm', art: 'print', symbol: '▷', topic: 'Playlist', title: 'Watch programming lessons' },
  ],
}
const features = computed(() => (sections[props.sectionId] ?? []).flatMap(pick => {
  const resource = props.resources.find(item => item.id === pick.id)
  if (!resource) return []
  const example = pick.art === 'queens' && resource.suggestedLinks?.find(link => link.title === 'N Queens problem')
  return [{ ...pick, url: example ? example.url : resource.url, source: resource.title }]
}))
</script>

<template>
  <section v-if="features.length" class="feature-spread" :class="{ 'feature-pair': features.length === 2 }" aria-label="Featured resources">
    <a v-for="feature in features" :key="feature.id" :class="['feature', feature.art]" :href="feature.url" target="_blank" rel="noreferrer">
      <div v-if="feature.art === 'orb'" class="orb-art" aria-hidden="true">
        <i v-for="angle in [0, 30, 60, 90, 120, 150]" :key="angle" :style="{ transform: 'rotateY(' + angle + 'deg)' }"></i>
      </div>
      <div v-if="feature.art === 'branches'" class="branch-art" aria-hidden="true"><i></i><i></i><i></i></div>
      <div v-if="feature.art === 'queens'" class="chess-art" aria-hidden="true">♛</div>
      <span v-if="feature.symbol" class="print-art" aria-hidden="true">{{ feature.symbol }}</span>
      <span class="feature-topic">{{ feature.topic }}</span>
      <h2>{{ feature.title }}</h2>
      <span class="feature-source">{{ feature.source }} <span aria-hidden="true">↗</span></span>
    </a>
  </section>
</template>
