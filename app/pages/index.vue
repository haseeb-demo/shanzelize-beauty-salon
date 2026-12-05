<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => live.value || {
  title: "Shanzelize beauty salon",
  category: "Beauty salon",
  categories: ["Beauty salon"],
  address: "First floor shop 3&4, plaza 1155, main double road, PWD, Islamabad, Pakistan",
  complete_address: {
    street: "First floor shop 3&4, plaza 1155, main double road",
    borough: "Block C Police Foundation",
    city: "Islamabad",
    state: "",
    postal_code: "",
    country: "PK"
  },
  latitude: 33.5672997,
  longitude: 73.1346216,
  phone: "+92 334 9061600",
  web_site: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeCc5ZPsM_DctotGioEzuON_ebYVhlwdXlRwaeYAlwNVMjErkuc-tLqZ0JqLxs33xy7UrAJkEp_ar49OouuuCUFBcfhPdc2bynMFZrieBXTgs2HkbPXuryXjArBp2G712AKSNE6hfUs1aZF=w408-h272-k-no",
  review_count: 76,
  review_rating: 4.9,
  open_hours: {
    Monday: ["10:30 AM–10:30 PM"],
    Tuesday: ["10:30 AM–10:30 PM"],
    Wednesday: ["10:30 AM–10:30 PM"],
    Thursday: ["10:30 AM–10:30 PM"],
    Friday: ["10:30 AM–10:30 PM"],
    Saturday: ["10:30 AM–10:30 PM"],
    Sunday: ["10:30 AM–10:30 PM"]
  },
  user_reviews: []
})

useSeoMeta({
  title: `${b.value?.title || 'Shanzelize beauty salon'} | Beauty salon in Islamabad`,
  description: `Experience exceptional beauty services, professional styling, hair treatments, and makeup artistry at ${b.value?.title || 'Shanzelize beauty salon'}. Rated 4.9 by customers in Islamabad.`,
  ogTitle: `${b.value?.title || 'Shanzelize beauty salon'} | Beauty salon in Islamabad`,
  ogDescription: `Experience exceptional beauty services, professional styling, hair treatments, and makeup artistry at ${b.value?.title || 'Shanzelize beauty salon'}. Rated 4.9 by customers in Islamabad.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Shanzelize beauty salon'} | Beauty salon in Islamabad`,
  twitterDescription: `Experience exceptional beauty services, professional styling, hair treatments, and makeup artistry at ${b.value?.title || 'Shanzelize beauty salon'}. Rated 4.9 by customers in Islamabad.`
})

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
  defineWebPage({
    name: b.value?.title || 'Shanzelize beauty salon'
  }),
  defineWebSite({
    name: b.value?.title || 'Shanzelize beauty salon'
  }),
  defineLocalBusiness({
    '@type': 'BeautySalon',
    name: b.value?.title || 'Shanzelize beauty salon',
    image: b.value?.thumbnail || '',
    telephone: b.value?.phone || '',
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || b.value?.address || '',
      addressLocality: b.value?.complete_address?.city || 'Islamabad',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 33.5672997,
      longitude: b.value?.longitude || 73.1346216
    },
    priceRange: '$$',
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value?.review_rating || 4.9,
      reviewCount: b.value?.review_count || 76
    }
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDay.value = days[new Date().getDay()]
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function submitContactForm() {
  if (contactForm.value.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    formMessage.value = 'Your message has been prepared.'
    return
  }

  if (!contactForm.value.name.trim() || !contactForm.value.email.trim() || !contactForm.value.message.trim()) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill in all required fields.'
    return
  }

  formStatus.value = 'sending'

  const recipient = 'contact@example.com' // fallback or business email if available
  const subject = encodeURIComponent(`Enquiry from ${contactForm.value.name} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.value.name}\nEmail: ${contactForm.value.email}\nPhone: ${contactForm.value.phone || 'Not provided'}\n\nMessage:\n${contactForm.value.message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${b.value?.phone || 'our phone number'}.`
}

