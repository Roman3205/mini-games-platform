<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Poker Table -->
      <div class="relative w-full max-w-4xl aspect-[2/1] bg-green-800 rounded-[100px] border-8 border-brown-800">
        <!-- Dealer's Cards -->
        <div class="absolute top-4 left-1/2 -translate-x-1/2 flex gap-2">
          <div v-for="(card, index) in dealerCards" :key="index"
            class="w-16 h-24 bg-white rounded-lg flex items-center justify-center text-2xl font-bold"
            :class="{ 'bg-gray-800 text-transparent': !showdown }">
            {{ showdown ? card : '?' }}
          </div>
        </div>

        <!-- Player's Cards -->
        <div class="absolute bottom-4 left-1/2 -translate-x-1/2 flex gap-2">
          <div v-for="(card, index) in playerCards" :key="index"
            class="w-16 h-24 bg-white rounded-lg flex items-center justify-center text-2xl font-bold"
            :style="getCardStyle(card)">
            {{ card }}
          </div>
        </div>

        <!-- Community Cards -->
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 flex gap-2">
          <div v-for="(card, index) in communityCards" :key="index"
            class="w-16 h-24 bg-white rounded-lg flex items-center justify-center text-2xl font-bold"
            :style="getCardStyle(card)">
            {{ card || '?' }}
          </div>
        </div>
      </div>

      <!-- Controls -->
      <div class="w-full max-w-2xl space-y-4">
        <div class="flex items-center justify-between mb-4">
          <div class="text-xl">Balance: ${{ balance }}</div>
          <div class="text-xl">Pot: ${{ pot }}</div>
        </div>

        <div class="flex gap-4 justify-center" v-if="gamePhase === 'betting'">
          <button @click="fold" 
            class="px-6 py-3 bg-red-600 hover:bg-red-700 rounded-lg transition-colors">
            Fold
          </button>
          <button @click="call" 
            class="px-6 py-3 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            Call ${{ currentBet }}
          </button>
          <button @click="raise" 
            class="px-6 py-3 bg-accent hover:bg-accent/90 rounded-lg transition-colors">
            Raise
          </button>
        </div>

        <button v-if="gamePhase === 'start'" @click="startHand"
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
          :disabled="balance < minBet">
          Deal Hand (${{ minBet }} min)
        </button>
      </div>

      <!-- Result Message -->
      <div v-if="message" 
        class="text-2xl font-bold"
        :class="{'text-green-500': won, 'text-red-500': !won && message !== 'Push!'}">
        {{ message }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const suits = ['♠', '♥', '♦', '♣']
const values = ['2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K', 'A']
const deck = ref([])
const playerCards = ref([])
const dealerCards = ref([])
const communityCards = ref(['', '', '', '', ''])
const balance = ref(1000)
const pot = ref(0)
const currentBet = ref(20)
const minBet = ref(20)
const gamePhase = ref('start')
const message = ref('')
const won = ref(false)
const showdown = ref(false)

const createDeck = () => {
  const newDeck = []
  for (const suit of suits) {
    for (const value of values) {
      newDeck.push(`${value}${suit}`)
    }
  }
  return newDeck.sort(() => Math.random() - 0.5)
}

const getCardStyle = (card) => {
  if (!card) return {}
  const isRed = card.includes('♥') || card.includes('♦')
  return {
    color: isRed ? '#dc2626' : '#000000'
  }
}

const startHand = () => {
  if (balance.value < minBet.value) return

  deck.value = createDeck()
  playerCards.value = [deck.value.pop(), deck.value.pop()]
  dealerCards.value = [deck.value.pop(), deck.value.pop()]
  communityCards.value = ['', '', '', '', '']
  pot.value = minBet.value * 2
  balance.value -= minBet.value
  currentBet.value = minBet.value
  gamePhase.value = 'betting'
  message.value = ''
  showdown.value = false
}

const fold = () => {
  message.value = 'You folded'
  won.value = false
  gamePhase.value = 'start'
}

const call = async () => {
  balance.value -= currentBet.value
  pot.value += currentBet.value * 2

  // Deal community cards
  if (communityCards.value[0] === '') {
    // Flop
    communityCards.value = [
      deck.value.pop(),
      deck.value.pop(),
      deck.value.pop(),
      '', ''
    ]
  } else if (communityCards.value[3] === '') {
    // Turn
    communityCards.value[3] = deck.value.pop()
  } else if (communityCards.value[4] === '') {
    // River
    communityCards.value[4] = deck.value.pop()
    await showdownHand()
  }
}

const raise = () => {
  if (balance.value >= currentBet.value * 2) {
    currentBet.value *= 2
  }
}

const showdownHand = async () => {
  showdown.value = true
  gamePhase.value = 'start'

  // Simplified poker hand evaluation
  const randomWin = Math.random() > 0.5
  if (randomWin) {
    balance.value += pot.value
    message.value = `You won $${pot.value}!`
    won.value = true
  } else {
    message.value = 'Dealer wins'
    won.value = false
  }
  pot.value = 0
}
</script>