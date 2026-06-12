<script setup lang="ts">
import { ref } from 'vue'
import { ShieldCheck, Flame, ChefHat, Heart, Award, Users } from '@lucide/vue'

const baseURL = import.meta.env.BASE_URL;
const values = ref([
  {
    icon: ShieldCheck,
    title: 'Bahan Segar & Berkualitas',
    description: 'Kami hanya menggunakan dada ayam fillet premium yang segar dan tidak dibekukan dalam jangka panjang untuk menjaga kelembutan dan serat daging tetap juicy.',
    colorClass: 'text-green-600 bg-green-50'
  },
  {
    icon: Flame,
    title: 'Digoreng Dadakan (Made-To-Order)',
    description: 'Jajanan Anda baru akan digoreng dan dibumbui setelah pesanan diterima. Menjamin kerenyahan maksimal (crispy) dan kehangatan hidangan saat disajikan.',
    colorClass: 'text-shihlin-red bg-shihlin-red/5'
  },
  {
    icon: ChefHat,
    title: 'Bumbu Rahasia Khas Taiwan',
    description: 'Resep bumbu bubuk Shihlin diimpor langsung dari Taiwan untuk menjaga keaslian rasa gurih, pedas, manis, dan aromatik khas pasar malam tradisional.',
    colorClass: 'text-shihlin-gold bg-shihlin-gold/10'
  }
])

const stats = ref([
  { value: '150+', label: 'Cabang Outlet' },
  { value: '20+', label: 'Tahun Melayani' },
  { value: '1M+', label: 'Pelanggan Setia' }
])

const milestones = ref([
  { year: '2003', title: 'Outlet Pertama Berdiri', desc: 'Shihlin Taiwan Street Snacks pertama kali diperkenalkan di Singapura dan langsung menjadi fenomena kuliner.' },
  { year: '2005', title: 'Ekspansi ke Indonesia', desc: 'Outlet pertama dibuka di Jakarta, membawa kelezatan XXL Crispy Chicken langsung ke pecinta kuliner Indonesia.' },
  { year: '2012', title: 'Sertifikasi Halal Resmi', desc: 'Mendapatkan sertifikasi halal resmi dari MUI (BPJPH) untuk memberikan ketenangan konsumsi bagi seluruh pelanggan.' },
  { year: '2023', title: '20 Tahun Kelezatan', desc: 'Merayakan dua dekade menyajikan cita rasa pasar malam Taiwan yang otentik dan konsisten di seluruh Indonesia.' }
])
</script>

