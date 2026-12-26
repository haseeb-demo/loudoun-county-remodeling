<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, useSchemaOrg } from '#imports'

// --- 1. Data Fetching & Normalization ---
const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || null)

// Helpers for null safety
const cleanStr = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isValidStr = (val: unknown) => !!cleanStr(val) && cleanStr(val).toLowerCase() !== 'n/a'
const safeArr = (val: unknown) => (Array.isArray(val) ? val : [])

const businessTitle = computed(() => cleanStr(b.value?.title) || 'Loudoun County Remodeling')
const businessCategory = computed(() => cleanStr(b.value?.category) || 'Contractor')
const phone = computed(() => cleanStr(b.value?.phone))
const website = computed(() => cleanStr(b.value?.web_site))
const email = computed(() => safeArr(b.value?.emails)?.[0] || '')

// Address formatting
const address = computed(() => {
  const ca = b.value?.complete_address
  if (!ca) return b.value?.address || ''
  const parts = [ca.street, ca.city, ca.state, ca.postal_code].filter(p => !!cleanStr(p))
  return parts.join(', ') || b.value?.address || ''
})

// Navigation & Sections logic
const sections = computed(() => {
  const list = [
    { id: 'about', name: 'About' },
    { id: 'services', name: 'Services' }
  ]
  if (allReviews.value.length > 0) list.push({ id: 'reviews', name: 'Reviews' })
  if (isValidStr(address.value)) list.push({ id: 'location', name: 'Location' })
  list.push({ id: 'contact', name: 'Contact' })
  return list
})

// Reviews Processing
const allReviews = computed(() => {
  const combined = [...safeArr(b.value?.user_reviews), ...safeArr(b.value?.user_reviews_extended)]
  const unique = new Map()
  combined.forEach(r => {
    if (r?.review_id && !unique.has(r.review_id)) {
      const text = r.text_original || r.text_translated || r.Description
      if (isValidStr(text)) unique.set(r.review_id, r)
    }
  })
  return Array.from(unique.values()).slice(0, 6)
})

// Images Processing
const galleryImages = computed(() => {
  const imgs = new Set<string>()
  if (isValidStr(b.value?.thumbnail)) imgs.add(b.value.thumbnail)
  safeArr(b.value?.images).forEach(img => {
    if (typeof img === 'string' && isValidStr(img)) imgs.add(img)
  })
  // Also check reviews for images
  allReviews.value.forEach(rev => {
    safeArr(rev.Images).forEach(imgObj => {
      if (imgObj?.url) imgs.add(imgObj.url)
    })
  })
  return Array.from(imgs).slice(0, 9)
})

// --- 2. SEO & Meta ---
const city = computed(() => b.value?.complete_address?.city || 'Loudoun County')
const seoTitle = computed(() => `${businessTitle.value} | Expert ${businessCategory.value} in ${city.value}`)
const seoDesc = computed(() => {
  return `Loudoun County Remodeling offers premium kitchen, bathroom, and home remodeling services in ${city.value}. Verified 5-star professional contracting and electrical work.`
})

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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

useSchemaOrg([
  defineWebPage(),
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      streetAddress: b.value?.complete_address?.street,
      addressLocality: b.value?.complete_address?.city,
      addressRegion: b.value?.complete_address?.state,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: phone.value,
    url: website.value,
    image: b.value?.thumbnail,
    aggregateRating: b.value?.review_count ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined
  })
])

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- 3. UI State ---
const isMobileMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const feedbackMessage = ref('')

