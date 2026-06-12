<script setup lang="ts">
import { ref, computed } from 'vue'
import { ShoppingBag, Search, Flame, Star, Coffee, Sparkles } from '@lucide/vue'

const emit = defineEmits<{
  (e: 'addToCart', item: any): void
}>()

const baseURL = import.meta.env.BASE_URL;
const searchQuery = ref('')
const selectedCategory = ref('semua')

const categories = ref([
  { id: 'semua', label: 'Semua Menu' },
  { id: 'ayam', label: 'Spesial Ayam' },
  { id: 'seafood', label: 'Seafood' },
  { id: 'sampingan', label: 'Sampingan' },
  { id: 'minuman', label: 'Minuman' }
])

const menuItems = ref([
  {
    id: 'xxl-chicken',
    name: 'XXL Crispy Chicken',
    category: 'ayam',
    description: 'Dada ayam fillet goreng tepung renyah khas Shihlin. Disajikan hangat dengan taburan bumbu bubuk bubuk pilihan Anda.',
    price: 48000,
    image: '/images/XXL_crispy_chicken.jpg',
    spicy: true,
    rating: 4.9,
    reviews: 1420
  },
  {
    id: 'oyster-mee-sua',
    name: 'Handmade Oyster Mee Sua',
    category: 'seafood',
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
    category: 'seafood',
    description: 'Tempura ikan premium khas pasar malam Taiwan dengan rasa seafood yang gurih, digoreng dadakan hingga garing dan kenyal.',
    price: 42000,
    image: '/images/Seafood_Tempura.jpg',
    spicy: true,
    rating: 4.7,
    reviews: 650
  },
  {
    id: 'potato-fries',
    name: 'Plum Sweet Potato Fries',
    category: 'sampingan',
    description: 'Ubi manis kuning goreng renyah yang ditaburi dengan bubuk plum asam manis khas Taiwan yang segar.',
    price: 32000,
    image: '/images/sweet_potato.jpg',
    spicy: false,
    rating: 4.8,
    reviews: 720
  },
  {
    id: 'bubble-tea',
    name: 'Brown Sugar Bubble Milk Tea',
    category: 'minuman',
    description: 'Teh susu klasik Taiwan dipadukan dengan sirup gula aren premium yang manis legit dan boba tapioka yang kenyal.',
    price: 28000,
    image: '/images/brown_sugar.jpg',
    spicy: false,
    rating: 4.9,
    reviews: 1040
  },
  {
    id: 'crispy-floss-crepe',
    name: 'Crispy Floss Egg Crepe',
    category: 'ayam',
    description: 'Crepe telur khas Taiwan bertabur daun bawang segar dan chicken floss gurih, digulung dan dipotong dadu.',
    price: 38000,
    image: '/images/crispy_floss.jpg', // Fallback to main chicken styling
    spicy: false,
    rating: 4.6,
    reviews: 450
  },
  {
    id: 'crispy-mushroom',
    name: 'Crispy Mushroom',
    category: 'sampingan',
    description: 'Jamur tiram pilihan berlapis tepung renyah Shihlin dengan bumbu gurih asin pedas yang menggugah selera.',
    price: 35000,
    image: '/images/crispy_mushroom.jpg', // Fallback to tempura visual style
    spicy: true,
    rating: 4.6,
    reviews: 320
  },
  {
    id: 'lemon-aloe',
    name: 'Honey Lemon Aloe Vera',
    category: 'minuman',
    description: 'Minuman madu lemon dingin yang segar dan kaya vitamin, dilengkapi dengan topping lidah buaya premium yang kenyal.',
    price: 25000,
    image: '/images/lemon_aloe.jpg', // Fallback to drink visual style
    spicy: false,
    rating: 4.7,
    reviews: 280
  }
])

