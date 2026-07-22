<script setup lang="ts">

</script>

<template>
  <div class="relative h-full w-full antialiased font-mono text-foreground bg-background">
    <div class="scanlines fixed inset-0 z-0" aria-hidden="true"/>
    <div
class="fixed inset-0 z-0 pointer-events-none" aria-hidden="true"
      style="background: radial-gradient(ellipse at center, transparent 55%, rgba(0,0,0,0.55) 100%);"/>
    <div class="relative z-10 h-full w-full">
      <slot />
    </div>
  </div>
</template>
