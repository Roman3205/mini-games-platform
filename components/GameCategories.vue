<template>
  <section class="mb-12">
    <h2 class="text-3xl font-bold mb-8">Game Categories</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
      <div v-for="category in categories" 
        :key="category.name"
        class="group relative h-48 rounded-xl overflow-hidden cursor-pointer">
        <img :src="category.image" :alt="category.name" 
          class="w-full h-full object-cover transition-transform group-hover:scale-110" />
        <div class="absolute inset-0 bg-black/50 flex items-center justify-center">
          <h3 class="text-2xl font-bold">{{ category.name }}</h3>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const categories = [
  {
    name: 'Slot Games',
    image: 'https://www.egt.com/wp-content/uploads/2025/01/what-is-a-slot-machine.webp'
  },
  {
    name: 'Table Games',
    image: 'https://cdn.apartmenttherapy.info/image/upload/v1667575155/stock/custom%20stock/2022-11-custom-stock/games-0228-edit.jpg'
  },
  {
    name: 'Live Casino',
    image: 'https://www.intralot.com/images/Fit_802x493/files/IG_LiveCasino__CategoryPage-inside_.jpg'
  }
]
</script>