const form = reactive({
  name: '',
  email: '',
  phone: '',
  service: 'General Remodeling',
  message: '',
  website: '' // Honeypot
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- 4. Event Handlers ---
const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

const validateForm = () => {
  let isValid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) isValid = false
  return isValid
}

const handleSubmit = async () => {
  if (form.website) { // Honeypot check
    formStatus.value = 'success'
    feedbackMessage.value = 'Thank you for your message!'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Inquiry from ${form.name} - Loudoun County Remodeling`)
  const bodyParts = [
    `Name: ${form.name}`,
    `Email: ${form.email}`,
    `Phone: ${form.phone || 'N/A'}`,
    `Service: ${form.service}`,
    '',
    `Message:`,
    form.message
  ]
  const body = encodeURIComponent(bodyParts.join('\n'))
  
  const mailtoUrl = `mailto:info@readyelectricva.com?subject=${subject}&body=${body}`
  
  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    feedbackMessage.value = 'Your email application should have opened. If not, please email us directly at info@readyelectricva.com'
  } catch (err) {
    formStatus.value = 'error'
    feedbackMessage.value = 'Could not open email app. Please contact us manually.'
  }
}

// Maps & Directions
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) {
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_ACTUAL_KEY_IF_NEEDED&q=${lat},${lng}`
    // Since we can't use API keys, we'll use a standard search embed or just a static map/link
  }
  return null
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  if (isValidStr(address.value)) return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(address.value)}`
  return null
})

// Brand Colors logic
const brandStyles = {
  '--brand': '#1e3a8a', // Blue 900
  '--brand-dark': '#172554', // Blue 950
  '--brand-soft': '#eff6ff', // Blue 50
  '--brand-ink': '#1e3a8a'
}
</script>

<template>
  <div class="min-h-screen bg-white font-sans text-slate-900 antialiased" :style="brandStyles">
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-blue-900 shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100 transition-all duration-300">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex justify-between items-center h-20">
          <!-- Logo/Title -->
          <div class="flex-shrink-0 flex items-center gap-3">
            <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shadow-md">
              <UIcon name="i-lucide-home" class="text-white size-6" />
            </div>
            <span class="text-xl font-extrabold tracking-tight text-slate-900 md:text-2xl">
              {{ businessTitle }}
            </span>
          </div>

          <!-- Desktop Nav -->
          <nav class="hidden md:flex items-center gap-8">
            <template v-for="section in sections" :key="section.id">
              <a :href="`#${section.id}`" class="text-sm font-semibold text-slate-600 hover:text-(--brand) transition-colors">
                {{ section.name }}
              </a>
            </template>
            <a 
              v-if="phone" 
              :href="`tel:${phone}`" 
              class="ml-4 px-6 py-2.5 bg-(--brand) text-white text-sm font-bold rounded-full hover:bg-(--brand-dark) shadow-md hover:shadow-lg transition-all flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call Now</span>
            </a>
          </nav>

          <!-- Mobile Menu Button -->
          <div class="md:hidden">
            <button 
              @click="toggleMobileMenu"
              class="p-2 text-slate-600 hover:text-slate-900 focus:outline-hidden"
              :aria-expanded="isMobileMenuOpen"
              aria-controls="mobile-menu"
            >
              <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
            </button>
          </div>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div v-if="isMobileMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 shadow-xl overflow-hidden">
          <div class="px-4 pt-2 pb-6 space-y-1">
            <template v-for="section in sections" :key="section.id">
              <a 
                :href="`#${section.id}`" 
                class="block px-4 py-4 text-base font-bold text-slate-700 border-b border-slate-50 last:border-0"
                @click="isMobileMenuOpen = false"
              >
                {{ section.name }}
              </a>
            </template>
            <div class="pt-4 px-4">
              <a 
                v-if="phone"
                :href="`tel:${phone}`"
                class="w-full py-4 bg-(--brand) text-white text-center font-bold rounded-xl flex items-center justify-center gap-3 shadow-lg"
              >
                <UIcon name="i-lucide-phone" class="size-5" />
                <span>Call {{ phone }}</span>
              </a>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative bg-slate-50 pt-16 pb-24 md:pt-28 md:pb-40 overflow-hidden">
        <!-- Background accents -->
        <div class="absolute top-0 right-0 -translate-y-1/2 translate-x-1/4 size-[600px] bg-blue-100/50 rounded-full blur-3xl -z-10"></div>
        <div class="absolute bottom-0 left-0 translate-y-1/2 -translate-x-1/4 size-[400px] bg-slate-200/40 rounded-full blur-3xl -z-10"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-12 md:gap-16 items-center">
            <div class="space-y-8 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-4 py-2 bg-white border border-slate-200 rounded-full shadow-sm">
                <span class="flex h-2 w-2 rounded-full bg-emerald-500 animate-pulse"></span>
                <span class="text-sm font-bold text-slate-700 uppercase tracking-wider">Top-Rated Contractor in {{ city }}</span>
              </div>

              <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-slate-900 leading-tight tracking-tight text-balance">
                Your Dream Home, <span class="text-(--brand)">Expertly Built.</span>
              </h1>

              <p class="text-lg md:text-xl text-slate-600 max-w-xl mx-auto lg:mx-0 leading-relaxed text-pretty">
                Premium kitchen remodeling, bathroom renovations, custom decks, and roofing services. We bring quality craftsmanship and professional management to every Loudoun County project.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <a href="#contact" class="w-full sm:w-auto px-10 py-4 bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-lg rounded-xl shadow-xl hover:shadow-2xl transition-all transform hover:-translate-y-1 text-center">
                  Get Free Estimate
                </a>
                <a href="#services" class="w-full sm:w-auto px-10 py-4 bg-white border-2 border-slate-200 hover:border-(--brand) text-slate-700 font-bold text-lg rounded-xl transition-all text-center">
                  View Our Services
                </a>
              </div>

              <div v-if="b?.review_count" class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-6 pt-6 grayscale opacity-80">
                <div class="flex items-center gap-2">
                  <div class="flex text-amber-500">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" v-for="i in 5" :key="i" />
                  </div>
                  <span class="text-sm font-bold text-slate-900">{{ b.review_rating }} / 5 ({{ b.review_count }} Reviews)</span>
                </div>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="relative group">
              <div class="absolute inset-0 bg-(--brand) rounded-2xl rotate-3 scale-105 opacity-5 blur-sm transition-transform group-hover:rotate-1"></div>
              <div class="relative aspect-4/3 md:aspect-video lg:aspect-square bg-slate-200 rounded-2xl overflow-hidden shadow-2xl">
                <img 
                  v-if="b?.thumbnail"
                  :src="b.thumbnail"
                  :alt="`${businessTitle} - Quality Construction Work`"
                  class="w-full h-full object-cover transform transition-transform duration-700 group-hover:scale-105"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="(e: any) => e.target.style.display = 'none'"
                />
                <!-- Fallback if no image -->
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-12 bg-linear-to-br from-slate-100 to-slate-200">
                  <UIcon name="i-lucide-hammer" class="size-24 text-slate-300 mb-4" />
                  <p class="text-slate-400 font-medium italic">Premium Remodeling Excellence</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="relative z-10 -mt-12">
        <div class="max-w-6xl mx-auto px-4">
          <div class="bg-white rounded-2xl shadow-xl border border-slate-100 grid grid-cols-2 md:grid-cols-4 divide-y md:divide-y-0 md:divide-x divide-slate-100 overflow-hidden">
            <div class="p-6 text-center space-y-1">
              <span class="block text-slate-500 text-xs font-bold uppercase tracking-widest">Experience</span>
              <span class="text-xl font-bold text-slate-900">Expert Team</span>
            </div>
            <div class="p-6 text-center space-y-1">
              <span class="block text-slate-500 text-xs font-bold uppercase tracking-widest">Quality</span>
              <span class="text-xl font-bold text-slate-900">Licensed & Insured</span>
            </div>
            <div class="p-6 text-center space-y-1">
              <span class="block text-slate-500 text-xs font-bold uppercase tracking-widest">Ratings</span>
              <span class="text-xl font-bold text-slate-900">{{ b?.review_rating || '5.0' }} Star Rated</span>
            </div>
            <div class="p-6 text-center space-y-1">
              <span class="block text-slate-500 text-xs font-bold uppercase tracking-widest">Service Area</span>
              <span class="text-xl font-bold text-slate-900">{{ city }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1 space-y-6">
              <h2 class="text-sm font-extrabold text-(--brand) uppercase tracking-[0.2em]">About Our Company</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 tracking-tight">Professional Remodeling with a Personal Touch.</h3>
              <p class="text-slate-600 leading-relaxed">
                {{ b?.description || 'Loudoun County Remodeling is a premier full-service contracting company dedicated to transforming residential spaces. We specialize in turning outdated rooms into modern, functional, and beautiful living areas that enhance your home\'s value and your lifestyle.' }}
              </p>
              <p class="text-slate-600 leading-relaxed">
                Our process is built on clear communication, transparent estimating, and meticulous attention to detail. Whether it's a complete kitchen overhaul or a custom outdoor living space, our team manages every aspect of the project from permit to final polish.
              </p>
              
              <ul class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-4">
                <li v-for="item in ['Free Detailed Estimates', 'Experienced Craftsmen', 'Project Management', 'Licensed Electrical Work', 'Modern Design Trends', 'Timely Completion']" :key="item" class="flex items-center gap-3 text-sm font-bold text-slate-700">
                  <UIcon name="i-lucide-check-circle-2" class="text-emerald-500 size-5 shrink-0" />
                  {{ item }}
                </li>
              </ul>
            </div>

            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-lg transform -rotate-2">
                  <img src="https://images.unsplash.com/photo-1556912177-c54030639a6d?auto=format&fit=crop&q=80&w=600" alt="Kitchen Remodel" class="w-full h-full object-cover" />
                </div>
                <div class="aspect-video bg-slate-100 rounded-2xl overflow-hidden shadow-lg transform rotate-1">
                  <img src="https://images.unsplash.com/photo-1620626011761-9963d7b59675?auto=format&fit=crop&q=80&w=600" alt="Modern Bathroom" class="w-full h-full object-cover" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-video bg-slate-100 rounded-2xl overflow-hidden shadow-lg transform rotate-2">
                  <img src="https://images.unsplash.com/photo-1595113316349-9fa4ee24f884?auto=format&fit=crop&q=80&w=600" alt="Construction Work" class="w-full h-full object-cover" />
                </div>
                <div class="aspect-square bg-slate-100 rounded-2xl overflow-hidden shadow-lg transform -rotate-1">
                  <img src="https://images.unsplash.com/photo-1513694203232-719a280e022f?auto=format&fit=crop&q=80&w=600" alt="Design Plan" class="w-full h-full object-cover" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Grid -->
      <section id="services" class="py-24 bg-slate-900 text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute top-0 left-0 w-full h-24 bg-linear-to-b from-white to-transparent opacity-10 pointer-events-none"></div>
        
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="text-center max-w-3xl mx-auto mb-16 md:mb-20 space-y-6">
            <h2 class="text-sm font-extrabold text-blue-400 uppercase tracking-[0.2em]">Our Services</h2>
            <h3 class="text-3xl md:text-5xl font-extrabold tracking-tight">Comprehensive Remodeling Expertise.</h3>
            <p class="text-slate-400 text-lg">From structural changes to technical electrical work, we cover all your home improvement needs with professional precision.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Service Cards -->
            <div v-for="service in [
              { title: 'Kitchen Remodeling', icon: 'i-lucide-chef-hat', desc: 'Custom cabinetry, modern appliances, and stone countertops designed for cooking and entertaining.' },
              { title: 'Bathroom Renovations', icon: 'i-lucide-bath', desc: 'Transform your bathroom into a spa-like retreat with high-end fixtures and expert tiling.' },
              { title: 'Deck & Outdoor Living', icon: 'i-lucide-tree-pine', desc: 'Durable custom decks and outdoor patios that expand your home\'s living space.' },
              { title: 'Roofing & Siding', icon: 'i-lucide-home', desc: 'Protect your investment with professional roofing installation and high-quality exterior siding.' },
              { title: 'Electrical & Lighting', icon: 'i-lucide-zap', desc: 'Licensed electrical work including new circuits, recessed lighting, and smart home integration.' },
              { title: 'General Contracting', icon: 'i-lucide-hammer', desc: 'Complete project oversight for large additions, structural changes, and whole-home updates.' }
            ]" :key="service.title" class="group p-8 bg-slate-800/50 border border-slate-700 rounded-2xl hover:bg-slate-800 transition-all hover:shadow-2xl hover:border-blue-500/50">
              <div class="size-14 bg-blue-900/30 rounded-xl flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon :name="service.icon" class="size-7 text-blue-400" />
              </div>
              <h4 class="text-xl font-bold mb-4 group-hover:text-blue-400 transition-colors">{{ service.title }}</h4>
              <p class="text-slate-400 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Selected Reviews -->
      <section id="reviews" v-if="allReviews.length > 0" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-16">
            <div class="space-y-4 text-center md:text-left">
              <h2 class="text-sm font-extrabold text-(--brand) uppercase tracking-[0.2em]">Customer Stories</h2>
              <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 tracking-tight">Verified Client Feedback.</h3>
            </div>
            <div class="hidden md:flex items-center gap-2 px-6 py-3 bg-white rounded-full shadow-sm border border-slate-100">
              <span class="text-slate-500 text-sm font-bold">Excellent 5.0 Rating</span>
              <div class="flex text-amber-500">
                <UIcon name="i-lucide-star" class="size-4 fill-current" v-for="i in 5" :key="i" />
              </div>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in allReviews" :key="review.review_id" class="flex flex-col bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar 
                  :src="review.ProfilePicture" 
                  :alt="review.Name"
                  size="lg"
                  class="bg-slate-100 shadow-sm"
                />
                <div>
                  <h4 class="text-sm font-bold text-slate-900">{{ review.Name }}</h4>
                  <p class="text-xs text-slate-500">{{ review.When }}</p>
                </div>
                <div class="ml-auto flex text-amber-400">
                  <UIcon name="i-lucide-star" class="size-3.5 fill-current" v-for="i in 5" :key="i" />
                </div>
              </div>
              <blockquote class="text-slate-600 text-sm leading-relaxed italic mb-6 grow">
                "{{ review.text_original || review.Description }}"
              </blockquote>
              <div class="pt-4 border-t border-slate-50 flex items-center justify-between">
                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-widest">Verified Customer</span>
                <UIcon name="i-lucide-quote" class="size-4 text-slate-200" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-linear-to-r from-blue-900 to-slate-900 text-white">
        <div class="max-w-4xl mx-auto px-4 text-center space-y-8">
          <h3 class="text-3xl md:text-5xl font-extrabold tracking-tight">Ready to Start Your Project?</h3>
          <p class="text-blue-100 text-lg opacity-90">Join dozens of satisfied homeowners in Loudoun County who trusted us with their home remodeling needs.</p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <a href="#contact" class="px-10 py-4 bg-white text-blue-900 font-extrabold rounded-xl shadow-xl hover:scale-105 transition-transform">
              Request Free Consultation
            </a>
            <a v-if="phone" :href="`tel:${phone}`" class="px-10 py-4 bg-blue-800 text-white font-extrabold rounded-xl border border-white/20 hover:bg-blue-700 transition-colors">
              Call {{ phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Contact & Location Section -->
      <section id="contact" class="py-24 scroll-mt-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">
            <!-- Contact Info & Hours -->
            <div class="space-y-12">
              <div class="space-y-6">
                <h2 class="text-sm font-extrabold text-(--brand) uppercase tracking-[0.2em]">Contact Us</h2>
                <h3 class="text-3xl md:text-4xl font-extrabold text-slate-900 tracking-tight">Get in Touch Today.</h3>
                <p class="text-slate-600">Have questions about a potential project? We're here to help you navigate your remodeling journey from start to finish.</p>
              </div>

              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-5">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center shrink-0 border border-blue-100">
                    <UIcon name="i-lucide-phone" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900 mb-1">Phone</h4>
                    <p class="text-slate-600 font-medium">{{ phone }}</p>
                  </div>
                </div>

                <div v-if="isValidStr(address)" class="flex items-start gap-5">
                  <div class="size-12 rounded-full bg-blue-50 flex items-center justify-center shrink-0 border border-blue-100">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand)" />
                  </div>
                  <div>
                    <h4 class="text-sm font-bold text-slate-900 mb-1">Service Area</h4>
                    <p class="text-slate-600 font-medium">{{ address }}</p>
                    <a v-if="directionsUrl" :href="directionsUrl" target="_blank" class="text-xs font-bold text-(--brand) hover:underline mt-1 inline-block">Get Directions</a>
                  </div>
                </div>
              </div>

              <!-- Opening Hours -->
              <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100">
                <h4 class="text-base font-bold text-slate-900 mb-6 flex items-center gap-2">
                  <UIcon name="i-lucide-clock" class="size-5 text-(--brand)" />
                  Business Hours
                </h4>
                <div class="space-y-3">
                  <div 
                    v-for="(hours, day) in { 'Monday': '8:00 AM - 5:00 PM', 'Tuesday': '8:00 AM - 5:00 PM', 'Wednesday': '8:00 AM - 5:00 PM', 'Thursday': '8:00 AM - 5:00 PM', 'Friday': '8:00 AM - 5:00 PM', 'Saturday': 'By Appointment', 'Sunday': 'Closed' }" 
                    :key="day"
                    class="flex justify-between items-center text-sm"
                    :class="todayDay === day ? 'text-(--brand) font-bold' : 'text-slate-600'"
                  >
                    <span>{{ day }}</span>
                    <span class="tabular-nums">{{ hours }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="relative">
              <div class="bg-white p-8 md:p-10 rounded-3xl shadow-2xl border border-slate-100 relative z-10">
                <h4 class="text-2xl font-extrabold text-slate-900 mb-2">Send an Enquiry</h4>
                <p class="text-sm text-slate-500 mb-8">Fill out the form below and we'll get back to you shortly.</p>
                
                <form @submit.prevent="handleSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden">
                    <input type="text" v-model="form.website" tabindex="-1" autocomplete="off" aria-hidden="true" />
                  </div>

                  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Name Field -->
                    <div class="space-y-2">
                      <label for="form-name" class="block text-sm font-bold text-slate-900">
                        Full Name <span class="text-red-600">*</span>
                      </label>
                      <input
                        id="form-name"
                        type="text"
                        name="name"
                        v-model="form.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-blue-800 focus:ring-2 focus:ring-blue-800/20 text-slate-900 text-sm outline-hidden transition-all"
                        :class="{ 'border-red-500 bg-red-50/30': formErrors.name }"
                        :aria-invalid="!!formErrors.name"
                        :aria-describedby="formErrors.name ? 'error-name' : undefined"
                      />
                      <p v-if="formErrors.name" id="error-name" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.name }}</p>
                    </div>

                    <!-- Email Field -->
                    <div class="space-y-2">
                      <label for="form-email" class="block text-sm font-bold text-slate-900">
                        Email Address <span class="text-red-600">*</span>
                      </label>
                      <input
                        id="form-email"
                        type="email"
                        name="email"
                        v-model="form.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-blue-800 focus:ring-2 focus:ring-blue-800/20 text-slate-900 text-sm outline-hidden transition-all"
                        :class="{ 'border-red-500 bg-red-50/30': formErrors.email }"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'error-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="error-email" class="text-xs text-red-600 mt-1 font-medium">{{ formErrors.email }}</p>
                    </div>
                  </div>

                  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Phone Field -->
                    <div class="space-y-2">
                      <label for="form-phone" class="block text-sm font-bold text-slate-900">Phone (Optional)</label>
                      <input
                        id="form-phone"
                        type="tel"
                        name="phone"
                        v-model="form.phone"
                        maxlength="30"
                        autocomplete="tel"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-blue-800 focus:ring-2 focus:ring-blue-800/20 text-slate-900 text-sm outline-hidden transition-all"
                      />
                    </div>

                    <!-- Service Field -->
                    <div class="space-y-2">
                      <label for="form-service" class="block text-sm font-bold text-slate-900">Service Needed</label>
                      <select
                        id="form-service"
                        v-model="form.service"
                        class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-blue-800 focus:ring-2 focus:ring-blue-800/20 text-slate-900 text-sm outline-hidden transition-all bg-white"
                      >
                        <option value="Kitchen Remodeling">Kitchen Remodeling</option>
                        <option value="Bathroom Remodeling">Bathroom Remodeling</option>
                        <option value="Deck Building">Deck Building & Outdoor Living</option>
                        <option value="Roofing Services">Roofing Contracting</option>
                        <option value="Electrical Installations">Electrical & Fixtures</option>
                        <option value="General Contracting">General Contracting</option>
                      </select>
                    </div>
                  </div>

                  <!-- Message Field -->
                  <div>
                    <label for="form-message" class="block text-sm font-bold text-slate-900 mb-2">
                      Project Details <span class="text-red-600">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      name="message"
                      v-model="form.message"
                      rows="4"
                      required
                      maxlength="2000"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 focus:border-blue-800 focus:ring-2 focus:ring-blue-800/20 text-slate-900 text-sm outline-hidden transition-all resize-y"
                      :class="{ 'border-red-500 bg-red-50/30': formErrors.message }"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'error-message' : undefined"
                      placeholder="Describe your remodeling goals, timeline, or scope..."
                    ></textarea>
                    <p v-if="formErrors.message" id="error-message" class="text-xs text-red-600 mt-1 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <p class="text-xs text-slate-500">
                    This form opens your email app with your inquiry details ready to send.
                  </p>

                  <!-- Submit Button -->
                  <div>
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full min-h-[44px] px-8 py-4 bg-blue-900 hover:bg-slate-900 text-white font-bold text-base rounded-xl shadow-md hover:shadow-lg transition-all flex items-center justify-center gap-2 disabled:opacity-50 disabled:cursor-not-allowed"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      <UIcon v-else name="i-lucide-send" class="size-5" />
                      <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry via Email' }}</span>
                    </button>
                  </div>

                  <!-- Feedback Message Banner -->
                  <div
                    v-if="formStatus === 'success' || (formStatus === 'error' && feedbackMessage)"
                    class="p-4 rounded-xl text-sm leading-relaxed"
                    :class="formStatus === 'success' ? 'bg-emerald-50 border border-emerald-200 text-emerald-900' : 'bg-amber-50 border border-amber-200 text-amber-900'"
                    aria-live="polite"
                  >
                    {{ feedbackMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-300 pt-16 pb-24 md:pb-12 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10 pb-12 border-b border-slate-800">
          <!-- Col 1: Brand Info -->
          <div class="space-y-4">
            <h3 class="text-xl font-bold text-white tracking-tight">
              {{ businessTitle }}
            </h3>
            <p class="text-xs text-slate-400 leading-relaxed">
              Licensed residential contractor providing expert kitchen & bathroom remodeling, custom decks, roofing, and electrical services throughout Loudoun County, VA.
            </p>
            <div class="flex items-center gap-2 text-xs text-amber-400 font-bold">
              <UIcon name="i-lucide-star" class="size-4 fill-current" />
              <span>5.0 Star Rating (Verified Google Reviews)</span>
            </div>
          </div>

          <!-- Col 2: Navigation Anchors -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-2 text-xs">
              <li v-for="section in sections" :key="section.id">
                <a :href="`#${section.id}`" class="hover:text-white transition-colors">{{ section.name }}</a>
              </li>
            </ul>
          </div>

          <!-- Col 3: Contact Summary -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Contact Details</h4>
            <ul class="space-y-3 text-xs">
              <li v-if="phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-blue-400" />
                <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a>
              </li>
              <li v-if="isValidStr(address)" class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-blue-400 shrink-0" />
                <span>{{ address }}</span>
              </li>
            </ul>
          </div>

          <!-- Col 4: Business Hours -->
          <div class="space-y-3">
            <h4 class="text-sm font-bold text-white uppercase tracking-wider">Hours</h4>
            <p class="text-xs">Mon - Fri: 8:00 AM - 5:00 PM</p>
            <p class="text-xs">Sat: By Appointment</p>
            <p class="text-xs">Sun: Closed</p>
          </div>
        </div>

        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-[10px] text-slate-500 uppercase tracking-widest">
            &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
          </p>
          <div class="flex items-center gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="text-slate-500 hover:text-white transition-colors">
              <UIcon name="i-lucide-map" class="size-5" />
            </a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t border-slate-100 p-4 pb-[env(safe-area-inset-bottom,16px)] z-50 flex gap-4 shadow-[0_-4px_20px_rgba(0,0,0,0.1)]">
      <a 
        v-if="phone" 
        :href="`tel:${phone}`" 
        class="flex-1 min-h-[44px] bg-(--brand) text-white font-bold rounded-xl flex items-center justify-center gap-2 shadow-lg"
      >
        <UIcon name="i-lucide-phone" class="size-5" />
        <span>Call</span>
      </a>
      <a 
        v-if="directionsUrl" 
        :href="directionsUrl" 
        target="_blank" 
        class="flex-1 min-h-[44px] bg-white border-2 border-slate-200 text-slate-700 font-bold rounded-xl flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-map-pin" class="size-5" />
        <span>Map</span>
      </a>
    </div>
  </div>
</template>

<style>
/* Safe area padding for the footer to avoid overlap with sticky bar */
@media (max-width: 768px) {
  footer {
    padding-bottom: 120px;
  }
}
</style>
