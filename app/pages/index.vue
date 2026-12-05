<script setup lang="ts">
/**
 * Shanzelize beauty salon - Premium Beauty Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * 
 * This is a self-contained production-ready landing page generated from business data.
 */

import { computed, ref, onMounted } from 'vue'
import { 
  useFetch, 
  useHead, 
  useSeoMeta, 
  useSchemaOrg, 
  defineLocalBusiness, 
  defineWebSite, 
  defineWebPage,
  defineOgImage 
} from '#imports'

// --- 1. Data Fetching & Normalization ---

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value)

/**
 * Defensive string cleaning helper
 */
function clean(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

/**
 * Defensive array helper
 */
function safeArr<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

/**
 * Safe number conversion
 */
function safeNum(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// Derived properties for template use
const title = computed(() => clean(b.value?.title) || 'Shanzelize beauty salon')
const phone = computed(() => clean(b.value?.phone))
const category = computed(() => clean(b.value?.category) || 'Beauty salon')
const address = computed(() => clean(b.value?.address))
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const rating = computed(() => safeNum(b.value?.review_rating))
const reviewsCount = computed(() => safeNum(b.value?.review_count))
const thumbnail = computed(() => b.value?.thumbnail || '')

// Hours normalization
const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const currentDay = ref<string | null>(null)

onMounted(() => {
  // Use business timezone if available, otherwise browser local
  try {
    const options: Intl.DateTimeFormatOptions = { weekday: 'long' }
    if (b.value?.timezone) {
      options.timeZone = b.value.timezone
    }
    currentDay.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
  } catch (e) {
    currentDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  }
})

// --- 2. SEO & Metadata ---

const seoDescription = computed(() => {
  const base = `${title.value} is a premier ${category.value} in ${city.value}.`
  if (rating.value && reviewsCount.value) {
    return `${base} Highly rated with ${rating.value}/5 stars by ${reviewsCount.value} customers.`
  }
  return base
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Professional ${category.value} in ${city.value}`,
  description: seoDescription.value,
  ogTitle: title.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image declarations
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

useSchemaOrg([
  defineWebSite({
    name: title.value,
  }),
  defineWebPage(),
  defineLocalBusiness({
    '@type': 'HealthAndBeautyBusiness',
    name: title.value,
    address: {
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || '',
      addressRegion: b.value?.complete_address?.state || '',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone || undefined,
    image: thumbnail.value || undefined,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewsCount.value || 0
    } : undefined
  })
])

// --- 3. UI State ---

const isMenuOpen = ref(false)
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

// Form logic
async function handleContactSubmit() {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (contactForm.value.website) {
    formStatus.value = 'success'
    return
  }

  // Basic validation
  if (!contactForm.value.name.trim() || !contactForm.value.email.trim() || !contactForm.value.message.trim()) {
    return
  }

  formStatus.value = 'sending'
  
  const businessEmail = safeArr<string>(b.value?.emails)[0] || 'info@shanzelize.pk'
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\n` +
    `Email: ${contactForm.value.email}\n` +
    `Phone: ${contactForm.value.phone}\n\n` +
    `Message:\n${contactForm.value.message}`
  )

  const mailtoUrl = `mailto:${businessEmail}?subject=${subject}&body=${body}`
  
  // Simulate small delay for UX before opening email client
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

// Directions helper
const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  if (address.value) {
    return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
  }
  return '#'
})

// --- 4. Content Mapping ---

const services = [
  { 
    name: 'Makeup Artistry', 
    description: 'Expert bridal, nikkah, and party makeup looks tailored to your unique vision.', 
    icon: 'i-lucide-palette' 
  },
  { 
    name: 'Hair Styling & Color', 
    description: 'Specialized in hair dyeing, highlights, and blending to achieve your perfect shade.', 
    icon: 'i-lucide-scissors' 
  },
  { 
    name: 'Skin Care & Facials', 
    description: 'Premium facials, skin polishing, and waxing services for a radiant glow.', 
    icon: 'i-lucide-sparkles' 
  }
]

const reviews = computed(() => {
  const list = safeArr<any>(b.value?.user_reviews)
  return list.filter(r => r.Description || r.text_original).slice(0, 6)
})

const faqs = computed(() => [
  {
    q: 'Where is Shanzelize beauty salon located?',
    a: `We are located at ${address.value || 'Block C Police Foundation, Islamabad'}.`
  },
  {
    q: 'What are your opening hours?',
    a: 'We are open daily from 10:30 AM to 10:30 PM.'
  },
  {
    q: 'How can I book an appointment?',
    a: `You can reach us at ${phone.value || 'our salon'} to schedule your visit.`
  },
  {
    q: 'Do you offer bridal makeup services?',
    a: 'Yes, we specialize in bridal, nikkah, and event makeup and styling.'
  }
])

</script>

<template>
  <div 
    class="min-h-screen bg-white text-slate-900 selection:bg-pink-100 selection:text-pink-900"
    style="
      --brand: #d977a3;
      --brand-dark: #b85683;
      --brand-soft: #fdf2f7;
      --brand-ink: #7d2d4f;
    "
  >
    <!-- Skip to content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md"
    >
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="fixed top-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-16 sm:h-20">
          <div class="flex items-center">
            <a href="#" class="text-xl sm:text-2xl font-serif font-bold text-(--brand-ink) tracking-tight">
              Shanzelize
            </a>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center space-x-8">
            <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">About</a>
            <a href="#services" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Services</a>
            <a href="#reviews" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Reviews</a>
            <a href="#contact" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">Contact</a>
            <UButton 
              v-if="phone" 
              :to="`tel:${phone}`" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white px-5 py-2 rounded-full font-semibold shadow-sm transition-all"
            >
              Book Now
            </UButton>
          </nav>

          <!-- Mobile Menu Button -->
          <button 
            class="md:hidden p-2 text-slate-600" 
            @click="toggleMenu"
            :aria-expanded="isMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
          >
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
        <div 
          v-if="isMenuOpen" 
          id="mobile-menu"
          class="md:hidden absolute top-full left-0 right-0 bg-white border-b border-slate-100 shadow-xl p-4 space-y-2"
        >
          <a @click="closeMenu" href="#about" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-(--brand-soft) rounded-lg">About</a>
          <a @click="closeMenu" href="#services" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-(--brand-soft) rounded-lg">Services</a>
          <a @click="closeMenu" href="#reviews" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-(--brand-soft) rounded-lg">Reviews</a>
          <a @click="closeMenu" href="#contact" class="block px-4 py-3 text-base font-medium text-slate-700 hover:bg-(--brand-soft) rounded-lg">Contact</a>
        </div>
      </Transition>
    </header>

    <main id="main-content" class="pt-16 sm:pt-20">
      <!-- Hero Section -->
      <section class="relative bg-(--brand-soft) overflow-hidden min-h-[80vh] flex items-center">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16 lg:py-24 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10 space-y-8 text-center lg:text-left">
            <div class="inline-flex items-center space-x-2 px-3 py-1 bg-white rounded-full text-xs font-bold tracking-wider text-(--brand-ink) uppercase shadow-sm">
              <UIcon name="i-lucide-map-pin" class="size-3" />
              <span>Islamabad's Premier Salon</span>
            </div>
            
            <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold text-slate-900 leading-tight">
              Where Beauty Meets <span class="text-(--brand-ink)">Elegance</span>
            </h1>
            
            <p class="text-lg sm:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 text-pretty">
              Experience the perfect blend of professional makeup, styling, and relaxing spa treatments at Shanzelize beauty salon.
            </p>

            <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4">
              <UButton 
                v-if="phone" 
                :to="`tel:${phone}`"
                class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white text-lg px-8 py-4 rounded-full font-bold shadow-lg shadow-pink-200 transition-all"
              >
                Book Appointment
              </UButton>
              <UButton 
                href="#services"
                variant="ghost"
                class="w-full sm:w-auto text-slate-700 hover:text-(--brand-ink) text-lg font-semibold px-8 py-4"
              >
                View Services
              </UButton>
            </div>

            <div v-if="rating" class="flex items-center justify-center lg:justify-start space-x-4">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="text-slate-900 font-bold">{{ rating }}/5</span>
              <span class="text-slate-400">|</span>
              <span class="text-slate-600">{{ reviewsCount }}+ Google Reviews</span>
            </div>
          </div>

          <div class="relative lg:h-full flex justify-center lg:justify-end">
            <div class="relative size-72 sm:size-96 lg:size-[500px] rounded-3xl overflow-hidden shadow-2xl rotate-3 group transition-transform hover:rotate-0 duration-500">
              <img 
                v-if="thumbnail"
                :src="thumbnail" 
                :alt="title"
                class="absolute inset-0 size-full object-cover"
                loading="eager"
                fetchpriority="high"
                referrerpolicy="no-referrer"
              />
              <div v-else class="absolute inset-0 bg-gradient-to-br from-pink-200 to-rose-300"></div>
            </div>
            <!-- Floating element -->
            <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl hidden sm:block animate-bounce-subtle">
              <div class="flex items-center space-x-4">
                <div class="size-12 bg-(--brand-soft) rounded-full flex items-center justify-center text-(--brand-ink)">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <div>
                  <p class="text-sm font-bold text-slate-900">Professional Staff</p>
                  <p class="text-xs text-slate-500">Expert Makeup Artists</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section id="about" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="space-y-6">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900">Elevate Your Natural Beauty</h2>
              <p class="text-lg text-slate-600 leading-relaxed">
                Shanzelize beauty salon is your sanctuary in Islamabad, dedicated to making you look and feel your absolute best. 
                Our team of talented professionals combines years of experience with high-quality products to deliver results that exceed expectations.
              </p>
              <div class="grid grid-cols-2 gap-6 pt-4">
                <div class="space-y-2">
                  <div class="text-(--brand-ink) font-bold text-2xl">Clean & Safe</div>
                  <p class="text-sm text-slate-500">Strict hygiene protocols for your safety and comfort.</p>
                </div>
                <div class="space-y-2">
                  <div class="text-(--brand-ink) font-bold text-2xl">Relaxing Vibe</div>
                  <p class="text-sm text-slate-500">Beautifully decorated salon with a calm atmosphere.</p>
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="aspect-[4/5] bg-slate-100 rounded-2xl overflow-hidden mt-8">
                <div class="size-full bg-linear-to-br from-pink-50 to-pink-100 flex items-center justify-center">
                  <UIcon name="i-lucide-crown" class="size-12 text-(--brand-ink) opacity-20" />
                </div>
              </div>
              <div class="aspect-[4/5] bg-slate-100 rounded-2xl overflow-hidden">
                <div class="size-full bg-linear-to-br from-rose-50 to-rose-100 flex items-center justify-center">
                  <UIcon name="i-lucide-flower-2" class="size-12 text-(--brand-ink) opacity-20" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-4">Our Services</h2>
            <p class="text-slate-600">From everyday essentials to special occasions, we offer a wide range of premium beauty treatments.</p>
          </div>
          
          <div class="grid md:grid-cols-3 gap-8">
            <div v-for="service in services" :key="service.name" class="bg-white p-8 rounded-3xl shadow-sm border border-slate-100 transition-all hover:shadow-md hover:-translate-y-1">
              <div class="size-14 bg-(--brand-soft) text-(--brand-ink) rounded-2xl flex items-center justify-center mb-6">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.name }}</h3>
              <p class="text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
          
          <div class="mt-16 text-center">
            <p class="text-slate-500 mb-8 italic">Including facials, waxing, skin polishing, hair dye, and full bridal/nikkah looks.</p>
            <UButton 
              v-if="phone" 
              :to="`tel:${phone}`"
              variant="outline"
              class="border-(--brand) text-(--brand-ink) hover:bg-(--brand-soft) px-8 py-3 rounded-full font-bold"
            >
              Inquire About Pricing
            </UButton>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16 sm:py-24 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-8 mb-16">
            <div class="max-w-xl">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-4">What Our Clients Say</h2>
              <p class="text-slate-600">Join the thousands of happy customers who have experienced the magic of Shanzelize.</p>
            </div>
            <div v-if="rating" class="bg-(--brand-soft) p-6 rounded-2xl flex items-center space-x-6">
              <div class="text-center">
                <div class="text-4xl font-bold text-(--brand-ink)">{{ rating }}</div>
                <div class="text-xs font-bold text-slate-500 uppercase tracking-widest mt-1">Rating</div>
              </div>
              <div class="h-10 w-px bg-pink-200"></div>
              <div class="text-center">
                <div class="text-4xl font-bold text-(--brand-ink)">{{ reviewsCount }}</div>
                <div class="text-xs font-bold text-slate-500 uppercase tracking-widest mt-1">Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in reviews" :key="review.review_id" class="bg-slate-50 p-6 rounded-3xl relative flex flex-col justify-between">
              <div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4" :class="{ 'fill-current': i <= (review.Rating || 5) }" />
                </div>
                <blockquote class="text-slate-700 text-sm leading-relaxed mb-6 italic line-clamp-6">
                  "{{ review.text_original || review.Description }}"
                </blockquote>
              </div>
              <div class="flex items-center space-x-3">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  size="sm"
                  class="ring-2 ring-white"
                />
                <div>
                  <p class="text-sm font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
              </div>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <a 
              v-if="b?.link" 
              :href="b.link" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="text-sm font-bold text-(--brand-ink) hover:underline"
            >
              View all Google Reviews
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Map -->
      <section class="py-16 sm:py-24 bg-slate-50 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-start">
          <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-slate-100">
            <h2 class="text-2xl font-serif font-bold text-slate-900 mb-8 flex items-center">
              <UIcon name="i-lucide-clock" class="size-6 mr-3 text-(--brand-ink)" />
              Opening Hours
            </h2>
            <div class="space-y-4">
              <div 
                v-for="day in days" 
                :key="day" 
                class="flex justify-between items-center py-2 border-b border-slate-50 last:border-0"
                :class="{ 'text-(--brand-ink) font-bold': day === currentDay }"
              >
                <div class="flex items-center">
                  <span class="w-24">{{ day }}</span>
                  <UBadge v-if="day === currentDay" variant="subtle" size="xs" class="ml-2 bg-pink-100 text-pink-700">Today</UBadge>
                </div>
                <div class="text-slate-600">
                  <span v-if="b?.open_hours?.[day]">{{ b.open_hours[day][0] }}</span>
                  <span v-else class="text-slate-400">Closed</span>
                </div>
              </div>
            </div>
            
            <div class="mt-10 p-4 bg-(--brand-soft) rounded-2xl">
              <p class="text-sm text-(--brand-ink) text-center">
                <UIcon name="i-lucide-info" class="size-4 inline-block mr-1" />
                Hours may vary on public holidays.
              </p>
            </div>
          </div>

          <div class="space-y-8">
            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-sm border border-slate-100">
              <h2 class="text-2xl font-serif font-bold text-slate-900 mb-4 flex items-center">
                <UIcon name="i-lucide-map-pin" class="size-6 mr-3 text-(--brand-ink)" />
                Location
              </h2>
              <p class="text-slate-600 mb-6 leading-relaxed">{{ address || 'Block C Police Foundation, Islamabad, Pakistan' }}</p>
              
              <!-- Embedded Map -->
              <div v-if="b?.latitude && (b?.longitude || b?.longtitude)" class="aspect-video w-full rounded-2xl overflow-hidden bg-slate-100 border border-slate-100">
                <iframe 
                  width="100%" 
                  height="100%" 
                  frameborder="0" 
                  style="border:0"
                  :src="`https://www.google.com/maps/embed/v1/view?key=UNAVAILABLE&center=${b.latitude},${b.longitude || b.longtitude}&zoom=15`"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business location map"
                ></iframe>
              </div>
              <div v-else class="aspect-video w-full rounded-2xl bg-slate-100 flex items-center justify-center p-8 text-center text-slate-400 italic">
                Map view currently unavailable
              </div>

              <div class="mt-8">
                <UButton 
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  block
                  class="bg-slate-900 hover:bg-slate-800 text-white py-4 rounded-xl font-bold flex justify-center items-center space-x-2"
                >
                  <UIcon name="i-lucide-navigation" class="size-5" />
                  <span>Get Directions</span>
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-16 sm:py-24 bg-white">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <h2 class="text-3xl font-serif font-bold text-slate-900 text-center mb-12">Common Questions</h2>
          <div class="space-y-4">
            <details v-for="faq in faqs" :key="faq.q" class="group bg-slate-50 rounded-2xl border border-slate-100 overflow-hidden">
              <summary class="flex justify-between items-center p-6 cursor-pointer list-none">
                <span class="font-bold text-slate-900 pr-4">{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-400 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="px-6 pb-6 text-slate-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16">
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl sm:text-4xl font-serif font-bold text-slate-900 mb-4">Get in Touch</h2>
                <p class="text-slate-600 max-w-md">Have a question or want to book a bridal consultation? We're here to help.</p>
              </div>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-start space-x-4 group">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 group-hover:bg-(--brand-soft) transition-colors">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Call Us</p>
                    <a :href="`tel:${phone}`" class="text-lg font-bold text-slate-900 hover:text-(--brand-ink)">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start space-x-4 group">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 group-hover:bg-(--brand-soft) transition-colors">
                    <UIcon name="i-lucide-mail" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Email Us</p>
                    <p class="text-lg font-bold text-slate-900">{{ safeArr<string>(b?.emails)[0] || 'info@shanzelize.pk' }}</p>
                  </div>
                </div>

                <div v-if="address" class="flex items-start space-x-4 group">
                  <div class="size-12 bg-white rounded-xl shadow-sm flex items-center justify-center text-(--brand-ink) shrink-0 group-hover:bg-(--brand-soft) transition-colors">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-xs font-bold text-slate-400 uppercase tracking-widest">Visit Us</p>
                    <p class="text-lg font-bold text-slate-900 leading-snug max-w-xs">{{ address }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 sm:p-10 rounded-3xl shadow-xl border border-slate-100">
              <h3 class="text-2xl font-serif font-bold text-slate-900 mb-2">Send an Enquiry</h3>
              <p class="text-slate-500 mb-8">Fill out the form below and it will prepare an email for you.</p>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-slate-700">Name</label>
                    <input 
                      id="name" 
                      v-model="contactForm.name" 
                      required 
                      maxlength="100"
                      type="text" 
                      placeholder="Your name"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-slate-700">Email</label>
                    <input 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      type="email" 
                      maxlength="254"
                      placeholder="your@email.com"
                      class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                    />
                  </div>
                </div>
                
                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-slate-700">Phone (Optional)</label>
                  <input 
                    id="phone" 
                    v-model="contactForm.phone" 
                    type="tel" 
                    maxlength="30"
                    placeholder="e.g. +92 334..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-slate-700">Message</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4" 
                    maxlength="2000"
                    placeholder="Tell us about the services you're interested in..."
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-hidden focus:ring-2 focus:ring-(--brand-soft) focus:border-(--brand) transition-all resize-none"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'success'" class="p-4 bg-green-50 text-green-700 rounded-xl text-sm border border-green-100 flex items-start">
                  <UIcon name="i-lucide-check-circle" class="size-5 mr-3 mt-0.5 shrink-0" />
                  <div>
                    <p class="font-bold">Message Ready!</p>
                    <p>Your email application should have opened. If it did not, please email us directly.</p>
                  </div>
                </div>

                <UButton 
                  type="submit" 
                  block 
                  :disabled="formStatus === 'sending'"
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white py-4 rounded-xl font-bold transition-all shadow-md active:scale-[0.98]"
                >
                  {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                </UButton>
                
                <p class="text-center text-xs text-slate-400">
                  This form opens your email app with your message ready to send.
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-16 pb-24 md:pb-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-12 pb-16 border-b border-slate-800">
          <div class="space-y-6">
            <h2 class="text-2xl font-serif font-bold text-pink-300">Shanzelize</h2>
            <p class="text-slate-400 leading-relaxed text-sm">
              Premier beauty destination in Islamabad offering luxury makeup, styling, and hair services to help you glow on your special day.
            </p>
            <div class="flex space-x-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="size-10 bg-slate-800 rounded-full flex items-center justify-center hover:bg-slate-700 transition-colors">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          
          <div>
            <h3 class="font-bold text-lg mb-6">Quick Links</h3>
            <ul class="space-y-4 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-pink-300 transition-colors">About Salon</a></li>
              <li><a href="#services" class="hover:text-pink-300 transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-pink-300 transition-colors">Testimonials</a></li>
              <li><a href="#contact" class="hover:text-pink-300 transition-colors">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-lg mb-6">Contact</h3>
            <ul class="space-y-4 text-sm text-slate-400">
              <li v-if="phone" class="flex items-center">
                <UIcon name="i-lucide-phone" class="size-4 mr-3 text-pink-300" />
                {{ phone }}
              </li>
              <li class="flex items-start">
                <UIcon name="i-lucide-map-pin" class="size-4 mr-3 mt-1 text-pink-300" />
                {{ address || 'Islamabad, PK' }}
              </li>
            </ul>
          </div>

          <div>
            <h3 class="font-bold text-lg mb-6">Opening Hours</h3>
            <p class="text-sm text-slate-400 leading-loose">
              Mon – Sun: 10:30 AM – 10:30 PM
            </p>
            <UButton 
              v-if="phone" 
              :to="`tel:${phone}`"
              class="mt-6 bg-white/10 hover:bg-white/20 text-white rounded-lg px-4 py-2 text-xs font-bold uppercase tracking-widest"
            >
              Book via Phone
            </UButton>
          </div>
        </div>
        
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex space-x-6">
            <span>Beauty Salon in Islamabad</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] shadow-2xl">
      <div class="grid grid-cols-2 gap-4">
        <UButton 
          v-if="phone" 
          :to="`tel:${phone}`"
          class="bg-(--brand) text-white font-bold h-12 rounded-xl flex items-center justify-center space-x-2"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          <span>Call Salon</span>
        </UButton>
        <UButton 
          :href="directionsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="bg-slate-900 text-white font-bold h-12 rounded-xl flex items-center justify-center space-x-2"
        >
          <UIcon name="i-lucide-navigation" class="size-5" />
          <span>Directions</span>
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes bounce-subtle {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.animate-bounce-subtle {
  animation: bounce-subtle 4s ease-in-out infinite;
}

/* Custom scrollbar for better design feel */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f8fafc;
}

::-webkit-scrollbar-thumb {
  background: #e2e8f0;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #d977a3;
}
</style>
