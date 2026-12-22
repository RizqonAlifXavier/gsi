<script setup lang="ts">
import logoMarkImg from '@/assets/logo-gsi-mark.png'

const currentYear = new Date().getFullYear()

const services = [
  { name: 'Fire alarm & deteksi dini', href: '#layanan' },
  { name: 'Paket IP CCTV & VMS', href: '#layanan' },
  { name: 'Access control & smart lock', href: '#layanan' },
  { name: 'Konsultasi & instalasi', href: '#kontak' },
]

const quickLinks = [
  { name: 'Beranda', href: '#beranda' },
  { name: 'Layanan', href: '#layanan' },
  { name: 'Tanya jawab', href: '#faq' },
  { name: 'Kontak', href: '#kontak' },
]
</script>

<template>
  <footer class="bg-navy-950 text-[#c4c8d1] pt-16" aria-label="Footer PT Golden Solution Indonesia">
    <div class="container-site">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-10 pb-12 border-b border-white/10">
        <!-- Official Brand Mark + Wordmark -->
        <div class="lg:col-span-4">
          <a href="#beranda" class="inline-flex items-center gap-3 mb-4" title="PT Golden Solution Indonesia">
            <img
              :src="logoMarkImg"
              alt="Logo PT Golden Solution Indonesia"
              class="w-10 h-10 object-contain shrink-0"
              loading="lazy"
              decoding="async"
            />
            <span class="flex flex-col leading-tight">
              <span class="text-[15.5px] font-semibold text-white">PT Golden Solution Indonesia</span>
              <span class="text-[12px] text-gold-300/90 mt-0.5">Security &amp; Fire Systems</span>
            </span>
          </a>

          <p class="text-[14px] leading-relaxed text-[#a8adb9] max-w-[34ch]">
            Penyedia perangkat resmi dan jasa pemasangan sistem keamanan meliputi fire alarm, IP CCTV &amp; VMS, serta access control dan smart door lock di Indonesia.
          </p>
        </div>

        <div class="lg:col-span-2">
          <h4 class="text-[14px] font-semibold text-white mb-4">Navigasi</h4>
          <ul class="space-y-2.5">
            <li v-for="link in quickLinks" :key="link.name">
              <a :href="link.href" class="text-[14px] text-[#a8adb9] hover:text-white transition-colors">
                {{ link.name }}
              </a>
            </li>
          </ul>
        </div>

        <div class="lg:col-span-3">
          <h4 class="text-[14px] font-semibold text-white mb-4">Layanan</h4>
          <ul class="space-y-2.5">
            <li v-for="service in services" :key="service.name">
              <a :href="service.href" class="text-[14px] text-[#a8adb9] hover:text-white transition-colors">
                {{ service.name }}
              </a>
            </li>
          </ul>
        </div>

        <div class="lg:col-span-3">
          <h4 class="text-[14px] font-semibold text-white mb-4">Kontak resmi</h4>
          <ul class="space-y-3 text-[14px] text-[#a8adb9]">
            <li class="flex items-start gap-2.5">
              <svg class="w-4 h-4 text-[#8f95a3] mt-0.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                <polyline points="22,6 12,13 2,6"/>
              </svg>
              <div class="flex flex-col gap-0.5">
                <a href="mailto:sales@gsindonesia.com" class="hover:text-white transition-colors">sales@gsindonesia.com</a>
                <a href="mailto:sales1@gsindonesia.com" class="hover:text-white transition-colors">sales1@gsindonesia.com</a>
              </div>
            </li>
            <li class="flex items-start gap-2.5">
              <svg class="w-4 h-4 text-[#8f95a3] mt-0.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
              </svg>
              <a href="tel:+622126055968" class="hover:text-white transition-colors tabular">(021) 26055968</a>
            </li>
            <li class="flex items-start gap-2.5">
              <svg class="w-4 h-4 text-[#8f95a3] mt-0.5 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
                <circle cx="12" cy="10" r="3"/>
              </svg>
              <span>Jakarta &amp; seluruh Indonesia</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="pt-6 pb-32 sm:pb-7 sm:pr-44 flex flex-col sm:flex-row items-center justify-between gap-2 text-[13px] text-[#8f95a3] text-center sm:text-left">
        <p>&copy; {{ currentYear }} PT Golden Solution Indonesia</p>
        <p>Jakarta &amp; seluruh Indonesia</p>
      </div>
    </div>
  </footer>
</template>
