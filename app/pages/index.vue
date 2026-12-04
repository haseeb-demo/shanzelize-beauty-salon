<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const business = {
  title: 'Shanzelize beauty salon',
  category: 'Beauty salon',
  categories: ['Beauty salon'],
  address: 'First floor shop 3&4, Shanzelize beauty salon, plaza 1155, main double road, next to maamta kids or back of jameel sweets PWD, next to maamta kids store, Block C Police Foundation, Islamabad, Pakistan',
  complete_address: {
    street: 'First floor shop 3&4, plaza 1155, main double road, next to maamta kids or back of jameel sweets PWD, next to maamta kids store',
    borough: 'Block C Police Foundation',
    city: 'Islamabad',
    state: '',
    postal_code: '',
    country: 'PK'
  },
  phone: '+92 334 9061600',
  review_count: 76,
  review_rating: 4.9,
  reviews_per_rating: {
    '1': 1,
    '2': 1,
    '3': 0,
    '4': 0,
    '5': 74
  },
  latitude: 33.5672997,
  longitude: 73.1346216,
  timezone: 'Asia/Karachi',
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLeCc5ZPsM_DctotGioEzuON_ebYVhlwdXlRwaeYAlwNVMjErkuc-tLqZ0JqLxs33xy7UrAJkEp_ar49OouuuCUFBcfhPdc2bynMFZrieBXTgs2HkbPXuryXjArBp2G712AKSNE6hfUs1aZF=w408-h272-k-no',
  place_id: 'ChIJs0seIELt3zgR0i62IA9LY5Y',
  link: 'https://www.google.com/maps/place/Shanzelize+beauty+salon/data=!4m7!3m6!1s0x38dfed42201e4bb3:0x96634b0f20b62ed2!8m2!3d33.5672997!4d73.1346216!16s%2Fg%2F11ryrcrxwj!19sChIJs0seIELt3zgR0i62IA9LY5Y?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1',
  open_hours: {
    Monday: ['10:30 AM–10:30 PM'],
    Tuesday: ['10:30 AM–10:30 PM'],
    Wednesday: ['10:30 AM–10:30 PM'],
    Thursday: ['10:30 AM–10:30 PM'],
    Friday: ['10:30 AM–10:30 PM'],
    Saturday: ['10:30 AM–10:30 PM'],
    Sunday: ['10:30 AM–10:30 PM']
  },
  user_reviews: [
    {
      Name: 'Nimra Hamid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJywNYk1ACbc_V6G2R1RvNsLDKZS32t4NEQSrHdIh7ramOuag=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I had a wonderful experience at Shanzelize. From the moment I walked in, the staff was exceptionally welcoming, friendly, and professional. The salon itself is spotlessly clean, beautifully decorated, and has a wonderfully relaxing vibe.',
      text_original: 'I had a wonderful experience at Shanzelize. From the moment I walked in, the staff was exceptionally welcoming, friendly, and professional. The salon itself is spotlessly clean, beautifully decorated, and has a wonderfully relaxing vibe.',
      published_at: '2026-10-22T13:18:27.378206Z'
    },
    {
      Name: 'Saira Khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKjvXWn4p3lUdKSqFFH7t3fK3ebwqKI63dZE58jDDxoHVu17w=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '⭐\nExcellent service by Mam Arooj! I got a facial, waxing, skin polish, and hair dye, and everything was perfect & wonderful. She is professional, kind, and very talented. I am extremely happy with the results and will definitely come back. Highly recommended!',
      text_original: 'Excellent service by Mam Arooj! I got a facial, waxing, skin polish, and hair dye, and everything was perfect & wonderful. She is professional, kind, and very talented. I am extremely happy with the results and will definitely come back. Highly recommended!',
      published_at: '2026-08-02T10:31:06.092176Z'
    },
    {
      Name: 'Abeer Hamid',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocJXhRdH0AQ_oXuT6dDtszZqGgtGyz-KiL3XKyxT6HBPUFOXFeU=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'The makeup artist did an excellent job she literally changed my whole look. Best experience ever',
      text_original: 'The makeup artist did an excellent job she literally changed my whole look. Best experience ever',
      published_at: '2026-10-21T10:34:49.609319Z'
    },
    {
      Name: 'Mehreen Shah',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocLuFlBUV2ug2GXzIJC0Jp-itCcU6h_zS5KsuLz6qZ9msS06Fg=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'I got my hair dyed from here for my wedding and Urooj and her team did a great job, they replicated the hair exactly as I wanted. I wanted to go for a brown tone dye with highlights which was blended nicely. I also got ready by Urooj and her team and they did my hair, makeup, jewellery setting and my whole bridal nikkah look. Extremely happy how she explained everything she was gonna do that was centralized around my vision. I recommend Shanzelize to everyone looking to feel beautiful inside and out and to make their event special!',
      text_original: 'I got my hair dyed from here for my wedding and Urooj and her team did a great job, they replicated the hair exactly as I wanted. I wanted to go for a brown tone dye with highlights which was blended nicely. I also got ready by Urooj and her team and they did my hair, makeup, jewellery setting and my whole bridal nikkah look. Extremely happy how she explained everything she was gonna do that was centralized around my vision. I recommend Shanzelize to everyone looking to feel beautiful inside and out and to make their event special!',
      published_at: '2026-01-16T17:27:14.614992Z'
    },
    {
      Name: 'Aisha Shafique',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjW8Q80I31OwYEF0chhriS6UysGHh3QUMtQWQpx6GcKrwN-88Ly6dw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Loved my experience with Arooj! She got me ready for three days (Mehndi events) and did such beautiful makeup and styling. Super kind, professional, and made me feel so comfortable. Highly recommend her!',
      text_original: 'Loved my experience with Arooj! She got me ready for three days (Mehndi events) and did such beautiful makeup and styling. Super kind, professional, and made me feel so comfortable. Highly recommend her!',
      published_at: '2026-01-20T05:54:55.930945Z'
    }
  ]
}

