<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Keno Board -->
      <div class="grid grid-cols-10 gap-2 p-4 bg-dark/50 rounded-xl">
        <button v-for="n in 80" :key="n"
          @click="toggleNumber(n)"
          :class="[
            'w-10 h-10 rounded-lg font-bold transition-colors',
            selectedNumbers.includes(n) ? 'bg-accent text-white' : 'bg-gray-700 hover:bg-gray-600',
            drawnNumbers.includes(n) && 'ring-2 ring-green-500',
            'disabled:opacity-50 disabled:cursor-not-allowed'
          ]"
          :disabled="isDrawing || selectedNumbers.length >= maxSelections">
          {{ n }}
        </button>
      </div>

      <!-- Controls -->
      <div class="w-full max-w-2xl space-y-4">
        <div class="flex items-center justify-between mb-4">
          <div class="text-xl">Balance: ${{ balance }}</div>
          <div class="text-xl">Bet: ${{ currentBet }}</div>
        </div>

        <div class="flex items-center justify-between mb-4">
          <div>Selected: {{ selectedNumbers.length }}/{{ maxSelections }}</div>
          <button @click="quickPick" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors"
            :disabled="isDrawing">
            Quick Pick
          </button>
          <button @click="clearSelection" 
            class="px-4 py-2 bg-red-600 hover:bg-red-700 rounded-lg transition-colors"
            :disabled="isDrawing">
            Clear
          </button>
        </div>

        <div class="flex gap-4 justify-center" v-if="!isDrawing">
          <button @click="decreaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            - Bet
          </button>
          <button @click="increaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            + Bet
          </button>
        </div>

        <button @click="startDraw" 
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
          :disabled="isDrawing || selectedNumbers.length === 0 || balance < currentBet">
          {{ isDrawing ? 'Drawing...' : 'START DRAW' }}
        </button>
      </div>

      <!-- Payout Table -->
      <div class="w-full max-w-2xl">
        <h3 class="text-lg font-semibold mb-2">Payout Table</h3>
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div v-for="(multiplier, matches) in payoutTable" :key="matches"
            class="flex justify-between px-3 py-1 bg-dark/30 rounded">
            <span>{{ matches }} matches</span>
            <span>{{ multiplier }}x</span>
          </div>
        </div>
      </div>

      <!-- Result Message -->
      <div v-if="message" 
        class="text-2xl font-bold"
        :class="{'text-green-500': won, 'text-red-500': !won}">
        {{ message }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const selectedNumbers = ref([])
const drawnNumbers = ref([])
const isDrawing = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const message = ref('')
const won = ref(false)
const maxSelections = 10

const payoutTable = {
  10: 10000,
  9: 4500,
  8: 1000,
  7: 300,
  6: 75,
  5: 20,
  4: 5,
  3: 2,
  2: 1
}

const toggleNumber = (number) => {
  if (isDrawing.value) return
  
  const index = selectedNumbers.value.indexOf(number)
  if (index === -1 && selectedNumbers.value.length < maxSelections) {
    selectedNumbers.value.push(number)
  } else if (index !== -1) {
    selectedNumbers.value.splice(index, 1)
  }
}

const quickPick = () => {
  if (isDrawing.value) return
  
  selectedNumbers.value = []
  while (selectedNumbers.value.length < maxSelections) {
    const number = Math.floor(Math.random() * 80) + 1
    if (!selectedNumbers.value.includes(number)) {
      selectedNumbers.value.push(number)
    }
  }
}

const clearSelection = () => {
  if (!isDrawing.value) {
    selectedNumbers.value = []
  }
}

const startDraw = async () => {
  if (isDrawing.value || selectedNumbers.value.length === 0 || balance.value < currentBet.value) return

  isDrawing.value = true
  balance.value -= currentBet.value
  drawnNumbers.value = []
  message.value = ''

  // Draw 20 numbers
  const numbers = Array.from({length: 80}, (_, i) => i + 1)
  for (let i = 0; i < 20; i++) {
    await new Promise(resolve => setTimeout(resolve, 100))
    const index = Math.floor(Math.random() * numbers.length)
    const number = numbers.splice(index, 1)[0]
    drawnNumbers.value.push(number)
  }

  // Count matches
  const matches = selectedNumbers.value.filter(n => drawnNumbers.value.includes(n)).length
  
  // Calculate winnings
  const multiplier = payoutTable[matches] || 0
  if (multiplier > 0) {
    const winnings = currentBet.value * multiplier
    balance.value += winnings
    message.value = `${matches} matches! You won $${winnings}!`
    won.value = true
  } else {
    message.value = `${matches} matches. Better luck next time!`
    won.value = false
  }

  isDrawing.value = false
}

const increaseBet = () => {
  if (currentBet.value < 100) currentBet.value += 10
}

const decreaseBet = () => {
  if (currentBet.value > 10) currentBet.value -= 10
}
</script>