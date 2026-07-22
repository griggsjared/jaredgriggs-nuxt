<script setup lang="ts">
defineProps<{
  name: string
  title?: string
}>()
</script>

<template>
  <div class="flex flex-col items-center gap-1">
    <h1 class="font-bold text-4xl sm:text-5xl text-green tracking-wide">{{ name }}</h1>
    <h2 v-if="title" class="text-xl sm:text-2xl text-blue tracking-widest">{{ title }}</h2>
  </div>
</template>
