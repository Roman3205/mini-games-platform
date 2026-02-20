<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Game Grid -->
      <div class="grid grid-cols-6 gap-2 p-4 bg-pink-900/30 rounded-xl">
        <div v-for="(symbol, index) in grid" :key="index"
          class="w-16 h-16 flex items-center justify-center text-4xl transition-all duration-300"
          :class="{ 'scale-110': winningPositions.includes(index) }">
          {{ symbol }}
        </div>
      </div>

      <!-- Controls -->
      <div class="w-full max-w-2xl space-y-4">
        <div class="flex items-center justify-between mb-4">
          <div class="text-xl">Balance: ${{ balance }}</div>
          <div class="text-xl">Bet: ${{ currentBet }}</div>
        </div>

        <div class="flex gap-4 justify-center" v-if="!spinning">
          <button @click="decreaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            - Bet
          </button>
          <button @click="increaseBet" 
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
            + Bet
          </button>
        </div>

        <button @click="spin" 
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
          :disabled="spinning || balance < currentBet">
          {{ spinning ? 'Spinning...' : 'SPIN' }}
        </button>
      </div>

      <!-- Payout Info -->
      <div class="text-center">
        <h3 class="text-lg font-semibold mb-2">Symbol Values (Per Line)</h3>
        <div class="grid grid-cols-2 gap-2 text-sm">
          <div v-for="(value, symbol) in symbolValues" :key="symbol"
            class="flex items-center justify-between px-3 py-1 bg-dark/30 rounded">
            <span>{{ symbol }}</span>
            <span>x{{ value }}</span>
          </div>
        </div>
      </div>

      <!-- Win Message -->
      <div v-if="message" 
        class="text-2xl font-bold text-green-500 animate-bounce">
        {{ message }}
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const symbols = ['🍬', '🍭', '🍪', '🍫', '🎂', '🍰']
const symbolValues = {
  '🍬': 2,
  '🍭': 3,
  '🍪': 4,
  '🍫': 5,
  '🎂': 10,
  '🍰': 15
}

const grid = ref(Array(36).fill('🍬'))
const spinning = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const message = ref('')
const winningPositions = ref([])

const spin = async () => {
  if (spinning.value || balance.value < currentBet.value) return
  
  spinning.value = true
  balance.value -= currentBet.value
  message.value = ''
  winningPositions.value = []

  // Animate spinning
  const spinDuration = 2000
  const startTime = Date.now()
  
  const spinInterval = setInterval(() => {
    grid.value = grid.value.map(() => symbols[Math.floor(Math.random() * symbols.length)])
  }, 100)

  await new Promise(resolve => setTimeout(resolve, spinDuration))
  clearInterval(spinInterval)

  // Generate final result
  grid.value = grid.value.map(() => symbols[Math.floor(Math.random() * symbols.length)])

  // Check for wins
  let totalWin = 0
  
  // Check horizontal lines
  for (let row = 0; row < 6; row++) {
    const startIndex = row * 6
    const line = grid.value.slice(startIndex, startIndex + 6)
    const firstSymbol = line[0]
    let count = 1
    let positions = [startIndex]

    for (let i = 1; i < 6; i++) {
      if (line[i] === firstSymbol) {
        count++
        positions.push(startIndex + i)
      } else {
        break
      }
    }

    if (count >= 3) {
      const win = currentBet.value * symbolValues[firstSymbol] * (count - 2)
      totalWin += win
      winningPositions.value.push(...positions)
    }
  }

  // Check vertical lines
  for (let col = 0; col < 6; col++) {
    const line = []
    const positions = []
    for (let row = 0; row < 6; row++) {
      line.push(grid.value[row * 6 + col])
      positions.push(row * 6 + col)
    }

    const firstSymbol = line[0]
    let count = 1
    let winPositions = [positions[0]]

    for (let i = 1; i < 6; i++) {
      if (line[i] === firstSymbol) {
        count++
        winPositions.push(positions[i])
      } else {
        break
      }
    }

    if (count >= 3) {
      const win = currentBet.value * symbolValues[firstSymbol] * (count - 2)
      totalWin += win
      winningPositions.value.push(...winPositions)
    }
  }

  if (totalWin > 0) {
    balance.value += totalWin
    message.value = `You won $${totalWin}!`
  }

  spinning.value = false
}

const increaseBet = () => {
  if (currentBet.value < 100) currentBet.value += 10
}

const decreaseBet = () => {
  if (currentBet.value > 10) currentBet.value -= 10
}
</script>