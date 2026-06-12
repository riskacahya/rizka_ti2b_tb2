<script setup lang="ts">
import { ref } from 'vue'
import { Clock, MapPin, Mail, Send } from '@lucide/vue'

const emit = defineEmits<{
  (e: 'navigate', page: string): void
}>()

const email = ref('')
const isSubscribed = ref(false)
const errorMsg = ref('')

const handleSubscribe = () => {
  if (!email.value) {
    errorMsg.value = 'Silakan masukkan email Anda.'
    return
  }
  const regex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!regex.test(email.value)) {
    errorMsg.value = 'Format email tidak valid.'
    return
  }

  errorMsg.value = ''
  isSubscribed.value = true
  email.value = ''
  
  setTimeout(() => {
    isSubscribed.value = false
  }, 4000)
}

const navigateTo = (page: string) => {
  emit('navigate', page)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}
</script>

<template>
  <footer class="bg-shihlin-charcoal text-white pt-16 pb-8 border-t-4 border-shihlin-red mt-auto">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Footer Top Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
        
        <!-- Brand Info Column -->
        <div class="flex flex-col space-y-4">
          <div class="flex items-center cursor-pointer" @click="navigateTo('home')">
            <div class="bg-shihlin-red text-shihlin-gold px-3 py-1.5 rounded-lg font-display font-extrabold text-xl border-2 border-shihlin-gold shadow-md">
              Shihlin
            </div>
            <span class="ml-2 font-display text-sm font-bold tracking-widest text-shihlin-gold uppercase">
              Street Snacks
            </span>
          </div>
          <p class="text-sm text-gray-400 leading-relaxed font-sans">
            Menyajikan jajanan pasar khas Taiwan paling otentik sejak tahun 2003. Renyah di luar, juicy di dalam, dibalut dengan bumbu rahasia kami.
          </p>
          <!-- Social Icons -->
          <div class="flex space-x-3 pt-2">
            <a href="https://instagram.com" target="_blank" class="w-10 h-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center text-gray-400 hover:bg-shihlin-red hover:text-white hover:border-shihlin-red transition-all duration-300">
              <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
            </a>
            <a href="https://facebook.com" target="_blank" class="w-10 h-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center text-gray-400 hover:bg-shihlin-red hover:text-white hover:border-shihlin-red transition-all duration-300">
              <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M18 2h-3a5 5 0 0 0 -5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"></path></svg>
            </a>
            <a href="mailto:info@shihlinsnacks.co.id" class="w-10 h-10 rounded-full bg-white/5 border border-white/10 flex items-center justify-center text-gray-400 hover:bg-shihlin-red hover:text-white hover:border-shihlin-red transition-all duration-300">
              <Mail class="w-5 h-5" />
            </a>
          </div>
        </div>

        <!-- Quick Navigation -->
        <div>
          <h3 class="font-display font-bold text-lg text-shihlin-gold mb-5 relative inline-block after:content-[''] after:absolute after:bottom-[-6px] after:left-0 after:w-8 after:h-0.5 after:bg-shihlin-red">
            Peta Situs
          </h3>
          <ul class="space-y-3 font-sans text-sm">
            <li>
              <button @click="navigateTo('home')" class="text-gray-400 hover:text-shihlin-gold hover:translate-x-1.5 transition-all duration-200 cursor-pointer">
                Beranda
              </button>
            </li>
            <li>
              <button @click="navigateTo('menu')" class="text-gray-400 hover:text-shihlin-gold hover:translate-x-1.5 transition-all duration-200 cursor-pointer">
                Menu Makanan
              </button>
            </li>
            <li>
              <button @click="navigateTo('about')" class="text-gray-400 hover:text-shihlin-gold hover:translate-x-1.5 transition-all duration-200 cursor-pointer">
                Tentang Kami
              </button>
            </li>
            <li>
              <button @click="navigateTo('contact')" class="text-gray-400 hover:text-shihlin-gold hover:translate-x-1.5 transition-all duration-200 cursor-pointer">
                Kontak & Lokasi
              </button>
            </li>
          </ul>
        </div>

        <!-- Operational & Contact Info -->
        <div>
          <h3 class="font-display font-bold text-lg text-shihlin-gold mb-5 relative inline-block after:content-[''] after:absolute after:bottom-[-6px] after:left-0 after:w-8 after:h-0.5 after:bg-shihlin-red">
            Jam Layanan
          </h3>
          <ul class="space-y-4 font-sans text-sm text-gray-400">
            <li class="flex items-start space-x-3">
              <Clock class="w-5 h-5 text-shihlin-red shrink-0 mt-0.5" />
              <div>
                <p class="font-bold text-white">Jam Operasional</p>
                <p class="text-xs">Setiap Hari: 10:00 - 22:00 WIB</p>
              </div>
            </li>
            <li class="flex items-start space-x-3">
              <MapPin class="w-5 h-5 text-shihlin-red shrink-0 mt-0.5" />
              <div>
                <p class="font-bold text-white">Kantor Pusat</p>
                <p class="text-xs">Jl. Boulevard Raya Block WA2 No. 12-14, Kelapa Gading, Jakarta Utara</p>
              </div>
            </li>
          </ul>
        </div>

        <!-- Newsletter Column -->
        <div class="flex flex-col space-y-4">
          <h3 class="font-display font-bold text-lg text-shihlin-gold mb-1 relative inline-block after:content-[''] after:absolute after:bottom-[-6px] after:left-0 after:w-8 after:h-0.5 after:bg-shihlin-red">
            Dapatkan Promo Spesial!
          </h3>
          <p class="text-sm text-gray-400 font-sans leading-relaxed">
            Daftarkan email Anda untuk mendapatkan info menu baru, voucher diskon, dan kejutan promo eksklusif.
          </p>
          <form @submit.prevent="handleSubscribe" class="flex flex-col space-y-2">
            <div class="flex bg-white/5 border border-white/10 rounded-full p-1 focus-within:border-shihlin-red transition-all duration-300">
              <input 
                type="email" 
                v-model="email" 
                placeholder="Masukkan email Anda" 
                class="flex-1 bg-transparent border-none outline-none px-4 py-2 text-sm text-white placeholder-gray-500"
              />
              <button type="submit" class="bg-shihlin-red text-white p-2 rounded-full hover:bg-shihlin-red-dark transition-all duration-200 cursor-pointer" aria-label="Subscribe">
                <Send class="w-4 h-4" />
              </button>
            </div>
            <span v-if="isSubscribed" class="text-xs text-green-400 font-sans mt-1">
              ✓ Pendaftaran Berhasil! Cek inbox email Anda secara berkala.
            </span>
            <span v-if="errorMsg" class="text-xs text-shihlin-red font-sans mt-1">
              ✗ {{ errorMsg }}
            </span>
          </form>
        </div>

      </div>

      <!-- Divider -->
      <div class="border-t border-white/10 my-8"></div>

      <!-- Footer Bottom -->
      <div class="flex flex-col md:flex-row justify-between items-center space-y-4 md:space-y-0 text-xs text-gray-500 font-sans">
        <p>
          &copy; {{ new Date().getFullYear() }} Shihlin Taiwan Street Snacks Indonesia. Seluruh hak cipta dilindungi undang-undang.
        </p>
        <div class="flex space-x-4">
          <a href="#" class="hover:text-shihlin-gold transition-colors" @click.prevent>Kebijakan Privasi</a>
          <span>•</span>
          <a href="#" class="hover:text-shihlin-gold transition-colors" @click.prevent>Syarat & Ketentuan</a>
        </div>
      </div>
    </div>
  </footer>
</template>
