<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileMenuOpen = ref(false)

const navLinks = [
  { name: 'Beranda', href: '#beranda' },
  { name: 'Tentang Kami', href: '#tentang' },
  { name: 'Layanan', href: '#layanan' },
  { name: 'Produk', href: '#produk' },
  { name: 'Testimoni', href: '#testimoni' },
  { name: 'FAQ', href: '#faq' },
  { name: 'Kontak', href: '#kontak' },
]

function handleScroll() {
  isScrolled.value = window.scrollY > 40
}

function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}

function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<template>
  <header class="navbar-wrapper">
    <nav class="navbar" :class="{ scrolled: isScrolled }" aria-label="Navigasi Utama">
      <div class="container nav-container">
        <a href="#beranda" class="nav-logo" @click="closeMobileMenu" title="PT Golden Solution Indonesia - Beranda">
          <div class="logo-icon">
            <svg width="36" height="36" viewBox="0 0 36 36" fill="none" aria-hidden="true">
              <rect width="36" height="36" rx="8" fill="url(#nav-logo-grad)"/>
              <path d="M18 7L9 11V17C9 22.5 12.8 27.6 18 29C23.2 27.6 27 22.5 27 17V11L18 7Z" stroke="#0A1628" stroke-width="2.5" fill="none"/>
              <path d="M15 17.5L17.5 20L21.5 15" stroke="#0A1628" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
              <defs>
                <linearGradient id="nav-logo-grad" x1="0" y1="0" x2="36" y2="36">
                  <stop offset="0%" stop-color="#FDE68A"/>
                  <stop offset="50%" stop-color="#D4A843"/>
                  <stop offset="100%" stop-color="#B8922F"/>
                </linearGradient>
              </defs>
            </svg>
          </div>
          <div class="logo-text">
            <span class="logo-name">GOLDEN SOLUTION</span>
            <span class="logo-sub">INDONESIA • SECURITY SYSTEMS</span>
          </div>
        </a>

        <div class="nav-links" :class="{ active: isMobileMenuOpen }">
          <a
            v-for="link in navLinks"
            :key="link.name"
            :href="link.href"
            class="nav-link"
            @click="closeMobileMenu"
          >
            {{ link.name }}
          </a>
          <a href="#kontak" class="btn btn-primary nav-cta" @click="closeMobileMenu">
            Konsultasi Gratis
          </a>
        </div>

        <button
          class="mobile-toggle"
          @click="toggleMobileMenu"
          :aria-expanded="isMobileMenuOpen"
          :aria-label="isMobileMenuOpen ? 'Tutup navigasi' : 'Buka navigasi menu'"
        >
          <span :class="{ open: isMobileMenuOpen }"></span>
          <span :class="{ open: isMobileMenuOpen }"></span>
          <span :class="{ open: isMobileMenuOpen }"></span>
        </button>
      </div>
    </nav>
  </header>
</template>

<style scoped>
.navbar-wrapper {
  position: relative;
}

.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 1000;
  padding: 18px 0;
  transition: all var(--transition-normal);
  background: transparent;
}

.navbar.scrolled {
  background: rgba(10, 22, 40, 0.94);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  box-shadow: 0 4px 30px rgba(0, 0, 0, 0.25);
  padding: 12px 0;
  border-bottom: 1px solid rgba(212, 168, 67, 0.2);
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  z-index: 1001;
  text-decoration: none;
}

.logo-text {
  display: flex;
  flex-direction: column;
}

.logo-name {
  font-weight: 800;
  font-size: 1.05rem;
  letter-spacing: 0.5px;
  color: var(--gsi-white);
}

.logo-sub {
  font-size: 0.65rem;
  font-weight: 600;
  color: var(--gsi-gold);
  letter-spacing: 1.5px;
}

.nav-links {
  display: flex;
  align-items: center;
  gap: 26px;
}

.nav-link {
  font-size: 0.88rem;
  font-weight: 500;
  color: rgba(255, 255, 255, 0.85);
  transition: all var(--transition-fast);
  position: relative;
  padding: 4px 0;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--gsi-gold);
  transition: width var(--transition-normal);
}

.nav-link:hover {
  color: var(--gsi-gold);
}

.nav-link:hover::after {
  width: 100%;
}

.nav-cta {
  padding: 10px 22px;
  font-size: 0.85rem;
}

.mobile-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 6px;
  z-index: 1001;
}

.mobile-toggle span {
  display: block;
  width: 26px;
  height: 2.5px;
  background: var(--gsi-white);
  transition: all var(--transition-normal);
  border-radius: 2px;
}

.mobile-toggle span.open:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}

.mobile-toggle span.open:nth-child(2) {
  opacity: 0;
}

.mobile-toggle span.open:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

@media (max-width: 992px) {
  .mobile-toggle {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: var(--gsi-navy);
    flex-direction: column;
    justify-content: center;
    gap: 24px;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s ease;
    padding: 40px;
  }

  .nav-links.active {
    opacity: 1;
    pointer-events: all;
  }

  .nav-link {
    font-size: 1.15rem;
    font-weight: 600;
  }
}
</style>
