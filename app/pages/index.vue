<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

/**
 * TECHNICAL NOTE: 
 * This component implements a production-ready landing page for 'All Weather Roofing Company'.
 * It uses Nuxt 4 patterns, Nuxt UI icons, and Tailwind CSS v4.
 * Data is fetched from /api/info.json with full defensive null-safety.
 */

definePageMeta({
  colorMode: 'light'
})

// --- DATA FETCHING & NORMALIZATION ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || null)

// Helpers for data integrity
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived business facts
const businessName = computed(() => cleanString(b.value?.title) || 'All Weather Roofing Company')
const category = computed(() => cleanString(b.value?.category) || 'Roofing Contractor')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Fresno')
const email = computed(() => cleanString(b.value?.emails?.[0]) || 'chris_11015@yahoo.com')
const phone = computed(() => cleanString(b.value?.phone))
const website = computed(() => cleanString(b.value?.web_site))
const addressString = computed(() => cleanString(b.value?.address))
const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 0)

// Services derived from reviews and business name
const services = [
  {
    title: 'Roof Replacement',
    description: 'Expert complete roof tear-offs and replacements using premium, weather-resistant materials designed to last for decades.',
    icon: 'i-lucide-house'
  },
  {
    title: 'Weatherproofing',
    description: 'Specialized sealants and barrier installations to protect your home against Fresno’s extreme heat and seasonal rains.',
    icon: 'i-lucide-cloud-rain'
  },
  {
    title: 'Residential Roofing',
    description: 'Dedicated service for homeowners, focusing on aesthetics, structural integrity, and long-term protection.',
    icon: 'i-lucide-hammer'
  },
  {
    title: 'Storm Damage Repair',
    description: 'Rapid response to leaks and structural damage caused by wind, debris, or severe weather conditions.',
    icon: 'i-lucide-wind'
  }
]

// --- UI STATE ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
  
  // Close menu on escape
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }

// --- CONTACT FORM LOGIC ---

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.value.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.value.name || !form.value.email || !form.value.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} - All Weather Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.value.name}\n` +
    `Email: ${form.value.email}\n` +
    `Phone: ${form.value.phone || 'Not provided'}\n\n` +
    `Message:\n${form.value.message}`
  )

  window.location.href = `mailto:${email.value}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// --- SEO & SCHEMA ---

