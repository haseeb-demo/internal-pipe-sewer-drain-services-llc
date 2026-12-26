<script setup lang="ts">
/**
 * Internal Pipe Sewer & Drain Services, LLC - Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => live.value || null)

// --- Helper Functions ---
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  return (!res || res.toLowerCase() === 'n/a') ? '' : res
}

const safeArray = <T>(val: unknown): T[] => Array.isArray(val) ? val as T[] : []

const safeNumber = (val: unknown): number | null => {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

const formatPhone = (phone: string) => cleanString(phone)

// --- Computed Business Facts ---
const businessName = computed(() => cleanString(b.value?.title) || 'Internal Pipe Sewer & Drain Services')
const category = computed(() => cleanString(b.value?.category) || 'Plumber')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Metairie')
const state = computed(() => cleanString(b.value?.complete_address?.state) || 'Louisiana')
const fullAddress = computed(() => cleanString(b.value?.address))
const phone = computed(() => cleanString(b.value?.phone))
const email = computed(() => safeArray<string>(b.value?.emails)?.[0] || '')
const rating = computed(() => safeNumber(b.value?.review_rating))
const reviewCount = computed(() => safeNumber(b.value?.review_count))

// --- Image Handling ---
const images = computed(() => {
  const list = safeArray<{ image: string, title?: string }>(b.value?.images)
  const thumb = b.value?.thumbnail
  const result = list.map(img => img.image).filter(Boolean)
  if (thumb && !result.includes(thumb)) result.unshift(thumb)
  return [...new Set(result)].slice(0, 9)
})

const heroImage = computed(() => images.value[0] || 'https://images.unsplash.com/photo-1581244277943-fe4a9c777189?auto=format&fit=crop&q=80&w=1200')

// --- SEO & Metadata ---
const seoTitle = computed(() => `${businessName.value} | ${category.value} in ${city.value}, ${state.value}`)
const seoDesc = computed(() => `Professional plumbing, sewer, and drain services in ${city.value}. rated ${rating.value}/5 by ${reviewCount.value} customers. 24/7 emergency support available.`)

useSeoMeta({
  title: seoTitle.value,
  description: seoDesc.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDesc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: businessName.value,
    address: {
      streetAddress: cleanString(b.value?.complete_address?.street),
      addressLocality: city.value,
      addressRegion: state.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code),
      addressCountry: cleanString(b.value?.complete_address?.country) || 'US'
    },
    geo: {
      latitude: safeNumber(b.value?.latitude),
      longitude: safeNumber(b.value?.longitude || b.value?.longtitude)
    },
    telephone: phone.value,
    image: heroImage.value,
    aggregateRating: rating.value ? {
      ratingValue: rating.value,
      reviewCount: reviewCount.value || 1
    } : undefined
  })
])

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Form Handling ---
const handleContact = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'
  
  const recipient = email.value || 'info@internalpipesewer.com'
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 1000)
}

// --- Navigation ---
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Contact', href: '#contact' }
]

// --- FAQs ---
const faqItems = computed(() => [
  {
    label: "Do you offer emergency services?",
    content: "Yes, we provide 24/7 emergency drain and sewer services on weekends (Friday through Sunday) and late-night service on weekdays until 12 AM."
  },
  {
    label: "Do you provide onsite estimates?",
    content: "We offer both online estimates and onsite diagnostic services to ensure we provide the most accurate solution for your plumbing needs."
  },
  {
    label: "What payment methods do you accept?",
    content: "We accept all major credit cards (American Express, Discover, MasterCard, VISA) and NFC mobile payments for your convenience."
  },
  {
    label: "Which areas do you serve?",
    content: `We are based in ${city.value}, ${state.value} and serve the surrounding Metairie and Greater New Orleans area.`
  }
])

// --- Dynamic Services (from data/reviews) ---
const services = [
  { title: 'Sewer Line Repair', desc: 'Expert diagnosis and repair for deteriorated or damaged sewer lines.', icon: 'i-lucide-pipette' },
  { title: 'Drain Cleaning', desc: 'Professional clearing of recurring drain line clogs and blockages.', icon: 'i-lucide-droplets' },
  { title: 'Water Jetting', desc: 'High-pressure water jet cutting service for stubborn obstructions.', icon: 'i-lucide-zap' },
  { title: 'Water Heater Services', desc: 'Replacement and repair of residential and commercial water heaters.', icon: 'i-lucide-thermometer' }
]
</script>

<template>
  <div class="min-h-dvh flex flex-col font-sans text-neutral-900 bg-white selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
       style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip to content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-[100] bg-white px-4 py-2 border rounded-md shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-neutral-100 transition-shadow duration-300" :class="{ 'shadow-sm': true }">
      <div class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group">
          <div class="size-10 rounded-lg bg-(--brand) flex items-center justify-center text-white shadow-md">
            <UIcon name="i-lucide-pipe" class="size-6" />
          </div>
          <span class="font-bold text-xl tracking-tight hidden sm:block">{{ businessName }}</span>
          <span class="font-bold text-lg tracking-tight sm:hidden">Internal Pipe</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-neutral-600 hover:text-(--brand) transition-colors">
            {{ link.label }}
          </a>
          <UButton :to="`tel:${phone}`" color="neutral" variant="solid" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-6">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden size-10 flex items-center justify-center text-neutral-600 focus:outline-none"
                aria-label="Toggle Menu"
                :aria-expanded="isMenuOpen"
                aria-controls="mobile-menu">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <Transition enter-active-class="transition duration-200 ease-out" 
                  enter-from-class="opacity-0 -translate-y-4" 
                  enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" 
                  leave-from-class="opacity-100 translate-y-0" 
                  leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden absolute top-full left-0 w-full bg-white border-b shadow-xl px-4 py-6 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             @click="isMenuOpen = false"
             class="text-lg font-semibold text-neutral-800 py-2 border-b border-neutral-50">
            {{ link.label }}
          </a>
          <div class="flex flex-col gap-3 mt-4">
            <UButton :to="`tel:${phone}`" block size="lg" class="bg-(--brand) hover:bg-(--brand-dark) text-white">
              Call {{ phone }}
            </UButton>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative min-h-[80dvh] flex items-center overflow-hidden">
        <div class="absolute inset-0 z-0">
          <img :src="heroImage" 
               :alt="`${businessName} premises`" 
               class="w-full h-full object-cover brightness-[0.4]"
               fetchpriority="high"
               loading="eager"
               referrerpolicy="no-referrer" />
          <div class="absolute inset-0 bg-linear-to-t from-black/80 via-black/20 to-transparent"></div>
        </div>

        <div class="container mx-auto px-4 relative z-10 py-20">
          <div class="max-w-3xl">
            <UBadge v-if="category" color="neutral" variant="soft" class="mb-6 bg-white/20 text-white backdrop-blur-sm border-none px-4 py-1 text-sm font-bold uppercase tracking-widest">
              {{ category }}
            </UBadge>
            <h1 class="text-4xl md:text-6xl lg:text-7xl font-extrabold text-white leading-tight text-balance mb-6">
              {{ businessName }}
            </h1>
            <p class="text-xl md:text-2xl text-neutral-200 mb-10 text-pretty leading-relaxed">
              Professional sewer and drain solutions in {{ city }}. We diagnose, clear, and repair with prompt precision and fair pricing.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton :to="`tel:${phone}`" size="xl" class="bg-(--brand) hover:bg-(--brand-dark) text-white px-10 font-bold shadow-lg shadow-blue-500/20">
                Get an Estimate
              </UButton>
              <UButton href="#contact" variant="outline" size="xl" class="border-white text-white hover:bg-white hover:text-neutral-900 px-10 font-bold transition-all">
                Our Services
              </UButton>
            </div>
            
            <div v-if="rating" class="mt-12 flex items-center gap-4 text-white">
              <div class="flex gap-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-5" 
                       :class="i <= Math.floor(rating) ? 'text-yellow-400 fill-yellow-400' : 'text-neutral-500'" />
              </div>
              <span class="text-lg font-medium">{{ rating }} / 5 rating from {{ reviewCount }} reviews</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="bg-white py-12 border-b border-neutral-100">
        <div class="container mx-auto px-4">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center mb-4">
                <UIcon name="i-lucide-clock" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="text-sm text-neutral-500 font-medium">Availability</span>
              <span class="font-bold">24/7 Weekends</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center mb-4">
                <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="text-sm text-neutral-500 font-medium">Located in</span>
              <span class="font-bold">{{ city }}, {{ state }}</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center mb-4">
                <UIcon name="i-lucide-credit-card" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="text-sm text-neutral-500 font-medium">Payments</span>
              <span class="font-bold">Cards Accepted</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <div class="size-12 rounded-full bg-(--brand-soft) flex items-center justify-center mb-4">
                <UIcon name="i-lucide-clipboard-check" class="size-6 text-(--brand-ink)" />
              </div>
              <span class="text-sm text-neutral-500 font-medium">Estimates</span>
              <span class="font-bold">Online Estimates</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative">
              <div class="aspect-4/3 rounded-2xl overflow-hidden shadow-2xl">
                <img :src="images[1] || images[0]" 
                     alt="Plumbing work in progress" 
                     class="w-full h-full object-cover"
                     loading="lazy"
                     referrerpolicy="no-referrer" />
              </div>
              <div class="absolute -bottom-8 -right-8 bg-white p-8 rounded-2xl shadow-xl hidden md:block max-w-xs">
                <p class="italic text-neutral-600 mb-4">"These professionals take their craft and commitment to service seriously."</p>
                <p class="font-bold text-sm text-(--brand-ink)">- Verified Customer</p>
              </div>
            </div>
            <div>
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Our Story</h2>
              <h3 class="text-4xl font-extrabold mb-6 leading-tight">Committed to Restoring Your Peace of Mind</h3>
              <div class="space-y-4 text-lg text-neutral-600 text-pretty">
                <p>
                  {{ businessName }} specializes in clearing complex drain clogs and repairing deteriorated sewer lines. Whether it's a recurring issue or a midnight emergency, our team is equipped with the latest technology, including water jet cutting services, to resolve your plumbing challenges efficiently.
                </p>
                <p>
                  Customers frequently highlight our professionalism, prompt response times, and fair pricing. We don't just fix the problem; we explain the cause and provide long-term solutions, ensuring our work stands the test of time.
                </p>
              </div>
              <div class="mt-10 grid sm:grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 mt-1" />
                  <div>
                    <h4 class="font-bold">Prompt Response</h4>
                    <p class="text-sm text-neutral-500">Arriving quickly for emergencies.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-check-circle-2" class="size-6 text-green-600 mt-1" />
                  <div>
                    <h4 class="font-bold">Thorough Clean-up</h4>
                    <p class="text-sm text-neutral-500">We leave your home as clean as we found it.</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-white scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Expertise</h2>
            <h3 class="text-4xl font-extrabold mb-6">Our Specialized Services</h3>
            <p class="text-lg text-neutral-600">From routine maintenance to complex sewer replacements, we handle every job with industrial-grade precision.</p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="service in services" :key="service.title" 
                 class="p-8 rounded-2xl border border-neutral-100 bg-neutral-50 hover:bg-white hover:shadow-xl hover:border-(--brand-soft) transition-all duration-300 group">
              <div class="size-14 rounded-xl bg-white shadow-sm flex items-center justify-center mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-8" />
              </div>
              <h4 class="text-xl font-bold mb-4">{{ service.title }}</h4>
              <p class="text-neutral-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-20 bg-(--brand)">
        <div class="container mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-extrabold text-white mb-8">Facing a Plumbing Emergency?</h2>
          <p class="text-xl text-blue-100 mb-10 max-w-2xl mx-auto">Our team is available for prompt service. Don't wait for the problem to grow—call the professionals now.</p>
          <div class="flex flex-col sm:flex-row justify-center gap-4">
            <UButton :to="`tel:${phone}`" size="xl" class="bg-white text-(--brand) hover:bg-blue-50 px-10 font-bold">
              Call {{ phone }}
            </UButton>
            <UButton href="#contact" size="xl" variant="outline" class="border-white text-white hover:bg-white/10 px-10 font-bold">
              Send a Message
            </UButton>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="images.length >= 3" class="py-24 bg-white">
        <div class="container mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-4xl font-extrabold mb-4">Our Work in Action</h2>
            <p class="text-neutral-600">Real photos from our job sites in the {{ city }} area.</p>
          </div>
          <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
            <div v-for="(img, idx) in images" :key="img" 
                 class="overflow-hidden rounded-xl bg-neutral-100 aspect-square group">
              <img :src="img" 
                   :alt="`Business image ${idx + 1}`" 
                   class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                   loading="lazy"
                   referrerpolicy="no-referrer" />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-24 bg-neutral-50 scroll-mt-24">
        <div class="container mx-auto px-4">
          <div class="flex flex-col lg:flex-row justify-between items-end mb-16 gap-8">
            <div class="max-w-2xl">
              <h2 class="text-sm font-bold text-(--brand) uppercase tracking-widest mb-4">Testimonials</h2>
              <h3 class="text-4xl font-extrabold mb-4">What Our Clients Say</h3>
              <p class="text-lg text-neutral-600">We take pride in our 4.9/5 rating. Read the experiences of your neighbors in {{ city }}.</p>
            </div>
            <div class="bg-white p-6 rounded-2xl shadow-sm border border-neutral-100 flex items-center gap-6">
              <div class="text-center">
                <div class="text-4xl font-black text-neutral-900">{{ rating }}</div>
                <div class="text-xs font-bold text-neutral-400 uppercase tracking-tighter">Rating</div>
              </div>
              <div class="h-12 w-px bg-neutral-100"></div>
              <div>
                <div class="flex gap-1 mb-1">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 text-yellow-400 fill-yellow-400" />
                </div>
                <div class="text-sm font-bold text-neutral-500">{{ reviewCount }} Reviews</div>
              </div>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in safeArray(b?.user_reviews).slice(0, 6)" :key="review.review_id" 
                 class="bg-white p-8 rounded-2xl shadow-sm border border-neutral-100 flex flex-col">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" />
                <div>
                  <div class="font-bold text-neutral-900">{{ review.Name || 'Anonymous' }}</div>
                  <div class="text-xs text-neutral-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex gap-1 mb-4">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" 
                       class="size-4" 
                       :class="i <= (review.Rating || 5) ? 'text-yellow-400 fill-yellow-400' : 'text-neutral-200'" />
              </div>
              <p class="text-neutral-600 italic leading-relaxed flex-grow line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Details & Hours -->
      <section class="py-24 bg-white">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-16">
            <!-- Opening Hours -->
            <div>
              <h3 class="text-3xl font-extrabold mb-8">Business Hours</h3>
              <div class="bg-neutral-50 rounded-2xl p-8 border border-neutral-100">
                <div class="space-y-4">
                  <div v-for="(hours, day) in b?.open_hours" :key="day" 
                       class="flex justify-between items-center py-3 border-b border-neutral-200 last:border-0"
                       :class="{ 'text-(--brand-ink) font-bold': todayDay === day }">
                    <div class="flex items-center gap-3">
                      <span class="w-24">{{ day }}</span>
                      <UBadge v-if="todayDay === day" size="xs" color="neutral" variant="solid" class="bg-(--brand) text-white">Today</UBadge>
                    </div>
                    <span class="text-right">{{ hours?.[0] || 'Closed' }}</span>
                  </div>
                </div>
                <div class="mt-8 p-4 bg-yellow-50 rounded-lg flex items-start gap-3">
                  <UIcon name="i-lucide-info" class="size-5 text-yellow-600 mt-0.5" />
                  <p class="text-sm text-yellow-800">
                    <strong>Special Note:</strong> We are open 24 hours from Friday morning through Sunday night to handle all weekend emergencies.
                  </p>
                </div>
              </div>
            </div>

            <!-- FAQ Section -->
            <div>
              <h3 class="text-3xl font-extrabold mb-8">Common Questions</h3>
              <UAccordion :items="faqItems" 
                          variant="ghost"
                          class="bg-white"
                          :ui="{ 
                            item: 'border-b border-neutral-100 last:border-0 mb-2',
                            trigger: 'py-4 font-bold text-lg hover:text-(--brand) transition-colors',
                            content: 'text-neutral-600 pb-4'
                          }" />
            </div>
          </div>
        </div>
      </section>

      <!-- Location & Contact -->
      <section id="contact" class="py-24 bg-neutral-900 text-white scroll-mt-24 overflow-hidden">
        <div class="container mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <!-- Form Column -->
            <div>
              <h2 class="text-sm font-bold text-blue-400 uppercase tracking-widest mb-4">Contact Us</h2>
              <h3 class="text-4xl font-extrabold mb-8">Request an Estimate</h3>
              
              <div v-if="formStatus === 'success'" class="bg-green-500/10 border border-green-500/30 rounded-2xl p-8 text-center" aria-live="polite">
                <div class="size-16 rounded-full bg-green-500 flex items-center justify-center mx-auto mb-6">
                  <UIcon name="i-lucide-check" class="size-10 text-white" />
                </div>
                <h4 class="text-2xl font-bold mb-4 text-green-400">Success!</h4>
                <p class="text-lg text-neutral-300">Your email application should have opened. If it did not, please contact us directly at <span class="text-white font-bold">{{ phone }}</span>.</p>
                <UButton @click="formStatus = 'idle'" variant="link" class="mt-6 text-green-400 underline">Start again</UButton>
              </div>

              <form v-else @submit.prevent="handleContact" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" aria-hidden="true" />
                </div>

                <div class="grid sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-neutral-400">Your Name *</label>
                    <input id="name" v-model="form.name" required type="text" maxlength="100"
                           class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                           placeholder="John Doe" />
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-400">Email Address *</label>
                    <input id="email" v-model="form.email" required type="email" maxlength="254"
                           class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                           placeholder="john@example.com" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="tel" class="text-sm font-bold text-neutral-400">Phone Number (Optional)</label>
                  <input id="tel" v-model="form.phone" type="tel" maxlength="30"
                         class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all"
                         placeholder="(555) 000-0000" />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-400">How can we help? *</label>
                  <textarea id="message" v-model="form.message" required rows="4" maxlength="2000"
                            class="w-full bg-white/5 border border-white/10 rounded-xl px-4 py-3 focus:outline-none focus:ring-2 focus:ring-(--brand) transition-all resize-none"
                            placeholder="Tell us about your plumbing issue..."></textarea>
                </div>

                <div class="pt-4">
                  <p class="text-sm text-neutral-400 mb-4 italic">Note: This form will open your email application to send the message.</p>
                  <UButton type="submit" size="xl" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 text-lg"
                           :loading="formStatus === 'sending'"
                           :disabled="formStatus === 'sending'">
                    Launch Email Application
                  </UButton>
                </div>
              </form>
            </div>

            <!-- Info Column -->
            <div class="flex flex-col">
              <div class="flex-grow">
                <h3 class="text-3xl font-extrabold mb-8">Contact Information</h3>
                <div class="space-y-8">
                  <div class="flex items-start gap-5">
                    <div class="size-12 rounded-xl bg-white/5 flex items-center justify-center shrink-0 border border-white/10">
                      <UIcon name="i-lucide-map-pin" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <h4 class="font-bold text-neutral-400 uppercase text-xs tracking-widest mb-1">Office Address</h4>
                      <p class="text-lg">{{ fullAddress }}</p>
                      <a :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" 
                         target="_blank" rel="noopener noreferrer"
                         class="text-blue-400 hover:underline text-sm font-bold mt-2 inline-block">Get Directions</a>
                    </div>
                  </div>
                  
                  <div class="flex items-start gap-5">
                    <div class="size-12 rounded-xl bg-white/5 flex items-center justify-center shrink-0 border border-white/10">
                      <UIcon name="i-lucide-phone" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <h4 class="font-bold text-neutral-400 uppercase text-xs tracking-widest mb-1">Call for Service</h4>
                      <a :href="`tel:${phone}`" class="text-2xl font-black text-white hover:text-blue-400 transition-colors">{{ phone }}</a>
                      <p class="text-sm text-neutral-500 mt-1">Available 24/7 on Weekends</p>
                    </div>
                  </div>

                  <div v-if="email" class="flex items-start gap-5">
                    <div class="size-12 rounded-xl bg-white/5 flex items-center justify-center shrink-0 border border-white/10">
                      <UIcon name="i-lucide-mail" class="size-6 text-blue-400" />
                    </div>
                    <div>
                      <h4 class="font-bold text-neutral-400 uppercase text-xs tracking-widest mb-1">Email Directly</h4>
                      <a :href="`mailto:${email}`" class="text-lg hover:text-blue-400 transition-colors">{{ email }}</a>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Map Embed -->
              <div class="mt-12 rounded-2xl overflow-hidden border border-white/10 aspect-video lg:aspect-auto lg:h-64">
                <iframe 
                  v-if="fullAddress"
                  width="100%" 
                  height="100%" 
                  style="border:0" 
                  loading="lazy" 
                  allowfullscreen 
                  referrerpolicy="no-referrer"
                  :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_API_KEY&q=${encodeURIComponent(fullAddress)}&zoom=15&maptype=roadmap`"
                  v-show="false"
                ></iframe>
                <!-- Fallback Map Card -->
                <div class="w-full h-full bg-neutral-800 flex flex-col items-center justify-center text-center p-8">
                  <UIcon name="i-lucide-map" class="size-12 text-neutral-600 mb-4" />
                  <p class="text-neutral-400 mb-6">Interactive map view available via Google Maps</p>
                  <UButton :to="`https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress)}`" 
                           target="_blank" variant="solid" color="neutral" class="bg-white text-neutral-900 font-bold px-6">
                    Open in Google Maps
                  </UButton>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-neutral-100 py-16">
      <div class="container mx-auto px-4">
        <div class="grid md:grid-cols-4 gap-12 mb-12">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 rounded-lg bg-(--brand) flex items-center justify-center text-white">
                <UIcon name="i-lucide-pipe" class="size-5" />
              </div>
              <span class="font-bold text-xl">{{ businessName }}</span>
            </div>
            <p class="text-neutral-500 max-w-sm mb-6 leading-relaxed">
              Metairie's trusted sewer and drain professionals. Dedicated to quality repairs, clear diagnosis, and prompt customer service.
            </p>
          </div>
          <div>
            <h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-neutral-400">Links</h5>
            <ul class="space-y-3">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-neutral-600 hover:text-(--brand) transition-colors text-sm font-medium">
                  {{ link.label }}
                </a>
              </li>
            </ul>
          </div>
          <div>
            <h5 class="font-bold mb-6 uppercase text-xs tracking-widest text-neutral-400">Emergency</h5>
            <div class="flex flex-col gap-2">
              <a :href="`tel:${phone}`" class="text-lg font-black text-neutral-900 hover:text-(--brand)">{{ phone }}</a>
              <p class="text-xs text-neutral-500">24/7 Support on Weekends</p>
            </div>
          </div>
        </div>
        <div class="pt-8 border-t border-neutral-100 flex flex-col md:flex-row justify-between items-center gap-6">
          <p class="text-sm text-neutral-400">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-4">
             <UIcon name="i-lucide-award" class="size-5 text-neutral-300" />
             <UIcon name="i-lucide-shield-check" class="size-5 text-neutral-300" />
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-neutral-100 shadow-[0_-4px_12px_rgba(0,0,0,0.05)] pb-[env(safe-area-inset-bottom)]">
      <div class="p-3 grid grid-cols-2 gap-3">
        <UButton :to="`tel:${phone}`" size="lg" block class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold">
          <template #leading>
            <UIcon name="i-lucide-phone" class="size-4" />
          </template>
          Call
        </UButton>
        <UButton :to="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(fullAddress)}`" 
                 target="_blank" size="lg" block variant="outline" color="neutral" class="font-bold">
          <template #leading>
            <UIcon name="i-lucide-map-pin" class="size-4" />
          </template>
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Base Overrides */
body {
  margin: 0;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Custom Utilities for Nuxt UI */
.line-clamp-6 {
  display: -webkit-box;
  -webkit-line-clamp: 6;
  -webkit-box-orient: vertical;  
  overflow: hidden;
}
</style>
