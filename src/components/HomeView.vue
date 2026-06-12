<script setup lang="ts">
import { ref } from 'vue'
import { ShoppingBag, ArrowRight, Star, ShieldCheck, Flame, Sparkles } from '@lucide/vue'

const emit = defineEmits<{
  (e: 'navigate', page: string): void
  (e: 'addToCart', item: any): void
}>()

const baseURL = import.meta.env.BASE_URL;
const bestSellers = ref([
  {
    id: 'xxl-chicken',
    name: 'XXL Crispy Chicken',
    description: 'Dada ayam fillet super besar digoreng renyah dengan balutan tepung khas Shihlin, dipotong tipis dan ditaburi bumbu bubuk pilihan.',
    price: 48000,
    image: '/images/XXL_crispy_chicken.jpg',
    spicy: true,
    rating: 4.9,
    reviews: 1420
  },
  {
    id: 'oyster-mee-sua',
    name: 'Handmade Oyster Mee Sua',
    description: 'Mie sutra khas Taiwan bertekstur lembut disajikan dengan kuah kental kaldu ayam hangat, tiram segar, dan suwiran ayam gurih.',
    price: 45000,
    image: '/images/mee_sua.jpg',
    spicy: false,
    rating: 4.8,
    reviews: 890
  },
  {
    id: 'seafood-tempura',
    name: 'Seafood Tempura',
    description: 'Tempura ikan premium khas pasar malam Taiwan dengan rasa seafood yang gurih, digoreng dadakan hingga garing dan kenyal.',
    price: 42000,
    image: '/images/Seafood_Tempura.jpg',
    spicy: true,
    rating: 4.7,
    reviews: 650
  }
])

const formatPrice = (value: number) => {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0
  }).format(value)
}

const handleAddToCart = (product: any) => {
  emit('addToCart', {
    id: product.id,
    name: product.name,
    price: product.price,
    image: product.image
  })
}
</script>