<template>
  <div class="pt-24 pb-20 min-h-screen bg-shihlin-cream/30 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Header -->
      <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
        <span class="inline-flex items-center space-x-1 bg-shihlin-red/10 border border-shihlin-red/20 px-3.5 py-1 rounded-full text-shihlin-red font-display font-extrabold text-xs uppercase tracking-wide">
          <Heart class="w-4 h-4 fill-shihlin-red text-shihlin-red" />
          <span>Kisah Kami</span>
        </span>
        <h1 class="font-display font-black text-3xl sm:text-4xl text-shihlin-dark">
          Tentang Shihlin Snacks
        </h1>
        <div class="w-12 h-1 bg-shihlin-red mx-auto rounded"></div>
      </div>

      <!-- Story Section (Grid 2 Cols) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center mb-20">
        <!-- Visual (5 Cols) -->
        <div class="lg:col-span-5 relative flex justify-center">
          <div class="absolute inset-0 bg-shihlin-gold/20 rounded-3xl blur-3xl -z-10"></div>
          <div class="relative w-full max-w-sm aspect-3/4 rounded-3xl border border-shihlin-red/10 overflow-hidden shadow-xl bg-shihlin-cream">
            <img 
              :src='baseURL + "/images/Shihlin_Logo.jpg"' 
              alt="Crispy Chicken" 
              class="w-full h-full object-contain p-6 scale-90"
            />
          </div>
          <!-- Decorative Stamp -->
          <div class="absolute -bottom-6 -right-6 bg-shihlin-red text-shihlin-gold border-4 border-white font-display font-extrabold p-4 rounded-full shadow-lg transform -rotate-12">
            100% Otentik
          </div>
        </div>

        <!-- Text (7 Cols) -->
        <div class="lg:col-span-7 space-y-6">
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-shihlin-dark">
            Membawa Suasana Pasar Malam Taiwan Ke Hadapan Anda
          </h2>
          <div class="w-12 h-0.5 bg-shihlin-red rounded"></div>
          <div class="space-y-4 font-sans text-sm sm:text-base text-shihlin-dark/70 leading-relaxed">
            <p>
              Terinspirasi dari suasana malam yang semarak, aroma bumbu panggangan yang harum, dan kemeriahan <strong>Pasar Malam Shihlin (Shihlin Night Market)</strong> yang terkenal di Taipei, brand kami didirikan untuk menghadirkan kembali pengalaman jajanan jalanan (street food) yang autentik tersebut.
            </p>
            <p>
              Setiap menu yang kami sajikan, mulai dari XXL Crispy Chicken yang renyah dan gurih, Handmade Oyster Mee Sua yang menenangkan jiwa, hingga Seafood Tempura yang empuk dan kenyal, dibuat dengan mengikuti resep tradisional asli Taiwan yang telah disempurnakan.
            </p>
            <p>
              Kami percaya bahwa makanan lezat berawal dari bahan makanan yang berkualitas. Oleh sebab itu, kami sangat selektif dalam memilih pemasok bahan baku lokal dan mengimpor bumbu rahasia kami langsung dari Taiwan untuk memastikan standar rasa yang konsisten di mana pun Anda berada.
            </p>
          </div>
        </div>
      </div>

      <!-- Stats Row -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-6 bg-white border border-shihlin-red/5 shadow-sm rounded-3xl p-8 mb-20 text-center relative">
        <div v-for="stat in stats" :key="stat.label" class="space-y-1">
          <p class="font-display font-black text-4xl text-shihlin-red">{{ stat.value }}</p>
          <p class="text-sm font-sans text-shihlin-dark/60">{{ stat.label }}</p>
        </div>
      </div>

      <!-- Core Values Section -->
      <div class="mb-20 space-y-10">
        <div class="text-center max-w-xl mx-auto space-y-2">
          <h2 class="font-display font-extrabold text-2xl text-shihlin-dark">
            Mengapa Memilih Shihlin?
          </h2>
          <p class="text-sm text-shihlin-dark/60 font-sans">Komitmen kami untuk menyajikan jajanan terbaik untuk Anda.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <div 
            v-for="val in values" 
            :key="val.title"
            class="bg-white border border-shihlin-red/5 rounded-3xl p-8 hover:shadow-lg hover:-translate-y-1 transition-all duration-300 flex flex-col items-center text-center space-y-4 shadow-sm"
          >
            <div :class="['p-4 rounded-2xl text-shihlin-red', val.colorClass]">
              <component :is="val.icon" class="w-8 h-8" />
            </div>
            <h3 class="font-display font-extrabold text-lg text-shihlin-dark">
              {{ val.title }}
            </h3>
            <p class="text-xs font-sans text-shihlin-dark/60 leading-relaxed">
              {{ val.description }}
            </p>
          </div>
        </div>
      </div>

      <!-- Timeline Milestones -->
      <div class="space-y-12">
        <div class="text-center max-w-xl mx-auto space-y-2">
          <h2 class="font-display font-extrabold text-2xl text-shihlin-dark">
            Perjalanan Sejarah Kami
          </h2>
          <p class="text-sm text-shihlin-dark/60 font-sans">Langkah-langkah penting perkembangan Shihlin di dunia kuliner.</p>
        </div>

        <!-- Vertical Timeline layout -->
        <div class="relative max-w-3xl mx-auto font-sans">
          <!-- Central Line -->
          <div class="absolute left-1/2 transform -translate-x-1/2 w-0.5 h-full bg-shihlin-red/20"></div>

          <!-- Milestones Grid -->
          <div class="space-y-12">
            <div 
              v-for="(mile, index) in milestones" 
              :key="mile.year"
              :class="[
                'relative flex items-center justify-between',
                index % 2 === 0 ? 'flex-row' : 'flex-row-reverse'
              ]"
            >
              <!-- Empty spacer to push content left/right -->
              <div class="w-5/12 hidden md:block"></div>

              <!-- Central Node -->
              <div class="absolute left-1/2 transform -translate-x-1/2 w-8 h-8 bg-shihlin-red border-4 border-white rounded-full flex items-center justify-center text-shihlin-gold shadow z-10">
                <span class="text-2xs font-bold">{{ index + 1 }}</span>
              </div>

              <!-- Content Card -->
              <div class="w-full md:w-5/12 bg-white border border-shihlin-red/5 p-6 rounded-3xl shadow-sm space-y-2 relative">
                <!-- Year floating badge -->
                <span class="inline-block bg-shihlin-red text-white font-display font-bold text-xs px-3 py-1 rounded-full">
                  {{ mile.year }}
                </span>
                <h3 class="font-display font-extrabold text-base text-shihlin-dark pt-1">
                  {{ mile.title }}
                </h3>
                <p class="text-xs text-shihlin-dark/60 leading-relaxed">
                  {{ mile.desc }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>
