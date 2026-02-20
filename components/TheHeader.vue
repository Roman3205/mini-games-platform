<template>
  <header
    class="bg-dark/95 backdrop-blur-sm border-b border-gray-800 sticky top-0 z-50"
  >
    <nav class="container mx-auto px-4 py-4">
      <div class="flex items-center justify-between">
        <NuxtLink to="/" class="text-2xl font-bold text-accent">
          Lucky Casino
        </NuxtLink>

        <div class="hidden md:flex items-center space-x-8">
          <NuxtLink
            v-for="item in menuItems"
            :key="item.path"
            :to="item.path"
            class="text-gray-300 hover:text-white transition-colors"
          >
            {{ item.name }}
          </NuxtLink>
        </div>

        <div class="flex items-center space-x-4">
          <button
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors"
          >
            Sign In
          </button>
          <button
            class="px-4 py-2 bg-accent hover:bg-accent/90 rounded-lg transition-colors"
          >
            Register
          </button>
        </div>
      </div>
    </nav>
  </header>
</template>

<script setup>
const menuItems = [
  { name: "Slots", path: "/slots" },
  { name: "Table Games", path: "/table-games" },
];
</script>
