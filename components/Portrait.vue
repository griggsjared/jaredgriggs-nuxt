<script setup lang="ts">
defineProps<{
  name: string
}>()
</script>

<template>
  <div class="border-4 border-green p-1 bg-surface shadow-[0_0_18px_rgba(122,204,92,0.25)]">
    <div class="overflow-hidden">
      <NuxtImg
        src="images/portrait.jpg"
        class="block w-full h-full object-cover"
        :alt="'Portrait of ' + name"
        loading="eager"
        width="240"
        height="304"
      />
    </div>
  </div>
</template>