<template>
  <div class="pt-20">
    <!-- Hero Section -->
    <section class="relative bg-gradient-to-br from-shihlin-cream to-shihlin-gold/15 overflow-hidden py-16 lg:py-24">
      <!-- Background Elements -->
      <div class="absolute inset-0 z-0 opacity-40">
        <div class="absolute top-10 left-10 w-72 h-72 bg-shihlin-gold/20 rounded-full blur-3xl"></div>
        <div class="absolute bottom-10 right-10 w-96 h-96 bg-shihlin-red/10 rounded-full blur-3xl"></div>
      </div>

      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
          
          <!-- Text Content (5 Columns) -->
          <div class="lg:col-span-5 text-center lg:text-left space-y-6">
            <div class="inline-flex items-center space-x-2 bg-shihlin-red/10 border border-shihlin-red/20 px-4 py-1.5 rounded-full text-shihlin-red font-display font-bold text-xs uppercase tracking-wider">
              <Sparkles class="w-4 h-4 text-shihlin-gold animate-bounce" />
              <span>Otentik Taiwan Street Food</span>
            </div>
            
            <h1 class="font-display font-extrabold text-4xl sm:text-5xl lg:text-6xl text-shihlin-dark leading-tight">
              Nikmati Sensasi <br class="hidden sm:inline" />
              <span class="text-shihlin-red relative inline-block">
                Street Food
                <span class="absolute bottom-1 left-0 w-full h-2 bg-shihlin-gold/40 -z-10 rounded"></span>
              </span> <br />
              Taiwan Asli!
            </h1>
            
            <p class="text-base sm:text-lg text-shihlin-dark/70 font-sans leading-relaxed max-w-xl mx-auto lg:mx-0">
              Garing di luar, empuk dan juicy di dalam! Manjakan lidahmu dengan kelezatan legendaris <strong class="text-shihlin-red">XXL Crispy Chicken</strong> dan bumbu rahasia warisan pasar malam Taiwan.
            </p>
            
            <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4">
              <button 
                @click="emit('navigate', 'menu')" 
                class="px-8 py-4 bg-shihlin-red text-white hover:bg-shihlin-red-dark font-display font-bold text-base rounded-full shadow-lg hover:shadow-xl transform hover:-translate-y-0.5 transition-all duration-200 flex items-center justify-center space-x-2 cursor-pointer"
              >
                <span>Lihat Menu Lengkap</span>
                <ArrowRight class="w-5 h-5" />
              </button>
              <button 
                @click="emit('navigate', 'contact')" 
                class="px-8 py-4 bg-white text-shihlin-red border border-shihlin-red/20 hover:bg-shihlin-cream-dark font-display font-bold text-base rounded-full shadow-sm hover:shadow transition-all duration-200 cursor-pointer"
              >
                Cari Cabang Terdekat
              </button>
            </div>

            <!-- Operational hours indicator -->
            <div class="pt-4 border-t border-shihlin-red/10 flex items-center justify-center lg:justify-start space-x-4 text-xs text-shihlin-dark/60">
              <span class="flex items-center"><Star class="w-4 h-4 text-shihlin-gold mr-1 fill-shihlin-gold" /> Terjual 1 Juta+ Porsi</span>
              <span class="text-shihlin-red">|</span>
              <span class="flex items-center"><ShieldCheck class="w-4 h-4 text-green-600 mr-1" /> 100% Bahan Segar</span>
            </div>
          </div>

          <!-- Hero Image (7 Columns) -->
          <div class="lg:col-span-7 flex justify-center relative">
            <!-- Glowing background aura -->
            <div class="absolute w-80 h-80 sm:w-110 sm:h-110 bg-shihlin-gold rounded-full filter blur-3xl opacity-20 animate-pulse"></div>
            
            <!-- Product frame -->
            <div class="relative w-full max-w-md sm:max-w-lg aspect-square float-anim z-10">
              <img 
                :src='baseURL + "/images/Shihlin_Logo.jpg"' 
                alt="XXL Crispy Chicken Shihlin" 
                class="w-full h-full object-contain drop-shadow-[0_20px_50px_rgba(211,47,47,0.4)]"
              />
              
              <!-- Promo badge overlay -->
              <div class="absolute -top-4 -right-4 sm:-right-8 bg-shihlin-gold text-shihlin-red border-4 border-white font-display font-black text-center p-3 rounded-2xl rotate-12 shadow-xl animate-pulse">
                <p class="text-xs uppercase tracking-wider font-bold">Terpopuler</p>
                <p class="text-xl sm:text-2xl">BEST SELLER</p>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- Brief Introduction Section -->
    <section class="py-16 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center max-w-3xl mx-auto space-y-4">
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-shihlin-dark">
            Tentang Shihlin Taiwan Street Snacks
          </h2>
          <div class="w-16 h-1 bg-shihlin-red mx-auto rounded"></div>
          <p class="text-sm sm:text-base text-shihlin-dark/70 font-sans leading-relaxed">
            Shihlin Taiwan Street Snacks adalah jaringan makanan cepat saji terkemuka yang menghadirkan jajanan khas pasar malam Taiwan ke Indonesia. Dengan mengutamakan cita rasa otentik, setiap produk kami disiapkan segar dan digoreng dadakan (made-to-order) dengan campuran bumbu premium untuk memastikan kerenyahan maksimal di setiap gigitan.
          </p>
          <button 
            @click="emit('navigate', 'about')" 
            class="text-shihlin-red hover:text-shihlin-red-dark font-display font-bold text-sm inline-flex items-center space-x-1 mt-2 group cursor-pointer"
          >
            <span>Selengkapnya Tentang Kami</span>
            <ArrowRight class="w-4 h-4 transform group-hover:translate-x-1 transition-transform" />
          </button>
        </div>
      </div>
    </section>

    <!-- Best Seller Section -->
    <section class="py-16 bg-shihlin-cream-dark/50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        
        <!-- Header -->
        <div class="flex flex-col sm:flex-row sm:justify-between sm:items-end mb-12">
          <div class="text-center sm:text-left space-y-2">
            <h2 class="font-display font-extrabold text-3xl text-shihlin-dark flex items-center justify-center sm:justify-start">
              <Flame class="w-7 h-7 text-shihlin-red mr-2 fill-shihlin-red animate-pulse" />
              Menu Best Seller
            </h2>
            <p class="text-sm text-shihlin-dark/60 font-sans">Jajanan paling favorit yang selalu dirindukan rasanya.</p>
          </div>
          <button 
            @click="emit('navigate', 'menu')" 
            class="hidden sm:inline-flex items-center space-x-1.5 px-6 py-2.5 bg-white border border-shihlin-red/10 text-shihlin-red hover:bg-shihlin-red hover:text-white rounded-full font-display font-bold text-sm transition-all cursor-pointer"
          >
            <span>Lihat Semua Menu</span>
            <ArrowRight class="w-4 h-4" />
          </button>
        </div>

        <!-- Product Cards Grid -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div 
            v-for="product in bestSellers" 
            :key="product.id"
            class="bg-white rounded-3xl border border-shihlin-red/5 shadow-md overflow-hidden hover:shadow-xl hover:-translate-y-1 transition-all duration-300 flex flex-col group"
          >
            <!-- Image Frame -->
            <div class="relative aspect-square overflow-hidden bg-shihlin-cream flex items-center justify-center p-6 border-b border-shihlin-red/5">
              <!-- Best Seller Badge -->
              <span class="absolute top-4 left-4 z-10 bg-shihlin-red text-white font-display font-extrabold text-xs px-3.5 py-1.5 rounded-full shadow flex items-center space-x-1">
                <Star class="w-3.5 h-3.5 fill-shihlin-gold text-shihlin-gold" />
                <span>Best Seller</span>
              </span>

              <img 
                :src="baseURL + product.image" 
                :alt="product.name" 
                class="w-full h-full object-contain transform group-hover:scale-105 transition-transform duration-300 drop-shadow-md"
              />
              
              <!-- Hot Spiciness overlay -->
              <span v-if="product.spicy" class="absolute bottom-4 right-4 bg-orange-100 text-orange-600 font-display font-bold text-xxs px-2.5 py-1 rounded-md border border-orange-200 flex items-center space-x-0.5">
                <Flame class="w-3.5 h-3.5 fill-orange-500 text-orange-500" />
                <span>Pedas Pilihan</span>
              </span>
            </div>

            <!-- Content Card -->
            <div class="p-6 flex-1 flex flex-col justify-between space-y-4">
              <div class="space-y-2">
                <!-- Title & Rating -->
                <div class="flex justify-between items-start">
                  <h3 class="font-display font-extrabold text-lg text-shihlin-dark leading-tight group-hover:text-shihlin-red transition-colors">
                    {{ product.name }}
                  </h3>
                </div>
                
                <!-- Rating Stars -->
                <div class="flex items-center space-x-1 text-xs text-shihlin-dark/70">
                  <div class="flex text-shihlin-gold">
                    <Star v-for="i in 5" :key="i" class="w-3.5 h-3.5 fill-shihlin-gold text-shihlin-gold" />
                  </div>
                  <span class="font-bold ml-1">{{ product.rating }}</span>
                  <span class="text-shihlin-dark/40">({{ product.reviews }} rating)</span>
                </div>

                <p class="text-xs text-shihlin-dark/60 font-sans leading-relaxed">
                  {{ product.description }}
                </p>
              </div>

              <div class="space-y-3">
                <div class="flex justify-between items-center border-t border-shihlin-red/5 pt-4">
                  <span class="text-xs text-shihlin-dark/50 font-sans">Harga</span>
                  <span class="font-display font-extrabold text-xl text-shihlin-red">{{ formatPrice(product.price) }}</span>
                </div>

                <!-- Add to Cart Action -->
                <button 
                  @click="handleAddToCart(product)"
                  class="w-full flex items-center justify-center space-x-2 py-3 bg-shihlin-red text-white hover:bg-shihlin-red-dark font-display font-bold text-sm rounded-full shadow hover:shadow-md transition-all cursor-pointer"
                >
                  <ShoppingBag class="w-4 h-4" />
                  <span>Tambah ke Keranjang</span>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Mobile CTA View All -->
        <div class="mt-8 text-center sm:hidden">
          <button 
            @click="emit('navigate', 'menu')" 
            class="w-full py-3 bg-white border border-shihlin-red/25 text-shihlin-red rounded-full font-display font-bold text-sm cursor-pointer"
          >
            Lihat Semua Menu Makanan
          </button>
        </div>

      </div>
    </section>
  </div>
</template>
