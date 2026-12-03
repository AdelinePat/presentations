<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

// Usage in a slide:  <ZoomImage src="/server-architecture-diagram.png" alt="..." height="380px" />
defineProps<{ src: string; alt?: string; height?: string }>()

const open = ref(false)
const fit = ref(false) // false = readable width (scroll), true = whole image fitted on screen

function onKey(event: KeyboardEvent) {
  if (event.key === 'Escape') open.value = false
}
onMounted(() => window.addEventListener('keydown', onKey))
onBeforeUnmount(() => window.removeEventListener('keydown', onKey))
</script>

<template>
  <figure class="zi-thumb" :style="{ height: height ?? '380px' }" @click="open = true" title="Click to enlarge">
    <img :src="src" :alt="alt ?? ''" />
    <figcaption>🔍 Click to enlarge</figcaption>
  </figure>

  <!-- Teleport: slides are scaled with CSS transforms, "fixed" would otherwise be relative to the slide -->
  <Teleport to="body">
    <div v-if="open" class="zi-overlay" @click.self="open = false">
      <div class="zi-bar">
        <button @click="fit = !fit">{{ fit ? 'Readable size' : 'Fit to screen' }}</button>
        <a :href="src" target="_blank" rel="noopener">Open in a new tab ↗</a>
        <button @click="open = false">Close (Esc)</button>
      </div>
      <div class="zi-scroll" @click.self="open = false">
        <img :src="src" :alt="alt ?? ''" :class="fit ? 'zi-fit' : 'zi-full'" @click="fit = !fit" />
      </div>
    </div>
  </Teleport>
</template>

<style scoped>
.zi-thumb {
  margin: 0;
  position: relative;
  cursor: zoom-in;
  background: white;
  border: 1px solid #dce7e3;
  border-radius: 14px;
  overflow: hidden;
  box-shadow: 0 10px 28px rgba(15, 107, 120, 0.12);
  transition: box-shadow 0.15s;
}
.zi-thumb:hover {
  box-shadow: 0 12px 32px rgba(15, 107, 120, 0.25);
}
.zi-thumb img {
  height: 100%;
  width: auto;
  display: block;
}
.zi-thumb figcaption {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 6px 8px;
  font-size: 10px;
  text-align: center;
  color: white;
  background: rgba(15, 107, 120, 0.9);
}
.zi-overlay {
  position: fixed;
  inset: 0;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  background: rgba(10, 30, 34, 0.92);
}
.zi-bar {
  display: flex;
  gap: 12px;
  justify-content: flex-end;
  align-items: center;
  padding: 10px 16px;
}
.zi-bar button,
.zi-bar a {
  background: white;
  color: #122d32;
  border: 0;
  border-radius: 8px;
  padding: 6px 12px;
  font-size: 13px;
  cursor: pointer;
  text-decoration: none;
}
.zi-scroll {
  flex: 1;
  overflow: auto;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 0 16px 24px;
}
.zi-full {
  width: min(1247px, 100%);
  height: auto;
  background: white;
  cursor: zoom-out;
}
.zi-fit {
  height: calc(100vh - 80px);
  width: auto;
  background: white;
  cursor: zoom-out;
}
</style>