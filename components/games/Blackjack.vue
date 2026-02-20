<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Dealer's Hand -->
      <div class="space-y-2">
        <h3 class="text-xl font-semibold">Dealer's Hand ({{ dealerScore }})</h3>
        <div class="flex gap-4">
          <div v-for="(card, index) in dealerHand" :key="index" 
            class="h-32 w-24 bg-white text-black rounded-lg flex items-center justify-center text-2xl"
            :class="{ 'bg-gray-800': !showDealerCards && index === 1 }">
            {{ !showDealerCards && index === 1 ? '?' : card }}
          </div>
        </div>
      </div>

      <!-- Player's Hand -->
      <div class="space-y-2">
        <h3 class="text-xl font-semibold">Your Hand ({{ playerScore }})</h3>
        <div class="flex gap-4">
          <div v-for="(card, index) in playerHand" :key="index" 
            class="h-32 w-24 bg-white text-black rounded-lg flex items-center justify-center text-2xl">
            {{ card }}
          </div>
        </div>
      </div>

      <!-- Controls -->
      <div class="space-y-4 text-center ">
        <div class="flex items-center  gap-4 mb-4">
          <div class="text-xl">Balance: ${{ balance }}</div>
          <div class="text-xl">Bet: ${{ bet }}</div>
        </div>
        
        <div v-if="!gameStarted" class="flex gap-4 flex justify-center ">
          <button @click="decreaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            - Bet
          </button>
          <button @click="increaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            + Bet
          </button>
        </div>

        <div v-if="!gameStarted" class="flex justify-center">
          <button @click="startGame" 
            class="px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
            :disabled="balance < bet">
            Deal Cards
          </button>
        </div>

        <div v-else-if="!gameEnded" class="flex gap-4">
          <button @click="hit" 
            class="flex-1 px-4 py-2 bg-accent hover:bg-accent/90 rounded-lg transition-colors">
            Hit
          </button>
          <button @click="stand" 
            class="flex-1 px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            Stand
          </button>
        </div>

        <button v-if="gameEnded" @click="newGame" 
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors">
          New Game
        </button>
      </div>

      <!-- Game Message -->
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
const values = ['A', '2', '3', '4', '5', '6', '7', '8', '9', '10', 'J', 'Q', 'K']
const deck = ref([])
const playerHand = ref([])
const dealerHand = ref([])
const gameStarted = ref(false)
const gameEnded = ref(false)
const showDealerCards = ref(false)
const balance = ref(1000)
const bet = ref(10)
const message = ref('')
const won = ref(false)

const createDeck = () => {
  const newDeck = []
  for (const suit of suits) {
    for (const value of values) {
      newDeck.push(`${value}${suit}`)
    }
  }
  return newDeck.sort(() => Math.random() - 0.5)
}

const calculateScore = (hand) => {
  let score = 0
  let aces = 0

  for (const card of hand) {
    const value = card.slice(0, -1)
    if (value === 'A') {
      aces++
      score += 11
    } else if (['K', 'Q', 'J'].includes(value)) {
      score += 10
    } else {
      score += parseInt(value)
    }
  }

  while (score > 21 && aces > 0) {
    score -= 10
    aces--
  }

  return score
}

const playerScore = computed(() => calculateScore(playerHand.value))
const dealerScore = computed(() => calculateScore(dealerHand.value))

const startGame = () => {
  deck.value = createDeck()
  playerHand.value = [deck.value.pop(), deck.value.pop()]
  dealerHand.value = [deck.value.pop(), deck.value.pop()]
  gameStarted.value = true
  gameEnded.value = false
  showDealerCards.value = false
  message.value = ''
  balance.value -= bet.value

  if (playerScore.value === 21) {
    stand()
  }
}

const hit = () => {
  playerHand.value.push(deck.value.pop())
  if (playerScore.value > 21) {
    endGame()
  }
}

const stand = async () => {
  showDealerCards.value = true
  
  while (dealerScore.value < 17) {
    await new Promise(resolve => setTimeout(resolve, 500))
    dealerHand.value.push(deck.value.pop())
  }
  
  endGame()
}

const endGame = () => {
  gameEnded.value = true
  showDealerCards.value = true

  if (playerScore.value > 21) {
    message.value = 'Bust! Dealer wins!'
    won.value = false
  } else if (dealerScore.value > 21) {
    message.value = 'Dealer busts! You win!'
    balance.value += bet.value * 2
    won.value = true
  } else if (playerScore.value > dealerScore.value) {
    message.value = 'You win!'
    balance.value += bet.value * 2
    won.value = true
  } else if (playerScore.value < dealerScore.value) {
    message.value = 'Dealer wins!'
    won.value = false
  } else {
    message.value = 'Push!'
    balance.value += bet.value
    won.value = false
  }
}

const newGame = () => {
  gameStarted.value = false
  gameEnded.value = false
  playerHand.value = []
  dealerHand.value = []
  message.value = ''
}

const increaseBet = () => {
  if (bet.value < 100) bet.value += 10
}

const decreaseBet = () => {
  if (bet.value > 10) bet.value -= 10
}
</script>