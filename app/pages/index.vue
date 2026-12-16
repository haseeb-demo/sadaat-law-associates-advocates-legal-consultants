<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// SEO & Metadata
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// Data Source
const { data: b } = await useFetch('/api/info.json', { default: () => null })

// Helper Functions
const cleanString = (val: unknown): string => (typeof val === 'string' ? val.trim() : '')
const safeArray = <T>(val: unknown): T[] => (Array.isArray(val) ? (val as T[]) : [])
const bName = computed(() => cleanString(b.value?.title) || 'Legal Services')
const bAddress = computed(() => b.value?.complete_address)

// Open Graph Images (Mandatory Declarations)
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSeoMeta({
  title: `${bName.value} | Law Firm in Lahore`,
  description: `Professional legal consulting and advocacy services in Lahore. Trusted by clients for complex and simple cases. Contact ${bName.value} for legal expertise.`
})

// UI State
const mobileMenuOpen = ref(false)
const contactForm = ref({ name: '', email: '', phone: '', message: '' })
const formStatus = ref<'idle' | 'success' | 'error'>('idle')

const submitForm = () => {
  const { name, email, message } = contactForm.value
  if (!name || !email || !message) return
  
  const mailto = `mailto:${'legal@sadaatlaw.com'}?subject=${encodeURIComponent('Enquiry from ' + name + ' via the website')}&body=${encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${contactForm.value.phone}\n\nMessage:\n${message}`)}`
  window.location.href = mailto
  formStatus.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900" style="--brand: #1e3a8a; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e3a8a;">
    <!-- Navigation -->
    <header class="fixed top-0 inset-x-0 z-50 bg-white/90 backdrop-blur-sm border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight text-(--brand)">{{ bName }}</a>
        <div class="hidden md:flex items-center gap-8">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-medium hover:bg-(--brand-dark)">Contact Us</a>
        </div>
        <button class="md:hidden p-2" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Menu">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Hero -->
    <section id="hero" class="pt-32 pb-20 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto grid lg:grid-cols-2 gap-12 items-center">
      <div>
        <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 tracking-tight mb-6">Expert Legal Advocacy in Lahore</h1>
        <p class="text-xl text-gray-600 mb-8 text-balance">Professional and responsible legal consulting. From simple advice to complex litigation, we provide articulate and dedicated support for your legal matters.</p>
        <div class="flex flex-wrap gap-4">
          <a href="#contact" class="px-6 py-3 bg-(--brand) text-white rounded-md font-semibold hover:bg-(--brand-dark)">Book Consultation</a>
          <a href="tel:+923214435696" class="px-6 py-3 border border-gray-300 rounded-md font-semibold hover:bg-gray-50 text-(--brand-ink)">Call +92 321 4435696</a>
        </div>
      </div>
      <div class="rounded-2xl overflow-hidden shadow-2xl">
        <img src="https://images.unsplash.com/photo-1589829545856-d13d5540325d?q=80&w=1200" width="800" height="600" alt="Professional Law Office" referrerpolicy="no-referrer" class="w-full h-full object-cover">
      </div>
    </section>

    <!-- Highlights -->
    <section class="bg-(--brand-soft) py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid grid-cols-2 md:grid-cols-4 gap-8">
        <div class="text-center">
          <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_rating || '5.0' }}</div>
          <div class="text-sm text-gray-600">Client Rating</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-(--brand-ink)">{{ b?.review_count || '11' }}</div>
          <div class="text-sm text-gray-600">Verified Reviews</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-(--brand-ink)">Law</div>
          <div class="text-sm text-gray-600">Specialization</div>
        </div>
        <div class="text-center">
          <div class="text-3xl font-bold text-(--brand-ink)">Lahore</div>
          <div class="text-sm text-gray-600">Service Area</div>
        </div>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="py-20 max-w-4xl mx-auto px-4 text-center">
      <h2 class="text-3xl font-bold mb-8">Professional Legal Consultants</h2>
      <p class="text-lg text-gray-600 mb-6">SADAAT LAW ASSOCIATES is a dedicated team of advocates providing professional legal consulting services in Lahore. We are known for our frank approach, articulate advocacy, and responsibility in handling everything from simple legal queries to complex litigation.</p>
      <p class="text-lg text-gray-600">Our commitment is to reach the last mile for our clients, ensuring satisfaction and professional legal success.</p>
    </section>

    <!-- Reviews -->
    <section id="reviews" class="py-20 bg-gray-50">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <h2 class="text-3xl font-bold text-center mb-12">Client Feedback</h2>
        <div class="grid md:grid-cols-3 gap-8">
          <div v-for="review in safeArray(b?.user_reviews).slice(0, 3)" :key="review.review_id" class="bg-white p-6 rounded-lg shadow-sm border border-gray-100">
            <div class="flex items-center mb-4 gap-3">
              <img :src="review.ProfilePicture" class="size-10 rounded-full" alt="Reviewer">
              <div>
                <div class="font-bold text-sm">{{ review.Name }}</div>
                <div class="text-yellow-500 text-xs">★★★★★</div>
              </div>
            </div>
            <p class="text-gray-600 text-sm italic">"{{ review.text_original }}"</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid md:grid-cols-2 gap-16">
      <div>
        <h2 class="text-3xl font-bold mb-6">Contact Our Legal Team</h2>
        <p class="text-gray-600 mb-8">Reach out to discuss your case. Our offices are located in Jinnah Tower, Turner Road, Lahore. We are available Monday through Saturday.</p>
        <div class="space-y-4">
          <div class="flex items-center gap-3 text-gray-700">
            <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand)" />
            <span>{{ bAddress?.street }}, {{ bAddress?.city }}</span>
          </div>
          <div class="flex items-center gap-3 text-gray-700">
            <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
            <span>{{ b?.phone }}</span>
          </div>
        </div>
      </div>
      <div class="bg-white p-8 rounded-xl shadow-lg border border-gray-100">
        <form @submit.prevent="submitForm" class="space-y-4">
          <div>
            <label class="block text-sm font-medium mb-1">Your Name</label>
            <input v-model="contactForm.name" required class="w-full p-2 border border-gray-300 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input type="email" v-model="contactForm.email" required class="w-full p-2 border border-gray-300 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="contactForm.message" required class="w-full p-2 border border-gray-300 rounded-md h-32"></textarea>
          </div>
          <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md font-bold hover:bg-(--brand-dark)">Send Enquiry</button>
          <p class="text-xs text-gray-500 mt-2">This form opens your email app with your message ready to send.</p>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-gray-400 py-12 text-center">
      <div class="max-w-7xl mx-auto px-4">
        <div class="font-bold text-white mb-4">{{ bName }}</div>
        <p class="text-sm mb-4">Professional legal consultants and advocates providing quality legal services in Lahore, Pakistan.</p>
        <p class="text-xs">&copy; {{ new Date().getFullYear() }} All Rights Reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
