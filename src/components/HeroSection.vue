<script setup lang="ts">
import heroBuildingImg from '@/assets/hero-corporate-security.jpg'

const corePillars = [
  {
    title: 'Perangkat jalur resmi',
    desc: 'Unit asli bergaransi distributor dengan kejelasan spesifikasi serta dukungan suku cadang.',
  },
  {
    title: 'Instalasi terstruktur',
    desc: 'Pemasangan rapi menggunakan pelindung kabel standar dan pengaturan jaringan oleh teknisi internal.',
  },
  {
    title: 'Cakupan nasional',
    desc: 'Melayani kebutuhan hunian, perkantoran, gudang, hingga kawasan industri di Jakarta dan seluruh Indonesia.',
  },
]
</script>

<template>
  <section id="beranda" class="bg-white pt-[108px] sm:pt-[124px] pb-16 lg:pb-24" aria-label="Pengenalan PT Golden Solution Indonesia">
    <div class="container-site">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-12 items-end">
        <div class="lg:col-span-7">
          <h1 class="text-[36px] sm:text-[48px] lg:text-[54px] font-semibold leading-[1.07] tracking-[-0.03em] text-ink-900">
            Sistem keamanan terintegrasi untuk bangunan modern
          </h1>
        </div>

        <div class="lg:col-span-5 lg:pb-1">
          <p class="text-[16px] sm:text-[17px] leading-[1.68] text-ink-600">
            Kami menangani pengadaan perangkat resmi hingga instalasi fire alarm, IP CCTV &amp; VMS, serta access control dan smart door lock yang dirancang rapi dan siap pakai.
          </p>
          <div class="mt-6 flex flex-wrap items-center gap-2.5 sm:gap-3">
            <a href="#kontak" class="btn-ink h-11 px-5 text-[14px]">
              Konsultasi produk
            </a>
            <a href="#layanan" class="btn-outline-light h-11 px-5 text-[14px]">
              Lihat sistem kami
            </a>
          </div>
        </div>
      </div>

      <!-- Full-Width Architectural Photography Stage -->
      <div class="mt-10 lg:mt-14 rounded-2xl overflow-hidden bg-navy-950 aspect-[16/10] sm:aspect-[21/9.4] shadow-[var(--shadow-panel)]">
        <img
          :src="heroBuildingImg"
          alt="Gedung komersial modern dan teknisi memeriksa panel kontrol keamanan"
          class="w-full h-full object-cover object-center"
          width="1344"
          height="756"
          fetchpriority="high"
          decoding="async"
        />
      </div>

      <!-- Quiet 3-Column Editorial Pillars -->
      <div class="mt-10 lg:mt-12 pt-8 border-t border-line-light grid grid-cols-1 md:grid-cols-3 gap-7 lg:gap-10">
        <div v-for="pillar in corePillars" :key="pillar.title">
          <h2 class="text-[16px] font-semibold text-ink-900 tracking-[-0.01em]">
            {{ pillar.title }}
          </h2>
          <p class="mt-2 text-[14.5px] leading-relaxed text-ink-600">
            {{ pillar.desc }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
