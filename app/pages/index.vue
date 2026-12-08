<script setup lang="ts">
import { ref, computed, onMounted } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  "longitude": 67.0671875,
  "input_id": "3bb6ed7f-519f-4b69-9266-caa9dd2b9d6f",
  "link": "https://www.google.com/maps/place/Dr.Sadaf+Tooth-Care/data=!4m7!3m6!1s0x3eb33f55cd1d8063:0xaf7af67a2f3c5932!8m2!3d24.8559375!4d67.0671875!16s%2Fg%2F11rvd5vb1z!19sChIJY4AdzVU_sz4RMlk8L3r2eq8?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  "cid": "12644689908435015986",
  "title": "Dr.Sadaf Tooth-Care",
  "categories": [
    "Dental clinic"
  ],
  "category": "Dental clinic",
  "address": "V348+9V2 Dr.Sadaf Tooth-Care, Dental clinic at PECHS Hospital(Ashiyana Clinics, across Railway line, next to NIBD Hospital, Block 6 P.E.C.H.S., Karachi, Pakistan",
  "open_hours": {
    "Friday": [
      "12–4 PM"
    ],
    "Monday": [
      "12–4 PM"
    ],
    "Saturday": [
      "12–4 PM"
    ],
    "Sunday": [
      "Closed"
    ],
    "Thursday": [
      "12–4 PM"
    ],
    "Tuesday": [
      "12–4 PM"
    ],
    "Wednesday": [
      "12–4 PM"
    ]
  },
  "popular_times": {},
  "web_site": "",
  "phone": "+92 315 2054583",
  "plus_code": "",
  "review_count": 14,
  "review_rating": 4.5,
  "reviews_per_rating": {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 3,
    "5": 10
  },
  "latitude": 24.8559375,
  "longtitude": 67.0671875,
  "status": "",
  "description": "",
  "reviews_link": "",
  "thumbnail": "https://lh3.googleusercontent.com/grass-cs/AABkmLf3dBr6Rv6d5aTOK4PZn0dTpZ4_lF78GQJbcZ4wqvZAZ1XXq4wfylENQZKAIsf-aDiJgz67JT7EEV5eb_iAurDhRQCuDgl8N7fPDW-_rBBQUqtUeabzOH66HNmo7K5WGneknNlLuw=w408-h408-k-no",
  "timezone": "Asia/Karachi",
  "price_range": "",
  "data_id": "0x3eb33f55cd1d8063:0xaf7af67a2f3c5932",
  "street_view_url": "",
  "place_id": "ChIJY4AdzVU_sz4RMlk8L3r2eq8",
  "images": [],
  "reservations": null,
  "order_online": null,
  "menu": {
    "link": "",
    "source": ""
  },
  "owner": {
    "id": "114597629574956084890",
    "name": "Dr.Sadaf Tooth-Care (Owner)",
    "link": "https://www.google.com/maps/contrib/114597629574956084890"
  },
  "complete_address": {
    "borough": "Block 6 P.E.C.H.S.",
    "street": "V348+9V2 Dental clinic at PECHS Hospital(Ashiyana Clinics, across Railway line, next to NIBD Hospital",
    "city": "Karachi",
    "postal_code": "",
    "state": "",
    "country": "PK"
  },
  "credit_cards_accepted": null,
  "about": null,
  "user_reviews": [
    {
      "Name": "Asma Talib",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocJtRsKWdq8eXACqqKUH22c1jvsiXlxTANU3YN84NwNdfMVgkA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "I got my root canal treatment done by Dr Sadaf . She is very professional and expert in her skills. She was very kind to have me multiple sittings due to pain management. She was as well guiding along the procedure. I was very comfortable during this procedure. I highly recommend her services.",
      "Images": null,
      "When": "11 months ago",
      "review_id": "Ci9DQUlRQUNvZENodHljRjlvT2pkNlJFNTNja1ExVFU5RVJYTmpUbHBTTld4T2EyYxAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/103642903435416545536/reviews?hl=en-US",
      "posted_at_unix_micros": 1765470419832117,
      "updated_at_unix_micros": 1765470419832117,
      "language": "en",
      "translated_lang": "",
      "text_original": "I got my root canal treatment done by Dr Sadaf . She is very professional and expert in her skills. She was very kind to have me multiple sittings due to pain management. She was as well guiding along the procedure. I was very comfortable during this procedure. I highly recommend her services.",
      "text_translated": "",
      "published_at": "2025-12-11T16:26:59.832117Z"
    },
    {
      "Name": "Saman Khalid",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUWPWMZCivFv2u5QheczJf106fpxlsvN1mPsKQ-OIWQoils8aDePw=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Extremely content with Dr. sadaf's care in diagnosis and treatment. I got a wisdom tooth removed two years ago and this year another wisdom tooth was bothering me. But she had a look and she \"trimmed\" it. There was no need to extract the tooth, and just by trimming it, my pain resolved, as the tooth had been cutting into my cheek. Highly recommend her for all dentistry issues.\n\nI also got my son's dental work done by her. He was very nervous but the time and care she put in throughout the process made it so easy and her rates are so reasonable!!",
      "Images": null,
      "When": "a year ago",
      "review_id": "ChdDSUhNMG9nS0VJQ0FnTUNncElhWi13RRAB",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/115747023693986204605/reviews?hl=en-US",
      "posted_at_unix_micros": 1739522011764345,
      "updated_at_unix_micros": 1739522988395789,
      "language": "en",
      "translated_lang": "",
      "text_original": "Extremely content with Dr. sadaf's care in diagnosis and treatment. I got a wisdom tooth removed two years ago and this year another wisdom tooth was bothering me. But she had a look and she \"trimmed\" it. There was no need to extract the tooth, and just by trimming it, my pain resolved, as the tooth had been cutting into my cheek. Highly recommend her for all dentistry issues.\n\nI also got my son's dental work done by her. He was very nervous but the time and care she put in throughout the process made it so easy and her rates are so reasonable!!",
      "text_translated": "",
      "published_at": "2025-02-14T08:33:31.764345Z"
    },
    {
      "Name": "Muhammad Hassan",
      "ProfilePicture": "https://lh3.googleusercontent.com/a-/ALV-UjUbi-1qM4kh8ThvzIcr8S0sxtBjfbdcc2I1RwV8UtH4cmbFXdjr=s120-c-rp-mo-ba12-br100",
      "Rating": 5,
      "Description": "I am writing to express my gratitude to Dr. Sadaf the care you provided during my root canal procedure and the scaling and polishing. Thanks to your expertise my teeth now look amazing. I am truly thankful for your impact on my oral health.\n\nYour dedication to your profession is evident, through the care you provide. Your kindness and genuine concern have made the entire experience more comfortable and reassuring. I sincerely appreciate your professionalism and the outstanding results.\n\nI definitely recommend her for your dental treatments and health. Best of luck Dr. Sadaf for your dental journey and a kind human.",
      "Images": [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcJrYdPpLlZAYdvWR059G2Iz7idhpGEnhUTPlBYUTuUoezO_QuX6-nbmntUOXqssJBvV2_o-IexXWXrWZQh2wA5-p1xETsVowhy-zbGWF6NEjABkJJ0wHm4odsVtIhlEylxrvR5dQ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfH89yFB-iwbwZVdHuck79iGCHzD6KCM0r64TnYBShyEPiBpexJloVguj10fHNqrBMDinQeSFgr8XMeLjAwlYalffQgAqH4olHLkiWD1t8koHYDMu8LINdU2XyFPFlTb7BYe5uH=k-no"
      ],
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSUR0N29lT2VREAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/109994989409804540219/reviews?hl=en-US",
      "posted_at_unix_micros": 1707067653107643,
      "updated_at_unix_micros": 1707067953859929,
      "language": "en",
      "translated_lang": "",
      "text_original": "I am writing to express my gratitude to Dr. Sadaf the care you provided during my root canal procedure and the scaling and polishing. Thanks to your expertise my teeth now look amazing. I am truly thankful for your impact on my oral health.\n\nYour dedication to your profession is evident, through the care you provide. Your kindness and genuine concern have made the entire experience more comfortable and reassuring. I sincerely appreciate your professionalism and the outstanding results.\n\nI definitely recommend her for your dental treatments and health. Best of luck Dr. Sadaf for your dental journey and a kind human.",
      "text_translated": "",
      "published_at": "2024-02-04T17:27:33.107643Z"
    },
    {
      "Name": "Farrukh Siddiqui",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLUo-r_WaVnIHMeSJamG0m0cECHa8jcIphobn04UYVIgXXx8A=s120-c-rp-mo-br100",
      "Rating": 4,
      "Description": "Nice experience. Dr sadaf cooperated with me as I am a chronic sinuses patient and get out of breath if lay down for a longer time so Dr complete the treatment standing. I installed bridge for six teeth and it have a satisfactory result.",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURYaUtIOFZBEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 4,
      "author_url": "https://www.google.com/maps/contrib/100285916510241476161/reviews?hl=en-US",
      "posted_at_unix_micros": 1729679416296902,
      "updated_at_unix_micros": 1729679416296902,
      "language": "en",
      "translated_lang": "",
      "text_original": "Nice experience. Dr sadaf cooperated with me as I am a chronic sinuses patient and get out of breath if lay down for a longer time so Dr complete the treatment standing. I installed bridge for six teeth and it have a satisfactory result.",
      "text_translated": "",
      "published_at": "2024-10-23T10:30:16.296902Z"
    },
    {
      "Name": "Kashif Farman",
      "ProfilePicture": "https://lh3.googleusercontent.com/a/ACg8ocLdjKA6FpLHitL4jjuL17bI1_kOGeMVFkavcidmx1Q6JCXnNA=s120-c-rp-mo-br100",
      "Rating": 5,
      "Description": "Today, i visited dr Sadaf tooth Care for teeth scaling, and she did an excellent job. My experience was thoroughly satisfying. I wish dr.Sadaf continued success and prosprity.\nKashif Bhutto",
      "Images": null,
      "When": "2 years ago",
      "review_id": "ChZDSUhNMG9nS0VJQ0FnSURYXzRlekpnEAE",
      "source": "Google",
      "rating_scale": 5,
      "rating_float": 5,
      "author_url": "https://www.google.com/maps/contrib/112467335242831343578/reviews?hl=en-US",
      "posted_at_unix_micros": 1730476863536996,
      "updated_at_unix_micros": 1730476863536996,
      "language": "en",
      "translated_lang": "",
      "text_original": "Today, i visited dr Sadaf tooth Care for teeth scaling, and she did an excellent job. My experience was thoroughly satisfying. I wish dr.Sadaf continued success and prosprity.\nKashif Bhutto",
      "text_translated": "",
      "published_at": "2024-11-01T16:01:03.536996Z"
    }
  ],
  "user_reviews_extended": null,
  "emails": null
}

