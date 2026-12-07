<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const rawB = computed(() => (live.value && typeof live.value === 'object' ? live.value : {}) as Record<string, any>)

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const b = computed(() => {
  const data = rawB.value
  return {
    title: cleanString(data.title) || 'Cosmos Dental Solutions',
    category: cleanString(data.category) || 'Dental clinic',
    categories: safeArray(data.categories).map(cleanString).filter(Boolean),
    description: cleanString(data.description),
    status: cleanString(data.status),
    price_range: cleanString(data.price_range),
    address: cleanString(data.address),
    complete_address: {
      borough: cleanString(data.complete_address?.borough),
      street: cleanString(data.complete_address?.street),
      city: cleanString(data.complete_address?.city),
      postal_code: cleanString(data.complete_address?.postal_code),
      state: cleanString(data.complete_address?.state),
      country: cleanString(data.complete_address?.country),
    },
    latitude: safeNumber(data.latitude) ?? 24.9112066,
    longitude: safeNumber(data.longitude) ?? safeNumber(data.longtitude) ?? 67.086758,
    link: cleanString(data.link),
    reviews_link: cleanString(data.reviews_link),
    phone: cleanString(data.phone) || '+92 313 2418029',
    web_site: cleanString(data.web_site),
    emails: safeArray(data.emails).map(cleanString).filter(Boolean),
    open_hours: (data.open_hours && typeof data.open_hours === 'object') ? data.open_hours : {},
    review_count: safeNumber(data.review_count) ?? 33,
    review_rating: safeNumber(data.review_rating) ?? 4.8,
    reviews_per_rating: data.reviews_per_rating || {},
    thumbnail: cleanString(data.thumbnail) || 'https://lh3.googleusercontent.com/grass-cs/AABkmLfMytYb1WSU7MkD9aC_vpvc8jvvm8pN1HyuDEb9yK2K_CX3gQlefjwzuUdfNyomqRrAINfoQ1m_88fI2OHxeUZB7fKvDEFj0EKlyE4LLTd6Idn-PR2ZHXrMCh444010Pjk62KtWtonoQCQ=w408-h314-k-no',
    images: safeArray(data.images).map(cleanString).filter(Boolean),
    about: safeArray(data.about),
    user_reviews: safeArray(data.user_reviews),
    plus_code: cleanString(data.plus_code),
  }
})

