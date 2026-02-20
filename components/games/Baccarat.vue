<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Baccarat Table -->
      <div class="relative w-full max-w-4xl aspect-[2/1] bg-green-800 rounded-[100px] border-8 border-brown-800">
        <!-- Banker's Cards -->
        <div class="absolute top-8 left-1/2 -translate-x-1/2 flex gap-2">
          <h3 class="absolute -top-6 text-white font-semibold">Banker</h3>
          <div v-for="(card, index) in bankerCards" :key="index"
            class="w-16 h-24 bg-white rounded-lg flex items-center justify-center text-2xl font-bold"
            :style="getCardStyle(card)">
            {{ card }}
          </div>
          <div class="absolute -right-16 text-xl font-bold">{{ bankerScore }}</div>
        </div>

        <!-- Player's Cards -->
        <div class="absolute bottom-8 left-1/2 -translate-x-1/2 flex gap-2">
          <h3 class="absolute -top-6 text-white font-semibold">Player</h3>
          <div v-for="(card, index) in playerCards" :key="index"
            class="w-16 h-24 bg-white rounded-lg flex items-center justify-center text-2xl font-bold"
            :style="getCardStyle(card)">
            {{ card }}
          </div>
          <div class="absolute -right-16 text-xl font-bold">{{ playerScore }}</div>
        </div>
      </div>

      <!-- Betting Controls -->
      <div class="w-full max-w-2xl space-y-4">
        <div class="flex items-center justify-between mb-4">
          <div class="text-xl">Balance: ${{ balance }}</div>
          <div class="text-xl">Bet: ${{ currentBet }}</div>
        </div>

        <div class="grid grid-cols-3 gap-4 mb-4">
          <button v-for="option in bettingOptions" :key="option.type"
            @click="selectBet(option.type)"
            class="px-4 py-3 rounded-lg text-center transition-colors"
            :class="[
              selectedBet === option.type ? 'bg-accent' : 'bg-primary hover:bg-primary/90',
              'disabled:opacity-50 disabled:cursor-not-allowed'
            ]"
            :disabled="dealing">
            {{ option.label }}
          </button>
        </div>

        <div class="flex gap-4 justify-center" v-if="!dealing">
          <button @click="decreaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            - Bet
          </button>
          <button @click="increaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            + Bet
          </button>
        </div>

        <button @click="deal" 
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
          :disabled="dealing || !selectedBet || balance < currentBet">
          {{ dealing ? 'Dealing...' : 'DEAL' }}
        </button>
      </div>

      <!-- Result Message -->
      <div v-if="message" 
        class="text-2xl font-bold"
        :class="{'text-green-500': won, 'text-red-500': !won && message !== 'Tie!'}">
        {{ message }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const suits = ['♠', '♥', '♦', '♣']
const values = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K']
const deck = ref([])
const playerCards = ref([])
const bankerCards = ref([])
const dealing = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const selectedBet = ref(null)
const message = ref('')
const won = ref(false)

const bettingOptions = [
  { type: 'player', label: 'Player (1:1)' },
  { type: 'banker', label: 'Banker (0.95:1)' },
  { type: 'tie', label: 'Tie (8:1)' }
]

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

const getCardValue = (card) => {
  const value = card.slice(0, -1)
  if (['J', 'Q', 'K', '10'].includes(value)) return 0
  if (value === 'A') return 1
  return parseInt(value)
}

const calculateScore = (cards) => {
  const total = cards.reduce((sum, card) => sum + getCardValue(card), 0)
  return total % 10
}

const playerScore = computed(() => calculateScore(playerCards.value))
const bankerScore = computed(() => calculateScore(bankerCards.value))

const selectBet = (type) => {
  if (!dealing.value) {
    selectedBet.value = type
  }
}

const deal = async () => {
  if (dealing.value || !selectedBet.value || balance.value < currentBet.value) return

  dealing.value = true
  balance.value -= currentBet.value
  message.value = ''

  deck.value = createDeck()
  playerCards.value = []
  bankerCards.value = []

  // Initial deal
  await new Promise(resolve => setTimeout(resolve, 500))
  playerCards.value.push(deck.value.pop())
  await new Promise(resolve => setTimeout(resolve, 500))
  bankerCards.value.push(deck.value.pop())
  await new Promise(resolve => setTimeout(resolve, 500))
  playerCards.value.push(deck.value.pop())
  await new Promise(resolve => setTimeout(resolve, 500))
  bankerCards.value.push(deck.value.pop())

  // Check if third card is needed
  if (playerScore.value <= 5) {
    await new Promise(resolve => setTimeout(resolve, 500))
    playerCards.value.push(deck.value.pop())
  }
  
  if (bankerScore.value <= 5) {
    await new Promise(resolve => setTimeout(resolve, 500))
    bankerCards.value.push(deck.value.pop())
  }

  // Determine winner
  let winner
  if (playerScore.value === bankerScore.value) {
    winner = 'tie'
  } else if (playerScore.value > bankerScore.value) {
    winner = 'player'
  } else {
    winner = 'banker'
  }

  // Calculate winnings
  if (winner === selectedBet.value) {
    let winnings
    if (winner === 'tie') {
      winnings = currentBet.value * 8
    } else if (winner === 'banker') {
      winnings = currentBet.value * 1.95
    } else {
      winnings = currentBet.value * 2
    }
    balance.value += winnings
    message.value = `You won $${winnings.toFixed(2)}!`
    won.value = true
  } else {
    message.value = winner === 'tie' ? 'Tie!' : `${winner.charAt(0).toUpperCase() + winner.slice(1)} wins!`
    won.value = false
  }

  dealing.value = false
}

const increaseBet = () => {
  if (currentBet.value < 100) currentBet.value += 10
}

const decreaseBet = () => {
  if (currentBet.value > 10) currentBet.value -= 10
}
</script>