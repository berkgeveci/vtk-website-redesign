<script setup lang="ts">
import DefaultTheme from 'vitepress/theme'
</script>

<template>
  <DefaultTheme.Layout>
    <template #layout-top>
      <div class="kitware-bar">
        <div class="atlas-wrap kitware-bar-inner">
          <a class="kitware-wordmark" href="https://www.kitware.com/">Kitware</a>
          <a href="https://www.kitware.com/support/">Professional VTK support</a>
        </div>
      </div>
    </template>
    <template #layout-bottom>
      <footer class="kitware-footer">
        <div class="atlas-wrap kitware-footer-inner">
          <div>
            <h2>Work with Kitware</h2>
            <p>VTK is developed by Kitware and an open-source community. Kitware offers professional support, training, and custom development for teams building with VTK.</p>
          </div>
          <nav aria-label="Kitware resources">
            <a href="https://www.kitware.com/support/">Professional support</a>
            <a href="https://www.kitware.com/training/">Training</a>
            <a href="https://www.kitware.com/contact/">Contact Kitware</a>
            <a href="https://www.kitware.com/privacy/">Privacy notice</a>
          </nav>
        </div>
      </footer>
    </template>
  </DefaultTheme.Layout>
</template>
