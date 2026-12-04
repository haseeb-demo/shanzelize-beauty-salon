<script setup lang="ts">
const business = {
  title: "Shanzelize beauty salon",
  category: "Beauty salon",
  address: "First floor shop 3&4, plaza 1155, main double road, PWD, Islamabad, Pakistan",
  phone: "+92 334 9061600",
  rating: 4.9,
  reviewCount: 76,
  hours: {
    "Mon-Sun": "10:30 AM – 10:30 PM"
  },
  description: "A professional and relaxing beauty salon in Islamabad offering expert makeup, bridal services, facials, hair styling, and skincare treatments.",
  reviews: [
    { name: "Nimra Hamid", text: "From the moment I walked in, the staff was exceptionally welcoming, friendly, and professional.", rating: 5 },
    { name: "Saira Khan", text: "Excellent service! I got a facial, waxing, skin polish, and hair dye, and everything was perfect & wonderful.", rating: 5 },
    { name: "Abeer Hamid", text: "The makeup artist did an excellent job she literally changed my whole look. Best experience ever.", rating: 5 }
  ]
}

useSeoMeta({
  title: `${business.title} | ${business.category}`,
  description: business.description,
  ogTitle: business.title,
  ogDescription: business.description,
})

defineOgImage('BusinessInfo.takumi', {}, {
  width: 1200,
  height: 630
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-6 py-4 flex items-center justify-between">
        <span class="text-xl font-bold tracking-tight">{{ business.title }}</span>
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-pink-600 transition-colors">{{ link.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="bg-pink-600 text-white px-5 py-2 rounded-full text-sm font-semibold hover:bg-pink-700 transition-colors">Call Now</a>
        </div>
      </nav>
    </header>

    <!-- Hero -->
    <section class="max-w-7xl mx-auto px-6 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
      <div>
        <div class="inline-flex items-center gap-2 bg-pink-50 text-pink-700 px-3 py-1 rounded-full text-xs font-semibold mb-6">
          <span>★ {{ business.rating }} Rating ({{ business.reviewCount }} reviews)</span>
        </div>
        <h1 class="text-5xl md:text-6xl font-extrabold mb-6 leading-tight">{{ business.title }}</h1>
        <p class="text-xl text-gray-600 mb-8 max-w-lg">{{ business.description }}</p>
        <div class="flex gap-4">
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="bg-gray-900 text-white px-8 py-3 rounded-full font-semibold hover:bg-gray-800 transition">Book Appointment</a>
        </div>
      </div>
      <div class="bg-gray-100 rounded-3xl aspect-square md:aspect-video flex items-center justify-center overflow-hidden">
        <img src="https://lh3.googleusercontent.com/grass-cs/AABkmLeCc5ZPsM_DctotGioEzuON_ebYVhlwdXlRwaeYAlwNVMjErkuc-tLqZ0JqLxs33xy7UrAJkEp_ar49OouuuCUFBcfhPdc2bynMFZrieBXTgs2HkbPXuryXjArBp2G712AKSNE6hfUs1aZF=w408-h272-k-no" alt="Salon Interior" class="w-full h-full object-cover">
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="max-w-7xl mx-auto px-6 py-20">
      <h2 class="text-3xl font-bold mb-12">Our Services</h2>
      <div class="grid md:grid-cols-3 gap-8">
        <div v-for="service in ['Bridal Makeup', 'Facials & Skincare', 'Hair Styling & Dye', 'Waxing & Polishing']" :key="service" class="p-8 border border-gray-100 rounded-3xl hover:shadow-lg transition">
          <h3 class="text-xl font-semibold mb-2">{{ service }}</h3>
          <p class="text-gray-600">Professional treatments tailored to enhance your natural beauty.</p>
        </div>
      </div>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="bg-gray-50 py-20">
      <div class="max-w-7xl mx-auto px-6">
        <h2 class="text-3xl font-bold mb-12 text-center">What Our Clients Say</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in business.reviews" :key="review.name" class="bg-white p-8 rounded-3xl shadow-sm">
            <div class="flex text-pink-500 mb-4">★★★★★</div>
            <p class="text-gray-700 italic mb-6">"{{ review.text }}"</p>
            <p class="font-semibold text-sm">— {{ review.name }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact & Location -->
    <section id="contact" class="max-w-7xl mx-auto px-6 py-20 grid md:grid-cols-2 gap-12">
      <div>
        <h2 class="text-3xl font-bold mb-8">Visit Us</h2>
        <div class="space-y-6 text-lg text-gray-700">
          <p><strong>Address:</strong><br>{{ business.address }}</p>
          <p><strong>Phone:</strong><br><a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="text-pink-600 underline">{{ business.phone }}</a></p>
          <p><strong>Hours:</strong><br>Mon-Sun: 10:30 AM – 10:30 PM</p>
        </div>
      </div>
      <div class="h-96 bg-gray-100 rounded-3xl flex items-center justify-center border border-gray-200">
        <a href="https://www.google.com/maps/place/Shanzelize+beauty+salon/" target="_blank" class="text-pink-600 font-semibold underline">View on Google Maps</a>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t border-gray-100 py-12 text-center text-gray-500 text-sm">
      <p class="mb-2">&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
      <p>Beautiful transformations in Islamabad.</p>
    </footer>
  </div>
</template>
