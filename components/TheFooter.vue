<template>
  <footer class="bg-dark/95 border-t border-gray-800 py-12">
    <div class="container mx-auto px-4">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <div>
          <h3 class="text-xl font-bold mb-4">Lucky Casino</h3>
          <p class="text-gray-400">Experience the best online casino games with secure payments and 24/7 support.</p>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">Games</h4>
          <ul class="space-y-2">
            <li><a href="#" class="text-gray-400 hover:text-white">Slots</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Table Games</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Live Casino</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Jackpots</a></li>
          </ul>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">Support</h4>
          <ul class="space-y-2">
            <li><a href="#" class="text-gray-400 hover:text-white">Help Center</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Responsible Gaming</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Terms & Conditions</a></li>
            <li><a href="#" class="text-gray-400 hover:text-white">Privacy Policy</a></li>
          </ul>
        </div>
        
        <div>
          <h4 class="text-lg font-semibold mb-4">Contact</h4>
          <ul class="space-y-2">
            <li class="text-gray-400">Email: support@luckycasino.com</li>
            <li class="text-gray-400">24/7 Live Chat Support</li>
          </ul>
        </div>
      </div>
      
      <div class="mt-12 pt-8 border-t border-gray-800 text-center text-gray-400">
        <p>© {{ new Date().getFullYear() }} Lucky Casino. All rights reserved.</p>
      </div>
    </div>
  </footer>
</template>