// Filtered items computed property
const filteredItems = computed(() => {
  return menuItems.value.filter(item => {
    const matchesSearch = item.name.toLowerCase().includes(searchQuery.value.toLowerCase()) || 
                          item.description.toLowerCase().includes(searchQuery.value.toLowerCase())
    const matchesCategory = selectedCategory.value === 'semua' || item.category === selectedCategory.value
    
    return matchesSearch && matchesCategory
  })
})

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
  <div class="pt-24 pb-20 min-h-screen bg-shihlin-cream/30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Page Header -->
      <div class="text-center max-w-2xl mx-auto mb-10 space-y-3">
        <span class="inline-flex items-center space-x-1.5 bg-shihlin-gold/25 border border-shihlin-gold px-3.5 py-1 rounded-full text-shihlin-red font-display font-extrabold text-xs uppercase tracking-wide">
          <Coffee class="w-4 h-4 text-shihlin-red" />
          <span>Daftar Menu Makanan</span>
        </span>
        <h1 class="font-display font-black text-3xl sm:text-4xl text-shihlin-dark">
          Pilih Menu Favoritmu
        </h1>
        <div class="w-12 h-1 bg-shihlin-red mx-auto rounded"></div>
        <p class="text-sm text-shihlin-dark/60 font-sans">
          Semua produk kami disajikan hangat dan dibuat secara higienis saat Anda memesan.
        </p>
      </div>

      <!-- Search & Filters Container -->
      <div class="space-y-6 mb-12">
        <!-- Search bar -->
        <div class="max-w-md mx-auto relative flex items-center bg-white border border-shihlin-red/10 rounded-full shadow-sm focus-within:border-shihlin-red transition-all p-1">
          <Search class="w-5 h-5 text-gray-400 ml-4 shrink-0" />
          <input 
            type="text" 
            v-model="searchQuery" 
            placeholder="Cari menu Shihlin..." 
            class="w-full bg-transparent border-none outline-none px-3 py-2 text-sm text-shihlin-dark font-sans"
          />
          <button 
            v-if="searchQuery" 
            @click="searchQuery = ''"
            class="text-xs font-bold text-gray-400 hover:text-shihlin-red px-3 cursor-pointer"
          >
            Bersihkan
          </button>
        </div>

        <!-- Category Buttons Slider/Grid -->
        <div class="flex flex-wrap justify-center gap-2 sm:gap-3">
          <button 
            v-for="cat in categories" 
            :key="cat.id"
            @click="selectedCategory = cat.id"
            :class="[
              'px-5 py-2.5 rounded-full font-display text-sm font-bold shadow-sm transition-all duration-200 cursor-pointer',
              selectedCategory === cat.id 
                ? 'bg-shihlin-red text-white border-none' 
                : 'bg-white text-shihlin-dark border border-shihlin-red/10 hover:bg-shihlin-red/5'
            ]"
          >
            {{ cat.label }}
          </button>
        </div>
      </div>

      <!-- Menu Grid -->
      <transition-group 
        tag="div" 
        name="fade"
        class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6"
      >
        <div 
          v-for="item in filteredItems" 
          :key="item.id"
          class="bg-white rounded-3xl border border-shihlin-red/5 shadow-sm overflow-hidden hover:shadow-lg transition-all duration-300 flex flex-col group"
        >
          <!-- Image Container -->
          <div class="relative aspect-square overflow-hidden bg-shihlin-cream flex items-center justify-center p-6 border-b border-shihlin-red/5">
            <!-- Badge Promo/Best seller -->
            <span 
              v-if="item.id === 'xxl-chicken' || item.id === 'oyster-mee-sua'"
              class="absolute top-3 left-3 bg-shihlin-gold text-shihlin-red font-display font-extrabold text-2xs px-2.5 py-1 rounded-full shadow flex items-center space-x-0.5"
            >
              <Star class="w-3 h-3 fill-shihlin-red" />
              <span>Favorit</span>
            </span>

            <img 
              :src="baseURL + item.image" 
              :alt="item.name" 
              class="w-full h-full object-contain transform group-hover:scale-103 transition-transform duration-300 drop-shadow-sm"
            />
            
            <!-- Spicy label -->
            <span v-if="item.spicy" class="absolute bottom-3 right-3 bg-red-100 text-red-600 font-display font-bold text-3xs px-2 py-0.5 rounded border border-red-200 flex items-center space-x-0.5">
              <Flame class="w-3 h-3 fill-red-500 text-red-500" />
              <span>Pedas</span>
            </span>
          </div>

          <!-- Product Details -->
          <div class="p-5 flex-1 flex flex-col justify-between space-y-4">
            <div class="space-y-1">
              <h3 class="font-display font-extrabold text-base text-shihlin-dark group-hover:text-shihlin-red transition-colors">
                {{ item.name }}
              </h3>
              <div class="flex items-center space-x-1 text-2xs text-shihlin-dark/60">
                <Star class="w-3 h-3 fill-shihlin-gold text-shihlin-gold" />
                <span class="font-bold text-shihlin-dark">{{ item.rating }}</span>
                <span>({{ item.reviews }} reviews)</span>
              </div>
              <p class="text-2xs text-shihlin-dark/50 leading-relaxed font-sans pt-1">
                {{ item.description }}
              </p>
            </div>

            <!-- Price and Buy Action -->
            <div class="space-y-3">
              <div class="flex justify-between items-center border-t border-shihlin-red/5 pt-3">
                <span class="text-3xs text-shihlin-dark/50 font-sans">Harga</span>
                <span class="font-display font-extrabold text-base text-shihlin-red">{{ formatPrice(item.price) }}</span>
              </div>
              <button 
                @click="handleAddToCart(item)"
                class="w-full flex items-center justify-center space-x-1.5 py-2.5 bg-shihlin-red text-white hover:bg-shihlin-red-dark font-display font-bold text-xs rounded-full shadow transition-all cursor-pointer"
              >
                <ShoppingBag class="w-3.5 h-3.5" />
                <span>Tambah Ke Keranjang</span>
              </button>
            </div>
          </div>
        </div>
      </transition-group>

      <!-- Empty state when no items match filter/search -->
      <div v-if="filteredItems.length === 0" class="text-center py-20">
        <div class="inline-flex p-4 bg-shihlin-red/5 rounded-full text-shihlin-red mb-3">
          <Search class="w-10 h-10" />
        </div>
        <h3 class="text-lg font-display font-bold text-shihlin-dark">Menu Tidak Ditemukan</h3>
        <p class="text-sm text-shihlin-dark/60 mt-1">Gagal menemukan menu dengan kata kunci "{{ searchQuery }}". Coba cari menu lainnya.</p>
        <button 
          @click="searchQuery = ''; selectedCategory = 'semua'"
          class="mt-4 px-6 py-2 bg-shihlin-red text-white font-display font-bold text-sm rounded-full shadow hover:bg-shihlin-red-dark cursor-pointer"
        >
          Reset Pencarian
        </button>
      </div>

    </div>
  </div>
</template>
