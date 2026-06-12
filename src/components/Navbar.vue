<script setup lang="ts">
import { ref, computed } from 'vue'
import { ShoppingBag, Menu, X, Trash2, Plus, Minus, ArrowRight } from '@lucide/vue'

interface CartItem {
  id: string
  name: string
  price: number
  image: string
  qty: number
}

const props = defineProps<{
  currentPage: string
  cart: CartItem[]
}>()

const emit = defineEmits<{
  (e: 'navigate', page: string): void
  (e: 'updateQty', id: string, qty: number): void
  (e: 'removeItem', id: string): void
  (e: 'checkout'): void
}>()

const isCartOpen = ref(false)
const isMobileMenuOpen = ref(false)

const totalItems = computed(() => {
  return props.cart.reduce((sum, item) => sum + item.qty, 0)
})

const totalPrice = computed(() => {
  return props.cart.reduce((sum, item) => sum + (item.price * item.qty), 0)
})

const formatPrice = (value: number) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0
  }).format(value)
}

const navigateTo = (page: string) => {
  emit('navigate', page)
  isMobileMenuOpen.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

const triggerCheckout = () => {
  emit('checkout')
  isCartOpen.value = false
}
</script>

<template>
  <nav class="fixed top-0 left-0 w-full z-50 bg-shihlin-cream/90 backdrop-blur-md border-b border-shihlin-red/10 shadow-sm transition-all duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-20 items-center">
        <!-- Logo -->
        <div class="flex-shrink-0 flex items-center cursor-pointer" @click="navigateTo('home')">
          <div class="bg-shihlin-red text-shihlin-gold px-3 py-1.5 rounded-lg font-display font-extrabold text-xl sm:text-2xl shadow-md border-2 border-shihlin-gold tracking-wider transform hover:scale-105 transition-transform duration-200">
            Shihlin
          </div>
          <span class="ml-2 font-display text-xs font-bold tracking-widest text-shihlin-red uppercase hidden sm:inline-block">
            Taiwan Street Snacks
          </span>
        </div>

        <!-- Desktop Navigation -->
        <div class="hidden md:flex space-x-1 bg-shihlin-cream-dark p-1 rounded-full border border-shihlin-red/5">
          <button 
            v-for="item in [
              { id: 'home', label: 'Beranda' },
              { id: 'menu', label: 'Menu' },
              { id: 'about', label: 'Tentang Kami' },
              { id: 'contact', label: 'Kontak & Lokasi' }
            ]"
            :key="item.id"
            @click="navigateTo(item.id)"
            :class="[
              'px-5 py-2 rounded-full font-display text-sm font-semibold transition-all duration-200',
              currentPage === item.id 
                ? 'bg-shihlin-red text-white shadow-md' 
                : 'text-shihlin-dark hover:bg-shihlin-red/10 hover:text-shihlin-red'
            ]"
          >
            {{ item.label }}
          </button>
        </div>

        <!-- Actions -->
        <div class="flex items-center space-x-3">
          <!-- Shopping Bag Button -->
          <button 
            @click="isCartOpen = !isCartOpen"
            class="relative p-2.5 rounded-full bg-shihlin-cream-dark border border-shihlin-red/10 text-shihlin-red hover:bg-shihlin-red hover:text-white transition-all duration-200 shadow-sm cursor-pointer"
          >
            <ShoppingBag class="w-5.5 h-5.5" />
            <span 
              v-if="totalItems > 0" 
              class="absolute -top-1 -right-1 bg-shihlin-gold text-shihlin-red text-xs font-bold w-5 h-5 rounded-full flex items-center justify-center border-2 border-shihlin-cream shadow"
            >
              {{ totalItems }}
            </span>
          </button>

          <!-- Order CTA -->
          <button 
            @click="navigateTo('menu')"
            class="hidden sm:inline-flex items-center space-x-1.5 px-5 py-2.5 bg-shihlin-red text-white hover:bg-shihlin-red-dark font-display font-bold text-sm rounded-full shadow-md hover:shadow-lg transform hover:-translate-y-0.5 transition-all duration-200 cursor-pointer"
          >
            <span>Pesan Sekarang</span>
          </button>

          <!-- Mobile menu button -->
          <button 
            @click="isMobileMenuOpen = !isMobileMenuOpen"
            class="md:hidden p-2 rounded-lg text-shihlin-dark hover:bg-shihlin-cream-dark focus:outline-none cursor-pointer"
          >
            <Menu v-if="!isMobileMenuOpen" class="w-6 h-6 text-shihlin-red" />
            <X v-else class="w-6 h-6 text-shihlin-red" />
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer -->
    <transition
      enter-active-class="transition duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-4"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-4"
    >
      <div v-show="isMobileMenuOpen" class="md:hidden bg-shihlin-cream border-t border-shihlin-red/10 shadow-lg px-4 pt-2 pb-6 space-y-2">
        <button 
          v-for="item in [
            { id: 'home', label: 'Beranda' },
            { id: 'menu', label: 'Menu' },
            { id: 'about', label: 'Tentang Kami' },
            { id: 'contact', label: 'Kontak & Lokasi' }
          ]"
          :key="item.id"
          @click="navigateTo(item.id)"
          :class="[
            'w-full text-left px-4 py-3 rounded-xl font-display text-base font-bold transition-all duration-150',
            currentPage === item.id 
              ? 'bg-shihlin-red text-white' 
              : 'text-shihlin-dark hover:bg-shihlin-red/5 hover:text-shihlin-red'
          ]"
        >
          {{ item.label }}
        </button>
        <button 
          @click="navigateTo('menu')"
          class="w-full mt-4 py-3 bg-shihlin-gold text-shihlin-red font-display font-extrabold rounded-xl shadow text-center hover:bg-shihlin-gold/90 transition-colors"
        >
          Pesan via Ojek Online
        </button>
      </div>
    </transition>

    <!-- Slide-out Cart Drawer -->
    <transition
      enter-active-class="transition ease-in-out duration-300 transform"
      enter-from-class="translate-x-full"
      enter-to-class="translate-x-0"
      leave-active-class="transition ease-in-out duration-300 transform"
      leave-from-class="translate-x-0"
      leave-to-class="translate-x-full"
    >
      <div v-show="isCartOpen" class="fixed inset-y-0 right-0 max-w-full flex pl-10 z-50">
        <div class="w-screen max-w-md">
          <div class="h-full flex flex-col bg-shihlin-cream shadow-2xl border-l border-shihlin-red/10">
            <!-- Header -->
            <div class="flex-1 py-6 overflow-y-auto px-4 sm:px-6">
              <div class="flex items-start justify-between border-b border-shihlin-red/10 pb-4">
                <h2 class="text-lg font-display font-bold text-shihlin-red flex items-center">
                  <ShoppingBag class="w-5 h-5 mr-2" /> Keranjang Belanja
                </h2>
                <div class="ml-3 h-7 flex items-center">
                  <button 
                    @click="isCartOpen = false"
                    class="p-2 rounded-full hover:bg-shihlin-cream-dark text-shihlin-dark hover:text-shihlin-red transition-all cursor-pointer"
                  >
                    <X class="w-5 h-5" />
                  </button>
                </div>
              </div>

              <!-- Cart List -->
              <div class="mt-8">
                <div class="flow-root">
                  <ul v-if="cart.length > 0" role="list" class="-my-6 divide-y divide-shihlin-red/5">
                    <li v-for="item in cart" :key="item.id" class="py-6 flex">
                      <div class="flex-shrink-0 w-20 h-20 border border-shihlin-red/10 rounded-lg overflow-hidden bg-shihlin-cream-dark flex items-center justify-center">
                        <img :src="item.image" :alt="item.name" class="w-full h-full object-cover object-center" />
                      </div>

                      <div class="ml-4 flex-1 flex flex-col">
                        <div>
                          <div class="flex justify-between text-base font-display font-bold text-shihlin-dark">
                            <h3>{{ item.name }}</h3>
                            <p class="ml-4 text-shihlin-red">{{ formatPrice(item.price * item.qty) }}</p>
                          </div>
                          <p class="mt-1 text-xs text-shihlin-dark/60">{{ formatPrice(item.price) }} / porsi</p>
                        </div>
                        <div class="flex-1 flex items-end justify-between text-sm">
                          <!-- Quantity Controls -->
                          <div class="flex items-center border border-shihlin-red/10 rounded-lg bg-white overflow-hidden">
                            <button 
                              @click="emit('updateQty', item.id, item.qty - 1)" 
                              class="p-1.5 hover:bg-shihlin-cream-dark text-shihlin-red"
                              :disabled="item.qty <= 1"
                            >
                              <Minus class="w-3.5 h-3.5" />
                            </button>
                            <span class="px-3 py-1 font-display font-bold text-shihlin-dark">{{ item.qty }}</span>
                            <button 
                              @click="emit('updateQty', item.id, item.qty + 1)" 
                              class="p-1.5 hover:bg-shihlin-cream-dark text-shihlin-red"
                            >
                              <Plus class="w-3.5 h-3.5" />
                            </button>
                          </div>

                          <div class="flex">
                            <button 
                              @click="emit('removeItem', item.id)"
                              type="button" 
                              class="font-medium text-shihlin-red hover:text-shihlin-red-dark flex items-center space-x-1 cursor-pointer"
                            >
                              <Trash2 class="w-4 h-4" />
                              <span class="hidden sm:inline">Hapus</span>
                            </button>
                          </div>
                        </div>
                      </div>
                    </li>
                  </ul>

                  <!-- Empty state -->
                  <div v-else class="text-center py-16 px-4">
                    <div class="inline-flex p-4 bg-shihlin-red/5 rounded-full text-shihlin-red mb-4">
                      <ShoppingBag class="w-12 h-12" />
                    </div>
                    <h3 class="text-lg font-display font-bold text-shihlin-dark">Keranjang Kosong</h3>
                    <p class="text-sm text-shihlin-dark/60 mt-1">Belum ada jajanan lezat di keranjangmu. Yuk, pesan sekarang!</p>
                    <button 
                      @click="navigateTo('menu'); isCartOpen = false" 
                      class="mt-6 px-6 py-2.5 bg-shihlin-red text-white font-display font-bold text-sm rounded-full shadow hover:bg-shihlin-red-dark transition-all cursor-pointer"
                    >
                      Mulai Belanja
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <!-- Footer Checkout Section -->
            <div v-if="cart.length > 0" class="border-t border-shihlin-red/10 py-6 px-4 sm:px-6 bg-shihlin-cream-dark">
              <div class="flex justify-between text-base font-display font-bold text-shihlin-dark">
                <p>Subtotal</p>
                <p class="text-xl text-shihlin-red">{{ formatPrice(totalPrice) }}</p>
              </div>
              <p class="mt-0.5 text-xs text-shihlin-dark/50">Harga belum termasuk ongkos kirim ojek online.</p>
              <div class="mt-6">
                <button 
                  @click="triggerCheckout"
                  class="w-full flex justify-center items-center px-6 py-3 border border-transparent rounded-full shadow-lg text-base font-display font-extrabold text-white bg-shihlin-red hover:bg-shihlin-red-dark transition-all cursor-pointer"
                >
                  Checkout via Ojek Online <ArrowRight class="w-5 h-5 ml-2" />
                </button>
              </div>
            </div>
          </div>
        </div>
      </div>
    </transition>
    
    <!-- Backdrop for cart drawer -->
    <div 
      v-show="isCartOpen" 
      @click="isCartOpen = false" 
      class="fixed inset-0 bg-black/40 z-40 backdrop-blur-xs transition-opacity duration-300"
    ></div>
  </nav>
</template>