useSeoMeta({
  title: `${b.value.title} | ${b.value.category} in ${b.value.complete_address.city || 'Karachi'}`,
  description: `Professional ${b.value.category.toLowerCase()} offering expert dental care, teeth whitening, implants, and scaling. Rated ${b.value.review_rating}/5 by patients.`,
  ogTitle: `${b.value.title} | ${b.value.category}`,
  ogDescription: `Expert dental treatments in ${b.value.complete_address.city || 'Karachi'}. Professional care in a clean and modern environment.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value.title} | ${b.value.category}`,
  twitterDescription: `Expert dental treatments in ${b.value.complete_address.city || 'Karachi'}. Professional care in a clean and modern environment.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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
    name: b.value.title
  }),
  defineWebSite({
    name: b.value.title
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: b.value.title,
    image: b.value.thumbnail,
    telephone: b.value.phone,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value.complete_address.street,
      addressLocality: b.value.complete_address.city,
      postalCode: b.value.complete_address.postal_code,
      addressCountry: b.value.complete_address.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value.latitude,
      longitude: b.value.longitude
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday'],
        opens: '15:00',
        closes: '22:00'
      }
    ],
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    }
  })
])

const mobileMenuOpen = ref(false)
const currentDay = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  try {
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: b.value.timezone || 'Asia/Karachi', weekday: 'long' })
    currentDay.value = formatter.format(new Date())
  } catch {
    currentDay.value = days[new Date().getDay()]
  }
})

// Contact form state
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

const handleContactSubmit = () => {
  if (formWebsite.value) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || name.length > 100) {
    formErrorMsg.value = 'Please provide a valid name (up to 100 characters).'
    formStatus.value = 'error'
    return
  }
  if (!email || email.length > 254 || !email.includes('@')) {
    formErrorMsg.value = 'Please provide a valid email address.'
    formStatus.value = 'error'
    return
  }
  if (phone.length > 30) {
    formErrorMsg.value = 'Phone number is too long.'
    formStatus.value = 'error'
    return
  }
  if (!message || message.length > 2000) {
    formErrorMsg.value = 'Please enter a message (up to 2000 characters).'
    formStatus.value = 'error'
    return
  }

  formErrorMsg.value = ''
  formStatus.value = 'sending'

  const recipientEmail = b.value.emails[0] || 'info@cosmosdental.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)

  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open your email application automatically.'
  }
}

const servicesList = [
  {
    title: 'Teeth Whitening',
    description: 'Professional whitening procedures carried out meticulously to brighten your smile safely and effectively.',
    icon: 'i-lucide-sparkles'
  },
  {
    title: 'Dental Implants',
    description: 'Advanced, durable tooth replacement solutions provided by experienced specialists for a natural look and feel.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Scaling & Polishing',
    description: 'Comprehensive plaque and tartar removal combined with thorough polishing for optimal gum health and clean teeth.',
    icon: 'i-lucide-smile'
  },
  {
    title: 'Hair PRP Treatments',
    description: 'Specialized platelet-rich plasma therapy delivered in a professional and comfortable clinical setting.',
    icon: 'i-lucide-activity'
  }
]

const whyChooseUs = [
  {
    title: 'Highly Rated & Trusted',
    description: 'Rated 4.8 out of 5 stars by dozens of satisfied patients for exceptional clinical care and results.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Experienced Specialists',
    description: 'Expert dental practitioners providing calm, professional, and patient-centered treatments.',
    icon: 'i-lucide-user-check'
  },
  {
    title: 'Clean & Modern Facility',
    description: 'State-of-the-art, well-equipped clinic featuring wheelchair-accessible entrances and a comforting atmosphere.',
    icon: 'i-lucide-check-circle'
  }
]

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (b.value.thumbnail) imgs.push(b.value.thumbnail)
  b.value.images.forEach(img => {
    if (img && !imgs.includes(img)) imgs.push(img)
  })
  b.value.user_reviews.forEach(rev => {
    if (Array.isArray(rev.Images)) {
      rev.Images.forEach((img: string) => {
        if (img && !imgs.includes(img)) imgs.push(img)
      })
    }
  })
  return imgs.slice(0, 9)
})

const faqs = [
  {
    question: 'What are your operating hours?',
    answer: 'We are open Monday through Saturday from 3:00 PM to 10:00 PM. We are closed on Sundays.'
  },
  {
    question: 'Where is the clinic located?',
    answer: `We are located at ${b.value.complete_address.street || b.value.address}, ${b.value.complete_address.borough}, ${b.value.complete_address.city}, ${b.value.complete_address.postal_code}.`
  },
  {
    question: 'Do you offer teeth whitening and dental implants?',
    answer: 'Yes, we provide professional teeth whitening, dental implants, scaling, polishing, and other specialized dental treatments.'
  },
  {
    question: 'Is the clinic wheelchair accessible?',
    answer: 'Yes, our clinic features a wheelchair-accessible entrance to ensure all patients can visit comfortably.'
  },
  {
    question: 'How can I schedule an appointment?',
    answer: `You can easily reach us by calling ${b.value.phone} or by filling out the contact form below to prepare an enquiry email.`
  }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-cyan-100 selection:text-cyan-900 [--brand:#0891b2] [--brand-dark:#0e7490] [--brand-soft:#ecfeff] [--brand-ink:#155e75]">
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-slate-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center font-bold text-lg shadow-xs group-hover:bg-(--brand) group-hover:text-white transition-colors">
            C
          </div>
          <div class="flex flex-col">
            <span class="font-bold text-lg tracking-tight text-slate-900 leading-tight">
              {{ b.title }}
            </span>
            <span class="text-xs text-slate-500 font-medium">
              {{ b.category }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#highlights" class="hover:text-(--brand) transition-colors">Highlights</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-slate-900 bg-slate-100 hover:bg-slate-200 px-4 py-2.5 rounded-xl transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
          <UButton to="#contact" color="neutral" class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-xl shadow-xs transition-colors">
            Book Visit
          </UButton>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-xl text-slate-600 hover:text-slate-900 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-slate-100 bg-white px-4 pt-2 pb-6 space-y-3 shadow-lg">
        <a
          href="#about"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          About
        </a>
        <a
          href="#services"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Services
        </a>
        <a
          href="#highlights"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Highlights
        </a>
        <a
          href="#reviews"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Reviews
        </a>
        <a
          href="#location"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block px-3 py-2 rounded-lg text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          Contact
        </a>
        <div class="pt-2 flex flex-col gap-2">
          <a :href="`tel:${b.phone}`" class="flex items-center justify-center gap-2 w-full py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-semibold">
            <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
            <span>{{ b.phone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-28 bg-linear-to-b from-(--brand-soft) to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white text-(--brand-ink) font-medium text-xs sm:text-sm shadow-xs border border-cyan-100">
                <UIcon name="i-lucide-star" class="w-4 h-4 text-amber-500 fill-amber-500" />
                <span>{{ b.review_rating }} / 5.0 rating from {{ b.review_count }} verified patient reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance leading-tight">
                Expert Dental Care & Radiant Smiles in Karachi
              </h1>

              <p class="text-lg text-slate-600 text-pretty max-w-2xl mx-auto lg:mx-0">
                Welcome to <strong class="font-semibold text-slate-900">{{ b.title }}</strong>. Located in Gulshan-e-Iqbal, we offer professional dental treatments including teeth whitening, dental implants, scaling, and polishing in a calm, modern environment.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton to="#contact" class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-8 py-4 rounded-xl shadow-md transition-all text-base flex items-center justify-center gap-2">
                  <UIcon name="i-lucide-calendar" class="w-5 h-5" />
                  <span>Book an Appointment</span>
                </UButton>
                <a :href="`tel:${b.phone}`" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-4 rounded-xl bg-white hover:bg-slate-50 text-slate-900 font-semibold border border-slate-200 transition-colors shadow-xs">
                  <UIcon name="i-lucide-phone-call" class="w-5 h-5 text-(--brand)" />
                  <span>Call {{ b.phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-slate-200/60 grid grid-cols-2 sm:grid-cols-3 gap-6 text-left max-w-xl mx-auto lg:mx-0">
                <div>
                  <span class="block text-2xl font-bold text-slate-900">{{ b.review_rating }}★</span>
                  <span class="text-xs text-slate-500 font-medium">Patient Satisfaction</span>
                </div>
                <div>
                  <span class="block text-2xl font-bold text-slate-900">3–10 PM</span>
                  <span class="text-xs text-slate-500 font-medium">Open Mon–Sat</span>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <span class="block text-2xl font-bold text-slate-900">Gulshan</span>
                  <span class="text-xs text-slate-500 font-medium">Block 13-C, Karachi</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 bg-linear-to-r from-cyan-500 to-blue-500 rounded-3xl opacity-20 blur-xl"></div>
                <div class="relative bg-white p-3 rounded-2xl shadow-xl border border-slate-100">
                  <img
                    :src="b.thumbnail"
                    alt="Cosmos Dental Solutions Clinic"
                    class="w-full h-[380px] object-cover rounded-xl"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div class="absolute bottom-6 left-6 right-6 bg-white/95 backdrop-blur-md p-4 rounded-xl shadow-lg border border-slate-100 flex items-center justify-between">
                    <div class="flex items-center gap-3">
                      <div class="w-10 h-10 rounded-full bg-emerald-100 text-emerald-700 flex items-center justify-center font-bold">
                        ✓
                      </div>
                      <div>
                        <p class="text-xs font-bold text-slate-900">Wheelchair Accessible</p>
                        <p class="text-xs text-slate-500">Maimoona Square, Ground Floor</p>
                      </div>
                    </div>
                    <UBadge color="neutral" class="bg-cyan-50 text-(--brand) font-semibold px-2.5 py-1">Verified</UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Stats -->
      <section id="highlights" class="py-12 bg-white border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-star" class="w-6 h-6 fill-(--brand)" />
              </div>
              <div>
                <span class="block text-xl font-bold text-slate-900">{{ b.review_rating }} / 5.0</span>
                <span class="text-xs text-slate-500 font-medium">Based on {{ b.review_count }} reviews</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xl font-bold text-slate-900">3:00 PM – 10:00 PM</span>
                <span class="text-xs text-slate-500 font-medium">Monday to Saturday</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xl font-bold text-slate-900">Gulshan-e-Iqbal</span>
                <span class="text-xs text-slate-500 font-medium">Block 13-C, Karachi</span>
              </div>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-100 flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-accessibility" class="w-6 h-6" />
              </div>
              <div>
                <span class="block text-xl font-bold text-slate-900">Accessible</span>
                <span class="text-xs text-slate-500 font-medium">Wheelchair friendly entrance</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">
                <span>About Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
                Dedicated to exceptional dental health and patient comfort
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                At <strong class="font-semibold text-slate-900">{{ b.title }}</strong>, patients frequently highlight our clean and well-equipped environment, calm chairside manner, and professional expertise. Whether you are seeking cosmetic improvements like teeth whitening or major procedures like dental implants, our practitioners explain each step clearly to ensure a comfortable and painless experience.
              </p>
              <div class="space-y-3 pt-2">
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    ✓
                  </div>
                  <p class="text-sm font-medium text-slate-700">Experienced specialists including Dr. Yumna Yahya, Dr. Sarosh, and Dr. Talal.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    ✓
                  </div>
                  <p class="text-sm font-medium text-slate-700">Thorough explanations prior to every procedure for total patient peace of mind.</p>
                </div>
                <div class="flex items-start gap-3">
                  <div class="w-6 h-6 rounded-full bg-cyan-100 text-(--brand) flex items-center justify-center shrink-0 mt-0.5">
                    ✓
                  </div>
                  <p class="text-sm font-medium text-slate-700">Convenient evening hours from 3 PM to 10 PM, Monday through Saturday.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="bg-white p-3 rounded-2xl shadow-sm border border-slate-200">
                  <img
                    src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&w=600&q=80"
                    alt="Dental care environment"
                    class="w-full h-48 object-cover rounded-xl"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
                <div class="bg-(--brand) p-6 rounded-2xl text-white space-y-2">
                  <span class="text-3xl font-bold">4.8★</span>
                  <p class="text-sm font-medium text-cyan-100">Average patient rating based on 33 verified Google reviews.</p>
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="bg-white p-6 rounded-2xl shadow-sm border border-slate-200 space-y-2">
                  <span class="text-sm font-bold text-(--brand)">Specialized Care</span>
                  <p class="text-xs text-slate-600 leading-relaxed">From cosmetic whitening to restorative implants and hair PRP treatments.</p>
                </div>
                <div class="bg-white p-3 rounded-2xl shadow-sm border border-slate-200">
                  <img
                    src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&w=600&q=80"
                    alt="Modern clinic equipment"
                    class="w-full h-48 object-cover rounded-xl"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Our Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Professional Dental & Clinical Treatments
            </h2>
            <p class="text-base text-slate-600">
              Delivered with precision and calm professionalism in a clean, well-equipped clinic environment.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
            <div v-for="(service, index) in servicesList" :key="index" class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-cyan-200 transition-all hover:shadow-lg space-y-4 group">
              <div class="w-12 h-12 rounded-xl bg-white text-(--brand) shadow-sm flex items-center justify-center group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">{{ service.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 bg-slate-50 border-y border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Why Choose Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Trusted by patients from across the region
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div v-for="(item, idx) in whyChooseUs" :key="idx" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 space-y-4">
              <div class="w-12 h-12 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center">
                <UIcon :name="item.icon" class="w-6 h-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">{{ item.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed">{{ item.description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Clinic & Patient Results
            </h2>
            <p class="text-base text-slate-600">
              A glimpse into our clean facility and successful patient transformations.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(imgUrl, index) in galleryImages" :key="index" class="overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 h-64 shadow-xs">
              <img
                :src="imgUrl"
                :alt="`Clinic and treatment photo ${index + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready for a healthier, brighter smile?
          </h2>
          <p class="text-cyan-100 max-w-2xl mx-auto text-base">
            Book your appointment today at Cosmos Dental Solutions in Gulshan-e-Iqbal, Karachi.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <UButton to="#contact" class="bg-white hover:bg-slate-100 text-(--brand) font-semibold px-8 py-4 rounded-xl shadow-md transition-colors text-base">
              Book Visit Now
            </UButton>
            <a :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 px-8 py-4 rounded-xl bg-cyan-700 hover:bg-cyan-800 text-white font-semibold transition-colors">
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>Call {{ b.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Patient Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected reviews from our patients
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-500 pt-2">
              <UIcon v-for="n in 5" :key="n" name="i-lucide-star" class="w-5 h-5 fill-amber-500" />
              <span class="text-slate-900 font-bold ml-2">{{ b.review_rating }} / 5.0</span>
              <span class="text-slate-500 font-medium">({{ b.review_count }} reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="(rev, idx) in b.user_reviews" :key="idx" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-200 flex flex-col justify-between space-y-6">
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar
                      :src="rev.ProfilePicture"
                      :alt="rev.Name"
                      size="md"
                    />
                    <div>
                      <h3 class="font-bold text-slate-900 text-sm">{{ rev.Name || 'Patient' }}</h3>
                      <p class="text-xs text-slate-500">{{ rev.published_at ? new Date(rev.published_at).toLocaleDateString() : rev.When }}</p>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="star in (rev.Rating || 5)" :key="star" name="i-lucide-star" class="w-4 h-4 fill-amber-500" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed line-clamp-6">
                  "{{ rev.text_original || rev.Description }}"
                </p>
              </div>

              <div v-if="Array.isArray(rev.Images) && rev.Images.length > 0" class="pt-2">
                <img :src="rev.Images[0]" alt="Review photo" class="w-full h-32 object-cover rounded-xl border border-slate-100" loading="lazy" referrerpolicy="no-referrer" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Opening Hours
            </h2>
            <p class="text-base text-slate-600">
              Visit us during our weekly operational hours.
            </p>
          </div>

          <div class="bg-slate-50 p-8 rounded-2xl border border-slate-200 shadow-sm">
            <div class="divide-y divide-slate-200">
              <div
                v-for="(times, day) in b.open_hours"
                :key="day"
                class="py-4 flex items-center justify-between text-sm"
                :class="{ 'font-bold text-(--brand)': currentDay === day }"
              >
                <div class="flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="currentDay === day" class="text-xs bg-cyan-100 text-(--brand-ink) px-2 py-0.5 rounded-full font-medium">Today</span>
                </div>
                <span class="text-slate-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Location</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Visit Our Clinic in Karachi
            </h2>
            <p class="text-base text-slate-600">
              {{ b.address }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-slate-200 shadow-sm">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-lg">Address</h3>
                  <p class="text-sm text-slate-600 mt-1 leading-relaxed">{{ b.address }}</p>
                </div>
              </div>

              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <h3 class="font-bold text-slate-900 text-lg">Phone</h3>
                  <a :href="`tel:${b.phone}`" class="text-sm text-(--brand) font-semibold hover:underline mt-1 block">{{ b.phone }}</a>
                </div>
              </div>

              <div v-if="b.link" class="pt-4">
                <a
                  :href="b.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="flex items-center justify-center gap-2 w-full py-3.5 px-4 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold transition-colors text-sm shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-slate-200 shadow-sm bg-white">
              <iframe
                title="Cosmos Dental Solutions Location Map"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600">
              Find answers to common questions about our dental clinic and services.
            </p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(faq, idx) in faqs"
              :key="idx"
              class="group bg-slate-50 border border-slate-200/80 rounded-2xl p-6 open:bg-white open:shadow-md transition-all"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>{{ faq.question }}</span>
                <span class="transition-transform group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed">
                {{ faq.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-slate-50 border-t border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) font-medium text-xs">Get in Touch</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Contact Us & Book Your Visit
            </h2>
            <p class="text-base text-slate-600">
              Reach out via phone or prepare an enquiry message directly through our contact form.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Contact Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-sm space-y-6">
                <h3 class="text-xl font-bold text-slate-900">Clinic Information</h3>
                
                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="text-xs text-slate-500 font-medium">Address</p>
                      <p class="text-sm font-semibold text-slate-900 mt-0.5">{{ b.address }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="text-xs text-slate-500 font-medium">Phone</p>
                      <a :href="`tel:${b.phone}`" class="text-sm font-semibold text-(--brand) hover:underline mt-0.5 block">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="w-10 h-10 rounded-xl bg-cyan-50 text-(--brand) flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="w-5 h-5" />
                    </div>
                    <div>
                      <p class="text-xs text-slate-500 font-medium">Hours</p>
                      <p class="text-sm font-semibold text-slate-900 mt-0.5">Mon–Sat: 3:00 PM – 10:00 PM</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>

                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="name" class="block text-sm font-semibold text-slate-700">Full Name <span class="text-red-500">*</span></label>
                      <input
                        type="text"
                        id="name"
                        v-model="formName"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="Your full name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-white"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-semibold text-slate-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="formEmail"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="your@email.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-white"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="block text-sm font-semibold text-slate-700">Phone Number (Optional)</label>
                    <input
                      type="tel"
                      id="phone"
                      v-model="formPhone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 ..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-white"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-semibold text-slate-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="formMessage"
                      required
                      maxlength="2000"
                      rows="4"
                      placeholder="Please let us know how we can help you..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-(--brand) text-sm bg-white"
                    ></textarea>
                  </div>

                  <div v-if="formStatus === 'error'" class="p-4 rounded-xl bg-red-50 text-red-700 text-sm font-medium" aria-live="polite">
                    {{ formErrorMsg }}
                  </div>

                  <div v-if="formStatus === 'success'" class="p-4 rounded-xl bg-emerald-50 text-emerald-700 text-sm font-medium" aria-live="polite">
                    Your email app should have opened. If it did not, please contact us directly at {{ b.phone }}.
                  </div>

                  <div class="space-y-3 pt-2">
                    <button
                      type="submit"
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold transition-colors shadow-sm disabled:opacity-50 text-base flex items-center justify-center gap-2"
                    >
                      <UIcon name="i-lucide-send" class="w-5 h-5" />
                      <span>Send Enquiry via Email App</span>
                    </button>
                    <p class="text-xs text-slate-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 pb-12 border-b border-slate-800">
          <div class="space-y-4">
            <span class="font-bold text-xl tracking-tight text-white block">{{ b.title }}</span>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental clinic providing expert care, teeth whitening, implants, and restorative treatments in Karachi.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm text-white uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#highlights" class="hover:text-white transition-colors">Highlights</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm text-white uppercase tracking-wider">Contact</h3>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li class="leading-relaxed">{{ b.address }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-bold text-sm text-white uppercase tracking-wider">Hours</h3>
            <p class="text-sm text-slate-400 leading-relaxed">
              Monday – Saturday<br />
              3:00 PM – 10:00 PM<br />
              Sunday: Closed
            </p>
          </div>
        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <p>Professional {{ b.category.toLowerCase() }} services.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a :href="`tel:${b.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 font-semibold text-sm">
        <UIcon name="i-lucide-phone" class="w-4 h-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm shadow-xs">
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>
