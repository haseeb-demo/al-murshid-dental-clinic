<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental care services in Karachi. Providing quality oral health care and dental treatments. Contact us to book your appointment.',
  ogTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  ogDescription: 'Professional dental care services in Karachi. Providing quality oral health care and dental treatments. Contact us to book your appointment.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  twitterDescription: 'Professional dental care services in Karachi. Providing quality oral health care and dental treatments. Contact us to book your appointment.'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

const navOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

function handleContactSubmit() {
  if (contactForm.value.website) return // Honeypot
  
  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    return
  }

  const mailto = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${encodeURIComponent(`Enquiry from ${name} via website`)}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #0891b2; --brand-dark: #0e7490; --brand-soft: #ecfeff; --brand-ink: #155e75;">
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <header class="sticky top-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="text-xl font-bold text-(--brand)">{{ b?.title || 'Clinic' }}</div>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#reviews" class="hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <UButton :to="`tel:${b?.phone}`" color="cyan" variant="solid" class="hidden md:flex">Call Now</UButton>
        <button class="md:hidden p-2" @click="navOpen = !navOpen" aria-label="Toggle menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <main id="main">
      <section class="max-w-7xl mx-auto px-4 py-20 text-center">
        <h1 class="text-5xl md:text-6xl font-extrabold tracking-tight mb-6">{{ b?.title || 'Professional Dental Care' }}</h1>
        <p class="text-xl text-gray-600 mb-10 max-w-2xl mx-auto">Providing high-quality dental care in {{ b?.complete_address?.city || 'Karachi' }}. Your oral health is our priority.</p>
        <div class="flex gap-4 justify-center">
          <UButton size="xl" :to="`tel:${b?.phone}`" icon="i-lucide-phone">Call Now</UButton>
          <UButton size="xl" variant="outline" to="#contact">Send Enquiry</UButton>
        </div>
      </section>

      <section id="about" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h2 class="text-3xl font-bold mb-6">Quality Dental Care</h2>
            <p class="text-gray-700 leading-relaxed mb-4">Welcome to {{ b?.title || 'our clinic' }}. We are dedicated to providing compassionate and professional dental treatments for patients of all ages in a clean, comfortable environment.</p>
            <p class="text-gray-700 leading-relaxed">Located in {{ b?.complete_address?.borough || b?.complete_address?.city || 'Karachi' }}, we prioritize your comfort and long-term oral health.</p>
          </div>
          <div class="rounded-2xl overflow-hidden shadow-xl aspect-video bg-gray-200">
            <img v-if="b?.thumbnail" :src="b.thumbnail" alt="Dental clinic facility" class="w-full h-full object-cover" referrerpolicy="no-referrer" loading="lazy" />
          </div>
        </div>
      </section>

      <section id="reviews" class="py-20 max-w-7xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12 text-center">Selected Reviews</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="(review, i) in (b?.user_reviews || []).slice(0, 3)" :key="i" class="p-6 border border-gray-200 rounded-2xl">
            <div class="flex items-center gap-2 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" />
              <div>
                <div class="font-bold text-sm">{{ review.Name }}</div>
                <div class="text-xs text-gray-500">{{ review.When }}</div>
              </div>
            </div>
            <div class="flex mb-4">
              <UIcon v-for="n in 5" :key="n" name="i-lucide-star" :class="n <= review.Rating ? 'text-yellow-400' : 'text-gray-200'" class="size-4" />
            </div>
            <p class="text-sm text-gray-600 line-clamp-4 italic">"Highly recommended dental service in the area."</p>
          </div>
        </div>
      </section>

      <section id="contact" class="py-20 bg-white">
        <div class="max-w-4xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" class="text-(--brand)" /> {{ b?.phone || 'Not available' }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" class="text-(--brand)" /> {{ b?.address || 'Karachi, Pakistan' }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-clock" class="text-(--brand)" /> Open 24 Hours</p>
            </div>
          </div>
          <form @submit.prevent="handleContactSubmit" class="space-y-4">
            <input type="text" name="website" tabindex="-1" class="hidden" v-model="contactForm.website" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contactForm.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input type="email" v-model="contactForm.email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contactForm.message" required class="w-full p-2 border rounded-md h-32" />
            </div>
            <p class="text-xs text-gray-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" size="lg" class="w-full justify-center">Submit Message</UButton>
            <div v-if="formStatus === 'success'" class="text-sm text-green-600">Your email app should have opened.</div>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-gray-50 border-t py-12 text-center text-sm text-gray-600">
      <p class="font-bold text-gray-900 mb-2">{{ b?.title || 'Clinic' }}</p>
      <p>&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
    </footer>

    <div class="md:hidden fixed bottom-0 left-0 right-0 p-4 bg-white border-t flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <UButton :to="`tel:${b?.phone}`" class="flex-1 justify-center" size="lg">Call Now</UButton>
      <UButton to="#contact" variant="outline" class="flex-1 justify-center" size="lg">Contact</UButton>
    </div>
  </div>
</template>

<style scoped>
html { scroll-behavior: smooth; }
</style>