useSeoMeta({
  title: `${businessName.value} | ${category.value} in ${city.value}`,
  description: `Professional roofing services in ${city.value}. Specialized in roof replacement, weatherproofing, and repairs. 5-star rated local contractor.`,
  ogTitle: `${businessName.value} - Roofing Specialists in ${city.value}`,
  ogDescription: `Top-rated roofing contractor in ${city.value}, California. Reliability and quality for all weather conditions.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    telephone: phone.value,
    url: website.value,
    image: b.value?.thumbnail,
    aggregateRating: {
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    }
  })
])

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// --- RENDER HELPERS ---

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  safeArray(b.value?.images).forEach((img: any) => { if (img) imgs.push(img) })
  // Add customer photos if needed, but the business photo is priority
  return [...new Set(imgs)].slice(0, 9)
})

const faqs = [
  {
    q: `Where is ${businessName.value} located?`,
    a: addressString.value ? `We are located at ${addressString.value} in the ${b.value?.complete_address?.borough || 'Fresno'} area.` : `We serve the greater ${city.value} area.`
  },
  {
    q: "What are your business hours?",
    a: "We are open Monday through Friday from 7:00 AM to 5:00 PM. We are closed on Saturdays and Sundays."
  },
  {
    q: "Do you offer roof replacements?",
    a: "Yes, roof replacement is one of our core specialties. We ensure a high-quality tear-off and installation process."
  },
  {
    q: "How can I get a quote?",
    a: "The best way to get a quote is to fill out our contact form below or email us directly at " + email.value + "."
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100" :style="{
    '--brand': '#1e3a8a',
    '--brand-dark': '#1e40af',
    '--brand-soft': '#eff6ff',
    '--brand-ink': '#1e3a8a'
  }">
    <!-- Skip to content -->
    <a href="#content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink)">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white">
            <UIcon name="i-lucide-shield-check" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight text-slate-900 leading-none">
            All Weather<br />
            <span class="text-xs font-semibold uppercase tracking-widest text-slate-500">Roofing Co.</span>
          </span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
          <UButton 
            :to="`mailto:${email}`" 
            size="lg" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white rounded-full px-6 transition-all shadow-md hover:shadow-lg"
          >
            Get a Quote
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="toggleMenu"
          class="md:hidden p-2 text-slate-600"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-20 inset-x-0 bg-white border-b border-slate-100 shadow-xl p-6 space-y-4">
          <a @click="isMenuOpen = false" href="#services" class="block text-lg font-medium text-slate-900">Services</a>
          <a @click="isMenuOpen = false" href="#about" class="block text-lg font-medium text-slate-900">About</a>
          <a @click="isMenuOpen = false" href="#reviews" class="block text-lg font-medium text-slate-900">Reviews</a>
          <a @click="isMenuOpen = false" href="#contact" class="block text-lg font-medium text-slate-900">Contact</a>
          <UButton block size="xl" class="bg-(--brand) text-white mt-4" :to="`mailto:${email}`">
            Email Us Today
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="lg:grid lg:grid-cols-2 lg:gap-16 items-center">
            <div class="max-w-2xl">
              <UBadge variant="soft" color="primary" class="mb-6 bg-(--brand-soft) text-(--brand-ink) font-semibold px-4 py-1.5 rounded-full">
                Professional Roofing in Fresno, CA
              </UBadge>
              <h1 class="text-5xl lg:text-7xl font-extrabold text-slate-900 leading-tight tracking-tight mb-8">
                Protecting Your Home in <span class="text-(--brand-ink)">Every Weather.</span>
              </h1>
              <p class="text-xl text-slate-600 mb-10 leading-relaxed text-pretty">
                Reliable roof replacements and expert weatherproofing services for Fresno homeowners. Built on quality craftsmanship and 5-star customer service.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4 mb-12">
                <UButton size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl shadow-lg" href="#contact">
                  Start Your Project
                </UButton>
                <UButton v-if="website" size="xl" variant="outline" class="border-slate-200 text-slate-700 hover:bg-slate-50 px-8 py-4 rounded-xl" :to="website" target="_blank">
                  Visit Full Site
                </UButton>
              </div>

              <div class="flex items-center gap-6 pt-8 border-t border-slate-100">
                <div class="flex -space-x-2">
                  <div v-for="i in 3" :key="i" class="size-10 rounded-full border-2 border-white bg-slate-100 flex items-center justify-center overflow-hidden">
                    <img :src="`https://i.pravatar.cc/100?img=${i+10}`" alt="Reviewer" class="size-full object-cover" />
                  </div>
                </div>
                <div>
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-sm font-semibold text-slate-900">Rated 5.0 by our local customers</p>
                </div>
              </div>
            </div>

            <div class="hidden lg:block relative">
              <div class="aspect-[4/5] rounded-3xl overflow-hidden shadow-2xl rotate-2 relative z-10 group">
                <img 
                  src="https://images.unsplash.com/photo-1632759145351-1d592919f522?q=80&w=1200&auto=format&fit=crop" 
                  alt="Modern grey roof installation" 
                  class="size-full object-cover group-hover:scale-105 transition-transform duration-700"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                />
                <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent"></div>
              </div>
              <div class="absolute -bottom-10 -left-10 size-64 bg-blue-50 rounded-full -z-10 blur-3xl opacity-50"></div>
              <div class="absolute -top-10 -right-10 size-64 bg-slate-100 rounded-full -z-10 blur-3xl opacity-50"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Band -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center lg:text-left">
              <p class="text-3xl font-bold text-slate-900 mb-1">5.0 / 5</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Perfect Rating</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-3xl font-bold text-slate-900 mb-1">Fresno</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Local Service</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-3xl font-bold text-slate-900 mb-1">Polite</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Staff Standard</p>
            </div>
            <div class="text-center lg:text-left">
              <p class="text-3xl font-bold text-slate-900 mb-1">Mon-Fri</p>
              <p class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Ready to help</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-24 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">What We Do</h2>
            <p class="text-4xl font-extrabold text-slate-900 mb-6">Expert Roofing Solutions for the Central Valley</p>
            <p class="text-lg text-slate-600 leading-relaxed">
              We provide a comprehensive suite of roofing services tailored to Fresno's unique climate, ensuring your home remains cool and dry year-round.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div 
              v-for="service in services" 
              :key="service.title" 
              class="p-8 bg-white border border-slate-100 rounded-3xl hover:shadow-xl hover:-translate-y-1 transition-all duration-300 group"
            >
              <div class="size-14 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-4">{{ service.title }}</h3>
              <p class="text-slate-600 leading-relaxed text-sm">
                {{ service.description }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- About / Attributes -->
      <section id="about" class="py-24 bg-slate-50 scroll-mt-20 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:flex gap-20 items-center">
            <div class="lg:w-1/2 mb-12 lg:mb-0 relative">
              <div class="relative rounded-3xl overflow-hidden aspect-video shadow-2xl">
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  alt="About All Weather Roofing Company" 
                  class="size-full object-cover" 
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-full bg-(--brand) flex items-center justify-center text-white">
                  <UIcon name="i-lucide-house" class="size-20 opacity-20" />
                </div>
              </div>
              <!-- Accessibility Badge -->
              <div class="absolute -bottom-6 -right-6 bg-white p-6 rounded-2xl shadow-xl max-w-64 border border-slate-100">
                <p class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-2">Accessibility</p>
                <div class="flex flex-col gap-2">
                  <div v-for="opt in safeArray(b?.about?.[0]?.options).filter(o => o.enabled)" :key="opt.name" class="flex items-center gap-2 text-sm font-medium text-slate-700">
                    <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-500" />
                    {{ opt.name }}
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:w-1/2">
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">About Us</h2>
              <h3 class="text-4xl font-extrabold text-slate-900 mb-6">Dedicated Craftsmanship in Fresno</h3>
              <div class="space-y-6 text-lg text-slate-600 leading-relaxed">
                <p>
                  {{ b?.description || `At All Weather Roofing Company, we understand that a roof is more than just shingles—it's the primary defense for your most valuable asset. Serving ${city.value} and surrounding communities, we pride ourselves on delivering professional, polite, and thorough roofing solutions.` }}
                </p>
                <p>
                  Our team focuses on long-term durability and weatherproofing, ensuring every project is handled with precision. Whether it's a minor repair or a full-scale replacement, we treat your home as if it were our own.
                </p>
                <div class="flex items-center gap-4 py-4">
                  <div class="size-12 rounded-full bg-emerald-100 flex items-center justify-center text-emerald-600">
                    <UIcon name="i-lucide-verified" class="size-6" />
                  </div>
                  <p class="font-bold text-slate-900">Fully Wheelchair Accessible Premises</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Our Work</h2>
            <p class="text-4xl font-extrabold text-slate-900">Project Highlights</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 lg:gap-8">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="aspect-square rounded-2xl overflow-hidden bg-slate-100 group shadow-sm"
            >
              <img 
                :src="img" 
                alt="Roofing project detail" 
                class="size-full object-cover group-hover:scale-110 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-24 bg-slate-900 text-white scroll-mt-20 relative overflow-hidden">
        <div class="absolute top-0 right-0 p-20 opacity-5">
           <UIcon name="i-lucide-quote" class="size-96" />
        </div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="flex flex-col lg:flex-row lg:items-end justify-between mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-base font-bold text-blue-400 uppercase tracking-widest mb-4">Testimonials</h2>
              <p class="text-4xl font-extrabold mb-6">What Our Customers Say</p>
              <div class="flex items-center gap-4">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-2xl font-bold">{{ rating.toFixed(1) }}</span>
                <span class="text-slate-400 font-medium">({{ reviewCount }} Reviews)</span>
              </div>
            </div>
            <UButton v-if="b?.link" size="xl" variant="outline" class="border-white/20 text-white hover:bg-white/10" :to="b.link" target="_blank">
              Read More on Google
            </UButton>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div 
              v-for="rev in safeArray(b?.user_reviews)" 
              :key="rev.review_id"
              class="bg-white/5 backdrop-blur-md p-10 rounded-3xl border border-white/10 flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center gap-4 mb-8">
                  <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" class="border-2 border-blue-500/30" />
                  <div>
                    <p class="font-bold text-lg">{{ rev.Name }}</p>
                    <p class="text-xs text-slate-400 font-medium tracking-wide uppercase">{{ rev.When || 'Recent Client' }}</p>
                  </div>
                </div>
                <p class="text-xl text-slate-200 leading-relaxed italic mb-8">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Hours & Location Split -->
      <section class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-2 gap-16">
            <!-- Hours -->
            <div class="mb-16 lg:mb-0">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Service Hours</h2>
              <div class="space-y-4">
                <div 
                  v-for="(hours, day) in b?.open_hours" 
                  :key="day" 
                  class="flex items-center justify-between py-4 border-b border-slate-50 last:border-0"
                  :class="{ 'bg-(--brand-soft) px-4 rounded-xl -mx-4 font-bold text-(--brand-ink)': todayDay === day }"
                >
                  <span class="font-medium text-slate-600" :class="{ 'text-(--brand-ink)': todayDay === day }">{{ day }}</span>
                  <div class="flex flex-col items-end">
                    <span v-for="range in safeArray(hours)" :key="range" class="text-slate-900">
                      {{ range }}
                    </span>
                    <span v-if="!hours || hours.length === 0 || hours[0] === 'Closed'" class="text-slate-400">Closed</span>
                  </div>
                </div>
              </div>
              <div class="mt-8 p-6 bg-slate-50 rounded-2xl flex items-start gap-4">
                <UIcon name="i-lucide-info" class="size-6 text-(--brand-ink) shrink-0 mt-1" />
                <p class="text-sm text-slate-600 leading-relaxed">
                  We specialize in scheduled maintenance and full replacements. Please contact us during business hours for estimates.
                </p>
              </div>
            </div>

            <!-- Location/Map -->
            <div id="location">
              <h2 class="text-3xl font-extrabold text-slate-900 mb-8">Find Us</h2>
              <div class="bg-slate-100 rounded-3xl overflow-hidden aspect-video shadow-inner mb-8 relative border border-slate-200">
                <iframe
                  v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                  width="100%"
                  height="100%"
                  style="border:0"
                  loading="lazy"
                  allowfullscreen
                  referrerpolicy="no-referrer-when-downgrade"
                  :src="`https://www.google.com/maps/embed/v1/view?key=&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
                ></iframe>
                <div v-else class="size-full flex flex-col items-center justify-center p-8 text-center bg-slate-100">
                  <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300 mb-4" />
                  <p class="font-semibold text-slate-900">{{ addressString || 'Fresno, CA' }}</p>
                  <p class="text-sm text-slate-500">Service area coverage throughout the Central Valley</p>
                </div>
              </div>
              <div class="space-y-4">
                <div v-if="addressString" class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Office Address</p>
                    <p class="text-slate-600">{{ addressString }}</p>
                  </div>
                </div>
                <div v-if="b?.plus_code" class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-(--brand-soft) flex items-center justify-center text-(--brand-ink) shrink-0">
                    <UIcon name="i-lucide-hash" class="size-5" />
                  </div>
                  <div>
                    <p class="font-bold text-slate-900">Plus Code</p>
                    <p class="text-slate-600">{{ b.plus_code }}</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-4xl font-extrabold text-slate-900 text-center mb-16">Frequently Asked Questions</h2>
          <div class="space-y-4">
            <details 
              v-for="(faq, idx) in faqs" 
              :key="idx" 
              class="group bg-white rounded-2xl border border-slate-200 overflow-hidden open:ring-2 open:ring-(--brand-ink)"
            >
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-slate-900 list-none">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-base font-bold text-(--brand-ink) uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-5xl font-extrabold text-slate-900 mb-8 leading-tight">Ready to Weather any Storm?</h3>
              <p class="text-xl text-slate-600 mb-12 leading-relaxed">
                Send us a message and we'll get back to you as soon as possible to discuss your roofing needs.
              </p>

              <div class="space-y-8">
                <div class="flex items-center gap-6">
                  <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-mail" class="size-8" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Email Address</p>
                    <a :href="`mailto:${email}`" class="text-2xl font-bold text-slate-900 hover:text-(--brand-ink)">{{ email }}</a>
                  </div>
                </div>

                <div v-if="phone" class="flex items-center gap-6">
                  <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-8" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Phone Number</p>
                    <p class="text-2xl font-bold text-slate-900">{{ phone }}</p>
                  </div>
                </div>

                <div v-if="website" class="flex items-center gap-6">
                  <div class="size-16 bg-(--brand-soft) rounded-2xl flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-globe" class="size-8" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-400 uppercase tracking-widest">Official Website</p>
                    <a :href="website" target="_blank" class="text-2xl font-bold text-slate-900 hover:text-(--brand-ink)">Visit Link</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="bg-white p-8 lg:p-12 rounded-[2.5rem] border border-slate-100 shadow-2xl relative">
              <div v-if="formStatus === 'success'" class="absolute inset-0 bg-white/90 backdrop-blur-sm z-20 flex flex-col items-center justify-center p-8 text-center rounded-[2.5rem]" aria-live="polite">
                <div class="size-20 bg-emerald-100 text-emerald-600 rounded-full flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-check-check" class="size-10" />
                </div>
                <h4 class="text-3xl font-extrabold text-slate-900 mb-4">Message Prepared</h4>
                <p class="text-slate-600 mb-8 max-w-sm">
                  Your email app should have opened. If it did not, please contact us directly at <span class="font-bold">{{ email }}</span>.
                </p>
                <UButton size="xl" class="bg-slate-900 text-white rounded-full px-10" @click="formStatus = 'idle'">
                  Go Back
                </UButton>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid md:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Full Name</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      required 
                      maxlength="100" 
                      type="text" 
                      autocomplete="name"
                      placeholder="John Doe"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email Address</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      required 
                      maxlength="254" 
                      type="email" 
                      autocomplete="email"
                      placeholder="john@example.com"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                    />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input 
                    id="tel" 
                    v-model="form.phone" 
                    maxlength="30" 
                    type="tel" 
                    autocomplete="tel"
                    placeholder="(555) 000-0000"
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    required 
                    maxlength="2000" 
                    rows="5" 
                    placeholder="Tell us about your roofing needs..."
                    class="w-full bg-slate-50 border border-slate-200 rounded-xl p-4 focus:ring-2 focus:ring-(--brand-ink) outline-hidden transition-all resize-none"
                  ></textarea>
                </div>

                <div class="pt-4">
                  <p class="text-xs text-slate-400 mb-4 italic">
                    Note: This form will prepare an email in your default application.
                  </p>
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-5 rounded-2xl shadow-xl transition-all"
                  >
                    Send My Enquiry
                  </UButton>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-950 text-slate-400 py-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="col-span-1 lg:col-span-1">
            <div class="flex items-center gap-2 mb-8">
              <div class="size-8 bg-(--brand) rounded flex items-center justify-center text-white">
                <UIcon name="i-lucide-shield-check" class="size-5" />
              </div>
              <span class="font-bold text-lg text-white">All Weather Roofing</span>
            </div>
            <p class="leading-relaxed mb-8">
              Professional roofing solutions in Fresno, California. Committed to reliability, quality, and protecting your home from the elements.
            </p>
            <div class="flex items-center gap-4 text-white">
              <div class="flex items-center gap-1 text-amber-400">
                <UIcon name="i-lucide-star" class="size-4 fill-current" />
                <span class="font-bold">{{ rating.toFixed(1) }}</span>
              </div>
              <span class="text-slate-600 text-sm">Rating on Google</span>
            </div>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8 uppercase tracking-widest text-sm">Navigation</h4>
            <ul class="space-y-4">
              <li><a href="#services" class="hover:text-white transition-colors">Our Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Customer Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact Form</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8 uppercase tracking-widest text-sm">Services</h4>
            <ul class="space-y-4">
              <li v-for="s in services" :key="s.title">{{ s.title }}</li>
              <li>Emergency Repairs</li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-8 uppercase tracking-widest text-sm">Office</h4>
            <p v-if="addressString" class="mb-4">{{ addressString }}</p>
            <p v-if="phone" class="mb-2 text-white font-bold">{{ phone }}</p>
            <p class="mb-6">{{ email }}</p>
            <UButton v-if="b?.link" variant="soft" color="neutral" class="bg-white/5 text-white border border-white/10" :to="b.link" target="_blank">
              Open in Maps
            </UButton>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-8">
            <span class="flex items-center gap-2"><UIcon name="i-lucide-award" class="size-4" /> Fresno Authorized</span>
            <span class="flex items-center gap-2"><UIcon name="i-lucide-lock" class="size-4" /> Secure Inquiry</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 z-50 shadow-[0_-10px_30px_rgba(0,0,0,0.05)] pb-[calc(1rem+env(safe-area-inset-bottom))]">
      <div class="flex gap-4">
        <UButton v-if="phone" block size="xl" class="grow bg-emerald-600 text-white" :to="`tel:${phone}`">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </UButton>
        <UButton block size="xl" :class="phone ? 'grow' : 'w-full'" class="bg-(--brand) text-white" href="#contact">
          <UIcon name="i-lucide-calendar" class="size-5" />
          Enquire
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom transitions and scroll behavior handled via Tailwind */
:root {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    scroll-behavior: auto;
  }
}
</style>