const b = computed(() => liveData.value || fallbackData)

const title = computed(() => b.value?.title || 'Dr. Sadaf Tooth-Care')
const category = computed(() => b.value?.category || 'Dental clinic')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')
const borough = computed(() => b.value?.complete_address?.borough || 'Block 6 P.E.C.H.S.')
const address = computed(() => b.value?.address || '')
const phone = computed(() => b.value?.phone || '')
const reviewRating = computed(() => b.value?.review_rating || 4.5)
const reviewCount = computed(() => b.value?.review_count || 14)

useSeoMeta({
  title: `${title.value} | ${category.value} in ${borough.value}, ${city.value}`,
  description: `Professional and patient-focused dental care in ${borough.value}, ${city.value}. Root canals, scaling, polishing, and expert restorative dentistry with Dr. Sadaf.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional and patient-focused dental care in ${borough.value}, ${city.value}. Expert treatments, gentle care, and patient-first consultations.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional and patient-focused dental care in ${borough.value}, ${city.value}.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()]
})

const allReviews = computed(() => {
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  const extended = Array.isArray(b.value?.user_reviews_extended) ? b.value.user_reviews_extended : []
  const combined = [...reviews, ...extended]
  const map = new Map()
  for (const r of combined) {
    if (r && r.review_id && (r.text_original || r.Description)) {
      map.set(r.review_id, r)
    }
  }
  return Array.from(map.values()).slice(0, 6)
})

const reviewPhotos = computed(() => {
  const photos: string[] = []
  const reviews = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  for (const r of reviews) {
    if (Array.isArray(r?.Images)) {
      for (const img of r.Images) {
        if (typeof img === 'string' && img) {
          photos.push(img)
        }
      }
    }
  }
  if (b.value?.thumbnail) {
    photos.unshift(b.value.thumbnail)
  }
  return photos.slice(0, 6)
})

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

function handleContactSubmit() {
  if (contactForm.value.website) {
    // Honeypot tripped, silent success
    formStatus.value = 'success'
    formMessage.value = 'Your message has been noted.'
    return
  }

  const name = contactForm.value.name.trim()
  const email = contactForm.value.email.trim()
  const message = contactForm.value.message.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  formStatus.value = 'sending'
  const recipient = 'info@drsadaftoothcare.example'
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${phone.value || recipient}.`
}

const faqs = [
  {
    q: 'What are your operating hours?',
    a: 'We are open Monday through Saturday from 12:00 PM to 4:00 PM. We are closed on Sundays.'
  },
  {
    q: 'Do I need to schedule an appointment in advance?',
    a: 'Yes, booking an appointment helps us manage your time and ensure dedicated care for pain management and treatments.'
  },
  {
    q: 'Where is the clinic located?',
    a: `We are located at ${address.value || 'PECHS Hospital, Block 6 P.E.C.H.S., Karachi'}.`
  },
  {
    q: 'What types of dental services are available?',
    a: 'We provide professional restorative and preventative care including root canal treatments, scaling and polishing, dental bridges, and specialized conservative pain management.'
  }
]
</script>

<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 antialiased selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;">
    
    <!-- Skip link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-800">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg">
            DS
          </div>
          <div>
            <span class="font-bold text-lg text-slate-900 block leading-tight">{{ title }}</span>
            <span class="text-xs text-slate-500 font-medium">{{ category }}</span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-teal-700 transition-colors">Hours</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="phone" :href="`tel:${phone}`" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm hover:bg-teal-100 transition-colors">
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs">
            <span>Book Consultation</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 transition-colors"
          aria-label="Toggle Menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-slate-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          Services
        </a>
        <a 
          href="#reviews" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          Reviews
        </a>
        <a 
          href="#hours" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          Hours
        </a>
        <a 
          href="#location" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          Location
        </a>
        <a 
          href="#faq" 
          @click="mobileMenuOpen = false"
          class="block py-2 text-base font-medium text-slate-700 hover:text-teal-700"
        >
          FAQ
        </a>
        <div class="pt-3 border-t border-slate-100 flex flex-col gap-2">
          <a 
            v-if="phone" 
            :href="`tel:${phone}`"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-semibold text-sm"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4" />
            <span>{{ phone }}</span>
          </a>
          <a 
            href="#contact" 
            @click="mobileMenuOpen = false"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm"
          >
            <span>Book Consultation</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-16 pb-20 md:pt-24 md:pb-32 overflow-hidden bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide">
                <UIcon name="i-lucide-shield-check" class="w-4 h-4" />
                <span>{{ category }} in {{ borough }}, {{ city }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-slate-900 text-balance">
                Gentle, Expert Dental Care Tailored For You
              </h1>

              <p class="text-lg text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Experience meticulous dental care, patient-focused pain management, and specialized restorative treatments with Dr. Sadaf in a comforting and professional environment.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a 
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-(--brand) text-white font-semibold shadow-md hover:bg-(--brand-dark) transition-colors text-base"
                >
                  <span>Book an Appointment</span>
                  <UIcon name="i-lucide-arrow-right" class="w-5 h-5" />
                </a>
                
                <a 
                  v-if="phone"
                  :href="`tel:${phone}`"
                  class="inline-flex items-center justify-center gap-2 px-7 py-4 rounded-xl bg-slate-100 text-slate-800 font-semibold hover:bg-slate-200 transition-colors text-base"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 text-teal-700" />
                  <span>Call {{ phone }}</span>
                </a>
              </div>

              <div class="pt-6 border-t border-slate-100 flex items-center gap-6">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
                </div>
                <div>
                  <div class="text-sm font-bold text-slate-900">
                    {{ reviewRating }} out of 5 stars
                  </div>
                  <div class="text-xs text-slate-500 font-medium">
                    Based on {{ reviewCount }} verified patient reviews
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-gradient-to-tr from-teal-100 to-teal-50 rounded-3xl -z-10 transform rotate-1"></div>
                <div class="aspect-4/3 sm:aspect-square rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-slate-100">
                  <img 
                    v-if="b?.thumbnail"
                    :src="b.thumbnail"
                    :alt="title"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                    @error="($event.target as HTMLElement).style.display = 'none'"
                  />
                  <div v-else class="w-full h-full flex items-center justify-center text-teal-800 bg-(--brand-soft)">
                    <UIcon name="i-lucide-activity" class="w-16 h-16 opacity-50" />
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-slate-200 bg-slate-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Location</div>
                <div class="text-sm font-bold text-slate-900">{{ borough }}, {{ city }}</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-clock" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Hours</div>
                <div class="text-sm font-bold text-slate-900">Mon - Sat: 12 PM - 4 PM</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-award" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Rating</div>
                <div class="text-sm font-bold text-slate-900">{{ reviewRating }} / 5.0 ({{ reviewCount }} reviews)</div>
              </div>
            </div>

            <div class="flex items-center justify-center md:justify-start gap-4">
              <div class="w-12 h-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                <UIcon name="i-lucide-heart-handshake" class="w-6 h-6" />
              </div>
              <div>
                <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Care Style</div>
                <div class="text-sm font-bold text-slate-900">Patient-First Approach</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold">
                <span>About the Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900 text-balance">
                Dedicated Dental Excellence & Pain Management
              </h2>
              <p class="text-base text-slate-600 leading-relaxed">
                At Dr. Sadaf Tooth-Care, patient comfort is our highest priority. Located in {{ borough }}, {{ city }}, our clinic is recognized by patients for gentle restorative procedures, expert root canal treatments, thoughtful diagnosis, and careful attention to patient anxiety and pain management.
              </p>
              <p class="text-base text-slate-600 leading-relaxed">
                Whether you require routine dental scaling and polishing, complex restorative care, or conservative wisdom tooth management, Dr. Sadaf ensures every procedure is handled with meticulous expertise and genuine kindness.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="font-bold text-slate-900 text-lg mb-1">Expert Skill</div>
                  <div class="text-sm text-slate-600">Precise diagnosis and gentle clinical execution.</div>
                </div>
                <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                  <div class="font-bold text-slate-900 text-lg mb-1">Patient Comfort</div>
                  <div class="text-sm text-slate-600">Special attention to nervous patients and pain control.</div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-teal-50 border border-teal-100 rounded-3xl p-8 sm:p-10 space-y-6">
                <h3 class="text-2xl font-bold text-slate-900">Why Patients Recommend Us</h3>
                <ul class="space-y-4">
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-600 text-white flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <strong class="text-slate-900 font-semibold block">Comfort-First Multi-Sitting Care</strong>
                      <span class="text-sm text-slate-600">Thoughtful pacing for pain management during long treatments like root canals.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-600 text-white flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <strong class="text-slate-900 font-semibold block">Conservative Interventions</strong>
                      <span class="text-sm text-slate-600">Opting for conservative solutions such as trimming when extraction is unnecessary.</span>
                    </div>
                  </li>
                  <li class="flex items-start gap-3">
                    <div class="w-6 h-6 rounded-full bg-teal-600 text-white flex items-center justify-center shrink-0 mt-0.5">
                      <UIcon name="i-lucide-check" class="w-4 h-4" />
                    </div>
                    <div>
                      <strong class="text-slate-900 font-semibold block">Family Friendly</strong>
                      <span class="text-sm text-slate-600">Patient care tailored to nervous family members with reassuring explanations throughout.</span>
                    </div>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Clinical Services</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Professional Dental Treatments Offered
            </h2>
            <p class="text-base text-slate-600">
              Our practice provides specialized dental care grounded in verified patient experiences and clinical expertise.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-activity" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Root Canal Treatments</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Expert root canal procedures performed with careful attention to pain management, multiple sittings when needed, and reassuring guidance throughout.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Scaling & Polishing</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Thorough professional teeth cleaning to eliminate plaque, safeguard your oral health, and leave your teeth looking immaculate and bright.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-4">
              <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="w-6 h-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900">Restorative & Conservative Care</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                Specialized dental bridge installations and conservative interventions such as tooth trimming to resolve discomfort without unnecessary extractions.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="reviewPhotos.length >= 3" class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Gallery</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Clinic & Patient Shared Photos
            </h2>
            <p class="text-base text-slate-600">
              Real images shared by patients and our clinic environment.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in reviewPhotos" 
              :key="idx" 
              class="aspect-4/3 rounded-2xl overflow-hidden border border-slate-200 bg-slate-100 shadow-xs"
            >
              <img 
                :src="img" 
                :alt="`Clinic and patient photo ${idx + 1}`"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                referrerpolicy="no-referrer"
                @error="($event.target as HTMLElement).style.display = 'none'"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-20 bg-teal-900 text-white text-center">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight">
            Ready for a comfortable and professional dental visit?
          </h2>
          <p class="text-teal-100 text-lg max-w-2xl mx-auto">
            Book your consultation with Dr. Sadaf today or reach out directly by phone.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a 
              href="#contact"
              class="px-8 py-4 rounded-xl bg-white text-teal-900 font-bold hover:bg-teal-50 transition-colors shadow-md text-base"
            >
              Book an Appointment
            </a>
            <a 
              v-if="phone"
              :href="`tel:${phone}`"
              class="px-8 py-4 rounded-xl bg-teal-800 text-white font-bold hover:bg-teal-700 transition-colors border border-teal-700 text-base flex items-center gap-2"
            >
              <UIcon name="i-lucide-phone" class="w-5 h-5" />
              <span>{{ phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Testimonials</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Selected Reviews from Our Patients
            </h2>
            <div class="flex items-center justify-center gap-2 pt-2">
              <div class="flex items-center text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" />
              </div>
              <span class="font-bold text-slate-900">{{ reviewRating }} / 5.0</span>
              <span class="text-slate-500 font-medium">({{ reviewCount }} verified reviews)</span>
            </div>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="review in allReviews" 
              :key="review.review_id"
              class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in (review.Rating || 5)" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" />
                  </div>
                  <span class="text-xs text-slate-400 font-medium">{{ review.When }}</span>
                </div>
                <p class="text-sm text-slate-700 leading-relaxed italic">
                  "{{ review.text_original || review.Description }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name || 'Patient'"
                  class="w-10 h-10 rounded-full object-cover"
                  referrerpolicy="no-referrer"
                  @error="($event.target as HTMLElement).style.display = 'none'"
                />
                <div v-else class="w-10 h-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center text-sm">
                  {{ (review.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <div class="font-bold text-sm text-slate-900">{{ review.Name || 'Verified Patient' }}</div>
                  <div class="text-xs text-slate-500">Google Review</div>
                </div>
              </div>
            </div>
          </div>
          <div v-else class="text-center text-slate-500">
            No patient reviews available at the moment.
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Schedule</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Opening Hours
            </h2>
            <p class="text-base text-slate-600">
              Plan your visit according to our weekly clinic schedule.
            </p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div 
              v-for="(times, day) in (b?.open_hours || {})" 
              :key="day"
              class="flex items-center justify-between px-6 py-4 border-b border-slate-200 last:border-b-0"
              :class="{ 'bg-teal-50/60 font-semibold': day === todayName }"
            >
              <div class="flex items-center gap-3">
                <span class="text-slate-900">{{ day }}</span>
                <span v-if="day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-teal-600 text-white font-medium">Today</span>
              </div>
              <div class="text-slate-600 font-medium">
                {{ Array.isArray(times) ? times.join(', ') : times }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Location</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Visit Our Clinic
            </h2>
            <p class="text-base text-slate-600">
              Conveniently located in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                </div>
                <div>
                  <div class="font-bold text-slate-900 text-lg mb-1">Clinic Address</div>
                  <div class="text-sm text-slate-600 leading-relaxed">{{ address }}</div>
                </div>
              </div>

              <div v-if="phone" class="flex items-start gap-4 pt-4 border-t border-slate-100">
                <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                  <UIcon name="i-lucide-phone" class="w-6 h-6" />
                </div>
                <div>
                  <div class="font-bold text-slate-900 text-lg mb-1">Phone Number</div>
                  <a :href="`tel:${phone}`" class="text-sm text-teal-700 font-semibold hover:underline">{{ phone }}</a>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  v-if="b?.link" 
                  :href="b.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="w-4 h-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="aspect-16/9 rounded-2xl overflow-hidden border border-slate-200 shadow-xs bg-white">
                <iframe 
                  v-if="b?.latitude && b?.longitude"
                  class="w-full h-full border-0"
                  loading="lazy"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex items-center justify-center text-slate-400 bg-slate-100">
                  Map coordinates unavailable
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">FAQ</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Frequently Asked Questions
            </h2>
            <p class="text-base text-slate-600">
              Find answers to common questions about our dental services and hours.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(faq, index) in faqs" 
              :key="index"
              class="group bg-slate-50 border border-slate-200 rounded-2xl p-6 open:bg-teal-50/40 transition-colors"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-lg list-none">
                <span>{{ faq.q }}</span>
                <span class="transition-transform group-open:rotate-180 text-slate-500">
                  <UIcon name="i-lucide-chevron-down" class="w-5 h-5" />
                </span>
              </summary>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-teal-800 bg-(--brand-soft) px-3 py-1 rounded-full">Contact Us</span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-slate-900">
              Get in Touch with Dr. Sadaf Tooth-Care
            </h2>
            <p class="text-base text-slate-600">
              Send us a message or contact us directly to schedule your appointment.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-8 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-2xl font-bold text-slate-900">Contact Information</h3>
              
              <div class="space-y-6">
                <div v-if="phone" class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Phone</div>
                    <a :href="`tel:${phone}`" class="text-base font-bold text-slate-900 hover:text-teal-700">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Address</div>
                    <div class="text-base font-bold text-slate-900">{{ address }}</div>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-12 h-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-clock" class="w-6 h-6" />
                  </div>
                  <div>
                    <div class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Hours</div>
                    <div class="text-base font-bold text-slate-900">Monday - Saturday: 12:00 PM – 4:00 PM</div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-white p-8 sm:p-10 rounded-2xl border border-slate-200 shadow-xs">
              <h3 class="text-2xl font-bold text-slate-900 mb-6">Send an Enquiry</h3>
              
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-sm font-bold text-slate-900 mb-2">Full Name *</label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-base"
                    placeholder="Enter your full name"
                  />
                </div>

                <div>
                  <label for="email" class="block text-sm font-bold text-slate-900 mb-2">Email Address *</label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="contactForm.email" 
                    required 
                    maxlength="254"
                    autocomplete="email"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-base"
                    placeholder="Enter your email address"
                  />
                </div>

                <div>
                  <label for="phone_input" class="block text-sm font-bold text-slate-900 mb-2">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone_input" 
                    v-model="contactForm.phone" 
                    maxlength="30"
                    autocomplete="tel"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-base"
                    placeholder="Enter your phone number"
                  />
                </div>

                <div>
                  <label for="message" class="block text-sm font-bold text-slate-900 mb-2">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    maxlength="2000"
                    rows="4"
                    class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 text-slate-900 text-base"
                    placeholder="How can we help you with your dental care?"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-4 rounded-xl bg-(--brand) text-white font-bold text-base hover:bg-(--brand-dark) transition-colors shadow-md disabled:opacity-50"
                  >
                    <span>{{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry' }}</span>
                  </button>
                  <p class="text-xs text-slate-500 mt-3 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-900 border border-teal-200'">
                  {{ formMessage }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-10">
          <div class="space-y-4">
            <div class="flex items-center gap-3">
              <div class="w-10 h-10 rounded-xl bg-teal-800 text-white flex items-center justify-center font-bold text-lg">
                DS
              </div>
              <span class="font-bold text-lg text-white block">{{ title }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed">
              Professional dental clinic providing expert restorative care, scaling, and compassionate patient pain management in {{ borough }}, {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-white text-base">Quick Links</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-white text-base">Contact Details</h4>
            <ul class="space-y-2 text-sm text-slate-400">
              <li v-if="phone"><a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a></li>
              <li class="leading-relaxed">{{ address }}</li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="font-bold text-white text-base">Opening Hours</h4>
            <p class="text-sm text-slate-400">
              Monday – Saturday<br />
              12:00 PM – 4:00 PM<br />
              Sunday: Closed
            </p>
          </div>
        </div>

        <div class="pt-12 mt-12 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <div>
            &copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.
          </div>
          <div>
            {{ category }} in {{ city }}, Pakistan
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="phone"
        :href="`tel:${phone}`"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand-soft) text-(--brand-ink) font-bold text-sm"
      >
        <UIcon name="i-lucide-phone" class="w-4 h-4" />
        <span>Call</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="w-4 h-4" />
        <span>Book</span>
      </a>
    </div>

  </div>
</template>