const servicesList = [
  {
    title: 'Professional Hair Styling & Dye',
    description: 'Customized hair coloring, highlights, blending, and bridal styling tailored to your exact vision by experienced stylists.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Facials & Skin Polish',
    description: 'Rejuvenating facial treatments and professional skin polishing designed to leave your skin glowing and refreshed.',
    icon: 'i-lucide-flower-2'
  },
  {
    title: 'Bridal & Event Makeup',
    description: 'Complete bridal looks, nikkah styling, and event makeup artistry that transform and accentuate your natural beauty.',
    icon: 'i-lucide-palette'
  },
  {
    title: 'Waxing & Grooming',
    description: 'Gentle, professional waxing and essential beauty grooming services delivered in a spotlessly clean environment.',
    icon: 'i-lucide-shield-check'
  }
]

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value?.thumbnail) imgs.push(b.value.thumbnail)
  if (Array.isArray(b.value?.images)) {
    b.value.images.forEach(img => {
      if (typeof img === 'string' && img) imgs.push(img)
    })
  }
  if (Array.isArray(b.value?.user_reviews)) {
    b.value.user_reviews.forEach(r => {
      if (Array.isArray(r?.Images)) {
        r.Images.forEach(img => {
          if (typeof img === 'string' && img) imgs.push(img)
        })
      }
    })
  }
  return imgs.slice(0, 9)
})

const reviewsList = computed(() => {
  if (!Array.isArray(b.value?.user_reviews)) return []
  return b.value.user_reviews.filter(r => r && (r.Description || r.text_original))
})

