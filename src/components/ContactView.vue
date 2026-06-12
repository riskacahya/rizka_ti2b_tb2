<script setup lang="ts">
import { ref, reactive } from 'vue'
import { MapPin, Phone, Clock, Mail, MessageSquare, ArrowUpRight, Send, CheckCircle } from '@lucide/vue'

const branches = ref([
  {
    id: 1,
    name: 'Shihlin Grand Indonesia',
    mall: 'East Mall, Lantai 5, Food Print',
    city: 'Jakarta Pusat',
    phone: '(021) 2358-0088',
    hours: '10:00 - 22:00 WIB',
    mapLink: 'https://maps.google.com'
  },
  {
    id: 2,
    name: 'Shihlin Central Park Mall',
    mall: 'Lantai LG, Food Hall Area',
    city: 'Jakarta Barat',
    phone: '(021) 5698-5000',
    hours: '10:00 - 22:00 WIB',
    mapLink: 'https://maps.google.com'
  },
  {
    id: 3,
    name: 'Shihlin Mall Kelapa Gading 3',
    mall: 'Lantai 3, Food Temptation',
    city: 'Jakarta Utara',
    phone: '(021) 4585-3999',
    hours: '10:00 - 22:00 WIB',
    mapLink: 'https://maps.google.com'
  },
  {
    id: 4,
    name: 'Shihlin Paskal 23',
    mall: 'Lantai 2, Food Market',
    city: 'Bandung',
    phone: '(022) 2056-8888',
    hours: '10:00 - 22:00 WIB',
    mapLink: 'https://maps.google.com'
  }
])

const activeBranch = ref(1)

const deliveryServices = ref([
  {
    name: 'GoFood',
    color: 'bg-[#00AA13] hover:bg-[#009010]',
    logoText: 'GoFood',
    link: 'https://gofood.co.id'
  },
  {
    name: 'GrabFood',
    color: 'bg-[#00B14F] hover:bg-[#009E44]',
    logoText: 'GrabFood',
    link: 'https://food.grab.com'
  },
  {
    name: 'ShopeeFood',
    color: 'bg-[#EE4D2D] hover:bg-[#D73C1E]',
    logoText: 'ShopeeFood',
    link: 'https://shopee.co.id/food'
  }
])

const form = reactive({
  name: '',
  email: '',
  message: ''
})

const errors = reactive({
  name: '',
  email: '',
  message: ''
})

const isSubmitting = ref(false)
const isSuccess = ref(false)

const validateForm = () => {
  let isValid = true
  
  if (!form.name.trim()) {
    errors.name = 'Nama lengkap wajib diisi.'
    isValid = false
  } else {
    errors.name = ''
  }

  if (!form.email.trim()) {
    errors.email = 'Alamat email wajib diisi.'
    isValid = false
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    errors.email = 'Format email tidak valid.'
    isValid = false
  } else {
    errors.email = ''
  }

  if (!form.message.trim()) {
    errors.message = 'Pesan Anda tidak boleh kosong.'
    isValid = false
  } else if (form.message.length < 10) {
    errors.message = 'Pesan minimal terdiri dari 10 karakter.'
    isValid = false
  } else {
    errors.message = ''
  }

  return isValid
}

const handleSubmit = () => {
  if (!validateForm()) return

  isSubmitting.value = true
  
  // Simulate API submit delay
  setTimeout(() => {
    isSubmitting.value = false
    isSuccess.value = true
    
    // Clear form
    form.name = ''
    form.email = ''
    form.message = ''
    
    // Reset success popup after 4 seconds
    setTimeout(() => {
      isSuccess.value = false
    }, 4000)
  }, 1500)
}
</script>

