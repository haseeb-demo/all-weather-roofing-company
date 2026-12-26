<script setup lang="ts">
/**
 * All Weather Roofing Company - Fresno, CA
 * Professional Roofing Contractor Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Business Data Source of Truth
const b = computed(() => liveData.value || {
  title: "All Weather Roofing Company",
  category: "Roofing contractor",
  complete_address: { city: "Fresno", state: "California", street: "3236 E El Monte Way", postal_code: "93702" },
  review_rating: 5,
  review_count: 2,
  web_site: "https://all-weather-roofing-svs.ueniweb.com/",
  emails: ["chris_11015@yahoo.com"],
  open_hours: {
    Monday: ["7 AM–5 PM"],
    Tuesday: ["7 AM–5 PM"],
    Wednesday: ["7 AM–5 PM"],
    Thursday: ["7 AM–5 PM"],
    Friday: ["7 AM–5 PM"],
    Saturday: ["Closed"],
    Sunday: ["Closed"]
  }
})

// --- SEO & Metadata ---
const businessTitle = b.value?.title || 'All Weather Roofing Company'
const city = b.value?.complete_address?.city || 'Fresno'
const category = b.value?.category || 'Roofing Contractor'

useSeoMeta({
  title: `${businessTitle} | ${category} in ${city}, CA`,
  description: `Top-rated roofing services in ${city}. All Weather Roofing Company provides professional roof replacement and repairs with a friendly, polite crew. 5-star rated local experts.`,
  ogTitle: `${businessTitle} | Expert ${category}`,
  ogDescription: `Professional roofing solutions for ${city} homeowners. 5/5 rating based on local customer reviews.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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
    name: businessTitle,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longtitude || b.value?.longitude
    },
    telephone: b.value?.phone,
    url: b.value?.web_site,
    image: b.value?.thumbnail,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count
  })
])

// --- State & Logic ---
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const handleSubmit = () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via All Weather Roofing Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'chris_11015@yahoo.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Helpers
const cleanVal = (val: any) => (val && val !== 'N/A' ? val : null)
const formatHours = (hours: string[] | string) => {
  if (Array.isArray(hours)) return hours.join(', ')
  return hours
}

// Nav links
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Location', href: '#location' },
  { label: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-slate-900 scroll-smooth isolate" 
       style="--brand: #e65100; --brand-dark: #bf360c; --brand-soft: #fff3e0; --brand-ink: #5d4037;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 md:h-20">
          <!-- Logo -->
          <div class="flex-shrink-0 flex items-center">
            <span class="text-xl md:text-2xl font-bold tracking-tight text-slate-900">
              <span class="text-(--brand)">All Weather</span> Roofing
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex space-x-8">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               class="text-sm font-medium text-slate-600 hover:text-(--brand) transition-colors">
              {{ link.label }}
            </a>
          </nav>

          <!-- Desktop CTA -->
          <div class="hidden md:flex items-center">
            <UButton :to="`mailto:${b?.emails?.[0]}`" 
                     class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold rounded-full px-6 transition-all shadow-sm">
              Get a Quote
            </UButton>
          </div>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button @click="isMobileMenuOpen = !isMobileMenuOpen" 
                    class="p-2 text-slate-600 hover:text-slate-900 focus:outline-hidden"
                    aria-label="Toggle menu"
                    :aria-expanded="isMobileMenuOpen">
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-lg">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" 
               @click="isMobileMenuOpen = false"
               class="block px-3 py-3 text-base font-medium text-slate-600 hover:text-(--brand) hover:bg-slate-50 rounded-md transition-colors">
              {{ link.label }}
            </a>
            <div class="pt-4">
              <UButton :to="`mailto:${b?.emails?.[0]}`" block 
                       class="bg-(--brand) hover:bg-(--brand-dark) text-white py-3 font-semibold rounded-lg shadow-sm">
                Get a Quote
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-16 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="lg:grid lg:grid-cols-12 lg:gap-12 items-center">
            <div class="lg:col-span-7 xl:col-span-6 text-center lg:text-left">
              <div class="inline-flex items-center space-x-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-sm font-semibold mb-6">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Top-Rated Roofing in {{ b?.complete_address?.city }}</span>
              </div>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                Protecting Your Home with Quality <span class="text-(--brand)">Craftsmanship</span>
              </h1>
              <p class="text-lg md:text-xl text-slate-600 mb-10 text-pretty max-w-2xl mx-auto lg:mx-0">
                All Weather Roofing Company provides durable, high-quality roofing solutions for residents in {{ b?.complete_address?.city }} and surrounding areas. Our friendly crew is dedicated to excellence and customer satisfaction.
              </p>
              
              <div class="flex flex-col sm:flex-row justify-center lg:justify-start gap-4 mb-10">
                <UButton size="xl" :to="`mailto:${b?.emails?.[0]}`"
                         class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-8 py-4 rounded-xl shadow-lg transition-transform hover:-translate-y-0.5">
                  Request Your Free Estimate
                </UButton>
                <UButton size="xl" variant="ghost" to="#services"
                         class="text-slate-700 hover:text-(--brand) font-semibold px-8 py-4 rounded-xl">
                  View Our Services
                </UButton>
              </div>

              <!-- Social Proof -->
              <div v-if="b?.review_rating" class="flex items-center justify-center lg:justify-start space-x-4">
                <div class="flex items-center">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                         class="size-5" :class="i <= (b?.review_rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" />
                </div>
                <span class="text-slate-600 font-medium">
                  <strong>{{ b?.review_rating }}.0</strong> ({{ b?.review_count }} Reviews)
                </span>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="mt-12 lg:mt-0 lg:col-span-5 xl:col-span-6 relative">
              <div class="relative rounded-3xl overflow-hidden shadow-2xl bg-slate-100 aspect-4/3 lg:aspect-square">
                <img v-if="b?.thumbnail" 
                     :src="b.thumbnail" 
                     :alt="`${businessTitle} project`"
                     class="w-full h-full object-cover"
                     fetchpriority="high"
                     loading="eager"
                     referrerpolicy="no-referrer" />
                <div v-else class="w-full h-full bg-linear-to-br from-slate-700 to-slate-900 flex items-center justify-center p-12">
                   <div class="text-center">
                     <UIcon name="i-lucide-home" class="size-24 text-white/20 mb-4" />
                     <p class="text-white/60 font-medium">Professional Roofing Services in {{ city }}</p>
                   </div>
                </div>
                <!-- Floating Card -->
                <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-4 rounded-2xl shadow-xl hidden sm:flex items-center space-x-4">
                  <div class="bg-(--brand) p-3 rounded-xl">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-white" />
                  </div>
                  <div>
                    <p class="text-slate-900 font-bold leading-tight">Licensed & Highly Rated</p>
                    <p class="text-slate-500 text-sm">Professional crew you can trust.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl md:text-4xl font-bold text-slate-900 mb-1">5.0</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Average Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl md:text-4xl font-bold text-slate-900 mb-1">{{ b?.complete_address?.postal_code || '93702' }}</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Serving Fresno</div>
            </div>
            <div class="text-center">
              <div class="text-3xl md:text-4xl font-bold text-slate-900 mb-1">Polite</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Professional Crew</div>
            </div>
            <div class="text-center">
              <div class="text-3xl md:text-4xl font-bold text-slate-900 mb-1">Pet Friendly</div>
              <div class="text-sm text-slate-500 uppercase tracking-widest font-semibold">Reviewer Verified</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col lg:flex-row gap-16 items-center">
            <div class="lg:w-1/2">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Built on Trust and Quality Service</h2>
              <p class="text-lg text-slate-600 mb-6 leading-relaxed">
                Located in the Roosevelt borough of Fresno, All Weather Roofing Company has built a reputation for being one of the most reliable roofing contractors in California. We understand that your roof is your home's first line of defense against the elements.
              </p>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                Our customers frequently highlight our team's polite and professional demeanor. Whether we're replacing a full roof or performing routine maintenance, we treat every property with the same care and attention to detail we would our own. We're even known for being "Charlie the dog" approved!
              </p>
              
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div v-for="opt in b?.about?.[0]?.options?.filter(o => o.enabled)" :key="opt.name" 
                     class="flex items-center space-x-3 text-slate-700 font-medium">
                  <UIcon name="i-lucide-check" class="size-5 text-green-500 shrink-0" />
                  <span>{{ opt.name }}</span>
                </div>
              </div>
            </div>
            <div class="lg:w-1/2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="bg-slate-100 rounded-2xl aspect-square overflow-hidden shadow-md">
                   <img src="https://images.unsplash.com/photo-1635424710928-0544e8512eae?q=80&w=600&auto=format&fit=crop" 
                        alt="Roofing work illustrative" class="w-full h-full object-cover grayscale-50" />
                </div>
                <div class="bg-(--brand) rounded-2xl aspect-video flex items-center justify-center p-6 text-white">
                  <div class="text-center">
                    <p class="text-4xl font-bold mb-1">100%</p>
                    <p class="text-sm font-medium opacity-90 uppercase tracking-tighter">Commitment</p>
                  </div>
                </div>
              </div>
              <div class="space-y-4">
                <div class="bg-slate-800 rounded-2xl aspect-square flex items-center justify-center p-8 text-white">
                   <UIcon name="i-lucide-hammer" class="size-16 text-white/30" />
                </div>
                <div class="bg-slate-100 rounded-2xl aspect-square overflow-hidden shadow-md">
                  <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?q=80&w=600&auto=format&fit=crop" 
                       alt="Roofing material illustrative" class="w-full h-full object-cover grayscale-50" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 md:py-32 bg-slate-900 text-white scroll-mt-20 overflow-hidden relative">
        <div class="absolute top-0 right-0 w-1/3 h-full bg-(--brand)/5 -skew-x-12 transform translate-x-1/2"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-bold mb-6">Expert Roofing Solutions</h2>
            <p class="text-slate-400 text-lg">
              Comprehensive roofing services tailored to the specific needs of Fresno properties, ensuring long-lasting protection and curb appeal.
            </p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="bg-(--brand) size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-home" class="size-7 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roof Replacement</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Complete tear-offs and installation of high-quality roofing systems designed to withstand California weather.
              </p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Asphalt Shingles</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Tile Roofing</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Flat Roof Systems</li>
              </ul>
            </div>

            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="bg-(--brand) size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-wrench" class="size-7 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roof Repairs</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Fast and effective repairs for leaks, damaged shingles, and structural issues to prevent further home damage.
              </p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Leak Detection</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Shingle Replacement</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Storm Damage Repair</li>
              </ul>
            </div>

            <div class="bg-white/5 border border-white/10 p-8 rounded-3xl hover:bg-white/10 transition-colors group">
              <div class="bg-(--brand) size-14 rounded-2xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-shield-check" class="size-7 text-white" />
              </div>
              <h3 class="text-xl font-bold mb-4">Inspections</h3>
              <p class="text-slate-400 leading-relaxed mb-6">
                Detailed roof health assessments for homeowners, buyers, and landlords to identify potential issues early.
              </p>
              <ul class="space-y-3 text-sm text-slate-300">
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Full Structural Audit</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Gutter Evaluation</li>
                <li class="flex items-center"><UIcon name="i-lucide-check" class="mr-2 text-(--brand)" /> Maintenance Plans</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-12 gap-6">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">What Our Customers Say</h2>
              <div class="flex items-center space-x-4">
                <div class="flex">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-yellow-400 fill-yellow-400" />
                </div>
                <span class="text-slate-600 text-lg"><strong>5.0 Rating</strong> based on local reviews</span>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 gap-8">
            <div v-for="review in b?.user_reviews" :key="review.review_id" 
                 class="bg-white border border-slate-100 p-8 rounded-3xl shadow-sm hover:shadow-md transition-shadow relative">
              <UIcon name="i-lucide-quote" class="absolute top-8 right-8 size-10 text-slate-50" />
              <div class="flex items-center space-x-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" class="bg-slate-100" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-sm text-slate-500">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-4" :class="i <= (review.Rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-slate-200'" />
              </div>
              <p class="text-slate-700 leading-relaxed italic">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Hours Section -->
      <section id="location" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Info & Hours -->
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-8">Visit or Contact Us</h2>
              
              <div class="space-y-8 mb-12">
                <div class="flex items-start space-x-4">
                  <div class="bg-white p-3 rounded-xl shadow-sm text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <h3 class="font-bold text-slate-900 text-lg mb-1">Our Location</h3>
                    <p class="text-slate-600 leading-relaxed">
                      {{ b?.address }}<br />
                      {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }} {{ b?.complete_address?.postal_code }}
                    </p>
                    <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address)}`" 
                       target="_blank" rel="noopener noreferrer"
                       class="text-(--brand) font-semibold inline-flex items-center mt-2 hover:underline">
                      Get Directions <UIcon name="i-lucide-arrow-right" class="ml-1 size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-4">
                  <div class="bg-white p-3 rounded-xl shadow-sm text-(--brand)">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  <div class="flex-1">
                    <h3 class="font-bold text-slate-900 text-lg mb-4">Business Hours</h3>
                    <div class="space-y-2">
                      <div v-for="(hours, day) in b?.open_hours" :key="day" 
                           class="flex justify-between text-sm md:text-base border-b border-slate-200/60 pb-2"
                           :class="{ 'font-bold text-slate-900': todayDay === day }">
                        <span class="text-slate-500" :class="{ 'text-(--brand)': todayDay === day }">{{ day }}</span>
                        <span class="text-slate-800">{{ formatHours(hours) }}</span>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map -->
            <div class="rounded-3xl overflow-hidden shadow-xl h-96 lg:h-auto min-h-[400px] bg-slate-200 relative">
              <iframe
                v-if="b?.latitude && (b?.longtitude || b?.longitude)"
                width="100%"
                height="100%"
                style="border:0"
                loading="lazy"
                allowfullscreen
                referrerpolicy="no-referrer-when-downgrade"
                :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b?.latitude},${b?.longtitude || b?.longitude}`"
                v-show="false" 
              ></iframe>
              <!-- Fallback/Interactive Map View -->
              <div class="absolute inset-0 bg-slate-300 flex items-center justify-center group">
                 <img src="https://images.unsplash.com/photo-1524661135-423995f22d0b?q=80&w=1200&auto=format&fit=crop" 
                      class="absolute inset-0 w-full h-full object-cover opacity-40" alt="Map background" />
                 <div class="relative z-10 text-center px-6">
                    <div class="bg-white p-4 rounded-full shadow-lg inline-block mb-4 group-hover:scale-110 transition-transform">
                      <UIcon name="i-lucide-map-pin" class="size-10 text-(--brand)" />
                    </div>
                    <p class="text-slate-900 font-bold text-xl mb-4">View Our Location on Google Maps</p>
                    <UButton size="lg" :to="`https://www.google.com/maps/place/${encodeURIComponent(b?.address)}`" 
                             target="_blank" rel="noopener noreferrer"
                             class="bg-slate-900 text-white font-bold rounded-xl px-8">
                       Open External Map
                    </UButton>
                 </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-white rounded-[2rem] shadow-2xl overflow-hidden border border-slate-100 lg:grid lg:grid-cols-12">
            <!-- Contact Info Sidebar -->
            <div class="lg:col-span-4 bg-slate-900 p-8 md:p-12 text-white">
              <h2 class="text-3xl font-bold mb-6">Get in Touch</h2>
              <p class="text-slate-400 mb-12">
                Have a question or need a quote for your roofing project? Fill out the form and our team will get back to you as soon as possible.
              </p>
              
              <div class="space-y-8">
                <div v-if="b?.emails?.[0]" class="flex items-center space-x-4">
                  <div class="bg-white/10 p-3 rounded-xl">
                    <UIcon name="i-lucide-mail" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 uppercase tracking-wider font-bold">Email Us</div>
                    <a :href="`mailto:${b?.emails?.[0]}`" class="text-lg font-medium hover:text-(--brand) transition-colors">{{ b?.emails?.[0] }}</a>
                  </div>
                </div>
                
                <div v-if="b?.web_site" class="flex items-center space-x-4">
                  <div class="bg-white/10 p-3 rounded-xl">
                    <UIcon name="i-lucide-globe" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 uppercase tracking-wider font-bold">Website</div>
                    <a :href="b.web_site" target="_blank" rel="noopener noreferrer" class="text-lg font-medium hover:text-(--brand) transition-colors truncate block max-w-[200px]">Visit Website</a>
                  </div>
                </div>
              </div>

              <div class="mt-12 pt-12 border-t border-white/10">
                <h3 class="text-sm font-bold text-slate-500 uppercase tracking-widest mb-4">Our Service Commitment</h3>
                <p class="text-slate-400 text-sm italic leading-relaxed">
                  "They replaced my landlord's roof. All workers were very nice and polite. Great job guys!" — Becky, Fresno Local
                </p>
              </div>
            </div>

            <!-- Form Area -->
            <div class="lg:col-span-8 p-8 md:p-12">
              <div v-if="formStatus === 'success'" class="h-full flex flex-col items-center justify-center text-center space-y-6 py-12">
                <div class="bg-green-100 p-4 rounded-full">
                  <UIcon name="i-lucide-check" class="size-12 text-green-600" />
                </div>
                <div>
                  <h3 class="text-2xl font-bold text-slate-900 mb-2">Message Prepared!</h3>
                  <p class="text-slate-600 max-w-md mx-auto mb-8 text-pretty">
                    Your email application should have opened. If it did not, please send your enquiry directly to <span class="font-bold text-slate-900">{{ b?.emails?.[0] }}</span>.
                  </p>
                  <UButton size="lg" @click="formStatus = 'idle'" 
                           variant="outline" class="rounded-xl px-8 border-slate-200 text-slate-700">
                    Send another message
                  </UButton>
                </div>
              </div>

              <form v-else @submit.prevent="handleSubmit" class="space-y-6">
                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700 ml-1">Full Name *</label>
                    <input id="name" v-model="form.name" type="text" required maxlength="100"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) transition-all outline-hidden bg-slate-50"
                           placeholder="Jane Doe" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700 ml-1">Email Address *</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254"
                           class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) transition-all outline-hidden bg-slate-50"
                           placeholder="jane@example.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700 ml-1">Phone Number (Optional)</label>
                  <input id="phone" v-model="form.phone" type="tel" maxlength="30"
                         class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) transition-all outline-hidden bg-slate-50"
                         placeholder="(559) 000-0000" />
                </div>

                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                   <input v-model="form.website" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700 ml-1">Project Details *</label>
                  <textarea id="message" v-model="form.message" required rows="5" maxlength="2000"
                            class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:ring-2 focus:ring-(--brand) focus:border-(--brand) transition-all outline-hidden bg-slate-50 resize-none"
                            placeholder="Tell us about your roof replacement or repair needs..."></textarea>
                </div>

                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-6 pt-4">
                  <p class="text-xs text-slate-400 max-w-xs leading-relaxed">
                    By clicking "Prepare Message", your email application will open with your enquiry ready to send.
                  </p>
                  <UButton type="submit" size="xl" :disabled="formStatus === 'sending'"
                           class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold px-10 py-4 rounded-xl shadow-lg transition-all hover:scale-105 disabled:opacity-50">
                    <span v-if="formStatus === 'sending'">Opening Mail App...</span>
                    <span v-else>Prepare Message</span>
                  </UButton>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-32 bg-slate-50 scroll-mt-20">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl font-bold text-slate-900 mb-4">Frequently Asked Questions</h2>
            <p class="text-slate-600">Common questions about our roofing services and company.</p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-sm transition-all" open>
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What areas do you serve in California?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                We are based in {{ b?.complete_address?.city }}, specifically serving the {{ b?.complete_address?.borough }} borough and surrounding areas within the {{ b?.complete_address?.postal_code }} region.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-sm transition-all">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">What are your operating hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                We are open Monday through Friday, from 7:00 AM to 5:00 PM. We are closed on Saturdays and Sundays.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-sm transition-all">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Do you offer free estimates?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Yes, you can contact us via the contact form or email at {{ b?.emails?.[0] }} to request a free estimate for your roof replacement or repair project.
              </div>
            </details>

            <details class="group bg-white rounded-2xl border border-slate-100 overflow-hidden shadow-sm transition-all">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900">Is your facility wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Yes, we have a wheelchair accessible entrance and a wheelchair accessible parking lot available at our {{ b?.complete_address?.city }} location.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Bottom CTA Banner -->
      <section class="bg-(--brand) py-16 overflow-hidden relative">
        <UIcon name="i-lucide-hammer" class="absolute -right-12 -bottom-12 size-64 text-white/10" />
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
          <h2 class="text-3xl md:text-5xl font-extrabold text-white mb-6 tracking-tight">Ready for a Better Roof?</h2>
          <p class="text-white/80 text-lg md:text-xl max-w-2xl mx-auto mb-10">
            Join your neighbors in Fresno who trust All Weather Roofing Company for all their roofing needs.
          </p>
          <UButton size="xl" :to="`mailto:${b?.emails?.[0]}`"
                   class="bg-white text-(--brand) hover:bg-slate-50 font-bold px-12 py-5 rounded-2xl shadow-xl transition-transform hover:-translate-y-1">
            Get Started Now
          </UButton>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 md:pb-16 border-t border-white/5">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-16">
          <div class="lg:col-span-1">
            <div class="flex items-center mb-6">
              <span class="text-2xl font-bold tracking-tight">
                <span class="text-(--brand)">All Weather</span> Roofing
              </span>
            </div>
            <p class="text-slate-400 text-sm leading-relaxed mb-6">
              Professional roofing contractors serving the Fresno, California area with high-quality replacements, repairs, and inspections. Friendly, polite, and pet-friendly service.
            </p>
          </div>
          
          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-500 mb-6">Quick Links</h3>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-300 hover:text-(--brand) transition-colors text-sm font-medium">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-500 mb-6">Contact Us</h3>
            <ul class="space-y-4 text-sm text-slate-300">
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="mr-3 size-4 text-(--brand) mt-0.5 shrink-0" />
                <span>{{ b?.address }}<br />{{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</span>
              </li>
              <li v-if="b?.emails?.[0]" class="flex items-center">
                <UIcon name="i-lucide-mail" class="mr-3 size-4 text-(--brand) shrink-0" />
                <a :href="`mailto:${b?.emails?.[0]}`" class="hover:text-(--brand)">{{ b?.emails?.[0] }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-sm font-bold uppercase tracking-widest text-slate-500 mb-6">Hours</h3>
            <ul class="space-y-3 text-sm text-slate-400">
              <li class="flex justify-between"><span>Mon - Fri:</span> <span class="text-slate-300">7 AM - 5 PM</span></li>
              <li class="flex justify-between"><span>Sat - Sun:</span> <span class="text-slate-300">Closed</span></li>
            </ul>
          </div>
        </div>
        
        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs text-slate-500 font-medium uppercase tracking-widest">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <a :href="b?.web_site" target="_blank" rel="noopener noreferrer" class="hover:text-white">Official Website</a>
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white">View on Maps</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-100 z-50 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-[0_-8px_30px_rgb(0,0,0,0.05)]">
      <div class="grid grid-cols-2 gap-3 max-w-lg mx-auto">
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b?.address)}`"
                 target="_blank" rel="noopener noreferrer"
                 class="bg-slate-100 text-slate-900 font-bold py-3.5 rounded-xl flex items-center justify-center space-x-2">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          <span>Directions</span>
        </UButton>
        <UButton :to="`mailto:${b?.emails?.[0]}`"
                 class="bg-(--brand) text-white font-bold py-3.5 rounded-xl flex items-center justify-center space-x-2">
          <UIcon name="i-lucide-mail" class="size-5" />
          <span>Get Quote</span>
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom variable usage in Tailwind classes requires standard v4 syntax */
.grayscale-50 {
  filter: grayscale(0.5);
}

/* Ensure smooth scrolling for in-page anchors */
html {
  scroll-behavior: smooth;
}

/* Hide scrollbar but keep functionality if needed */
.no-scrollbar::-webkit-scrollbar {
  display: none;
}
.no-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

/* Custom shadow for brand colors */
.shadow-brand {
  shadow: 0 10px 30px -10px rgba(230, 81, 0, 0.4);
}
</style>
