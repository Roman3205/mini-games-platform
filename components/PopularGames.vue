<template>
  <section class="mb-12">
    <h2 class="text-3xl font-bold mb-8">Popular Games</h2>
    <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
      <div
        v-for="game in games"
        :key="game.name"
        class="group relative rounded-xl overflow-hidden cursor-pointer"
      >
        <div class="aspect-[3/4]">
          <img
            :src="game.image"
            :alt="game.name"
            class="w-full h-full object-cover transition-transform group-hover:scale-110"
          />
        </div>
        <div
          class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent flex flex-col justify-end p-4"
        >
          <h3 class="text-lg font-bold mb-1">{{ game.name }}</h3>
          <p class="text-sm text-gray-300">{{ game.provider }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const games = [
  {
    name: "Starburst",
    provider: "NetEnt",
    image:
      "https://eidk95seyu2.exactdn.com/en/blog/wp-content/uploads/2024/01/Starburst.jpg?strip=all",
    rtp: 96.1,
  },
  {
    name: "Book of Dead",
    provider: "Play'n GO",
    image: "https://www.gameshub.com/wp-content/uploads/sites/5/2025/07/book-of-dead-slot-main-page-image.jpg",
    rtp: 96.21,
  },
  {
    name: "Gonzo's Quest",
    provider: "NetEnt",
    image:
      "https://tscom.imgix.net/08_thumb_v2_gonzosquest_82d5fe329a.png?auto=compress,format",
    rtp: 95.97,
  },
  {
    name: "Sweet Bonanza",
    provider: "Pragmatic Play",
    image:
      "https://www.sportsboom.co.uk/_next/image?url=https%3A%2F%2Fassets.sportsboom.com%2FSweet_Bonanza_Slot_Review_A_Sweet_Treat_With_a_High_RTP_That_s_Neat_a69c164d27.png&w=1920&q=75",
    rtp: 96.48,
  },
  {
    name: "Wolf Gold",
    provider: "Pragmatic Play",
    image:
      "https://avatars.mds.yandex.net/i?id=b8ce727f2b84a83e0e5a2093895c9bc5_l-5910407-images-thumbs&n=13",
    rtp: 96.01,
  },
  {
    name: "Reactoonz",
    provider: "Play'n GO",
    image:
      "https://avatars.mds.yandex.net/i?id=0883e389da4c663a12aeb169418c0108_l-8339915-images-thumbs&n=13",
    rtp: 96.51,
  },
  {
    name: "Money Train 2",
    provider: "Relax Gaming",
    image:
      "https://avatars.mds.yandex.net/i?id=b0ad3444805d3de379be9b4a1520fbd8_l-9291521-images-thumbs&n=13",
    rtp: 96.4,
  },
  {
    name: "Gates of Olympus",
    provider: "Pragmatic Play",
    image:
      "https://avatars.mds.yandex.net/i?id=4f7ca09653c2b997982bb86b2d9f601a_l-6956651-images-thumbs&n=13",
    rtp: 96.5,
  },
];
</script>
