<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold mb-8">Slot Games</h1>
    
    <!-- Playable Slot Machines -->
    <div class="grid grid-cols-1 gap-12 mb-12">
      <!-- Classic Slot Machine -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Lucky Spinner</h2>
        <ClientOnly>
          <GamesSlotMachine />
        </ClientOnly>
      </div>

      <!-- Sweet Bonanza -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Sweet Bonanza</h2>
        <ClientOnly>
          <GamesSweetBonanza />
        </ClientOnly>
      </div>

      <!-- Fruit Mania -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Fruit Mania</h2>
        <ClientOnly>
          <GamesFruitMania />
        </ClientOnly>
      </div>
    </div>
    
    <!-- Other Slot Games -->
    <h2 class="text-2xl font-bold mb-4">More Slots</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
      <div v-for="game in slotGames" 
        :key="game.name"
        class="group relative rounded-xl overflow-hidden cursor-pointer">
        <div class="aspect-[3/4]">
          <img :src="game.image" :alt="game.name" 
            class="w-full h-full object-cover transition-transform group-hover:scale-110" />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent flex flex-col justify-end p-4">
          <h3 class="text-lg font-bold mb-1">{{ game.name }}</h3>
          <p class="text-sm text-gray-300">{{ game.provider }}</p>
          <div class="mt-2">
            <span class="text-sm bg-accent/90 px-2 py-1 rounded">RTP {{ game.rtp }}%</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const slotGames = [
  {
    name: 'Starburst',
    provider: 'NetEnt',
    image: 'https://images.unsplash.com/photo-1605870445919-838d190e8e1b?auto=format&fit=crop&q=80',
    rtp: 96.1
  },
  {
    name: 'Book of Dead',
    provider: 'Play\'n GO',
    image: 'https://as6400825.ru/wp-content/uploads/2024/01/img1-4.jpg',
    rtp: 96.21
  },
  {
    name: 'Gonzo\'s Quest',
    provider: 'NetEnt',
    image: 'https://images.unsplash.com/photo-1636487658547-c05ee4cdc1ac?auto=format&fit=crop&q=80',
    rtp: 95.97
  },
  {
    name: 'Sweet Bonanza',
    provider: 'Pragmatic Play',
    image: 'https://avatars.mds.yandex.net/i?id=a0af0b31d83b9f86ab5de13ca48cb9a2_l-4982359-images-thumbs&n=13',
    rtp: 96.48
  },
  {
    name: 'Wolf Gold',
    provider: 'Pragmatic Play',
    image: 'https://avatars.mds.yandex.net/i?id=b8ce727f2b84a83e0e5a2093895c9bc5_l-5910407-images-thumbs&n=13',
    rtp: 96.01
  },
  {
    name: 'Reactoonz',
    provider: 'Play\'n GO',
    image: 'https://avatars.mds.yandex.net/i?id=0883e389da4c663a12aeb169418c0108_l-8339915-images-thumbs&n=13',
    rtp: 96.51
  },
  {
    name: 'Money Train 2',
    provider: 'Relax Gaming',
    image: 'https://avatars.mds.yandex.net/i?id=b0ad3444805d3de379be9b4a1520fbd8_l-9291521-images-thumbs&n=13',
    rtp: 96.4
  },
  {
    name: 'Gates of Olympus',
    provider: 'Pragmatic Play',
    image: 'https://avatars.mds.yandex.net/i?id=4f7ca09653c2b997982bb86b2d9f601a_l-6956651-images-thumbs&n=13',
    rtp: 96.5
  }
]
</script>