<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import logoFullImg from '@/assets/logo-gsi-full.png'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Beranda', href: '#beranda' },
  { name: 'Layanan', href: '#layanan' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Kontak', href: '#kontak' },
]

function handleScroll() {
  isScrolled.value = window.scrollY > 12
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false
  }
}

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <header
    class="fixed inset-x-0 top-0 z-50 bg-white/95 backdrop-blur-md border-b transition-[border-color,box-shadow] duration-200"
    :class="isScrolled ? 'border-stone-200 shadow-[0_4px_20px_rgba(16,24,39,0.06)]' : 'border-stone-200/75'"
  >
    <nav class="container-site h-[72px] flex items-center justify-between gap-6" aria-label="Navigasi utama">
      <!-- Official Full Company Logo -->
      <a
        href="#beranda"
        class="inline-flex items-center shrink-0 py-1"
        @click="closeMobileMenu"
        title="PT Golden Solution Indonesia"
      >
        <img
          :src="logoFullImg"
          alt="PT Golden Solution Indonesia"
          class="h-10 sm:h-12 w-auto object-contain"
          decoding="async"
          fetchpriority="high"
        />
      </a>

      <!-- Desktop Navigation -->
      <ul class="hidden md:flex items-center gap-1">
        <li v-for="link in navLinks" :key="link.name">
          <a
            :href="link.href"
            class="inline-flex items-center h-10 px-4 rounded-full text-[14.5px] font-medium text-slate-600 hover:text-navy-900 hover:bg-ivory-100 transition-colors"
          >
            {{ link.name }}
          </a>
        </li>
      </ul>

      <!-- Desktop Action -->
      <div class="hidden md:flex items-center">
        <a
          href="#konsultasi"
          class="inline-flex items-center justify-center h-10 px-5 rounded-full bg-navy-900 hover:bg-navy-800 text-white text-[14px] font-medium transition-colors"
        >
          Konsultasi
        </a>
      </div>

      <!-- Mobile Menu Button -->
      <button
        type="button"
        class="md:hidden inline-flex items-center justify-center w-10 h-10 rounded-full border border-stone-200 bg-ivory-50 text-navy-900 hover:bg-ivory-100 transition-colors cursor-pointer"
        @click="toggleMobileMenu"
        :aria-expanded="isMobileMenuOpen"
        aria-controls="mobile-nav-drawer"
        :aria-label="isMobileMenuOpen ? 'Tutup menu' : 'Buka menu'"
      >
        <svg v-if="!isMobileMenuOpen" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="3" y1="6" x2="21" y2="6"/>
          <line x1="3" y1="12" x2="21" y2="12"/>
          <line x1="3" y1="18" x2="21" y2="18"/>
        </svg>
        <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="18" y1="6" x2="6" y2="18"/>
          <line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </button>
    </nav>

    <!-- Mobile Drawer -->
    <div
      v-if="isMobileMenuOpen"
      id="mobile-nav-drawer"
      class="md:hidden bg-white border-t border-stone-200 shadow-lg"
      role="region"
      aria-label="Menu navigasi mobile"
    >
      <div class="container-site py-4 flex flex-col gap-3">
        <ul class="flex flex-col gap-1">
          <li v-for="link in navLinks" :key="link.name">
            <a
              :href="link.href"
              class="flex items-center h-11 px-3.5 rounded-xl text-[15px] font-medium text-navy-900 hover:bg-ivory-100 transition-colors"
              @click="closeMobileMenu"
            >
              {{ link.name }}
            </a>
          </li>
        </ul>

        <div class="pt-3 border-t border-stone-200 flex flex-col gap-1.5 text-[13.5px] text-slate-600 px-1">
          <a href="tel:+622126055968" class="hover:text-navy-900 tabular">(021) 26055968</a>
          <a href="mailto:sales@gsindonesia.com" class="hover:text-navy-900">sales@gsindonesia.com</a>
        </div>

        <a
          href="#konsultasi"
          class="btn-ink h-11 w-full text-[14px] mt-1"
          @click="closeMobileMenu"
        >
          Konsultasi produk
        </a>
      </div>
    </div>
  </header>
</template>
