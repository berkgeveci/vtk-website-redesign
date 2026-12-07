<script setup lang="ts">
import { computed, ref } from 'vue'
import { withBase } from 'vitepress'
import { showcases } from './showcases'

const selected = ref(0)
const featured = showcases.filter((item) => item.featured)
const story = computed(() => featured[selected.value])
const webgpu = '/whats-new/#web-rendering'
const backends = [
  { name: 'Metal', platform: 'macOS' },
  { name: 'Vulkan', platform: 'Linux' },
  { name: 'Direct3D 12', platform: 'Windows' }
]
const advances = [
  { title: 'A more natural Python API', text: 'Connect filters with an operator and work directly with named data arrays.', link: 'pythonic-vtk' },
  { title: 'VTK in the browser', text: 'Run compiled VTK pipelines in the browser with WebAssembly.', link: 'webassembly' },
  { title: 'GPU computing with Tack', text: 'Follow work on moving scientific data processing onto the GPU.', link: 'gpu-computing' }
]
</script>

<template>
  <main class="atlas">
    <section class="atlas-hero">
      <div class="atlas-wrap hero-layout">
        <div class="hero-copy">
          <a class="release-link" :href="withBase(webgpu)">Looking ahead to VTK 10 · WebGPU rendering</a>
          <h1>The Visualization<br>Toolkit<span>.</span></h1>
          <p>Open-source software for exploring scientific data. Turn simulations, scans, and measurements into images you can investigate.</p>
          <div class="hero-actions">
            <a class="atlas-button" :href="withBase('/showcases/')">Explore showcases</a>
            <a class="atlas-secondary" :href="withBase('/learn/')">Start using VTK</a>
          </div>
        </div>
        <figure class="hero-figure">
          <a :href="withBase(story.link)" class="figure-link">
            <img :src="withBase('/showcase/' + story.image)" :alt="story.alt" width="1100" height="860" fetchpriority="high">
            <span class="figure-caption" aria-live="polite">{{ story.title }}</span>
          </a>
        </figure>
        <div class="scene-selector" role="group" aria-label="Choose a featured visualization">
          <button v-for="(item, index) in featured" :key="item.link" :aria-pressed="index === selected" @click="selected = index">
            <span class="selector-mark" aria-hidden="true"></span>{{ item.domain }}
          </button>
          <a class="scene-all" :href="withBase('/showcases/')">See all showcases</a>
        </div>
      </div>
    </section>
    <section class="atlas-wrap atlas-section">
      <div class="section-heading"><h2>What’s new in VTK</h2><a :href="withBase('/whats-new/')">All developments</a></div>
      <div class="webgpu-feature">
        <div>
          <h3>WebGPU rendering</h3>
          <p>VTK brings modern GPU rendering to native desktop applications and to compatible browsers through VTK.wasm.</p>
          <a class="atlas-text-link" :href="withBase(webgpu)">Explore WebGPU in VTK</a>
        </div>
        <dl class="webgpu-backends" aria-label="Native graphics backends">
          <div v-for="backend in backends" :key="backend.name">
            <dt>{{ backend.platform }}</dt>
            <dd>{{ backend.name }}</dd>
          </div>
        </dl>
      </div>
      <div class="advance-grid">
        <a v-for="item in advances" :key="item.link" :href="withBase('/whats-new/#' + item.link)">
          <h3>{{ item.title }}</h3><p>{{ item.text }}</p>
        </a>
      </div>
    </section>
    <section class="atlas-band">
      <div class="atlas-wrap project-strip">
        <div><h2>Built on VTK</h2><p>ParaView uses VTK to explore simulations. 3D Slicer uses it to see inside the body. Both build on three decades of open-source visualization.</p></div>
        <a class="atlas-text-link" :href="withBase('/ecosystem/')">Explore the ecosystem</a>
      </div>
    </section>
  </main>
</template>
