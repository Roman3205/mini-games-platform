<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Dice Display -->
      <div class="flex gap-8">
        <div v-for="(die, index) in dice" :key="index"
          class="w-24 h-24 bg-red-600 rounded-xl shadow-lg flex items-center justify-center text-4xl"
          :class="{ 'animate-bounce': rolling }">
          {{ die }}
        </div>
      </div>

      <!-- Point Display -->
      <div v-if="point" class="text-2xl font-bold">
        Point: {{ point }}
      </div>

      <!-- Betting Options -->
      <div class="w-full max-w-2xl">
        <div class="grid grid-cols-3 gap-4 mb-6">
          <button v-for="bet in bettingOptions" :key="bet.type"
            @click="placeBet(bet.type)"
            class="px-4 py-3 rounded-lg text-center transition-colors"
            :class="[
              selectedBet === bet.type ? 'bg-accent' : 'bg-primary hover:bg-primary/90',
              'disabled:opacity-50 disabled:cursor-not-allowed'
            ]"
            :disabled="rolling">
            {{ bet.label }}
          </button>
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
            :disabled="rolling || !selectedBet || balance < currentBet">
            {{ rolling ? 'Rolling...' : 'ROLL DICE' }}
          </button>
        </div>
      </div>

      <!-- Payout Info -->
      <div class="text-center">
        <h3 class="text-lg font-semibold mb-2">Payouts</h3>
        <div class="space-y-1 text-sm">
          <p>Pass Line: 1:1</p>
          <p>Don't Pass: 1:1</p>
          <p>Field (2,12): 2:1</p>
          <p>Field (3-11): 1:1</p>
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

const dice = ref(['⚀', '⚀'])
const rolling = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const selectedBet = ref(null)
const message = ref('')
const won = ref(false)
const point = ref(null)

const diceSymbols = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅']

const bettingOptions = [
  { type: 'pass', label: 'Pass Line' },
  { type: 'dontPass', label: "Don't Pass" },
  { type: 'field', label: 'Field (2-12)' }
]

const placeBet = (type) => {
  if (!rolling.value) {
    selectedBet.value = type
  }
}

const roll = async () => {
  if (rolling.value || !selectedBet.value || balance.value < currentBet.value) return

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

  // Handle different bet types
  let isWin = false
  let multiplier = 0

  if (selectedBet.value === 'field') {
    if (sum === 2 || sum === 12) {
      isWin = true
      multiplier = 2
    } else if ([3,4,9,10,11].includes(sum)) {
      isWin = true
      multiplier = 1
    }
  } else if (selectedBet.value === 'pass') {
    if (!point.value) {
      if (sum === 7 || sum === 11) {
        isWin = true
        multiplier = 1
      } else if (sum === 2 || sum === 3 || sum === 12) {
        isWin = false
      } else {
        point.value = sum
        message.value = `Point is ${sum}`
        rolling.value = false
        return
      }
    } else {
      if (sum === point.value) {
        isWin = true
        multiplier = 1
        point.value = null
      } else if (sum === 7) {
        isWin = false
        point.value = null
      } else {
        message.value = `Roll again! Point is ${point.value}`
        rolling.value = false
        balance.value += currentBet.value
        return
      }
    }
  } else if (selectedBet.value === 'dontPass') {
    if (!point.value) {
      if (sum === 7 || sum === 11) {
        isWin = false
      } else if (sum === 2 || sum === 3) {
        isWin = true
        multiplier = 1
      } else if (sum === 12) {
        message.value = 'Push!'
        rolling.value = false
        balance.value += currentBet.value
        return
      } else {
        point.value = sum
        message.value = `Point is ${sum}`
        rolling.value = false
        return
      }
    } else {
      if (sum === 7) {
        isWin = true
        multiplier = 1
        point.value = null
      } else if (sum === point.value) {
        isWin = false
        point.value = null
      } else {
        message.value = `Roll again! Point is ${point.value}`
        rolling.value = false
        balance.value += currentBet.value
        return
      }
    }
  }

  if (isWin) {
    const winnings = currentBet.value * (1 + multiplier)
    balance.value += winnings
    message.value = `You won $${winnings}! (${sum})`
    won.value = true
  } else {
    message.value = `You lost! (${sum})`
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