const faqList = [
  {
    question: 'What are your opening hours?',
    answer: 'We are open every day of the week from 10:30 AM to 10:30 PM to serve you.'
  },
  {
    question: 'Where is the salon located?',
    answer: `We are located at ${b.value?.address || 'Islamabad, Pakistan'}. Look for us on the first floor, shop 3 & 4, near Maamta Kids store and behind Jameel Sweets PWD.`
  },
  {
    question: 'Do I need to book an appointment in advance?',
    answer: 'While walk-ins are welcomed when available, we highly recommend booking in advance by phone to ensure dedicated time with our senior stylists.'
  },
  {
    question: 'What services are most popular?',
    answer: 'Our customers frequently praise our bridal and event makeup, professional hair coloring and highlights, facials, and skin polishing services.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-rose-100 selection:text-rose-900 font-sans antialiased">
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-rose-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-serif font-medium tracking-tight text-zinc-900 hover:text-rose-800 transition-colors">
          {{ b?.title || 'Shanzelize' }}
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-zinc-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-medium text-zinc-900 bg-zinc-50 border border-zinc-200 px-4 py-2 rounded-full hover:bg-zinc-100 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-rose-700" />
            <span>{{ b.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-700 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-rose-500"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Services</a>
        <a href="#gallery" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Gallery</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Reviews</a>
        <a href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Location</a>
        <a href="#contact" class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900" @click="mobileMenuOpen = false">Contact</a>
        <div v-if="b?.phone" class="pt-2">
          <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full bg-rose-900 text-white py-3 rounded-xl font-medium text-sm">
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-rose-50/40 py-20 lg:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-8">
              <div v-if="b?.review_rating" class="inline-flex items-center gap-2 bg-white border border-rose-100 px-3.5 py-1.5 rounded-full shadow-xs">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span class="text-xs font-semibold text-zinc-800">
                  {{ b.review_rating }} Rating
                  <span v-if="b?.review_count" class="text-zinc-500 font-normal">({{ b.review_count }} reviews)</span>
                </span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-normal tracking-tight text-zinc-900 text-balance">
                {{ b?.title || 'Shanzelize beauty salon' }}
              </h1>

              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl font-light leading-relaxed text-pretty">
                An exceptional beauty sanctuary in Islamabad offering professional hair treatments, custom styling, skincare, and bridal artistry delivered with meticulous care.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  v-if="b?.phone"
                  :href="`tel:${b.phone}`"
                  class="inline-flex items-center justify-center gap-2 bg-zinc-900 text-white font-medium px-6 py-3.5 rounded-full hover:bg-zinc-800 transition-colors shadow-sm text-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call to Book</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 bg-white border border-zinc-200 text-zinc-800 font-medium px-6 py-3.5 rounded-full hover:bg-zinc-50 transition-colors text-sm"
                >
                  <span>Send Enquiry</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>

              <div class="pt-6 border-t border-zinc-200/60 grid grid-cols-3 gap-6 max-w-lg">
                <div>
                  <div class="text-2xl font-serif font-medium text-zinc-900">4.9/5</div>
                  <div class="text-xs text-zinc-500 mt-0.5">Client Rating</div>
                </div>
                <div>
                  <div class="text-2xl font-serif font-medium text-zinc-900">76+</div>
                  <div class="text-xs text-zinc-500 mt-0.5">Verified Reviews</div>
                </div>
                <div>
                  <div class="text-2xl font-serif font-medium text-zinc-900">Open Daily</div>
                  <div class="text-xs text-zinc-500 mt-0.5">10:30 AM – 10:30 PM</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="aspect-4/5 rounded-3xl overflow-hidden shadow-2xl bg-zinc-100 border border-zinc-200/60">
                  <img
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="b?.title || 'Salon interior'"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center bg-rose-100/50 text-rose-900">
                    <UIcon name="i-lucide-sparkles" class="size-16" />
                  </div>
                </div>
                <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-2xl shadow-xl border border-zinc-100 max-w-xs hidden sm:block">
                  <div class="flex items-center gap-3 mb-2">
                    <div class="size-8 rounded-full bg-rose-50 flex items-center justify-center text-rose-800">
                      <UIcon name="i-lucide-check-circle-2" class="size-5" />
                    </div>
                    <div class="text-sm font-medium text-zinc-900">Spotlessly Clean</div>
                  </div>
                  <p class="text-xs text-zinc-500 leading-relaxed">
                    "The salon itself is spotlessly clean, beautifully decorated, and has a wonderfully relaxing vibe."
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-zinc-900 text-white py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 md:grid-cols-4 gap-8 text-center md:text-left">
            <div class="space-y-1">
              <div class="text-rose-400 text-sm font-medium uppercase tracking-wider">Location</div>
              <div class="text-zinc-200 text-sm">{{ b?.complete_address?.borough || 'Block C PWD' }}, Islamabad</div>
            </div>
            <div class="space-y-1">
              <div class="text-rose-400 text-sm font-medium uppercase tracking-wider">Category</div>
              <div class="text-zinc-200 text-sm">{{ b?.category || 'Beauty Salon' }}</div>
            </div>
            <div class="space-y-1">
              <div class="text-rose-400 text-sm font-medium uppercase tracking-wider">Operating Hours</div>
              <div class="text-zinc-200 text-sm">Everyday: 10:30 AM – 10:30 PM</div>
            </div>
            <div class="space-y-1">
              <div class="text-rose-400 text-sm font-medium uppercase tracking-wider">Contact Phone</div>
              <div class="text-zinc-200 text-sm">
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="hover:underline">{{ b.phone }}</a>
                <span v-else>Available on request</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
                <UIcon name="i-lucide-sparkles" class="size-4" />
                <span>About Our Sanctuary</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 text-balance">
                Professional care and welcoming ambiance in Islamabad
              </h2>
              <p class="text-zinc-600 leading-relaxed font-light">
                Located in Block C Police Foundation, Islamabad, {{ b?.title || 'Shanzelize beauty salon' }} provides a refined space dedicated to personal care and aesthetic excellence. From the moment you arrive, our experienced team ensures a relaxing, welcoming, and professional environment tailored to your vision.
              </p>
              <p class="text-zinc-600 leading-relaxed font-light">
                Customers frequently highlight our exceptional service standards, meticulous cleanliness, and talented specialists who dedicate themselves to making every visit special.
              </p>
              <div class="pt-4">
                <a href="#contact" class="inline-flex items-center gap-2 text-sm font-medium text-rose-900 hover:text-rose-950">
                  <span>Get in touch with our team</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="bg-rose-50/60 p-6 rounded-3xl border border-rose-100/50 space-y-2">
                  <div class="size-10 rounded-full bg-white flex items-center justify-center text-rose-800 shadow-xs">
                    <UIcon name="i-lucide-shield-check" class="size-5" />
                  </div>
                  <h3 class="font-medium text-zinc-900 text-base">Expert Staff</h3>
                  <p class="text-xs text-zinc-600 leading-relaxed">
                    Skilled professionals specialized in hair, skin, and bridal styling.
                  </p>
                </div>
                <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/60 space-y-2">
                  <div class="size-10 rounded-full bg-white flex items-center justify-center text-zinc-800 shadow-xs">
                    <UIcon name="i-lucide-sparkles" class="size-5" />
                  </div>
                  <h3 class="font-medium text-zinc-900 text-base">Pristine Cleanliness</h3>
                  <p class="text-xs text-zinc-600 leading-relaxed">
                    Spotlessly maintained spaces designed for your comfort and peace of mind.
                  </p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-zinc-50 p-6 rounded-3xl border border-zinc-200/60 space-y-2">
                  <div class="size-10 rounded-full bg-white flex items-center justify-center text-zinc-800 shadow-xs">
                    <UIcon name="i-lucide-heart" class="size-5" />
                  </div>
                  <h3 class="font-medium text-zinc-900 text-base">Personalized Care</h3>
                  <p class="text-xs text-zinc-600 leading-relaxed">
                    Treatments tailored carefully around your individual preferences and vision.
                  </p>
                </div>
                <div class="bg-rose-50/60 p-6 rounded-3xl border border-rose-100/50 space-y-2">
                  <div class="size-10 rounded-full bg-white flex items-center justify-center text-rose-800 shadow-xs">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <h3 class="font-medium text-zinc-900 text-base">Convenient Hours</h3>
                  <p class="text-xs text-zinc-600 leading-relaxed">
                    Open daily from 10:30 AM to 10:30 PM to fit your schedule.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-zinc-50 border-y border-zinc-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-scissors" class="size-4" />
              <span>Our Offerings</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Professional Beauty Services
            </h2>
            <p class="text-zinc-600 font-light">
              Discover our core range of professional salon treatments designed to elevate your personal style.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, idx) in servicesList" :key="idx" class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-4 hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-rose-50 text-rose-800 flex items-center justify-center">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-lg font-medium text-zinc-900">{{ service.title }}</h3>
              <p class="text-sm text-zinc-600 leading-relaxed font-light">
                {{ service.description }}
              </p>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a
              v-if="b?.phone"
              :href="`tel:${b.phone}`"
              class="inline-flex items-center gap-2 bg-zinc-900 text-white font-medium px-8 py-3.5 rounded-full hover:bg-zinc-800 transition-colors text-sm shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ b.phone }} for appointments</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-image" class="size-4" />
              <span>Visual Gallery</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Glimpse of Our Work & Space
            </h2>
            <p class="text-zinc-600 font-light">
              Explore our pristine interior, styling spaces, and customer transformations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="aspect-4/3 rounded-2xl overflow-hidden bg-zinc-100 border border-zinc-200/60 shadow-xs">
              <img
                :src="img"
                :alt="`Salon gallery image ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-24 bg-rose-50/30 border-y border-rose-100/40">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Why Choose Us</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900 text-balance">
                Trusted by clients across Islamabad for exceptional styling
              </h2>
              <p class="text-zinc-600 leading-relaxed font-light">
                With a stellar 4.9 rating across dozens of verified reviews, our commitment to kindness, professional excellence, and client satisfaction remains our highest priority.
              </p>
              <div v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 font-medium text-rose-900 hover:text-rose-950 text-sm">
                  <span>Speak with us directly at {{ b.phone }}</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-3">
                <div class="text-rose-800 font-serif text-2xl">01</div>
                <h3 class="font-medium text-zinc-900 text-lg">Welcoming Staff</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Reviewers frequently mention our exceptionally welcoming, friendly, and professional team members.
                </p>
              </div>
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-3">
                <div class="text-rose-800 font-serif text-2xl">02</div>
                <h3 class="font-medium text-zinc-900 text-lg">Relaxing Atmosphere</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Enjoy a spotlessly clean, beautifully decorated sanctuary designed for pure relaxation.
                </p>
              </div>
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-3">
                <div class="text-rose-800 font-serif text-2xl">03</div>
                <h3 class="font-medium text-zinc-900 text-lg">Bridal & Event Experts</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Trusted for wedding hair, makeup, jewellery setting, and complete bridal Nikkah looks.
                </p>
              </div>
              <div class="bg-white p-8 rounded-3xl border border-zinc-200/60 shadow-xs space-y-3">
                <div class="text-rose-800 font-serif text-2xl">04</div>
                <h3 class="font-medium text-zinc-900 text-lg">Proven Satisfaction</h3>
                <p class="text-xs text-zinc-600 leading-relaxed">
                  Backed by 76+ glowing reviews with an outstanding 4.9 average customer rating.
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-zinc-900 text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-normal text-balance">
            Ready for your transformation at {{ b?.title || 'Shanzelize beauty salon' }}?
          </h2>
          <p class="text-zinc-400 font-light max-w-xl mx-auto text-sm sm:text-base">
            Book your appointment today or get in touch with our team for personalized styling and beauty treatments.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a
              v-if="b?.phone"
              :href="`tel:${b.phone}`"
              class="inline-flex items-center gap-2 bg-white text-zinc-900 font-medium px-8 py-3.5 rounded-full hover:bg-zinc-100 transition-colors text-sm"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-rose-800" />
              <span>Call {{ b.phone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 bg-zinc-800 text-white border border-zinc-700 font-medium px-8 py-3.5 rounded-full hover:bg-zinc-700 transition-colors text-sm"
            >
              <span>Send Message</span>
              <UIcon name="i-lucide-arrow-right" class="size-4" />
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section v-if="reviewsList.length > 0" id="reviews" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-star" class="size-4" />
              <span>Client Feedback</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Selected Reviews
            </h2>
            <p class="text-zinc-600 font-light">
              Read what our valued customers say about their experiences at our salon.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(review, idx) in reviewsList" :key="idx" class="bg-zinc-50 p-8 rounded-3xl border border-zinc-200/60 shadow-xs flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="s in (review.Rating || 5)" :key="s" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ review.When || 'Recently' }}</span>
                </div>
                <p class="text-sm text-zinc-700 leading-relaxed font-light italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <img
                  v-if="review.ProfilePicture"
                  :src="review.ProfilePicture"
                  :alt="review.Name || 'Reviewer'"
                  class="size-10 rounded-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                />
                <div v-else class="size-10 rounded-full bg-rose-100 text-rose-900 flex items-center justify-center font-serif text-sm">
                  {{ (review.Name || 'C').charAt(0) }}
                </div>
                <div>
                  <div class="text-sm font-medium text-zinc-900">{{ review.Name || 'Satisfied Client' }}</div>
                  <div class="text-xs text-zinc-500">Verified Google Review</div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-24 bg-zinc-50 border-y border-zinc-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-clock" class="size-4" />
              <span>Working Hours</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              When We Are Open
            </h2>
            <p class="text-zinc-600 font-light">
              Visit us seven days a week for convenient beauty services.
            </p>
          </div>

          <div class="max-w-xl mx-auto bg-white rounded-3xl border border-zinc-200/60 p-8 shadow-xs">
            <div class="space-y-4">
              <div
                v-for="(hours, day) in (b?.open_hours || {})"
                :key="day"
                class="flex items-center justify-between py-3 border-b border-zinc-100 last:border-none text-sm"
                :class="{ 'font-semibold text-rose-900': day === currentDay }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="day === currentDay" class="text-[10px] bg-rose-100 text-rose-800 px-2 py-0.5 rounded-full uppercase tracking-wider">Today</span>
                </div>
                <div class="text-zinc-600">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-map-pin" class="size-4" />
              <span>Find Us</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Our Location in Islamabad
            </h2>
            <p class="text-zinc-600 font-light">
              {{ b?.address || 'Block C Police Foundation, Islamabad, Pakistan' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-3xl border border-zinc-200/60">
              <h3 class="text-xl font-serif font-normal text-zinc-900">Visit Our Salon</h3>
              <p class="text-sm text-zinc-600 leading-relaxed font-light">
                First floor shop 3 & 4, Plaza 1155, main double road, next to Maamta Kids or back of Jameel Sweets PWD, Islamabad.
              </p>
              <div class="space-y-3 pt-2">
                <div v-if="b?.phone" class="flex items-center gap-3 text-sm text-zinc-700">
                  <div class="size-8 rounded-full bg-rose-50 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-4" />
                  </div>
                  <a :href="`tel:${b.phone}`" class="hover:underline font-medium">{{ b.phone }}</a>
                </div>
                <div class="flex items-start gap-3 text-sm text-zinc-700">
                  <div class="size-8 rounded-full bg-rose-50 text-rose-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-4" />
                  </div>
                  <span>Block C Police Foundation, Islamabad, Pakistan</span>
                </div>
              </div>
              <div class="pt-4">
                <a
                  v-if="b?.link"
                  :href="b.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 bg-zinc-900 text-white text-sm font-medium px-6 py-3 rounded-full hover:bg-zinc-800 transition-colors shadow-xs"
                >
                  <span>Open in Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-3xl overflow-hidden border border-zinc-200/60 shadow-xs bg-zinc-100">
                <iframe
                  v-if="b?.latitude && b?.longitude"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen=""
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Salon Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-zinc-400 text-sm">
                  Map coordinates unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-zinc-50 border-y border-zinc-200/60">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-help-circle" class="size-4" />
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 font-light">
              Find quick answers about our services, location, and operating hours.
            </p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqList" :key="idx" class="group bg-white rounded-2xl border border-zinc-200/60 p-6 shadow-xs open:bg-rose-50/20 transition-colors">
              <summary class="flex items-center justify-between cursor-pointer font-medium text-zinc-900 text-base list-none">
                <span>{{ faq.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-400 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed font-light">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 text-rose-800 text-sm font-medium tracking-wide uppercase">
              <UIcon name="i-lucide-mail" class="size-4" />
              <span>Get In Touch</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-serif font-normal text-zinc-900">
              Contact Our Salon
            </h2>
            <p class="text-zinc-600 font-light">
              Send us a message or reach out directly to book your appointment.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5 space-y-8 bg-zinc-50 p-8 rounded-3xl border border-zinc-200/60">
              <div class="space-y-2">
                <h3 class="text-xl font-serif font-normal text-zinc-900">Direct Contact</h3>
                <p class="text-sm text-zinc-600 leading-relaxed font-light">
                  We are ready to answer your questions and assist with bookings.
                </p>
              </div>

              <div class="space-y-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-sm font-medium text-zinc-900 hover:underline">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-800 flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 uppercase tracking-wider">Address</div>
                    <div class="text-sm text-zinc-700 leading-relaxed">{{ b?.address || 'Islamabad, Pakistan' }}</div>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-10 rounded-full bg-rose-50 text-rose-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-zinc-400 uppercase tracking-wider">Hours</div>
                    <div class="text-sm text-zinc-700">Everyday: 10:30 AM – 10:30 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/60">
              <form class="space-y-6" @submit.prevent="submitContactForm">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input id="website" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-700">Your Name <span class="text-rose-600">*</span></label>
                    <input
                      id="name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      class="w-full bg-white border border-zinc-300 rounded-xl px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                      placeholder="e.g. Saira Khan"
                    />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="block text-sm font-medium text-zinc-700">Email Address <span class="text-rose-600">*</span></label>
                    <input
                      id="email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full bg-white border border-zinc-300 rounded-xl px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                      placeholder="e.g. saira@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-zinc-700">Phone Number (Optional)</label>
                  <input
                    id="phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full bg-white border border-zinc-300 rounded-xl px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                    placeholder="e.g. +92 300 1234567"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-zinc-700">Message <span class="text-rose-600">*</span></label>
                  <textarea
                    id="message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    class="w-full bg-white border border-zinc-300 rounded-xl px-4 py-3 text-sm text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-rose-500 focus:border-rose-500"
                    placeholder="Write your enquiry or booking request here..."
                  ></textarea>
                </div>

                <div>
                  <button
                    type="submit"
                    class="w-full sm:w-auto inline-flex items-center justify-center gap-2 bg-zinc-900 text-white font-medium px-8 py-3.5 rounded-xl hover:bg-zinc-800 transition-colors text-sm shadow-sm min-h-[44px]"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-send" class="size-4" />
                  </button>
                </div>

                <p class="text-xs text-zinc-500 leading-relaxed" aria-live="polite">
                  This form opens your email app with your message ready to send. {{ formMessage }}
                </p>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-12">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-4">
            <div class="text-xl font-serif text-white font-medium">{{ b?.title || 'Shanzelize' }}</div>
            <p class="text-sm text-zinc-400 max-w-sm font-light leading-relaxed">
              An exceptional beauty sanctuary in Islamabad offering professional hair treatments, custom styling, and skincare.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-medium text-white uppercase tracking-wider">Quick Links</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-sm font-medium text-white uppercase tracking-wider">Contact</div>
            <div class="space-y-2 text-sm">
              <div v-if="b?.phone">
                <a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </div>
              <div>{{ b?.address || 'Islamabad, Pakistan' }}</div>
              <div>Open Daily: 10:30 AM – 10:30 PM</div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <div>&copy; {{ new Date().getFullYear() }} {{ b?.title || 'Shanzelize beauty salon' }}. All rights reserved.</div>
          <div class="flex items-center gap-4">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-400 transition-colors">Google Maps Profile</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center justify-between gap-4 shadow-lg">
      <a
        v-if="b?.phone"
        :href="`tel:${b.phone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 bg-rose-900 text-white font-medium py-3 rounded-xl text-sm shadow-sm"
      >
        <UIcon name="i-lucide-phone" class="size-4" />
        <span>Call Now</span>
      </a>
      <a
        v-if="b?.link"
        :href="b.link"
        target="_blank"
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center gap-2 bg-zinc-900 text-white font-medium py-3 rounded-xl text-sm shadow-sm"
      >
        <UIcon name="i-lucide-map-pin" class="size-4" />
        <span>Directions</span>
      </a>
    </div>
  </div>
</template>
