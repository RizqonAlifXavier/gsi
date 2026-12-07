<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Layanan', href: '#layanan' },
  { name: 'Cara kerja', href: '#tentang' },
  { name: 'Produk', href: '#produk' },
  { name: 'Penerapan', href: '#penerapan' },
  { name: 'FAQ', href: '#faq' },
]

function handleScroll() {
  isScrolled.value = window.scrollY > 8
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
  <header class="site-header" :class="{ scrolled: isScrolled }">
    <nav class="container nav-container" aria-label="Navigasi utama">
      <a href="#beranda" class="nav-logo" @click="closeMobileMenu" title="PT Golden Solution Indonesia">
        <span class="logo-mark" aria-hidden="true">
          <svg width="28" height="28" viewBox="0 0 28 28" fill="none">
            <rect width="28" height="28" rx="6" fill="#111827"/>
            <path d="M14 6L8 8.7V13.6C8 17.8 10.6 21.5 14 22.8C17.4 21.5 20 17.8 20 13.6V8.7L14 6Z" stroke="#D4B26A" stroke-width="1.5"/>
            <circle cx="14" cy="14" r="2.2" fill="#C69C43"/>
          </svg>
        </span>
        <span class="logo-name">Golden Solution Indonesia</span>
      </a>

      <div class="nav-desktop">
        <ul class="nav-links">
          <li v-for="link in navLinks" :key="link.name">
            <a :href="link.href" class="nav-link">{{ link.name }}</a>
          </li>
        </ul>
        <a href="#kontak" class="btn btn-primary btn-sm">
          Konsultasi
        </a>
      </div>

      <button
        type="button"
        class="mobile-toggle"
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

    <div
      v-if="isMobileMenuOpen"
      id="mobile-nav-drawer"
      class="mobile-drawer"
      role="region"
      aria-label="Menu navigasi"
    >
      <div class="container mobile-drawer-inner">
        <ul class="mobile-links">
          <li v-for="link in navLinks" :key="link.name">
            <a :href="link.href" class="mobile-link" @click="closeMobileMenu">
              {{ link.name }}
            </a>
          </li>
        </ul>
        <a href="#kontak" class="btn btn-primary mobile-cta" @click="closeMobileMenu">
          Konsultasi &amp; survey
        </a>
      </div>
    </div>
  </header>
</template>

<style scoped>
.site-header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  background: rgba(247, 246, 242, 0.92);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border-top: 2px solid var(--gold-fill);
  border-bottom: 1px solid var(--hairline);
  transition: background-color var(--dur-fast) var(--ease-out), box-shadow var(--dur-fast) var(--ease-out);
}

.site-header.scrolled {
  background: rgba(255, 255, 255, 0.96);
  box-shadow: var(--shadow-sm);
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px;
  gap: var(--space-5);
}

.nav-logo {
  display: inline-flex;
  align-items: center;
  gap: var(--space-3);
  flex-shrink: 0;
}

.logo-mark {
  display: flex;
  align-items: center;
}

.logo-name {
  font-size: 16px;
  line-height: 1;
  font-weight: 600;
  color: var(--text-primary);
  letter-spacing: -0.01em;
}

.nav-desktop {
  display: flex;
  align-items: center;
  gap: var(--space-6);
}

.nav-links {
  display: flex;
  align-items: center;
  gap: var(--space-1);
}

.nav-link {
  display: inline-flex;
  align-items: center;
  height: 36px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-sm);
  font-size: 14px;
  font-weight: 500;
  color: var(--text-secondary);
  transition: color var(--dur-fast) var(--ease-out), background-color var(--dur-fast) var(--ease-out);
}

.nav-link:hover {
  color: var(--text-primary);
  background: var(--bg-raised);
}

.mobile-toggle {
  display: none;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: var(--radius-md);
  background: var(--bg-card);
  border: 1px solid var(--hairline-strong);
  color: var(--text-primary);
}

.mobile-drawer {
  display: none;
  background: var(--bg-card);
  border-top: 1px solid var(--hairline);
  border-bottom: 1px solid var(--hairline);
  box-shadow: var(--shadow-float);
}

.mobile-drawer-inner {
  padding-top: var(--space-4);
  padding-bottom: var(--space-6);
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

.mobile-links {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.mobile-link {
  display: flex;
  align-items: center;
  height: 44px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-md);
  font-size: 15px;
  font-weight: 500;
  color: var(--text-primary);
}

.mobile-link:hover {
  background: var(--bg-raised);
}

.mobile-cta {
  width: 100%;
}

@media (max-width: 860px) {
  .nav-desktop {
    display: none;
  }

  .mobile-toggle {
    display: inline-flex;
  }

  .mobile-drawer {
    display: block;
  }
}

@media (max-width: 400px) {
  .logo-name {
    font-size: 15px;
  }
}
</style>
