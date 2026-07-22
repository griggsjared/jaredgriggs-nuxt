<script setup lang="ts">
defineProps<{
  name: string
  title?: string
}>()
</script>

<template>
  <div class="flex flex-col items-center gap-1">
    <h1 class="font-bold text-4xl sm:text-5xl text-green tracking-wide">{{ name }}</h1>
    <h2 v-if="title" class="text-sm sm:text-2xl tracking-wide md:tracking-widest whitespace-nowrap">
      <span class="text-blue">role</span>
      <span class="text-dimmed2">=</span>
      <span class="text-yellow text-glow-yellow">"{{ title }}"</span><span
        class="inline-block w-[0.55em] h-[1em] ml-1 translate-y-[0.12em] bg-green animate-blink"
        aria-hidden="true" />
    </h2>
  </div>
</template>
