<template>
  <div class="container mx-auto px-4 py-8">
    <h1 class="text-4xl font-bold mb-8">Table Games</h1>
    
    <!-- Playable Games -->
    <div class="grid grid-cols-1 gap-12 mb-12">
      <!-- Blackjack -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Blackjack</h2>
        <ClientOnly>
          <GamesBlackjack />
        </ClientOnly>
      </div>

      <!-- Poker -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Texas Hold'em Poker</h2>
        <ClientOnly>
          <GamesPoker />
        </ClientOnly>
      </div>

      <!-- Roulette -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Roulette</h2>
        <ClientOnly>
          <GamesRoulette />
        </ClientOnly>
      </div>

      <!-- Baccarat -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Baccarat</h2>
        <ClientOnly>
          <GamesBaccarat />
        </ClientOnly>
      </div>

      <!-- Craps -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Craps</h2>
        <ClientOnly>
          <GamesCraps />
        </ClientOnly>
      </div>

      <!-- Keno -->
      <div>
        <h2 class="text-2xl font-bold mb-4">Keno</h2>
        <ClientOnly>
          <GamesKeno />
        </ClientOnly>
      </div>
    </div>
    
    <!-- Other Table Games -->
    <h2 class="text-2xl font-bold mb-4">More Table Games</h2>
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <div v-for="game in tableGames" 
        :key="game.name"
        class="bg-dark/50 rounded-xl overflow-hidden">
        <div class="aspect-video relative">
          <img :src="game.image" :alt="game.name" 
            class="w-full h-full object-cover" />
          <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent"></div>
        </div>
        <div class="p-6">
          <h3 class="text-xl font-bold mb-2">{{ game.name }}</h3>
          <p class="text-gray-400 mb-4">{{ game.description }}</p>
          <div class="flex items-center justify-between">
            <span class="text-sm bg-primary/20 text-primary px-3 py-1 rounded-full">
              Min Bet: ${{ game.minBet }}
            </span>
            <button class="px-4 py-2 bg-accent hover:bg-accent/90 rounded-lg transition-colors">
              Play Now
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
const tableGames = [
  {
    name: 'European Roulette',
    description: 'Classic European Roulette with a single zero pocket. Bet on numbers, colors, or combinations.',
    image: 'https://images.unsplash.com/photo-1511193311914-0346f16efe90?auto=format&fit=crop&q=80',
    minBet: 1
  },
  {
    name: 'Baccarat',
    description: 'Elegant card game where you bet on the Player or Banker hand to win.',
    image: 'https://images.unsplash.com/photo-1513530176992-0cf39c4cbed4?auto=format&fit=crop&q=80',
    minBet: 5
  },
  {
    name: 'Caribbean Stud Poker',
    description: 'Poker variant played against the house with the chance to win a progressive jackpot.',
    image: 'https://images.unsplash.com/photo-1513542789411-b6a5d4f31634?auto=format&fit=crop&q=80',
    minBet: 5
  },
  {
    name: 'Craps',
    description: 'Exciting dice game with multiple betting options and great odds.',
    image: 'https://images.unsplash.com/photo-1595732301236-4a39e6e26d7c?auto=format&fit=crop&q=80',
    minBet: 1
  },
  {
    name: 'Three Card Poker',
    description: 'Fast-paced poker game with bonus payouts for strong hands.',
    image: 'https://images.unsplash.com/photo-1516116216624-53e697fedbea?auto=format&fit=crop&q=80',
    minBet: 5
  }
]
</script>