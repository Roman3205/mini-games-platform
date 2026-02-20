<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col md:flex-row gap-8">
      <!-- Roulette Wheel -->
      <div class="relative w-96 h-96">
        <div ref="wheelRef" class="absolute inset-0  rounded-full border-8 border-gold-600 overflow-hidden bg-wheel">
          <!-- Wheel Numbers -->
          <div v-for="(number, index) in numbers" :key="number.value"
            class="absolute w-12 h-48 ml-40 origin-bottom"
            :style="{
              transform: `rotate(${index * (360 / numbers.length)}deg)`,
              transformOrigin: '50% 100%'
            }">
            <div class="absolute top-0 left-0 w-full h-full flex items-start justify-center pt-4"
              :class="[number.color === 'red' ? 'bg-red-600' : number.color === 'black' ? 'bg-black' : 'bg-green-600']">
              <span class="text-sm font-bold transform -rotate-180 writing-vertical">{{ number.value }}</span>
            </div>
          </div>
        </div>
        <!-- Ball -->
        <div ref="ballRef" 
          class="absolute top-0 left-1/2 w-4 h-4 -ml-2 rounded-full bg-white shadow-lg"
          style="transform-origin: 0 192px;">
        </div>
        <!-- Center -->
        <div class="absolute top-1/2 left-1/2 w-24 h-24 -mt-12 -ml-12 rounded-full bg-gold-600 border-4 border-gold-700"></div>
      </div>

      <!-- Betting Table -->
      <div class="">
        <!-- Number Grid -->
        <div class="grid grid-cols-12 gap-1 mb-6">
          <div class="col-span-1">
            <button @click="placeBet('0')"
              class="w-full aspect-square bg-green-600 hover:bg-green-700 text-white font-bold rounded">
              0
            </button>
          </div>
          <div class="col-span-11 grid grid-cols-3 gap-1">
            <button v-for="n in 36" :key="n"
              @click="placeBet(n.toString())"
              :class="[
                'aspect-square font-bold rounded transition-colors',
                numbers.find(num => num.value === n)?.color === 'red' 
                  ? 'bg-red-600 hover:bg-red-700' 
                  : 'bg-black hover:bg-gray-900'
              ]">
              {{ n }}
            </button>
          </div>
        </div>

        <!-- Betting Options -->
        <div class="grid grid-cols-3 gap-4 mb-6">
          <button v-for="bet in bettingOptions" :key="bet.type"
            @click="placeBet(bet.type)"
            class="px-4 py-2 rounded-lg text-center transition-colors"
            :class="[
              selectedBet === bet.type ? 'bg-accent' : 'bg-primary hover:bg-primary/90',
              'disabled:opacity-50 disabled:cursor-not-allowed'
            ]"
            :disabled="spinning">
            {{ bet.label }}
          </button>
        </div>

        <!-- Controls -->
        <div class="space-y-4">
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
            :disabled="spinning || !selectedBet || balance < currentBet">
            {{ spinning ? 'Spinning...' : 'SPIN' }}
          </button>
        </div>

        <!-- Last Numbers -->
        <div class="mt-6">
          <h3 class="text-lg font-semibold mb-2">Last Numbers</h3>
          <div class="flex gap-2">
            <div v-for="(num, index) in lastNumbers" :key="index"
              class="w-8 h-8 rounded-full flex items-center justify-center text-sm font-bold"
              :class="[
                num.color === 'red' ? 'bg-red-600' : 
                num.color === 'black' ? 'bg-black' : 
                'bg-green-600'
              ]">
              {{ num.value }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Result Message -->
    <div v-if="message" 
      class="mt-6 text-2xl font-bold text-center"
      :class="{'text-green-500': won, 'text-red-500': !won}">
      {{ message }}
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import gsap from 'gsap'

const numbers = [
  { value: 0, color: 'green' },
  { value: 32, color: 'red' }, { value: 15, color: 'black' }, { value: 19, color: 'red' },
  { value: 4, color: 'black' }, { value: 21, color: 'red' }, { value: 2, color: 'black' },
  { value: 25, color: 'red' }, { value: 17, color: 'black' }, { value: 34, color: 'red' },
  { value: 6, color: 'black' }, { value: 27, color: 'red' }, { value: 13, color: 'black' },
  { value: 36, color: 'red' }, { value: 11, color: 'black' }, { value: 30, color: 'red' },
  { value: 8, color: 'black' }, { value: 23, color: 'red' }, { value: 10, color: 'black' },
  { value: 5, color: 'red' }, { value: 24, color: 'black' }, { value: 16, color: 'red' },
  { value: 33, color: 'black' }, { value: 1, color: 'red' }, { value: 20, color: 'black' },
  { value: 14, color: 'red' }, { value: 31, color: 'black' }, { value: 9, color: 'red' },
  { value: 22, color: 'black' }, { value: 18, color: 'red' }, { value: 29, color: 'black' },
  { value: 7, color: 'red' }, { value: 28, color: 'black' }, { value: 12, color: 'red' },
  { value: 35, color: 'black' }, { value: 3, color: 'red' }, { value: 26, color: 'black' }
]

const bettingOptions = [
  { type: 'red', label: 'Red (2x)' },
  { type: 'black', label: 'Black (2x)' },
  { type: 'even', label: 'Even (2x)' },
  { type: 'odd', label: 'Odd (2x)' },
  { type: '1-18', label: '1-18 (2x)' },
  { type: '19-36', label: '19-36 (2x)' }
]

const wheelRef = ref(null)
const ballRef = ref(null)
const spinning = ref(false)
const balance = ref(1000)
const currentBet = ref(10)
const selectedBet = ref(null)
const message = ref('')
const won = ref(false)
const lastNumbers = ref([])

const placeBet = (type) => {
  if (!spinning.value) {
    selectedBet.value = type
  }
}

const spin = async () => {
  if (spinning.value || !selectedBet.value || balance.value < currentBet.value) return

  spinning.value = true
  balance.value -= currentBet.value
  message.value = ''

  const wheelSpins = 5 + Math.floor(Math.random() * 3)
  const ballSpins = wheelSpins + 2 + Math.random()
  const result = numbers[Math.floor(Math.random() * numbers.length)]

  // Animate wheel and ball
  gsap.to(wheelRef.value, {
    rotation: 360 * wheelSpins,
    duration: 3,
    ease: 'power2.out'
  })

  await gsap.to(ballRef.value, {
    rotation: 360 * ballSpins,
    duration: 3,
    ease: 'power4.out'
  })

  // Add to last numbers
  lastNumbers.value.unshift(result)
  if (lastNumbers.value.length > 10) lastNumbers.value.pop()

  // Check win conditions
  let isWin = false
  let multiplier = 1

  if (selectedBet.value === result.value.toString()) {
    isWin = true
    multiplier = 35
  } else {
    switch (selectedBet.value) {
      case 'red':
        isWin = result.color === 'red'
        multiplier = 2
        break
      case 'black':
        isWin = result.color === 'black'
        multiplier = 2
        break
      case 'even':
        isWin = result.value !== 0 && result.value % 2 === 0
        multiplier = 2
        break
      case 'odd':
        isWin = result.value !== 0 && result.value % 2 !== 0
        multiplier = 2
        break
      case '1-18':
        isWin = result.value >= 1 && result.value <= 18
        multiplier = 2
        break
      case '19-36':
        isWin = result.value >= 19 && result.value <= 36
        multiplier = 2
        break
    }
  }

  if (isWin) {
    const winnings = currentBet.value * multiplier
    balance.value += winnings
    message.value = `You won $${winnings}! (${result.value} ${result.color})`
    won.value = true
  } else {
    message.value = `You lost! (${result.value} ${result.color})`
    won.value = false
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

<style scoped>
.bg-wheel {
  background: radial-gradient(circle at center,
    #2c1810 0%,
    #4a2416 40%,
    #623018 100%
  );
}

.writing-vertical {
  writing-mode: vertical-rl;
}

.bg-gold-600 {
  background-color: #b45309;
}

.border-gold-600 {
  border-color: #b45309;
}

.border-gold-700 {
  border-color: #92400e;
}
</style>