<template>
  <div class="pt-24 pb-20 min-h-screen bg-shihlin-cream/30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      
      <!-- Page Header -->
      <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
        <span class="inline-flex items-center space-x-1 bg-shihlin-red/10 border border-shihlin-red/20 px-3.5 py-1 rounded-full text-shihlin-red font-display font-extrabold text-xs uppercase tracking-wide">
          <MapPin class="w-4 h-4 text-shihlin-red" />
          <span>Lokasi & Kontak</span>
        </span>
        <h1 class="font-display font-black text-3xl sm:text-4xl text-shihlin-dark">
          Hubungi & Temukan Kami
        </h1>
        <div class="w-12 h-1 bg-shihlin-red mx-auto rounded"></div>
      </div>

      <!-- Quick Delivery Integration Section -->
      <div class="bg-white border border-shihlin-red/5 rounded-3xl p-6 sm:p-8 shadow-sm mb-12">
        <div class="text-center max-w-lg mx-auto space-y-4">
          <h2 class="font-display font-bold text-lg text-shihlin-dark">
            Malas Keluar Rumah? Pesan Instan via Ojol!
          </h2>
          <p class="text-xs text-shihlin-dark/60 font-sans leading-relaxed">
            Nikmati kerenyahan XXL Crispy Chicken langsung di pintu rumah Anda melalui mitra pengiriman online resmi kami.
          </p>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 pt-2">
            <a 
              v-for="service in deliveryServices" 
              :key="service.name" 
              :href="service.link" 
              target="_blank"
              :class="[
                'flex items-center justify-center space-x-2 py-3 text-white font-display font-black text-sm rounded-2xl shadow transition-all duration-200 cursor-pointer transform hover:-translate-y-0.5',
                service.color
              ]"
            >
              <span>{{ service.logoText }}</span>
              <ArrowUpRight class="w-4 h-4" />
            </a>
          </div>
        </div>
      </div>

      <!-- Main Section (Locator & Form) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        
        <!-- Store Locator (7 Columns) -->
        <div class="lg:col-span-7 bg-white border border-shihlin-red/5 rounded-3xl p-6 sm:p-8 shadow-sm space-y-6">
          <h2 class="font-display font-extrabold text-xl text-shihlin-dark flex items-center">
            <MapPin class="w-5 h-5 text-shihlin-red mr-2" />
            Cari Cabang Outlet
          </h2>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <!-- Branch Cards List -->
            <div class="space-y-3 max-h-[350px] overflow-y-auto pr-1">
              <button 
                v-for="branch in branches" 
                :key="branch.id"
                @click="activeBranch = branch.id"
                :class="[
                  'w-full text-left p-4 rounded-2xl border transition-all duration-200 cursor-pointer flex flex-col space-y-1',
                  activeBranch === branch.id 
                    ? 'border-shihlin-red bg-shihlin-red/5 shadow-sm' 
                    : 'border-shihlin-red/10 hover:bg-shihlin-cream-dark'
                ]"
              >
                <h3 class="font-display font-extrabold text-sm text-shihlin-dark">
                  {{ branch.name }}
                </h3>
                <p class="text-3xs text-shihlin-dark/60 font-sans">
                  {{ branch.mall }}
                </p>
                <p class="text-3xs text-shihlin-red font-display font-bold">
                  {{ branch.city }}
                </p>
              </button>
            </div>

            <!-- Active Branch Detail & Mockup Map -->
            <div class="flex flex-col space-y-4">
              <!-- Active Branch Info -->
              <div v-if="branches.find(b => b.id === activeBranch)" class="bg-shihlin-cream-dark p-4 rounded-2xl space-y-3 font-sans text-xs">
                <div class="space-y-2">
                  <h3 class="font-display font-bold text-sm text-shihlin-red">
                    {{ branches.find(b => b.id === activeBranch)?.name }}
                  </h3>
                  <p class="text-gray-600 flex items-start">
                    <MapPin class="w-4 h-4 text-shihlin-red mr-1.5 shrink-0 mt-0.5" />
                    <span>{{ branches.find(b => b.id === activeBranch)?.mall }}, {{ branches.find(b => b.id === activeBranch)?.city }}</span>
                  </p>
                  <p class="text-gray-600 flex items-center">
                    <Phone class="w-4 h-4 text-shihlin-red mr-1.5 shrink-0" />
                    <span>{{ branches.find(b => b.id === activeBranch)?.phone }}</span>
                  </p>
                  <p class="text-gray-600 flex items-center">
                    <Clock class="w-4 h-4 text-shihlin-red mr-1.5 shrink-0" />
                    <span>{{ branches.find(b => b.id === activeBranch)?.hours }}</span>
                  </p>
                </div>
                
                <a 
                  :href="branches.find(b => b.id === activeBranch)?.mapLink" 
                  target="_blank"
                  class="w-full inline-flex justify-center items-center py-2 bg-shihlin-red text-white hover:bg-shihlin-red-dark font-display font-bold rounded-lg shadow-sm transition-colors text-center cursor-pointer"
                >
                  <span>Petunjuk Arah</span>
                  <ArrowUpRight class="w-3.5 h-3.5 ml-1" />
                </a>
              </div>
            </div>
          </div>

          <!-- Mock Map Placeholder Frame -->
          <div class="relative w-full h-[220px] bg-shihlin-cream rounded-2xl border border-shihlin-red/10 overflow-hidden shadow-inner flex items-center justify-center">
            <!-- Simulated map background and pin -->
            <div class="absolute inset-0 bg-cover bg-center opacity-70" style="background-image: url('https://upload.wikimedia.org/wikipedia/commons/thumb/c/c5/Topographic_Map_of_Taipei.svg/512px-Topographic_Map_of_Taipei.svg.png'); filter: grayscale(1) sepia(0.2) contrast(1.1);"></div>
            <div class="absolute inset-0 bg-shihlin-gold/10 mix-blend-multiply"></div>
            
            <div class="absolute flex flex-col items-center justify-center text-center p-4 bg-white/95 backdrop-blur-xs rounded-xl shadow border border-shihlin-red/10 max-w-[280px]">
              <div class="w-10 h-10 rounded-full bg-shihlin-red text-shihlin-gold flex items-center justify-center mb-2 animate-bounce">
                <MapPin class="w-5 h-5" />
              </div>
              <h4 class="font-display font-bold text-xs text-shihlin-dark">Mockup Peta Outlet</h4>
              <p class="text-3xs text-shihlin-dark/60 font-sans mt-0.5">Dihubungkan dengan peta lokasi {{ branches.find(b => b.id === activeBranch)?.name }}</p>
            </div>
          </div>
        </div>

        <!-- Contact Form (5 Columns) -->
        <div class="lg:col-span-5 bg-white border border-shihlin-red/5 rounded-3xl p-6 sm:p-8 shadow-sm space-y-6">
          <h2 class="font-display font-extrabold text-xl text-shihlin-dark flex items-center">
            <MessageSquare class="w-5 h-5 text-shihlin-red mr-2" />
            Kirim Pesan
          </h2>

          <form @submit.prevent="handleSubmit" class="space-y-4 font-sans text-xs">
            <!-- Name Field -->
            <div class="space-y-1">
              <label for="name" class="font-bold text-shihlin-dark block">Nama Lengkap</label>
              <input 
                type="text" 
                id="name"
                v-model="form.name" 
                placeholder="Masukkan nama lengkap Anda" 
                class="w-full px-4 py-3 bg-shihlin-cream border border-shihlin-red/10 rounded-xl outline-none focus:border-shihlin-red transition-all"
              />
              <span v-if="errors.name" class="text-xxs text-shihlin-red block mt-0.5">✗ {{ errors.name }}</span>
            </div>

            <!-- Email Field -->
            <div class="space-y-1">
              <label for="email" class="font-bold text-shihlin-dark block">Alamat Email</label>
              <input 
                type="email" 
                id="email"
                v-model="form.email" 
                placeholder="nama@email.com" 
                class="w-full px-4 py-3 bg-shihlin-cream border border-shihlin-red/10 rounded-xl outline-none focus:border-shihlin-red transition-all"
              />
              <span v-if="errors.email" class="text-xxs text-shihlin-red block mt-0.5">✗ {{ errors.email }}</span>
            </div>

            <!-- Message Field -->
            <div class="space-y-1">
              <label for="message" class="font-bold text-shihlin-dark block">Isi Pesan</label>
              <textarea 
                id="message"
                v-model="form.message" 
                rows="4"
                placeholder="Tulis kritik, saran, atau pertanyaan kemitraan di sini..." 
                class="w-full px-4 py-3 bg-shihlin-cream border border-shihlin-red/10 rounded-xl outline-none focus:border-shihlin-red transition-all resize-none"
              ></textarea>
              <span v-if="errors.message" class="text-xxs text-shihlin-red block mt-0.5">✗ {{ errors.message }}</span>
            </div>

            <!-- Submit Button -->
            <button 
              type="submit" 
              :disabled="isSubmitting"
              class="w-full flex items-center justify-center space-x-2 py-3 bg-shihlin-red text-white hover:bg-shihlin-red-dark disabled:bg-gray-400 font-display font-bold text-sm rounded-xl shadow transition-colors cursor-pointer"
            >
              <span v-if="isSubmitting" class="w-4 h-4 border-2 border-white border-t-transparent rounded-full animate-spin"></span>
              <Send v-else class="w-4 h-4" />
              <span>{{ isSubmitting ? 'Mengirim...' : 'Kirim Pesan' }}</span>
            </button>
          </form>

          <!-- Success Popup Modal Inside Box -->
          <transition
            enter-active-class="transition duration-300 ease-out"
            enter-from-class="opacity-0 scale-95"
            enter-to-class="opacity-100 scale-100"
            leave-active-class="transition duration-200 ease-in"
            leave-from-class="opacity-100 scale-100"
            leave-to-class="opacity-0 scale-95"
          >
            <div v-if="isSuccess" class="bg-green-50 border border-green-200 p-4 rounded-2xl flex items-start space-x-3 mt-4">
              <CheckCircle class="w-5 h-5 text-green-600 shrink-0 mt-0.5" />
              <div>
                <h4 class="font-display font-extrabold text-xs text-green-800">Pesan Terkirim!</h4>
                <p class="text-3xs text-green-700 font-sans mt-0.5">Terima kasih atas saran Anda. Kami akan menghubungi Anda kembali via email secepatnya.</p>
              </div>
            </div>
          </transition>
        </div>

      </div>

    </div>
  </div>
</template>
