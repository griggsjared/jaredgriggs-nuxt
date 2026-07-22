<script setup lang="ts">
const colors = [
  { name: "red", hex: "var(--color-red)" },
  { name: "orange", hex: "var(--color-orange)" },
  { name: "yellow", hex: "var(--color-yellow)" },
  { name: "green", hex: "var(--color-green)" },
  { name: "blue", hex: "var(--color-blue)" },
  { name: "magenta", hex: "var(--color-magenta)" },
] as const
</script>

<template>
  <div class="flex h-2 w-full max-w-xs overflow-hidden border border-dimmed5">
    <div
      v-for="c in colors"
      :key="c.name"
      :title="c.name"
      class="flex-1 h-full"
      :style="{ backgroundColor: c.hex }"
    />
  </div>
</template>