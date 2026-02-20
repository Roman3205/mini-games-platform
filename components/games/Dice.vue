<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Dice Display -->
      <div class="flex gap-8">
        <div v-for="(die, index) in dice" :key="index"
          class="w-24 h-24 bg-black rounded-xl shadow-lg flex items-center justify-center text-4xl"
          :class="{ 'animate-bounce': rolling }">
          {{ die }}
        </div>
      </div>

      <!-- Betting Options -->
      <div class="w-full max-w-2xl space-y-6">
        <div class="grid grid-cols-2 gap-4">
          <div class="space-y-2">
            <label class="block text-sm font-medium">Target Sum</label>
            <input type="number" v-model="targetSum" min="2" max="12"
              class="w-full px-4 py-2 bg-dark rounded-lg border border-gray-700 focus:border-accent focus:ring-1 focus:ring-accent"
              :disabled="rolling">
          </div>
          <div class="space-y-2">
            <label class="block text-sm font-medium">Prediction</label>
            <select v-model="prediction"
              class="w-full px-4 py-2 bg-dark rounded-lg border border-gray-700 focus:border-accent focus:ring-1 focus:ring-accent"
              :disabled="rolling">
              <option value="over">Over</option>
              <option value="under">Under</option>
              <option value="exact">Exact</option>
            </select>
          </div>
        </div>

        <!-- Controls -->
        <div class="space-y-4">
          <div class="flex items-center justify-between mb-4">
            <div class="text-xl">Balance: ${{ balance }}</div>
            <div class="text-xl">Bet: ${{ currentBet }}</div>
          </div>
          
          <div class="flex gap-4 justify-center" v-if="!rolling">
            <button @click="decreaseBet" 
              class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
              - Bet
            </button>
            <button @click="increaseBet" 
              class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors">
              + Bet
            </button>
          </div>

          <button @click="roll" 
            class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors"
            :disabled="rolling || balance < currentBet || !isValidBet">
            {{ rolling ? 'Rolling...' : 'ROLL DICE' }}
          </button>
        </div>
      </div>

      <!-- Payout Info -->
      <div class="text-center">
        <h3 class="text-lg font-semibold mb-2">Payouts</h3>
        <div class="space-y-1 text-sm">
          <p>Over/Under: 2x</p>
          <p>Exact Number: 4x</p>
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
import { ref, computed } from 'vue'

const dice = ref(['⚀', '⚀'])
const rolling = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const targetSum = ref(7)
const prediction = ref('over')
const message = ref('')
const won = ref(false)

const diceSymbols = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅']

const isValidBet = computed(() => {
  return targetSum.value >= 2 && targetSum.value <= 12 && prediction.value
})

const roll = async () => {
  if (rolling.value || balance.value < currentBet.value || !isValidBet.value) return

  rolling.value = true
  balance.value -= currentBet.value
  message.value = ''

  // Animate rolling
  const rollInterval = setInterval(() => {
    dice.value = [
      diceSymbols[Math.floor(Math.random() * 6)],
      diceSymbols[Math.floor(Math.random() * 6)]
    ]
  }, 100)

  // Stop after 2 seconds
  await new Promise(resolve => setTimeout(resolve, 2000))
  clearInterval(rollInterval)

  // Get final result
  const die1 = Math.floor(Math.random() * 6) + 1
  const die2 = Math.floor(Math.random() * 6) + 1
  const sum = die1 + die2

  dice.value = [diceSymbols[die1 - 1], diceSymbols[die2 - 1]]

  // Check win conditions
  let isWin = false
  let multiplier = 0

  if (prediction.value === 'exact' && sum === targetSum.value) {
    isWin = true
    multiplier = 4
  } else if (prediction.value === 'over' && sum > targetSum.value) {
    isWin = true
    multiplier = 2
  } else if (prediction.value === 'under' && sum < targetSum.value) {
    isWin = true
    multiplier = 2
  }

  if (isWin) {
    const winnings = currentBet.value * multiplier
    balance.value += winnings
    message.value = `You won $${winnings}! (Sum: ${sum})`
    won.value = true
  } else {
    message.value = `You lost! (Sum: ${sum})`
    won.value = false
  }

  rolling.value = false
}

const increaseBet = () => {
  if (currentBet.value < 100) currentBet.value += 10
}

const decreaseBet = () => {
  if (currentBet.value > 10) currentBet.value -= 10
}
</script>