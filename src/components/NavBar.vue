<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import logoFullImg from '@/assets/logo-gsi-full.png'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)
const activeSection = ref('beranda')

const navLinks = [
  { id: 'beranda', name: 'Beranda', href: '#beranda' },
  { id: 'layanan', name: 'Layanan', href: '#layanan' },
  { id: 'faq', name: 'FAQ', href: '#faq' },
  { id: 'kontak', name: 'Kontak', href: '#kontak' },
]

let clickLockUntil = 0

function updateActiveSection() {
  if (performance.now() < clickLockUntil) return

  const scrollY = window.scrollY
  if (scrollY < 80) {
    activeSection.value = 'beranda'
    return
  }

  const docEl = document.documentElement
  if (window.innerHeight + scrollY >= docEl.scrollHeight - 48) {
    activeSection.value = 'kontak'
    return
  }

  const activationOffset = 140
  let current = 'beranda'
  for (const link of navLinks) {
    const el = document.getElementById(link.id)
    if (!el) continue
    if (el.getBoundingClientRect().top <= activationOffset) {
      current = link.id
    }
  }
  activeSection.value = current
}

function handleScroll() {
  isScrolled.value = window.scrollY > 12
  updateActiveSection()
}

function syncFromHash() {
  const hash = window.location.hash.replace('#', '')
  if (navLinks.some((link) => link.id === hash)) {
    activeSection.value = hash
    clickLockUntil = performance.now() + 650
  }
}

function selectSection(id: string) {
  activeSection.value = id
  clickLockUntil = performance.now() + 650
  closeMobileMenu()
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
  handleScroll()
  syncFromHash()
  window.addEventListener('scroll', handleScroll, { passive: true })
  window.addEventListener('hashchange', syncFromHash)
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('hashchange', syncFromHash)
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <header
    class="fixed inset-x-0 top-0 z-50 bg-white/95 backdrop-blur-md border-b transition-[border-color,box-shadow] duration-150"
    :class="isScrolled ? 'border-line-light shadow-[0_2px_12px_rgba(12,14,19,0.05)]' : 'border-line-light/80'"
  >
    <nav class="container-site h-[74px] flex items-center justify-between gap-6" aria-label="Navigasi utama">
      <a
        href="#beranda"
        class="inline-flex items-center shrink-0 py-1"
        @click="selectSection('beranda')"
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

      <ul class="hidden md:flex items-center gap-1.5">
        <li v-for="link in navLinks" :key="link.id">
          <a
            :href="link.href"
            class="inline-flex items-center h-9 px-3.5 rounded-md text-[14.5px] transition-colors duration-150"
            :class="
              activeSection === link.id
                ? 'bg-gold-100/75 text-gold-700 font-semibold ring-1 ring-inset ring-gold-400/35'
                : 'font-medium text-ink-600 hover:text-ink-900 hover:bg-ivory-50'
            "
            :aria-current="activeSection === link.id ? 'location' : undefined"
            @click="selectSection(link.id)"
          >
            {{ link.name }}
          </a>
        </li>
      </ul>

      <div class="hidden md:flex items-center gap-5">
        <a
          href="tel:+622126055968"
          class="hidden lg:inline-flex items-center gap-2 text-[14px] font-medium text-ink-600 hover:text-ink-900 transition-colors tabular"
        >
          <svg class="w-4 h-4 text-ink-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
          </svg>
          <span>(021) 26055968</span>
        </a>
        <a
          href="#kontak"
          class="btn-ink h-10 px-5 text-[14px]"
          @click="selectSection('kontak')"
        >
          Konsultasi
        </a>
      </div>

      <button
        type="button"
        class="md:hidden inline-flex items-center justify-center w-10 h-10 rounded-lg border border-line-control bg-white text-ink-900 hover:bg-ivory-50 transition-colors cursor-pointer"
        @click="toggleMobileMenu"
        :aria-expanded="isMobileMenuOpen"
        aria-controls="mobile-nav-drawer"
        :aria-label="isMobileMenuOpen ? 'Tutup menu' : 'Buka menu'"
      >
        <svg v-if="!isMobileMenuOpen" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="3" y1="6" x2="21" y2="6"/>
          <line x1="3" y1="12" x2="21" y2="12"/>
          <line x1="3" y1="18" x2="21" y2="18"/>
        </svg>
        <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <line x1="18" y1="6" x2="6" y2="18"/>
          <line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </button>
    </nav>

    <!-- Mobile Drawer -->
    <div
      v-if="isMobileMenuOpen"
      id="mobile-nav-drawer"
      class="md:hidden bg-white border-t border-line-light shadow-lg"
      role="region"
      aria-label="Menu navigasi mobile"
    >
      <div class="container-site py-4 flex flex-col gap-3">
        <ul class="flex flex-col gap-1">
          <li v-for="link in navLinks" :key="link.id">
            <a
              :href="link.href"
              class="flex items-center h-11 px-3 rounded-lg text-[15px] transition-colors"
              :class="
                activeSection === link.id
                  ? 'bg-gold-100/75 text-gold-700 font-semibold ring-1 ring-inset ring-gold-400/35'
                  : 'font-medium text-ink-900 hover:bg-ivory-50'
              "
              :aria-current="activeSection === link.id ? 'location' : undefined"
              @click="selectSection(link.id)"
            >
              {{ link.name }}
            </a>
          </li>
        </ul>

        <div class="pt-3 border-t border-line-light flex flex-col gap-2.5 text-[13.5px] text-ink-600 px-1">
          <a href="tel:+622126055968" class="inline-flex items-center gap-2.5 hover:text-ink-900 tabular">
            <svg class="w-4 h-4 text-ink-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
            </svg>
            <span>(021) 26055968</span>
          </a>
          <a href="mailto:sales@gsindonesia.com" class="inline-flex items-center gap-2.5 hover:text-ink-900">
            <svg class="w-4 h-4 text-ink-500 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
              <polyline points="22,6 12,13 2,6"/>
            </svg>
            <span>sales@gsindonesia.com</span>
          </a>
        </div>

        <a
          href="#kontak"
          class="btn-ink h-11 w-full text-[14px] mt-1"
          @click="selectSection('kontak')"
        >
          Konsultasi produk
        </a>
      </div>
    </div>
  </header>
</template>
