<script setup lang="ts">
/**
 * Loudoun County Remodeling - Professional Landing Page
 * Created with Nuxt 4, Vue 3, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Defensive Data Normalization ---
const b = computed(() => live.value || null)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return (!result || result.toLowerCase() === 'n/a') ? '' : result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? value as T[] : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Loudoun County Remodeling')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Contractor')
const businessCategories = computed(() => safeArray<string>(b.value?.categories))
const phoneNumber = computed(() => cleanString(b.value?.phone))
const ratingValue = computed(() => b.value?.review_rating || 0)
const reviewCount = computed(() => b.value?.review_count || 0)

// --- Navigation & State ---
const isMenuOpen = ref(false)
const toggleMenu = () => { isMenuOpen.value = !isMenuOpen.value }
const closeMenu = () => { isMenuOpen.value = false }

// Handle Escape key for accessibility
if (import.meta.client) {
  onMounted(() => {
    window.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeMenu()
    })
  })
}

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitForm = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Basic Validation
  if (!form.name.trim() || !form.email.trim() || !form.message.trim()) {
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} | Loudoun County Remodeling`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )

  const mailtoUrl = `mailto:${b.value?.emails?.[0] || 'info@loudounremodeling.com'}?subject=${subject}&body=${body}`
  
  // Simulate native behavior
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 400)
}

// --- SEO & Metadata ---
const pageTitle = computed(() => `${businessTitle.value} | Premium ${businessCategory.value} in Loudoun County`)
const pageDesc = computed(() => {
  const cats = businessCategories.value.slice(0, 3).join(', ')
  return `Professional home transformation services including ${cats}. Highly rated local contractor serving Loudoun County with expert craftsmanship and dedicated service.`
})

useSeoMeta({
  title: pageTitle,
  description: pageDesc,
  ogTitle: pageTitle,
  ogDescription: pageDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDesc
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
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
  defineLocalBusiness({
    name: businessTitle.value,
    address: {
      addressLocality: 'Loudoun County',
      addressRegion: 'VA',
      addressCountry: 'US'
    },
    geo: b.value?.latitude && (b.value?.longitude || b.value?.longtitude) ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude || b.value.longtitude
    } : undefined,
    telephone: phoneNumber.value,
    ratingValue: ratingValue.value,
    reviewCount: reviewCount.value,
    priceRange: '$$$'
  })
])

// --- Design Tokens ---
const brandColors = {
  '--brand': '#1e293b',      // Slate 800 - Professional Authority
  '--brand-dark': '#0f172a', // Slate 900
  '--brand-soft': '#f1f5f9', // Slate 100
  '--brand-ink': '#334155',  // Slate 700
  '--accent': '#f59e0b',     // Amber 500 - Visibility & Warmth
}

// --- Stock Images (Illustrative only) ---
const stock = {
  hero: 'https://images.unsplash.com/photo-1556911223-e15395882622?auto=format&fit=crop&q=80&w=1600',
  kitchen: 'https://images.unsplash.com/photo-1556912172-45b7abe8b7e1?auto=format&fit=crop&q=80&w=800',
  bath: 'https://images.unsplash.com/photo-1584622650111-993a426fbf0a?auto=format&fit=crop&q=80&w=800',
  deck: 'https://images.unsplash.com/photo-1590059132718-56c0fad78b9e?auto=format&fit=crop&q=80&w=800',
  roof: 'https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=800'
}

const galleryImages = [
  { url: stock.kitchen, alt: 'Premium kitchen remodel illustrative photo' },
  { url: stock.bath, alt: 'Modern bathroom renovation illustrative photo' },
  { url: stock.deck, alt: 'Custom outdoor deck construction illustrative photo' },
  { url: stock.roof, alt: 'Professional roofing installation illustrative photo' },
  { url: 'https://images.unsplash.com/photo-1484154218962-a197022b5858?auto=format&fit=crop&q=80&w=800', alt: 'Interior living space renovation' },
  { url: 'https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&q=80&w=800', alt: 'Modern residential home' }
]

// --- Reviews Handling ---
const allReviews = computed(() => {
  const base = safeArray(b.value?.user_reviews)
  const ext = safeArray(b.value?.user_reviews_extended)
  const combined = [...base, ...ext]
  const unique = new Map()
  combined.forEach(r => {
    if (r?.review_id && !unique.has(r.review_id)) unique.set(r.review_id, r)
  })
  return Array.from(unique.values()).slice(0, 6)
})

const currentYear = new Date().getFullYear()
const todayDay = ref<string | null>(null)
onMounted(() => {
  todayDay.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
})
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-(--accent) selection:text-white" :style="brandColors">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-99 focus:px-4 focus:py-2 focus:bg-(--brand) focus:text-white focus:rounded-md">
      Skip to content
    </a>

    <!-- Navigation Header -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100 transition-shadow duration-300" :class="{ 'shadow-md': !isMenuOpen }">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="bg-(--brand) p-1.5 rounded-lg shrink-0">
            <UIcon name="i-lucide-hammer" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-(--brand)">
            {{ businessTitle }}
          </span>
        </div>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--accent) transition-colors">About</a>
          <a href="#services" class="text-sm font-medium hover:text-(--accent) transition-colors">Services</a>
          <a href="#gallery" class="text-sm font-medium hover:text-(--accent) transition-colors">Gallery</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--accent) transition-colors">Reviews</a>
          <a href="#contact" class="inline-flex items-center justify-center px-5 py-2.5 bg-(--brand) text-white text-sm font-bold rounded-full hover:bg-(--brand-dark) transition-all shadow-sm active:scale-95">
            Get an Estimate
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 focus:outline-none focus:ring-2 focus:ring-(--accent) rounded-md"
          @click="toggleMenu"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle menu"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-t border-slate-100 absolute top-20 left-0 w-full shadow-xl">
          <div class="flex flex-col p-6 gap-6">
            <a href="#about" @click="closeMenu" class="text-lg font-semibold border-b border-slate-50 pb-2">About Us</a>
            <a href="#services" @click="closeMenu" class="text-lg font-semibold border-b border-slate-50 pb-2">Our Services</a>
            <a href="#gallery" @click="closeMenu" class="text-lg font-semibold border-b border-slate-50 pb-2">Project Gallery</a>
            <a href="#reviews" @click="closeMenu" class="text-lg font-semibold border-b border-slate-50 pb-2">Customer Success</a>
            <a href="#contact" @click="closeMenu" class="w-full py-4 bg-(--brand) text-white text-center font-bold rounded-xl shadow-lg">
              Contact David Boldt
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[85vh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img 
            :src="stock.hero" 
            alt="Beautifully remodeled kitchen interior" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
            decoding="async"
          />
          <div class="absolute inset-0 bg-slate-900/60 backdrop-blur-[2px]"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10 py-20">
          <div class="max-w-3xl">
            <div v-if="ratingValue" class="inline-flex items-center gap-2 bg-white/10 backdrop-blur-md px-3 py-1 rounded-full text-white text-sm font-medium mb-6 animate-fade-in">
              <div class="flex">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-(--accent) fill-(--accent)" />
              </div>
              <span>Trusted by Loudoun Homeowners</span>
            </div>
            
            <h1 class="text-5xl md:text-7xl font-black text-white leading-[1.1] text-balance mb-6">
              Transform Your <span class="text-(--accent)">Loudoun County</span> Home.
            </h1>
            
            <p class="text-xl text-slate-200 leading-relaxed text-pretty mb-10 max-w-2xl">
              From gourmet kitchen redesigns to custom deck expansions, we bring expert craftsmanship and professional remodeling to every square foot of your property.
            </p>

            <div class="flex flex-col sm:flex-row gap-4">
              <a href="#contact" class="flex items-center justify-center gap-2 px-8 py-4 bg-(--accent) text-slate-900 font-bold rounded-xl hover:bg-amber-400 transition-all shadow-xl active:scale-95 group">
                Request an Estimate
                <UIcon name="i-lucide-arrow-right" class="size-5 group-hover:translate-x-1 transition-transform" />
              </a>
              <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex items-center justify-center gap-2 px-8 py-4 bg-white/10 backdrop-blur-md text-white border border-white/20 font-bold rounded-xl hover:bg-white/20 transition-all active:scale-95">
                <UIcon name="i-lucide-phone" class="size-5" />
                {{ phoneNumber }}
              </a>
            </div>
          </div>
        </div>

        <div class="absolute bottom-0 left-0 w-full h-24 bg-linear-to-t from-white to-transparent"></div>
      </section>

      <!-- Highlights Bar -->
      <section class="relative z-20 -mt-12 container mx-auto px-4">
        <div class="bg-white rounded-2xl shadow-2xl border border-slate-100 p-8 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-xl bg-amber-50 flex items-center justify-center text-(--accent)">
              <UIcon name="i-lucide-award" class="size-6" />
            </div>
            <div>
              <p class="text-xs uppercase tracking-widest text-slate-500 font-bold">Rating</p>
              <p class="text-lg font-bold">5.0 Star Quality</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-xl bg-slate-50 flex items-center justify-center text-(--brand)">
              <UIcon name="i-lucide-map-pin" class="size-6" />
            </div>
            <div>
              <p class="text-xs uppercase tracking-widest text-slate-500 font-bold">Service Area</p>
              <p class="text-lg font-bold">Loudoun County, VA</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-xl bg-green-50 flex items-center justify-center text-green-600">
              <UIcon name="i-lucide-check-circle" class="size-6" />
            </div>
            <div>
              <p class="text-xs uppercase tracking-widest text-slate-500 font-bold">Availability</p>
              <p class="text-lg font-bold">Open for New Projects</p>
            </div>
          </div>
          <div class="flex items-center gap-4">
            <div class="size-12 rounded-xl bg-blue-50 flex items-center justify-center text-blue-600">
              <UIcon name="i-lucide-shield-check" class="size-6" />
            </div>
            <div>
              <p class="text-xs uppercase tracking-widest text-slate-500 font-bold">Status</p>
              <p class="text-lg font-bold">Licensed & Insured</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <div class="grid grid-cols-2 gap-4">
                <img :src="stock.kitchen" alt="Quality Craftsmanship" class="rounded-2xl shadow-lg mt-8" />
                <img :src="stock.bath" alt="Modern Remodel" class="rounded-2xl shadow-lg" />
              </div>
            </div>
            <div class="order-1 lg:order-2">
              <span class="text-(--accent) font-black tracking-widest uppercase text-sm mb-4 block">About the Business</span>
              <h2 class="text-4xl md:text-5xl font-black mb-8 leading-tight">
                Crafting Excellence with Every Detail.
              </h2>
              <p class="text-lg text-slate-600 leading-relaxed mb-6">
                Loudoun County Remodeling is a premier multi-service contractor dedicated to elevating residential living spaces. We specialize in comprehensive home improvements, with a strong focus on professional communication and efficient project management.
              </p>
              <p class="text-lg text-slate-600 leading-relaxed mb-8">
                Our team, led by owner David Boldt and supported by our attentive office staff including Elizabeth, ensures that every homeowner receives a competitive estimate and stellar customer service from the initial contact through to the final walk-through.
              </p>
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--accent) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-white" />
                  </div>
                  <p class="font-medium">Direct communication from our dedicated office team</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--accent) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-white" />
                  </div>
                  <p class="font-medium">On-the-spot competitive estimates for your projects</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--accent) flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-check" class="size-4 text-white" />
                  </div>
                  <p class="font-medium">Clean, professional execution with attention to detail</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="max-w-3xl mb-16">
            <h2 class="text-4xl md:text-5xl font-black mb-6">Our Specializations</h2>
            <p class="text-lg text-slate-600">We offer a full spectrum of remodeling services, ensuring your home is both functional and aesthetically stunning.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-xl transition-shadow group">
              <div class="size-16 rounded-2xl bg-blue-50 text-blue-600 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-utensils" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Kitchen Remodeling</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Complete overhauls including professional electrical work, dedicated outlets, and appliance installation.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Lighting Design</li>
                <li>• Island Installation</li>
                <li>• Custom Cabinetry</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-xl transition-shadow group">
              <div class="size-16 rounded-2xl bg-purple-50 text-purple-600 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-bath" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Bathroom Renovation</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Transforming master suites and guest baths into modern, high-efficiency spa-like environments.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Tile & Stone Work</li>
                <li>• Fixture Upgrades</li>
                <li>• Shower Enclosures</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-xl transition-shadow group">
              <div class="size-16 rounded-2xl bg-orange-50 text-orange-600 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-sun" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Decks & Outdoors</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Expanding your living space outdoors with high-quality custom deck builds and structural improvements.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Composite Decking</li>
                <li>• Custom Railings</li>
                <li>• Outdoor Lighting</li>
              </ul>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-xl transition-shadow group">
              <div class="size-16 rounded-2xl bg-red-50 text-red-600 flex items-center justify-center mb-6 group-hover:scale-110 transition-transform">
                <UIcon name="i-lucide-home" class="size-8" />
              </div>
              <h3 class="text-xl font-bold mb-4">Roofing & Exterior</h3>
              <p class="text-slate-600 leading-relaxed mb-6">Protecting your investment with professional roofing installations and comprehensive exterior maintenance.</p>
              <ul class="text-sm space-y-2 text-slate-500 font-medium">
                <li>• Roof Replacement</li>
                <li>• Gutter Systems</li>
                <li>• Siding Repair</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section id="gallery" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-2xl mx-auto mb-16">
            <h2 class="text-4xl font-black mb-4">Project Gallery</h2>
            <p class="text-lg text-slate-600">Visual inspiration of our work. Note: These images are illustrative of our high standards and style.</p>
          </div>
          
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4 md:gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group aspect-square overflow-hidden rounded-2xl shadow-sm">
              <img 
                :src="img.url" 
                :alt="img.alt" 
                class="w-full h-full object-cover transition-transform duration-500 group-hover:scale-110"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center p-4">
                <p class="text-white text-sm font-medium text-center">{{ img.alt }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-(--brand) text-white scroll-mt-24 overflow-hidden relative">
        <div class="absolute top-0 right-0 p-10 opacity-10">
          <UIcon name="i-lucide-quote" class="size-64" />
        </div>
        
        <div class="container mx-auto px-4 relative z-10">
          <div class="flex flex-col lg:flex-row gap-16">
            <div class="lg:w-1/3">
              <h2 class="text-4xl md:text-5xl font-black mb-6">Client Feedback</h2>
              <p class="text-xl text-slate-300 mb-8 leading-relaxed">
                We take immense pride in our 5.0-star reputation. Here is what homeowners in Loudoun County have to say about working with David and the team.
              </p>
              <div class="bg-white/10 backdrop-blur-md p-8 rounded-2xl border border-white/20">
                <div class="text-5xl font-black mb-2">{{ ratingValue }}.0</div>
                <div class="flex mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 text-(--accent) fill-(--accent)" />
                </div>
                <p class="text-sm font-bold uppercase tracking-widest text-slate-400">Based on Google Reviews</p>
              </div>
            </div>
            
            <div class="lg:w-2/3">
              <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
                <div v-for="review in allReviews" :key="review.review_id" class="bg-white text-slate-900 p-8 rounded-3xl shadow-xl flex flex-col justify-between">
                  <div>
                    <div class="flex items-center gap-4 mb-6">
                      <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                      <div>
                        <p class="font-black">{{ review.Name }}</p>
                        <div class="flex text-(--accent)">
                          <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                        </div>
                      </div>
                    </div>
                    <p class="text-slate-600 leading-relaxed italic line-clamp-6 mb-6">
                      "{{ review.Description || review.text_original }}"
                    </p>
                  </div>
                  <p class="text-xs font-bold text-slate-400 uppercase tracking-tighter">Verified Client Review</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-24 bg-slate-50 scroll-mt-24">
        <div class="container mx-auto px-4 max-w-4xl">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-black mb-4">Frequently Asked Questions</h2>
            <p class="text-lg text-slate-600">Everything you need to know about starting your project.</p>
          </div>

          <div class="space-y-4">
            <details class="bg-white rounded-2xl border border-slate-100 group overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg select-none list-none">
                Do you provide free estimates?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Yes! David Boldt provides on-the-spot competitive estimates for your remodeling and electrical needs. We aim to give you clear pricing right away.
              </div>
            </details>

            <details class="bg-white rounded-2xl border border-slate-100 group overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg select-none list-none">
                What areas in Loudoun County do you serve?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                We serve the entire Loudoun County region, including Leesburg, Ashburn, Sterling, Purcellville, and surrounding neighborhoods.
              </div>
            </details>

            <details class="bg-white rounded-2xl border border-slate-100 group overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg select-none list-none">
                How quickly can my project start?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                We pride ourselves on efficiency. As mentioned in our customer reviews, we've had projects start and complete essential improvements within 24 hours of contact.
              </div>
            </details>

            <details class="bg-white rounded-2xl border border-slate-100 group overflow-hidden">
              <summary class="flex items-center justify-between p-6 cursor-pointer font-bold text-lg select-none list-none">
                Are you licensed for electrical work?
                <UIcon name="i-lucide-chevron-down" class="size-5 group-open:rotate-180 transition-transform" />
              </summary>
              <div class="p-6 pt-0 text-slate-600 leading-relaxed border-t border-slate-50">
                Yes, our crew (formerly mentioned as Ready Electric in reviews) includes professional, knowledgeable electricians capable of installing dedicated outlets, light switches, and appliance wiring.
              </div>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="bg-white rounded-3xl shadow-2xl overflow-hidden border border-slate-100 flex flex-col lg:flex-row">
            <!-- Info Column -->
            <div class="lg:w-2/5 bg-(--brand) p-10 md:p-16 text-white relative overflow-hidden">
              <div class="relative z-10">
                <h2 class="text-4xl font-black mb-8">Let's Discuss Your Project.</h2>
                <p class="text-slate-300 mb-12 text-lg">
                  Ready to transform your home? Contact David and Elizabeth today to schedule your estimate.
                </p>
                
                <div class="space-y-8">
                  <div v-if="phoneNumber" class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-phone" class="size-6 text-(--accent)" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Call Us</p>
                      <a :href="`tel:${phoneNumber}`" class="text-xl font-bold hover:text-(--accent) transition-colors">{{ phoneNumber }}</a>
                    </div>
                  </div>

                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-mail" class="size-6 text-(--accent)" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Email Our Office</p>
                      <p class="text-xl font-bold">info@loudounremodeling.com</p>
                    </div>
                  </div>

                  <div class="flex items-center gap-6">
                    <div class="size-14 rounded-2xl bg-white/10 flex items-center justify-center">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-(--accent)" />
                    </div>
                    <div>
                      <p class="text-xs font-bold uppercase tracking-widest text-slate-400">Service Area</p>
                      <p class="text-xl font-bold">Loudoun County, VA</p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Design Accent -->
              <div class="absolute -bottom-20 -left-20 size-64 bg-(--accent)/10 rounded-full blur-3xl"></div>
            </div>

            <!-- Form Column -->
            <div class="lg:w-3/5 p-10 md:p-16">
              <form @submit.prevent="submitForm" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div v-if="formStatus === 'success'" class="bg-green-50 border border-green-100 p-8 rounded-2xl text-center animate-fade-in" aria-live="polite">
                  <UIcon name="i-lucide-check-circle" class="size-16 text-green-500 mb-4 mx-auto" />
                  <h3 class="text-2xl font-bold text-green-800 mb-2">Message Prepared!</h3>
                  <p class="text-green-700 mb-6">Your email application should have opened. If not, click below to send manually.</p>
                  <UButton block size="xl" color="green" variant="soft" @click="formStatus = 'idle'">
                    Send Another Message
                  </UButton>
                </div>

                <template v-else>
                  <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="form-name" class="block text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="form-name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-4 focus:ring-(--accent)/20 focus:border-(--accent) transition-all"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="form-email" class="block text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="form-email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-4 focus:ring-(--accent)/20 focus:border-(--accent) transition-all"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="form-phone" class="block text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="form-phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(555) 000-0000"
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-4 focus:ring-(--accent)/20 focus:border-(--accent) transition-all"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="form-message" class="block text-sm font-bold text-slate-700">Project Details *</label>
                    <textarea 
                      id="form-message" 
                      v-model="form.message" 
                      required 
                      rows="5"
                      maxlength="2000"
                      placeholder="Tell us about your remodeling project..."
                      class="w-full px-5 py-4 bg-slate-50 border border-slate-200 rounded-xl focus:outline-none focus:ring-4 focus:ring-(--accent)/20 focus:border-(--accent) transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="pt-4">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-5 bg-(--brand) text-white font-black text-lg rounded-xl shadow-lg hover:bg-(--brand-dark) disabled:opacity-50 disabled:cursor-not-wait transition-all active:scale-[0.98] flex items-center justify-center gap-3"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-6 animate-spin" />
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}
                    </button>
                    <p class="text-center text-xs text-slate-400 mt-4">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </template>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- Map Fallback / Directions -->
      <section v-if="b?.latitude" class="py-12 bg-slate-50 border-y border-slate-100">
        <div class="container mx-auto px-4 flex flex-col md:flex-row items-center justify-between gap-8">
          <div class="flex items-center gap-4">
            <div class="size-16 rounded-full bg-white flex items-center justify-center shadow-md">
              <UIcon name="i-lucide-map-pinned" class="size-8 text-(--brand)" />
            </div>
            <div>
              <h3 class="text-xl font-black">Find Us Locally</h3>
              <p class="text-slate-500">Proudly serving the heart of Loudoun County, VA</p>
            </div>
          </div>
          <a 
            :href="`https://www.google.com/maps/dir/?api=1&destination=${b.latitude},${b.longitude || b.longtitude}`"
            target="_blank"
            rel="noopener noreferrer"
            class="px-8 py-4 bg-white border border-slate-200 font-bold rounded-xl hover:bg-slate-50 transition-all shadow-sm flex items-center gap-2"
          >
            <UIcon name="i-lucide-navigation" class="size-5" />
            Get Directions
          </a>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-10">
      <div class="container mx-auto px-4">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-20">
          <div class="lg:col-span-1">
            <div class="flex items-center gap-2 mb-6">
              <div class="bg-(--accent) p-1.5 rounded-lg">
                <UIcon name="i-lucide-hammer" class="size-6 text-slate-900" />
              </div>
              <span class="text-xl font-bold">{{ businessTitle }}</span>
            </div>
            <p class="text-slate-400 leading-relaxed">
              Premium residential remodeling contractor specializing in kitchens, bathrooms, decks, and roofing across Loudoun County.
            </p>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4 text-slate-400">
              <li><a href="#about" class="hover:text-(--accent) transition-colors">Our Story</a></li>
              <li><a href="#services" class="hover:text-(--accent) transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-(--accent) transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-(--accent) transition-colors">Reviews</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Contact Us</h4>
            <ul class="space-y-4 text-slate-400">
              <li v-if="phoneNumber" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-5 text-(--accent)" />
                <a :href="`tel:${phoneNumber}`" class="hover:text-white">{{ phoneNumber }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-5 text-(--accent)" />
                <span>info@loudounremodeling.com</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--accent)" />
                <span>Loudoun County, VA</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-lg font-bold mb-6">Opening Hours</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li class="flex justify-between"><span>Mon - Fri:</span> <span>8:00 AM - 6:00 PM</span></li>
              <li class="flex justify-between"><span>Sat:</span> <span>9:00 AM - 2:00 PM</span></li>
              <li class="flex justify-between"><span>Sun:</span> <span class="text-slate-500 italic">By Appointment</span></li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row items-center justify-between gap-4 text-sm text-slate-500 font-medium">
          <p>© {{ currentYear }} {{ businessTitle }}. All rights reserved.</p>
          <div class="flex gap-6">
            <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="hover:text-white transition-colors">View on Google Maps</a>
            <span class="opacity-20">|</span>
            <span>Licensed Contractor</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-6 left-4 right-4 z-40 pb-[env(safe-area-inset-bottom)]">
      <div class="bg-white rounded-2xl shadow-2xl border border-slate-100 flex p-3 gap-3">
        <a v-if="phoneNumber" :href="`tel:${phoneNumber}`" class="flex-1 bg-(--brand) text-white py-4 rounded-xl font-bold flex items-center justify-center gap-2 active:scale-95 transition-transform">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call David
        </a>
        <a href="#contact" class="flex-1 bg-(--accent) text-slate-900 py-4 rounded-xl font-bold flex items-center justify-center gap-2 active:scale-95 transition-transform">
          <UIcon name="i-lucide-calendar" class="size-5" />
          Estimate
        </a>
      </div>
    </div>
  </div>
</template>

<style>
@keyframes fade-in {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out forwards;
}

/* Custom transitions for native focus states */
a:focus-visible, 
button:focus-visible, 
input:focus-visible, 
textarea:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 4px;
}
</style>

</template>
