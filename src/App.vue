<script setup lang="ts">
import HeroSection from './components/HeroSection.vue'
import WhaleTypes from './components/WhaleTypes.vue'
import EvolutionTimeline from './components/EvolutionTimeline.vue'
</script>

<template>
  <main class="app-container">
    <HeroSection />
    <WhaleTypes />
    <EvolutionTimeline />
    
    <footer class="glass-panel footer-section">
      <div class="container">
        <p>&copy; 2026 Whale Explorer. Eksplorasi Keajaiban Lautan.</p>
      </div>
    </footer>
  </main>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.footer-section {
  padding: 3rem 0;
  text-align: center;
  border-radius: 0;
  border-left: none;
  border-right: none;
  border-bottom: none;
  margin-top: 0;
  color: var(--text-muted);
}
</style>
