<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

const title = computed(() => `${b.value?.title || 'Clinic'} | ${b.value?.category || 'Aesthetics & Dentistry'} in ${b.value?.complete_address?.city || 'Karachi'}`)
const description = computed(() => `Visit ${b.value?.title || 'our clinic'} in ${b.value?.complete_address?.city || 'Karachi'} for professional aesthetics and dental care. Rated ${b.value?.review_rating || 4.6} stars by our patients.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Helpers
function cleanString(val: unknown): string {
  return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : ''
}

// State
const mobileMenuOpen = ref(false)
const today = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  today.value = days[new Date().getDay()]
})

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@musk.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #6366f1; --brand-dark: #4f46e5; --brand-soft: #eef2ff; --brand-ink: #312e81;">
    <a href="#main" class="sr-only">Skip to content</a>
    
    <nav class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <span class="font-bold text-xl tracking-tight text-slate-900">{{ b?.title }}</span>
        
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="bg-(--brand) text-white px-5 py-2.5 rounded-full text-sm font-semibold hover:bg-(--brand-dark) transition">Book Appointment</a>
        </div>
        
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Toggle menu" :aria-expanded="mobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </div>
      
      <div v-if="mobileMenuOpen" class="md:hidden bg-white border-t p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="mobileMenuOpen = false" class="text-lg font-medium p-2">{{ link.name }}</a>
      </div>
    </nav>

    <main id="main">
      <header class="relative bg-(--brand-soft) py-24 px-4 text-center">
        <div class="max-w-3xl mx-auto">
          <UBadge v-if="b?.category" color="indigo" variant="subtle" class="mb-4">{{ b.category }}</UBadge>
          <h1 class="text-5xl md:text-6xl font-extrabold text-slate-900 tracking-tight mb-6">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-10 text-balance">Providing professional aesthetics and dental care services in the heart of Karachi.</p>
          <div class="flex gap-4 justify-center">
            <a href="#contact" class="bg-(--brand) text-white px-8 py-3 rounded-full font-semibold hover:bg-(--brand-dark)">Book Now</a>
            <a :href="`tel:${b?.phone}`" class="bg-white text-slate-900 px-8 py-3 rounded-full font-semibold border border-slate-200 hover:border-slate-300">Call Clinic</a>
          </div>
        </div>
      </header>

      <section id="about" class="py-24 px-4 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">About Us</h2>
        <p class="text-lg text-slate-600 leading-relaxed">
          {{ b?.title }} offers a specialized range of skin care and dental treatments designed for your comfort and wellness. Our clinic, located in DHA Phase 6, is committed to providing modern care with a professional touch.
        </p>
      </section>

      <section id="reviews" class="py-24 px-4 bg-slate-50">
        <div class="max-w-7xl mx-auto">
          <h2 class="text-3xl font-bold mb-12 text-center">Selected reviews</h2>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="rev in (b?.user_reviews?.slice(0, 6) || [])" :key="rev.review_id" class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm">
              <div class="flex items-center gap-4 mb-4">
                <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="md" />
                <div>
                  <p class="font-semibold">{{ rev.Name }}</p>
                  <p class="text-xs text-slate-500">{{ rev.When }}</p>
                </div>
              </div>
              <p class="text-slate-600 italic line-clamp-4">"{{ rev.Description }}"</p>
            </div>
          </div>
        </div>
      </section>

      <section id="location" class="py-24 px-4 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-8">Location & Hours</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div>
            <p class="text-lg font-medium mb-2">Visit Us</p>
            <p class="text-slate-600 mb-6">{{ b?.address }}</p>
            <a :href="b?.link" target="_blank" rel="noopener" class="text-(--brand) font-semibold hover:underline">Get Directions</a>
          </div>
          <div>
            <p class="text-lg font-medium mb-4">Opening Hours</p>
            <div class="space-y-2">
              <div v-for="(hours, day) in b?.open_hours" :key="day" class="flex justify-between" :class="day === today ? 'font-bold text-(--brand)' : 'text-slate-600'">
                <span>{{ day }}</span>
                <span>{{ hours.join(', ') }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 px-4 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <p class="text-slate-600 mb-8">Have a question or want to book an appointment? Get in touch and we'll be happy to assist you.</p>
            <ul class="space-y-4">
              <li class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone }}</li>
            </ul>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border border-slate-200 rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border border-slate-200 rounded-md" />
            </div>
            <div class="mb-4">
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required rows="4" class="w-full p-2 border border-slate-200 rounded-md"></textarea>
            </div>
            <input v-model="form.website" type="text" tabindex="-1" class="hidden" aria-hidden="true" />
            <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-3 rounded-md font-semibold hover:bg-(--brand-dark)">Send Enquiry</button>
            <p v-if="status === 'success'" class="mt-4 text-sm text-(--brand-ink)">Your email app should have opened. If it did not, contact us directly.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 px-4 text-center text-slate-500 text-sm">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${b?.phone}`" class="flex-1 bg-slate-900 text-white text-center py-3 rounded-full font-semibold">Call Now</a>
      <a :href="b?.link" class="flex-1 bg-(--brand) text-white text-center py-3 rounded-full font-semibold">Directions</a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