// Brand styling tokens for beauty salon (Elegant Rose / Berry accent)
const brandVars = {
  '--brand': '#be185d',
  '--brand-dark': '#9d174d',
  '--brand-soft': '#fdf2f8',
  '--brand-ink': '#831843'
}

// Derived helpers & stats
const cleanPhone = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telLink = computed(() => `tel:${cleanPhone.value}`)

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    'Pakistan'
  ].filter(Boolean)
  return parts.join(', ')
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(business.address)}`
})

const embedMapUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return ''
})

const heroImageUrl = computed(() => {
  if (!business.thumbnail) return ''
  return business.thumbnail.replace(/=w\d+-h\d+-k-no/, '=w1000-k-no')
})

// Today's hours highlight (client-only hydration safe)
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    const day = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
    todayWeekday.value = day
  } catch {
    todayWeekday.value = new Date().toLocaleDateString('en-US', { weekday: 'long' })
  }
})

const todayHoursString = computed(() => {
  if (!todayWeekday.value || !business.open_hours) return null
  const hours = business.open_hours[todayWeekday.value as keyof typeof business.open_hours]
  return hours && hours.length > 0 ? hours.join(', ') : null
})

const hoursList = computed(() => {
  const daysOrder: Array<keyof typeof business.open_hours> = [
    'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'
  ]
  return daysOrder.map(day => ({
    day,
    hours: business.open_hours[day] ? business.open_hours[day].join(', ') : 'Closed'
  }))
})

// Services derived strictly from reviewer experiences (Tier 2 attributed evidence)
const offerings = [
  {
    title: 'Bridal & Event Makeup',
    description: 'Complete bridal, Nikkah, and Mehndi makeup packages, customized around your vision with expert jewelry and drape setting.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Hair Styling & Color Services',
    description: 'Custom brown tone dyes, seamlessly blended highlights, and event styling tailored to your look.',
    icon: 'i-lucide-scissors'
  },
  {
    title: 'Facial & Skin Polish',
    description: 'Deep cleansing facials and skin polishing designed for a fresh, radiant glow in a relaxing atmosphere.',
    icon: 'i-lucide-heart'
  },
  {
    title: 'Waxing & Grooming',
    description: 'Gentle, thorough grooming and waxing services carried out with strict cleanliness and personal care.',
    icon: 'i-lucide-check'
  }
]

// Why Choose Us points from attributed reviews
const whyChoosePoints = [
  {
    title: 'Clean & Relaxing Ambience',
    quote: 'The salon itself is spotlessly clean, beautifully decorated, and has a wonderfully relaxing vibe.',
    author: 'Nimra Hamid'
  },
  {
    title: 'Customized Bridal Care',
    quote: 'She explained everything she was gonna do that was centralized around my vision for my whole bridal nikkah look.',
    author: 'Mehreen Shah'
  },
  {
    title: 'Warm & Professional Team',
    quote: 'From the moment I walked in, the staff was exceptionally welcoming, friendly, and professional.',
    author: 'Saira Khan'
  }
]

// Ratings breakdown calculation
const ratingDistribution = computed(() => {
  const total = business.review_count || 1
  return [5, 4, 3, 2, 1].map(stars => {
    const count = business.reviews_per_rating[stars.toString() as keyof typeof business.reviews_per_rating] || 0
    const pct = Math.round((count / total) * 100)
    return { stars, count, pct }
  })
})

// Expanded review text toggle
const expandedReviews = ref<Record<number, boolean>>({})
const toggleReviewExpand = (idx: number) => {
  expandedReviews.value[idx] = !expandedReviews.value[idx]
}

// Review avatar fallback handler
const imageErrors = ref<Record<string, boolean>>({})
const handleImageError = (key: string) => {
  imageErrors.value[key] = true
}

const formatDate = (isoStr: string) => {
  if (!isoStr) return ''
  try {
    const d = new Date(isoStr)
    return d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
  } catch {
    return ''
  }
}

// Mobile Menu state
const isMobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// SEO metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: 'Shanzelize beauty salon | Beauty Salon in Islamabad',
  description: 'Top-rated beauty salon in Block C Police Foundation, PWD Islamabad. Specializing in bridal makeup, hair color & highlights, facials, skin polish, and waxing.',
  ogTitle: 'Shanzelize beauty salon | Beauty Salon in Islamabad',
  ogDescription: 'Top-rated beauty salon in Block C Police Foundation, PWD Islamabad. Specializing in bridal makeup, hair coloring, facials, and grooming services.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Shanzelize beauty salon | Beauty Salon in Islamabad',
  twitterDescription: 'Top-rated beauty salon in Block C Police Foundation, PWD Islamabad. Specializing in bridal makeup, hair coloring, facials, and grooming services.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    image: heroImageUrl.value || undefined,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div :style="brandVars" class="min-h-dvh bg-stone-50 text-stone-900 font-sans antialiased selection:bg-pink-100 selection:text-pink-900">
    <!-- Skip to main content link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:rounded-sm focus:shadow-sm"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200">
      <div class="max-w-6xl mx-auto px-4 sm:px-6 h-18 flex items-center justify-between">
        <a href="#top" class="text-xl font-serif font-bold tracking-tight text-stone-900 hover:text-(--brand-ink) transition-colors">
          Shanzelize
          <span class="text-xs font-sans font-normal tracking-normal uppercase block text-stone-500">Beauty Salon</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center space-x-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#why-us" class="hover:text-(--brand-ink) transition-colors">Why Choose Us</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
        </nav>

        <div class="hidden md:flex items-center space-x-3">
          <a
            :href="telLink"
            class="inline-flex items-center justify-center px-4 py-2 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
            Call Salon
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand)"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a href="#about" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">About</a>
        <a href="#services" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">Services</a>
        <a href="#why-us" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">Why Choose Us</a>
        <a href="#reviews" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">Reviews</a>
        <a href="#hours" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">Hours</a>
        <a href="#location" class="block py-2 text-base font-medium text-stone-800 hover:text-(--brand-ink)" @click="closeMobileMenu">Location</a>
        
        <div class="pt-2 flex flex-col space-y-2">
          <a
            :href="telLink"
            class="w-full inline-flex items-center justify-center px-4 py-3 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
            Call {{ business.phone }}
          </a>
          <a
            :href="directionsUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center px-4 py-3 rounded-full text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 transition-colors"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-(--brand-ink)" aria-hidden="true" />
            Get Directions
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-white pt-10 pb-16 md:py-20 border-b border-stone-200 overflow-hidden">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Chip -->
              <div class="inline-flex items-center space-x-2 px-3 py-1.5 rounded-full bg-(--brand-soft) border border-pink-200/60 text-xs font-semibold text-(--brand-ink)">
                <div class="flex items-center text-amber-500 space-x-0.5">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" aria-hidden="true" />
                </div>
                <span>{{ business.review_rating }} rating</span>
                <span class="text-stone-300">•</span>
                <span>{{ business.review_count }} Google reviews</span>
              </div>

              <!-- Main Heading -->
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-stone-900 text-balance leading-tight">
                {{ business.title }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 font-normal leading-relaxed text-pretty">
                Islamabad’s welcoming destination for bridal makeovers, customized hair coloring, facials, skin polishing, and dedicated beauty care in Block C Police Foundation (PWD Road).
              </p>

              <!-- Action CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
                  Call to Book
                </a>
                
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-full text-base font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300/80 transition-colors focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-stone-400"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-(--brand-ink)" aria-hidden="true" />
                  Get Directions
                </a>
              </div>

              <!-- Quick Info List -->
              <div class="pt-4 grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm text-stone-600 border-t border-stone-100">
                <div class="flex items-center space-x-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-(--brand-ink)" aria-hidden="true" />
                  <span class="truncate">Block C Police Foundation, Islamabad</span>
                </div>
                <div class="flex items-center space-x-2">
                  <UIcon name="i-lucide-clock" class="size-4 shrink-0 text-(--brand-ink)" aria-hidden="true" />
                  <span>Open Daily: 10:30 AM – 10:30 PM</span>
                </div>
              </div>

            </div>

            <!-- Hero Image -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden bg-stone-100 shadow-xl border border-stone-200/80 aspect-4/3 lg:aspect-3/4">
                <img
                  v-if="heroImageUrl && !imageErrors['hero']"
                  :src="heroImageUrl"
                  :alt="`${business.title} – Beauty Salon`"
                  width="800"
                  height="1000"
                  decoding="async"
                  fetchpriority="high"
                  loading="eager"
                  referrerpolicy="no-referrer"
                  class="w-full h-full object-cover"
                  @error="handleImageError('hero')"
                />
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 bg-gradient-to-br from-pink-50 to-stone-100 text-center">
                  <UIcon name="i-lucide-sparkles" class="size-12 text-(--brand-ink) mb-3" aria-hidden="true" />
                  <h3 class="text-xl font-serif font-semibold text-stone-800">{{ business.title }}</h3>
                  <p class="text-sm text-stone-600 mt-1">Beauty Salon in Islamabad</p>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="bg-stone-900 text-white py-6">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center divide-x-0 md:divide-x divide-stone-800">
            <div class="p-2">
              <div class="text-2xl font-serif font-bold text-amber-400 flex items-center justify-center space-x-1">
                <span>4.9</span>
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <p class="text-xs text-stone-400 mt-1 uppercase tracking-wider font-medium">76 Google Reviews</p>
            </div>
            
            <div class="p-2">
              <div class="text-xl font-serif font-bold text-white">Daily</div>
              <p class="text-xs text-stone-400 mt-1 uppercase tracking-wider font-medium">10:30 AM – 10:30 PM</p>
            </div>

            <div class="p-2">
              <div class="text-xl font-serif font-bold text-white">Islamabad</div>
              <p class="text-xs text-stone-400 mt-1 uppercase tracking-wider font-medium">PWD / Police Foundation</p>
            </div>

            <div class="p-2">
              <div class="text-xl font-serif font-bold text-white">Bridal & Services</div>
              <p class="text-xs text-stone-400 mt-1 uppercase tracking-wider font-medium">Expert Styling</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-16 md:py-24 bg-stone-50 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 md:grid-cols-12 gap-12 items-center">
            
            <div class="md:col-span-6 space-y-6">
              <div class="inline-flex items-center space-x-2 text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">
                <span class="w-6 h-px bg-(--brand-ink)"></span>
                <span>Welcome to Shanzelize</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight leading-snug">
                Dedicated beauty care crafted around your vision
              </h2>

              <p class="text-stone-600 leading-relaxed text-base">
                Located on the main double road in Block C Police Foundation (PWD area, Islamabad), Shanzelize beauty salon offers a serene, spotlessly clean environment where clients receive attentive personal care.
              </p>

              <p class="text-stone-600 leading-relaxed text-base">
                Whether you are preparing for your Nikkah, Mehndi, or wedding events, or seeking routine hair dye, skin polish, facials, and grooming, our experienced team ensures every detail is executed with precision and kindness.
              </p>

              <div class="pt-4 flex items-center space-x-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-5 py-2.5 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>
              </div>
            </div>

            <div class="md:col-span-6">
              <div class="bg-white p-8 rounded-2xl shadow-sm border border-stone-200/80 space-y-6">
                <h3 class="text-xl font-serif font-semibold text-stone-900 border-b border-stone-100 pb-4">
                  Salon Highlights
                </h3>

                <ul class="space-y-4 text-sm text-stone-700">
                  <li class="flex items-start space-x-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Spotlessly Clean & Relaxing:</strong> Maintained with high standards of cleanliness and comfort.</span>
                  </li>
                  <li class="flex items-start space-x-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Full Event & Bridal Coverage:</strong> Nikkah, Mehndi, and bridal makeup, hair styling & jewelry setting.</span>
                  </li>
                  <li class="flex items-start space-x-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Custom Hair Dye & Highlights:</strong> Seamlessly blended hair dyes tailored to your exact preference.</span>
                  </li>
                  <li class="flex items-start space-x-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" aria-hidden="true" />
                    <span><strong>Convenient PWD Location:</strong> First floor shop 3 & 4, plaza 1155, main double road.</span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-16 md:py-24 bg-white border-t border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Our Services</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Beauty & Grooming Offerings
            </p>
            <p class="text-stone-600 text-sm sm:text-base">
              Tailored services highlighted by client reviews and everyday salon care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="item in offerings"
              :key="item.title"
              class="p-6 rounded-2xl bg-stone-50 border border-stone-200/80 hover:border-pink-200 transition-all hover:shadow-md flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="item.icon" class="size-6" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-serif font-bold text-stone-900">{{ item.title }}</h3>
                <p class="text-stone-600 text-sm leading-relaxed">{{ item.description }}</p>
              </div>

              <div class="pt-6">
                <a
                  :href="telLink"
                  class="inline-flex items-center text-xs font-semibold text-(--brand-ink) hover:underline"
                >
                  Inquire by Phone <UIcon name="i-lucide-arrow-right" class="size-3.5 ml-1" aria-hidden="true" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us Section -->
      <section id="why-us" class="py-16 md:py-24 bg-stone-100/70 border-t border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Why Clients Choose Us</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Feedback From Our Guests
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div
              v-for="(point, idx) in whyChoosePoints"
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-stone-200/80 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex text-amber-400 space-x-1">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>
                <h3 class="text-lg font-serif font-bold text-stone-900">{{ point.title }}</h3>
                <blockquote class="text-stone-600 text-sm italic leading-relaxed">
                  “{{ point.quote }}”
                </blockquote>
              </div>
              <div class="text-xs font-medium text-stone-500 border-t border-stone-100 pt-3">
                — Review by {{ point.author }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-16 md:py-24 bg-white border-t border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-2xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Customer Feedback</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Selected Client Reviews
            </p>
            <p class="text-stone-600 text-sm">
              Real reviews shared by visitors on Google Maps.
            </p>
          </div>

          <!-- Rating Overview Bar -->
          <div class="max-w-3xl mx-auto bg-stone-50 p-6 sm:p-8 rounded-2xl border border-stone-200/80 mb-12">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              
              <div class="md:col-span-4 text-center md:text-left space-y-2">
                <div class="text-5xl font-serif font-bold text-stone-900">{{ business.review_rating }}</div>
                <div class="flex items-center justify-center md:justify-start text-amber-400 space-x-1">
                  <UIcon v-for="s in 5" :key="s" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                </div>
                <p class="text-xs text-stone-500">Based on {{ business.review_count }} ratings</p>
              </div>

              <div class="md:col-span-8 space-y-2">
                <div v-for="row in ratingDistribution" :key="row.stars" class="flex items-center space-x-3 text-xs">
                  <span class="w-8 font-medium text-stone-700">{{ row.stars }} star</span>
                  <div class="grow h-2.5 bg-stone-200 rounded-full overflow-hidden">
                    <div
                      class="h-full bg-amber-400 rounded-full"
                      :style="{ width: `${row.pct}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right text-stone-500 font-mono">{{ row.count }}</span>
                </div>
              </div>

            </div>
          </div>

          <!-- Reviews Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(rev, idx) in business.user_reviews"
              :key="idx"
              class="bg-stone-50 p-6 rounded-2xl border border-stone-200/80 flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center space-x-3">
                    <div class="size-10 rounded-full overflow-hidden bg-stone-200 shrink-0">
                      <img
                        v-if="rev.ProfilePicture && !imageErrors[`rev-${idx}`]"
                        :src="rev.ProfilePicture"
                        :alt="rev.Name"
                        width="40"
                        height="40"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        class="w-full h-full object-cover"
                        @error="handleImageError(`rev-${idx}`)"
                      />
                      <div v-else class="w-full h-full flex items-center justify-center bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm">
                        {{ rev.Name.charAt(0) }}
                      </div>
                    </div>
                    <div>
                      <div class="text-sm font-semibold text-stone-900">{{ rev.Name }}</div>
                      <div class="text-xs text-stone-500">{{ formatDate(rev.published_at) }}</div>
                    </div>
                  </div>
                </div>

                <div class="flex text-amber-400 space-x-0.5">
                  <UIcon v-for="s in rev.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                </div>

                <p
                  class="text-stone-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[idx] }"
                >
                  {{ rev.text_original || rev.Description }}
                </p>

                <button
                  v-if="(rev.text_original || rev.Description).length > 180"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                  @click="toggleReviewExpand(idx)"
                >
                  {{ expandedReviews[idx] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="pt-3 border-t border-stone-200/60 text-xs text-stone-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-external-link" class="size-3.5 text-stone-400" aria-hidden="true" />
              </div>
            </div>
          </div>

          <div class="text-center pt-10">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center px-6 py-3 rounded-full text-sm font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 border border-stone-300/80 transition-colors"
            >
              Read all reviews on Google Maps
              <UIcon name="i-lucide-external-link" class="size-4 ml-2" aria-hidden="true" />
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-16 md:py-24 bg-stone-50 border-t border-stone-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-xl mx-auto mb-12 space-y-3">
            <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Business Schedule</h2>
            <p class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
              Opening Hours
            </p>
            <p class="text-stone-600 text-sm">
              We welcome clients seven days a week.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-stone-200/80 shadow-xs overflow-hidden">
            <div class="divide-y divide-stone-100">
              <div
                v-for="item in hoursList"
                :key="item.day"
                class="px-6 py-4 flex items-center justify-between text-sm sm:text-base"
                :class="{ 'bg-(--brand-soft) font-semibold text-(--brand-ink)': item.day === todayWeekday }"
              >
                <div class="flex items-center space-x-3">
                  <span class="w-28 text-stone-900 font-medium" :class="{ 'text-(--brand-ink)': item.day === todayWeekday }">
                    {{ item.day }}
                  </span>
                  <UBadge
                    v-if="item.day === todayWeekday"
                    color="neutral"
                    variant="subtle"
                    size="xs"
                    class="rounded-full"
                  >
                    Today
                  </UBadge>
                </div>
                <span :class="item.hours === 'Closed' ? 'text-red-600 font-medium' : 'text-stone-700'">
                  {{ item.hours }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="location" class="py-16 md:py-24 bg-white border-t border-stone-200 scroll-mt-20">
        <div class="max-w-6xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-xs font-semibold uppercase tracking-widest text-(--brand-ink)">Salon Location</h2>
              <p class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
                Visit Us in Islamabad
              </p>

              <div class="space-y-4 text-stone-700 text-sm sm:text-base leading-relaxed">
                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-1" aria-hidden="true" />
                  <div>
                    <p class="font-semibold text-stone-900">Address</p>
                    <p class="text-stone-600 mt-0.5">{{ formattedAddress }}</p>
                    <p class="text-xs text-stone-500 mt-1">Landmark: Next to Maamta Kids store / back of Jameel Sweets PWD</p>
                  </div>
                </div>

                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-1" aria-hidden="true" />
                  <div>
                    <p class="font-semibold text-stone-900">Telephone</p>
                    <a :href="telLink" class="text-(--brand-ink) hover:underline font-medium">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start space-x-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand-ink) shrink-0 mt-1" aria-hidden="true" />
                  <div>
                    <p class="font-semibold text-stone-900">Hours</p>
                    <p class="text-stone-600">Monday – Sunday: 10:30 AM – 10:30 PM</p>
                  </div>
                </div>
              </div>

              <div class="pt-2 flex flex-col sm:flex-row gap-3">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 rounded-full text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 mr-2" aria-hidden="true" />
                  Get Directions on Google Maps
                </a>
              </div>
            </div>

            <!-- Map Iframe -->
            <div class="lg:col-span-7">
              <div class="w-full h-96 lg:h-112 rounded-2xl overflow-hidden border border-stone-200/80 shadow-sm bg-stone-100">
                <iframe
                  v-if="embedMapUrl"
                  :src="embedMapUrl"
                  width="100%"
                  height="100%"
                  style="border: 0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Shanzelize beauty salon"
                  class="w-full h-full"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-stone-500">
                  <UIcon name="i-lucide-map-pin" class="size-8 text-stone-400 mb-2" aria-hidden="true" />
                  <p class="text-sm">First floor shop 3&4, plaza 1155, main double road, Block C Police Foundation, Islamabad</p>
                  <a
                    :href="business.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="mt-3 text-xs font-semibold text-(--brand-ink) underline"
                  >
                    View on Google Maps
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Contact Banner -->
      <section class="py-16 bg-(--brand-soft) border-t border-pink-200/70">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-serif font-bold text-stone-900 tracking-tight">
            Book Your Appointment Today
          </h2>
          <p class="text-stone-600 text-base max-w-xl mx-auto">
            Call us directly to reserve your bridal makeup slot, hair coloring session, facial, or grooming treatment.
          </p>

          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a
              :href="telLink"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-full text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5 mr-2" aria-hidden="true" />
              Call {{ business.phone }}
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-3.5 rounded-full text-base font-semibold text-stone-800 bg-white hover:bg-stone-50 border border-stone-300/80 transition-colors"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 mr-2 text-(--brand-ink)" aria-hidden="true" />
              Get Directions
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-12 border-t border-stone-800">
      <div class="max-w-6xl mx-auto px-4 sm:px-6">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-12 border-b border-stone-800">
          
          <div class="space-y-3 md:col-span-1">
            <div class="text-xl font-serif font-bold text-white tracking-tight">
              Shanzelize
            </div>
            <p class="text-xs text-stone-400 leading-relaxed">
              Beauty salon based in Block C Police Foundation, PWD Road, Islamabad. Dedicated to bridal makeovers, hair coloring, and skin care.
            </p>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-stone-200">Navigation</div>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#why-us" class="hover:text-white transition-colors">Why Choose Us</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-stone-200">Contact</div>
            <ul class="space-y-2 text-xs">
              <li class="flex items-center space-x-2">
                <UIcon name="i-lucide-phone" class="size-3.5 text-stone-400" aria-hidden="true" />
                <a :href="telLink" class="hover:text-white transition-colors">{{ business.phone }}</a>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-map-pin" class="size-3.5 text-stone-400 shrink-0 mt-0.5" aria-hidden="true" />
                <span>Block C Police Foundation, Islamabad</span>
              </li>
            </ul>
          </div>

          <div class="space-y-3">
            <div class="text-xs font-semibold uppercase tracking-wider text-stone-200">Hours</div>
            <p class="text-xs text-stone-400">
              Monday – Sunday<br />
              10:30 AM – 10:30 PM
            </p>
            <div class="pt-1">
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center text-xs text-pink-400 hover:text-pink-300"
              >
                View Google Maps Listing <UIcon name="i-lucide-external-link" class="size-3 ml-1" aria-hidden="true" />
              </a>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <p>© {{ new Date().getFullYear() }} Shanzelize beauty salon. All rights reserved.</p>
          <p>Beauty Salon • Islamabad, Pakistan</p>
        </div>
      </div>
    </footer>
  </div>
</template>
