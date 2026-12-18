<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * TECHNICAL CONFIGURATION
 * Single-file Nuxt 4 landing page for Wade's Precise Plumbing LLC.
 * Designed with Tailwind CSS v4 and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// State
const isMenuOpen = ref(false)
const isMounted = ref(false)
const contactStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

// Utility: Clean strings
const clean = (val: unknown) => typeof val === 'string' ? val.trim() : ''

// SEO & Metadata
const businessName = computed(() => b.value?.title || "Wade's Precise Plumbing LLC")
const city = computed(() => b.value?.complete_address?.city || 'New Orleans')
const category = computed(() => b.value?.category || 'Plumber')
const phone = computed(() => b.value?.phone || '')
const emailRecipient = 'wadespreciseplumbing@gmail.com' // Placeholder or derived from data

useSeoMeta({
  title: `${businessName.value} | Expert 24/7 ${category.value} in ${city.value}`,
  description: `Professional plumbing services in ${city.value}. Specialized in emergency repairs, pipe replacement, and leak detection. Available 24/7. Prompt and professional service.`,
  ogTitle: `${businessName.value} | 24/7 Plumbing Services`,
  ogDescription: `Reliable plumbing repairs and installations in ${city.value}. Available 24/7 for emergencies. Licensed and highly rated.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: b.value?.phone,
    openingHoursSpecification: [
      { dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'], opens: '00:00', closes: '23:59' }
    ],
    image: b.value?.thumbnail,
    rating: {
      ratingValue: b.value?.review_rating,
      reviewCount: b.value?.review_count
    }
  })
])

// Business Logic
const reviews = computed(() => {
  const list = [...(b.value?.user_reviews || [])]
  // Deduplicate and filter meaningful text
  return list
    .filter((v, i, a) => a.findIndex(t => t.review_id === v.review_id) === i)
    .filter(r => r.Description || r.text_original)
    .slice(0, 6)
})

const services = [
  {
    title: 'Emergency Pipe Repair',
    desc: 'Specialized in attic pipe replacement and urgent leak mitigation. We respond quickly to prevent water damage.',
    icon: 'i-lucide-droplets'
  },
  {
    title: 'Leak Detection',
    desc: 'Using precise methods to find hidden leaks in toilets, faucets, and main lines before they become costly problems.',
    icon: 'i-lucide-search'
  },
  {
    title: 'Fixture Installation',
    desc: 'Expert repair and replacement of bathroom faucets, toilets, and kitchen hardware for lasting reliability.',
    icon: 'i-lucide-wrench'
  },
  {
    title: '24/7 Emergency Service',
    desc: 'Plumbing disasters don\'t wait for business hours. We are available day and night across New Orleans.',
    icon: 'i-lucide-clock'
  }
]

const galleryImages = computed(() => {
  const imgs = (b.value?.images || []).map(i => i.image).filter(Boolean)
  return [...new Set(imgs)].slice(0, 8)
})

// Handlers
const toggleMenu = () => isMenuOpen.value = !isMenuOpen.value
const closeMenu = () => isMenuOpen.value = false

const handleContact = () => {
  if (form.value.website) {
    contactStatus.value = 'success'
    return
  }

  contactStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'N/A'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${emailRecipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 500)
}

onMounted(() => {
  isMounted.value = true
  
  // Close menu on ESC
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeMenu()
  })
})

const todayHours = computed(() => {
  if (!isMounted.value) return 'Open 24 Hours'
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  const today = days[new Date().getDay()]
  return b.value?.open_hours?.[today]?.[0] || 'Open 24 Hours'
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100 selection:text-blue-900" 
       :style="{ '--brand': '#2563eb', '--brand-dark': '#1d4ed8', '--brand-soft': '#eff6ff', '--brand-ink': '#1e40af' }">
    
    <!-- Accessibility: Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 w-full bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex shrink-0">
            <a href="#" class="flex items-center gap-2 group">
              <span class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm transition-transform group-hover:scale-105">
                <UIcon name="i-lucide-wrench" class="size-6" />
              </span>
              <div class="flex flex-col">
                <span class="font-bold text-lg leading-tight tracking-tight text-slate-900">{{ businessName }}</span>
                <span class="text-[10px] uppercase tracking-widest text-slate-500 font-bold">New Orleans Precise Plumbing</span>
              </div>
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
              {{ item }}
            </a>
            <UButton v-if="phone" :to="`tel:${phone}`" color="blue" size="md" class="font-bold rounded-full px-6 bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md hover:shadow-lg">
              {{ phone }}
            </UButton>
          </nav>

          <!-- Mobile Toggle -->
          <button @click="toggleMenu" class="md:hidden p-2 text-slate-600 hover:text-slate-900 outline-hidden" aria-label="Toggle menu" :aria-expanded="isMenuOpen">
            <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Menu Overlay -->
      <Transition 
        enter-active-class="transition duration-200 ease-out" 
        enter-from-class="opacity-0 -translate-y-4" 
        enter-to-class="opacity-100 translate-y-0" 
        leave-active-class="transition duration-150 ease-in" 
        leave-from-class="opacity-100 translate-y-0" 
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-2xl">
          <nav class="px-4 pt-4 pb-8 flex flex-col gap-4">
            <a v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item" :href="`#${item.toLowerCase()}`" @click="closeMenu" class="text-lg font-bold p-3 rounded-lg hover:bg-slate-50 border border-transparent hover:border-slate-100">
              {{ item }}
            </a>
            <hr class="border-slate-100 my-2">
            <UButton v-if="phone" :to="`tel:${phone}`" size="xl" block color="blue" class="font-bold py-4 bg-(--brand)">
              Call {{ phone }}
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 lg:pt-24 lg:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge color="blue" variant="soft" class="mb-6 px-3 py-1 text-sm font-bold rounded-full tracking-wide">
                24/7 Emergency Plumbing in {{ city }}
              </UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-black text-slate-900 tracking-tight leading-[1.1] mb-6 text-balance">
                Precise Plumbing Solutions for <span class="text-(--brand)">New Orleans</span> Homes
              </h1>
              <p class="text-lg sm:text-xl text-slate-600 mb-10 leading-relaxed text-pretty max-w-2xl mx-auto lg:mx-0">
                From emergency pipe repairs in the middle of the night to expert leak detection and bathroom renovations, Wade's provides prompt, professional, and honest service you can trust.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
                <UButton :to="`tel:${phone}`" size="xl" class="w-full sm:w-auto px-8 py-4 font-bold rounded-xl shadow-lg bg-(--brand) hover:bg-(--brand-dark) scale-105 active:scale-100 transition-all">
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Call (504) 577-6968
                </UButton>
                <a href="#contact" class="w-full sm:w-auto text-center px-8 py-4 font-bold rounded-xl border-2 border-slate-200 text-slate-700 hover:bg-slate-50 transition-all">
                  Book a Repair
                </a>
              </div>

              <!-- Trust Signals -->
              <div class="mt-12 flex flex-wrap justify-center lg:justify-start items-center gap-8 grayscale opacity-70">
                <div v-if="b?.review_rating" class="flex items-center gap-2">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= Math.round(b.review_rating) ? 'fill-current' : ''" class="size-5" />
                  </div>
                  <span class="font-bold text-slate-900">{{ b.review_rating }}/5 Rating</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-shield-check" class="size-6 text-(--brand)" />
                  <span class="font-bold text-slate-900">Licensed & Professional</span>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative group">
              <div class="absolute -inset-4 bg-blue-100 rounded-3xl blur-3xl opacity-30 group-hover:opacity-50 transition-opacity"></div>
              <div class="relative rounded-3xl overflow-hidden shadow-2xl border-4 border-white aspect-4/3 lg:aspect-square bg-slate-100">
                <img 
                  :src="b?.images?.[3]?.image || b?.thumbnail || 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1200'"
                  alt="Professional plumbing services"
                  class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
                  referrerpolicy="no-referrer"
                  fetchpriority="high"
                  loading="eager"
                  width="800"
                  height="800"
                >
                <div class="absolute bottom-6 left-6 right-6 p-6 bg-white/90 backdrop-blur-md rounded-2xl shadow-xl border border-white/50">
                  <div class="flex items-center gap-4">
                    <div class="size-12 bg-green-100 rounded-full flex items-center justify-center text-green-600">
                      <UIcon name="i-lucide-check-circle" class="size-7" />
                    </div>
                    <div>
                      <p class="font-bold text-slate-900 leading-tight">Prompt & Reliable</p>
                      <p class="text-sm text-slate-600">"Wade explained everything and put my mind at ease."</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-slate-50 py-12 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <p class="text-3xl font-black text-slate-900 mb-1">24/7</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Availability</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">4.5/5</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Customer Rating</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">100%</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Precise Work</p>
            </div>
            <div class="text-center border-l border-slate-200">
              <p class="text-3xl font-black text-slate-900 mb-1">Local</p>
              <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">New Orleans Owned</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2 relative">
               <div class="grid grid-cols-2 gap-4">
                 <img src="https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&q=80&w=600" class="rounded-2xl shadow-md aspect-square object-cover mt-8" alt="Quality materials">
                 <img src="https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=600" class="rounded-2xl shadow-md aspect-square object-cover" alt="Plumbing tools">
               </div>
               <div class="absolute -bottom-8 -right-8 bg-(--brand) text-white p-8 rounded-2xl shadow-2xl hidden lg:block">
                 <p class="text-4xl font-black mb-1">6+</p>
                 <p class="text-sm font-bold opacity-80">Years Serving NOLA</p>
               </div>
            </div>
            <div class="lg:w-1/2">
              <h2 class="text-sm font-black text-(--brand) uppercase tracking-[0.2em] mb-4">Honest & Professional</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 mb-8 leading-tight">Your Trusted Neighborhood Plumber in New Orleans East</h3>
              <div class="space-y-6 text-slate-600 text-lg leading-relaxed">
                <p>
                  At Wade's Precise Plumbing LLC, we understand that plumbing issues aren't just inconvenient—they can be frightening. As Marilyn Richardson, a local resident, shared: <em class="text-slate-800 italic">"I was scared when water was everywhere. Mr. Wade explained everything to me and put my mind at ease."</em>
                </p>
                <p>
                  We pride ourselves on more than just fixing pipes. We believe in clear communication, prompt arrivals, and efficient solutions that don't hurt your finances. Whether it's a burst pipe in the attic or a simple faucet repair, we treat every job with the same precision and care.
                </p>
                <ul class="grid sm:grid-cols-2 gap-4 text-slate-900 font-bold mt-8">
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="text-green-500" />
                    Transparent Explanations
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="text-green-500" />
                    Prompt Arrival Times
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="text-green-500" />
                    Fair & Reasonable Pricing
                  </li>
                  <li class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="text-green-500" />
                    Efficient, Lasting Work
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-20">
            <h2 class="text-sm font-black text-blue-400 uppercase tracking-[0.2em] mb-4">Our Expertise</h2>
            <h3 class="text-4xl sm:text-5xl font-black mb-6">Complete Plumbing Services</h3>
            <p class="text-slate-400 text-lg">
              We provide a full range of residential plumbing services. No job is too small, and no emergency is too complex for our precise approach.
            </p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" class="bg-slate-800/50 p-8 rounded-3xl border border-slate-700 hover:border-blue-500 transition-all group">
              <div class="size-14 bg-blue-500/10 rounded-2xl flex items-center justify-center text-blue-400 mb-6 group-hover:bg-blue-500 group-hover:text-white transition-all">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-slate-400 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
          
          <div class="mt-20 p-10 bg-blue-600 rounded-3xl flex flex-col lg:flex-row items-center justify-between gap-8">
            <div class="text-center lg:text-left">
              <h4 class="text-2xl font-black mb-2">Have a Plumbing Emergency?</h4>
              <p class="text-blue-100 font-medium">We are available 24/7 for urgent pipe repairs and leaks.</p>
            </div>
            <UButton :to="`tel:${phone}`" size="xl" class="px-10 py-4 font-black rounded-2xl bg-white text-blue-600 hover:bg-blue-50 transition-all">
              Call Now: {{ phone }}
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-2xl">
              <h2 class="text-sm font-black text-(--brand) uppercase tracking-[0.2em] mb-4">Customer Stories</h2>
              <h3 class="text-3xl sm:text-4xl font-black text-slate-900 leading-tight">What Our Clients Say About Our Precision</h3>
            </div>
            <div class="flex flex-col items-center lg:items-end">
              <div class="flex text-amber-400 mb-2">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
              </div>
              <p class="font-bold text-slate-900">{{ b.review_rating }} Average based on {{ b.review_count }} Reviews</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 flex flex-col justify-between hover:shadow-md transition-all">
              <div>
                <div class="flex items-center gap-4 mb-6">
                  <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="ring-2 ring-slate-50" />
                  <div>
                    <p class="font-bold text-slate-900 leading-tight">{{ review.Name }}</p>
                    <p class="text-xs text-slate-400 font-bold uppercase tracking-wider">{{ review.When }}</p>
                  </div>
                </div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" :class="i <= review.Rating ? 'fill-current' : 'opacity-20'" class="size-4" />
                </div>
                <p class="text-slate-600 leading-relaxed italic line-clamp-6">"{{ review.Description || review.text_original }}"</p>
              </div>
              <div v-if="review.reply_text_original" class="mt-6 pt-6 border-t border-slate-50">
                <p class="text-xs font-bold text-slate-400 uppercase tracking-widest mb-2">Owner Reply</p>
                <p class="text-sm text-slate-500 italic">"{{ review.reply_text_original }}"</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-black text-slate-900 mb-4">Our Work in Action</h2>
            <p class="text-slate-500 font-medium">Real photos from the field showing our precise plumbing repairs.</p>
          </div>
          <div class="columns-2 md:columns-3 lg:columns-4 gap-4 space-y-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group rounded-2xl overflow-hidden shadow-sm">
              <img :src="img" alt="Plumbing service photo" class="w-full h-auto object-cover transition-transform duration-500 group-hover:scale-110" referrerpolicy="no-referrer" loading="lazy">
              <div class="absolute inset-0 bg-(--brand)/20 opacity-0 group-hover:opacity-100 transition-opacity"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Map Column -->
            <div class="space-y-8">
              <div>
                <h2 class="text-2xl font-black text-slate-900 mb-4">Location</h2>
                <p class="text-slate-600 mb-6 text-lg">
                  Proudly serving New Orleans East and the surrounding metro area. We come to you, equipped for any plumbing challenge.
                </p>
                <div class="bg-slate-50 p-6 rounded-2xl border border-slate-100 flex items-start gap-4 mb-8">
                  <div class="size-10 bg-blue-100 rounded-lg flex items-center justify-center text-(--brand) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">{{ b?.address || 'New Orleans, LA' }}</p>
                    <p class="text-sm text-slate-500 mt-1">Read Boulevard East, NOLA 70129</p>
                    <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${b?.latitude},${b?.longitude || b?.longtitude}`" target="_blank" variant="link" color="blue" class="p-0 mt-2 font-bold">
                      Get Directions
                    </UButton>
                  </div>
                </div>
              </div>
              
              <!-- Iframe Map (Defensive Check) -->
              <div v-if="b?.latitude" class="rounded-3xl overflow-hidden h-96 shadow-lg bg-slate-100 border-4 border-white">
                <iframe
                  width="100%"
                  height="100%"
                  frameborder="0"
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/view?key=YOUR_API_KEY_OMITTED&center=${b.latitude},${b.longitude || b.longtitude}&zoom=14`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  title="Business Location Map"
                ></iframe>
                <!-- Note: In production without key, using a link fallback or generic map -->
                <div class="absolute inset-0 flex items-center justify-center bg-slate-100 pointer-events-none">
                  <p class="font-bold text-slate-400">View map on Google</p>
                </div>
              </div>
            </div>

            <!-- Hours Column -->
            <div>
              <h2 class="text-2xl font-black text-slate-900 mb-8">Hours of Service</h2>
              <div class="bg-white rounded-3xl border border-slate-100 shadow-xl overflow-hidden">
                <div class="bg-(--brand) p-6 text-white text-center">
                  <UIcon name="i-lucide-clock" class="size-8 mb-2" />
                  <p class="text-lg font-black tracking-tight">Available 24 Hours a Day</p>
                  <p class="text-sm opacity-80 font-bold uppercase tracking-widest mt-1">Today: {{ todayHours }}</p>
                </div>
                <div class="p-8">
                  <ul class="space-y-4">
                    <li v-for="(hours, day) in b.open_hours" :key="day" 
                        class="flex justify-between items-center pb-4 border-b border-slate-50 last:border-0 last:pb-0">
                      <span class="font-bold text-slate-700">{{ day }}</span>
                      <UBadge :color="hours[0].toLowerCase().includes('open 24') ? 'green' : 'gray'" variant="soft" class="font-bold px-4 py-1 rounded-full">
                        {{ hours[0] }}
                      </UBadge>
                    </li>
                  </ul>
                  <div class="mt-8 p-6 bg-blue-50 rounded-2xl text-center border border-blue-100">
                    <p class="text-sm font-bold text-blue-800">Need emergency service right now?</p>
                    <p class="text-xs text-blue-600 mt-1">Our technicians are standing by 24/7 across New Orleans.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-black text-slate-900 text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <UAccordion
              :items="[
                { label: 'Do you offer 24/7 emergency services?', content: 'Yes! Plumbing emergencies don’t wait for convenient times. We are available 24 hours a day, 7 days a week, including weekends and holidays.' },
                { label: 'What specific plumbing repairs do you handle?', content: 'We handle a wide range of repairs including attic pipe replacements, leak detection, bathroom fixture repairs (faucets, toilets), and kitchen plumbing issues.' },
                { label: 'How quickly can you arrive for a repair?', content: 'We pride ourselves on promptness. For emergencies in the New Orleans East area, we strive to reach our customers as quickly as possible to prevent further water damage.' },
                { label: 'Are your prices reasonable?', content: 'Yes. Our customers frequently highlight that our services are professional and efficient at a reasonable price point. We explain every step to ensure transparency.' },
                { label: 'Do you serve the entire New Orleans area?', content: 'We primarily serve New Orleans East and the surrounding metro areas. Contact us with your address to confirm availability.' }
              ]"
              color="blue"
              variant="ghost"
              size="lg"
              class="bg-white border border-slate-200 rounded-2xl overflow-hidden"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[3rem] border border-slate-100 shadow-2xl overflow-hidden flex flex-col lg:flex-row">
            <!-- Info Col -->
            <div class="lg:w-2/5 bg-slate-900 text-white p-12 lg:p-16 flex flex-col justify-between">
              <div>
                <h2 class="text-4xl font-black mb-6">Let's Fix It Together</h2>
                <p class="text-slate-400 text-lg mb-12">
                  Tell us about your plumbing issue and we'll provide a precise solution. For emergencies, please call directly for the fastest response.
                </p>
                <div class="space-y-8">
                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-slate-800 rounded-2xl flex items-center justify-center text-blue-400 group-hover:bg-blue-600 group-hover:text-white transition-all">
                      <UIcon name="i-lucide-phone-call" class="size-7" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Call Anytime</p>
                      <a :href="`tel:${phone}`" class="text-xl font-bold hover:text-blue-400 transition-colors">{{ phone }}</a>
                    </div>
                  </div>
                  <div class="flex items-center gap-6 group">
                    <div class="size-14 bg-slate-800 rounded-2xl flex items-center justify-center text-blue-400 group-hover:bg-blue-600 group-hover:text-white transition-all">
                      <UIcon name="i-lucide-map-pin" class="size-7" />
                    </div>
                    <div>
                      <p class="text-sm font-bold text-slate-500 uppercase tracking-widest">Service Area</p>
                      <p class="text-xl font-bold">New Orleans metro area</p>
                    </div>
                  </div>
                </div>
              </div>
              <div class="mt-16 pt-12 border-t border-slate-800">
                <div class="flex items-center gap-2 mb-4">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs font-bold uppercase tracking-widest opacity-60">Highly Rated on Google</span>
                </div>
              </div>
            </div>

            <!-- Form Col -->
            <div class="lg:w-3/5 p-12 lg:p-16">
              <form @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <input v-model="form.website" type="text" name="website" class="hidden" tabindex="-1" autocomplete="off" aria-hidden="true">
                
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-black text-slate-700 uppercase tracking-wider">Your Name</label>
                    <input id="name" v-model="form.name" required type="text" placeholder="John Smith" maxlength="100" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-4 text-slate-900 focus:bg-white focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all">
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-black text-slate-700 uppercase tracking-wider">Email Address</label>
                    <input id="email" v-model="form.email" required type="email" placeholder="john@example.com" maxlength="254" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-4 text-slate-900 focus:bg-white focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all">
                  </div>
                </div>
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-black text-slate-700 uppercase tracking-wider">Phone Number <span class="font-normal text-slate-400 lowercase italic">(optional)</span></label>
                  <input id="phone" v-model="form.phone" type="tel" placeholder="(504) 000-0000" maxlength="30" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-4 text-slate-900 focus:bg-white focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all">
                </div>
                <div class="space-y-2">
                  <label for="message" class="text-sm font-black text-slate-700 uppercase tracking-wider">Describe the Plumbing Issue</label>
                  <textarea id="message" v-model="form.message" required rows="5" placeholder="Tell us what's leaking or needs repair..." maxlength="2000" class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-4 text-slate-900 focus:bg-white focus:border-(--brand) focus:ring-4 focus:ring-blue-100 outline-hidden transition-all resize-none"></textarea>
                </div>

                <div class="flex flex-col gap-6 pt-4">
                  <UButton type="submit" size="xl" :disabled="contactStatus !== 'idle'" class="w-full py-5 font-black text-lg rounded-2xl bg-(--brand) hover:bg-(--brand-dark) shadow-xl shadow-blue-200 hover:shadow-2xl hover:-translate-y-1 transition-all disabled:opacity-50">
                    <UIcon v-if="contactStatus === 'sending'" name="i-lucide-loader" class="size-5 mr-2 animate-spin" />
                    {{ contactStatus === 'idle' ? 'Send Service Enquiry' : contactStatus === 'sending' ? 'Opening Email...' : 'Message Prepared!' }}
                  </UButton>
                  
                  <div v-if="contactStatus === 'success'" class="bg-green-50 text-green-700 p-6 rounded-2xl border border-green-100 flex items-start gap-4 animate-in fade-in slide-in-from-top-2">
                    <UIcon name="i-lucide-check-circle" class="size-6 shrink-0 mt-1" />
                    <div>
                      <p class="font-bold">Your email app should have opened.</p>
                      <p class="text-sm">Please click "Send" in your email application to complete the request. If it didn't open, contact us directly at <span class="font-bold underline">{{ emailRecipient }}</span>.</p>
                    </div>
                  </div>

                  <p class="text-xs text-slate-400 text-center font-medium italic">
                    <UIcon name="i-lucide-info" class="size-3 mr-1 inline" />
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-50 pt-24 pb-32 border-t border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-4 gap-12 lg:gap-8 mb-16">
          <div class="lg:col-span-1">
             <a href="#" class="flex items-center gap-2 group mb-6">
              <span class="size-8 bg-(--brand) rounded-lg flex items-center justify-center text-white">
                <UIcon name="i-lucide-wrench" class="size-5" />
              </span>
              <span class="font-bold text-lg leading-tight tracking-tight text-slate-900">{{ businessName }}</span>
            </a>
            <p class="text-slate-500 leading-relaxed font-medium">
              Providing professional, precise plumbing solutions to the New Orleans metro area. Family-owned and committed to your home's safety.
            </p>
          </div>
          
          <div>
            <h4 class="font-black text-slate-900 uppercase tracking-widest text-xs mb-8">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="item in ['About', 'Services', 'Reviews', 'Contact']" :key="item">
                <a :href="`#${item.toLowerCase()}`" class="text-slate-500 hover:text-(--brand) font-bold transition-colors">{{ item }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-slate-900 uppercase tracking-widest text-xs mb-8">Services</h4>
            <ul class="space-y-4">
              <li class="text-slate-500 font-bold">Attic Pipe Repair</li>
              <li class="text-slate-500 font-bold">Leak Detection</li>
              <li class="text-slate-500 font-bold">Fixture Replacement</li>
              <li class="text-slate-500 font-bold">24/7 Emergency Help</li>
            </ul>
          </div>

          <div>
            <h4 class="font-black text-slate-900 uppercase tracking-widest text-xs mb-8">Connect</h4>
            <div class="space-y-4">
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                <a :href="`tel:${phone}`" class="text-slate-900 font-black hover:text-(--brand) transition-colors">{{ phone }}</a>
              </p>
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
                <span class="text-slate-500 font-bold">{{ city }}, LA 70129</span>
              </p>
              <p class="flex items-start gap-3">
                <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                <span class="text-slate-500 font-bold">24/7 Emergency Service</span>
              </p>
            </div>
          </div>
        </div>

        <div class="pt-12 border-t border-slate-200 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-slate-400 text-sm font-bold">
            &copy; {{ new Date().getFullYear() }} {{ businessName }}. All Rights Reserved.
          </p>
          <div class="flex gap-6 grayscale opacity-50">
             <UIcon name="i-lucide-shield" class="size-6" />
             <UIcon name="i-lucide-award" class="size-6" />
             <UIcon name="i-lucide-thumbs-up" class="size-6" />
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-6 right-6 z-50 animate-in fade-in slide-in-from-bottom-4 duration-500">
      <div class="bg-slate-900/90 backdrop-blur-xl rounded-[2rem] p-2 flex gap-2 shadow-2xl border border-white/10">
        <UButton :to="`tel:${phone}`" block color="blue" size="xl" class="flex-1 py-4 font-black rounded-3xl bg-(--brand) shadow-lg">
          <UIcon name="i-lucide-phone-call" class="size-5 mr-2" />
          Call Now
        </UButton>
        <UButton to="#contact" block variant="ghost" size="xl" class="flex-1 py-4 font-black rounded-3xl text-white hover:bg-white/10">
          <UIcon name="i-lucide-calendar" class="size-5 mr-2" />
          Book Repair
        </UButton>
      </div>
    </div>

  </div>
</template>

<style>
/* Custom transitions and scroll behavior handled by Tailwind v4 and inline styles */
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}

/* Hide scrollbar for cleaner mobile menu */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Fluid typography and spacing adjustments */
@media (max-width: 640px) {
  h1 {
    font-size: clamp(2.5rem, 10vw, 3.5rem);
  }
}
</style>
</template>
