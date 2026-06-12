<script setup lang="ts">
import { ref } from 'vue'
import Navbar from './components/Navbar.vue'
import Footer from './components/Footer.vue'
import HomeView from './components/HomeView.vue'
import MenuView from './components/MenuView.vue'
import AboutView from './components/AboutView.vue'
import ContactView from './components/ContactView.vue'

interface CartItem {
  id: string
  name: string
  price: number
  image: string
  qty: number
}

// Active page state
const currentPage = ref('home')
// Cart state
const cart = ref<CartItem[]>([])
// Success Modal state
const checkoutSuccess = ref(false)

const handleNavigate = (page: string) => {
  currentPage.value = page
  // Scroll to top of the page with smooth transition
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const handleAddToCart = (item: Omit<CartItem, 'qty'>) => {
  const existingItem = cart.value.find(i => i.id === item.id)
  if (existingItem) {
    existingItem.qty += 1
  } else {
    cart.value.push({ ...item, qty: 1 })
  }
}

const handleUpdateQty = (id: string, qty: number) => {
  const item = cart.value.find(i => i.id === id)
  if (item) {
    if (qty <= 0) {
      handleRemoveItem(id)
    } else {
      item.qty = qty
    }
  }
}

const handleRemoveItem = (id: string) => {
  cart.value = cart.value.filter(i => i.id !== id)
}

const handleCheckout = () => {
  checkoutSuccess.value = true
  // Reset cart after ordering
  cart.value = []
  
  setTimeout(() => {
    checkoutSuccess.value = false
  }, 6000)
}
</script>

<template>
  <div class="flex flex-col min-h-screen bg-shihlin-cream text-shihlin-dark">
    <!-- Header Navigation -->
    <Navbar 
      :current-page="currentPage" 
      :cart="cart"
      @navigate="handleNavigate" 
      @update-qty="handleUpdateQty"
      @remove-item="handleRemoveItem"
      @checkout="handleCheckout"
    />

    <!-- Main Content Area with transition animations -->
    <main class="flex-grow">
      <transition name="fade" mode="out-in">
        <HomeView 
          v-if="currentPage === 'home'" 
          @navigate="handleNavigate"
          @add-to-cart="handleAddToCart"
        />
        <MenuView 
          v-else-if="currentPage === 'menu'" 
          @add-to-cart="handleAddToCart"
        />
        <AboutView 
          v-else-if="currentPage === 'about'" 
        />
        <ContactView 
          v-else-if="currentPage === 'contact'" 
        />
      </transition>
    </main>

    <!-- Footer Area -->
    <Footer @navigate="handleNavigate" />

    <!-- Checkout Success Dialog Modal -->
    <transition
      enter-active-class="transition duration-300 ease-out"
      enter-from-class="opacity-0 scale-95"
      enter-to-class="opacity-100 scale-100"
      leave-active-class="transition duration-200 ease-in"
      leave-from-class="opacity-100 scale-100"
      leave-to-class="opacity-0 scale-95"
    >
      <div v-if="checkoutSuccess" class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-xs">
        <div class="bg-white border border-shihlin-red/10 max-w-sm w-full p-8 rounded-3xl text-center space-y-4 shadow-2xl relative">
          <div class="w-16 h-16 bg-green-50 text-green-600 rounded-full flex items-center justify-center mx-auto shadow-inner">
            <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7"></path>
            </svg>
          </div>
          <h3 class="font-display font-black text-xl text-shihlin-dark">Pesanan Diterima!</h3>
          <p class="text-xs text-shihlin-dark/70 font-sans leading-relaxed">
            Mitra Ojek Online kami sedang mempersiapkan pengantaran. Jajanan Shihlin terlezat akan segera tiba di lokasi Anda dengan hangat!
          </p>
          <button 
            @click="checkoutSuccess = false"
            class="w-full py-3 bg-shihlin-red text-white font-display font-extrabold text-sm rounded-full shadow hover:bg-shihlin-red-dark transition-colors cursor-pointer"
          >
            Tutup Halaman
          </button>
        </div>
      </div>
    </transition>
  </div>
</template>

<style>
/* Global style adjustments for body padding top so content starts below navbar */
body {
  margin: 0;
  padding: 0;
}
</style>
