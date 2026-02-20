<template>
  <div class="bg-dark/50 p-8 rounded-xl">
    <div class="flex flex-col items-center gap-8">
      <!-- Slot Machine Display -->
      <div
        class="grid grid-cols-3 gap-4 p-8 bg-dark rounded-xl border-4 border-accent/50"
      >
        <div
          v-for="(reel, index) in reels"
          :key="index"
          class="h-32 w-32 flex items-center justify-center bg-gray-800 rounded-lg overflow-hidden"
        >
          <div
            ref="reelRefs"
            class="transition-transform duration-1000 ease-out"
          >
            <div class="text-6xl">{{ reel }}</div>
          </div>
        </div>
      </div>

      <!-- Controls -->
      <div class="space-y-4 text-center">
        <div class="flex items-center gap-4 mb-4">
          <div class="text-2xl">Balance: ${{ balance }}</div>
          <div class="text-2xl">Bet: ${{ bet }}</div>
        </div>

        <div class="flex gap-4 w-full flex justify-center">
          <button
            @click="decreaseBet"
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors"
            :disabled="spinning"
          >
            - Bet
          </button>
          <button
            @click="increaseBet"
            class="px-4 py-2 bg-primary hover:bg-primary/90 rounded-lg transition-colors"
            :disabled="spinning"
          >
            + Bet
          </button>
        </div>

        <button
          @click="spin"
          class="w-full px-8 py-4 bg-accent hover:bg-accent/90 rounded-lg text-xl font-bold transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
          :disabled="spinning || balance < bet"
        >
          {{ spinning ? "Spinning..." : "SPIN" }}
        </button>
      </div>

      <!-- Win Message -->
      <div
        v-if="showWin"
        class="text-2xl font-bold text-green-500 animate-bounce"
      >
        You Won ${{ lastWin }}!
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";
import gsap from "gsap";

const symbols = ["🍒", "🍋", "🍊", "🍇", "💎", "7️⃣"];
const reels = ref(["🍒", "🍋", "🍋"]);
const reelRefs = ref([]);
const spinning = ref(false);
const balance = ref(1000);
const bet = ref(10);
const showWin = ref(false);
const lastWin = ref(0);

const spin = async () => {
  if (spinning.value || balance.value < bet.value) return;

  spinning.value = true;
  showWin.value = false;
  balance.value -= bet.value;

  // Animate each reel

  const promises = reelRefs.value.map((reel, index) => {
    return new Promise(async (resolve) => {
      const spins = 20 + Math.floor(Math.random() * 10);
      const duration = 1 + index * 0.3;
      const generateReel = () =>
        symbols[Math.floor(Math.random() * symbols.length)];
      for (let i = 0; i < 15; i++) {
        await new Promise((resolve) => setTimeout(resolve, 200));

        reels.value = [generateReel(), generateReel(), generateReel()];
      }

      gsap.to(reel, {
        y: -spins * 2,
        duration,
        ease: "power4.out",
        onComplete: () => {
          reels.value[index] = generateReel();
          gsap.set(reel, { y: 0 });
          resolve();
        },
      });
    });
  });

  await Promise.all(promises);
  checkWin();
  spinning.value = false;
};

const checkWin = () => {
  if (reels.value[0] === reels.value[1] && reels.value[1] === reels.value[2]) {
    // Jackpot
    const multiplier =
      reels.value[0] === "7️⃣" ? 50 : reels.value[0] === "💎" ? 25 : 10;
    lastWin.value = bet.value * multiplier;
    balance.value += lastWin.value;
    showWin.value = true;
  }
};

const increaseBet = () => {
  if (bet.value < 500) bet.value += 10;
};

const decreaseBet = () => {
  if (bet.value > 10) bet.value -= 10;
};
</script>
