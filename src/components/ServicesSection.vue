<script setup lang="ts">
import kitFireAlarmImg from '@/assets/kit-fire-alarm.jpg'
import kitCctvImg from '@/assets/kit-cctv-system.jpg'
import kitAccessLockImg from '@/assets/kit-access-lock.jpg'

interface CoreSystem {
  id: string
  category: string
  title: string
  summary: string
  image: string
  imageAlt: string
  dark?: boolean
  highlights: string[]
  ctaLabel: string
  ctaHref: string
}

const coreSystems: CoreSystem[] = [
  {
    id: 'fire-alarm',
    category: 'Proteksi kebakaran',
    title: 'Fire alarm & deteksi dini',
    summary: 'Peringatan dini asap dan panas untuk keselamatan penghuni gedung, kantor, serta area gudang.',
    image: kitFireAlarmImg,
    imageAlt: 'Panel kontrol fire alarm, detektor asap, detektor panas, dan manual call point',
    highlights: [
      'Sistem conventional dan addressable multi-zona',
      'Detektor asap serta sensor panas sesuai tipe ruangan',
      'Pemasangan panel zonasi hingga uji fungsi menyeluruh',
    ],
    ctaLabel: 'Konsultasi fire alarm',
    ctaHref: '#kontak',
  },
  {
    id: 'cctv-vms',
    category: 'Pengawasan terpusat',
    title: 'Paket IP CCTV & VMS',
    summary: 'Pemantauan jernih siang dan malam dari skala hunian hingga kontrol ratusan kamera industri.',
    image: kitCctvImg,
    imageAlt: 'Kamera IP dome, bullet, NVR, dan monitor pengawasan multi-kamera',
    dark: true,
    highlights: [
      'Kamera IP 4K, thermal, dan unit tahan cuaca untuk indoor maupun outdoor',
      'Pengelolaan rekaman multi-kamera terpusat lewat NVR maupun VMS',
      'Akses pantauan jarak jauh dari ruang kontrol maupun ponsel',
    ],
    ctaLabel: 'Konsultasi CCTV & VMS',
    ctaHref: '#kontak',
  },
  {
    id: 'access-control',
    category: 'Kontrol pintu & akses',
    title: 'Access control & smart lock',
    summary: 'Atur hak masuk ruangan, lobi, lift, dan pintu utama dengan praktis tanpa bergantung pada anak kunci.',
    image: kitAccessLockImg,
    imageAlt: 'Smart digital door lock biometrik, terminal RFID, magnetic lock, dan turnstile lobi',
    highlights: [
      'Kartu RFID, sidik jari, pengenalan wajah, dan akses ponsel',
      'Integrasi kontrol akses pintu, gerbang lobi, serta lift gedung',
      'Smart digital door lock untuk rumah, apartemen, dan kantor',
    ],
    ctaLabel: 'Konsultasi access control',
    ctaHref: '#kontak',
  },
]
</script>

<template>
  <section id="layanan" class="bg-ivory-50 py-18 lg:py-24 border-b border-stone-200/80" aria-label="Sistem utama dan paket instalasi PT Golden Solution Indonesia">
    <div class="container-site">
      <!-- Asymmetric Editorial Header (Natural & Breathing) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-4 lg:gap-8 items-end">
        <div class="lg:col-span-6">
          <p class="text-[13.5px] font-semibold text-gold-700">Layanan &amp; sistem keamanan</p>
          <h2 class="mt-2 text-[28px] sm:text-[36px] font-semibold tracking-[-0.025em] text-navy-900 leading-[1.15]">
            Sistem utama dan paket instalasi
          </h2>
        </div>
        <p class="lg:col-span-6 text-[15.5px] leading-relaxed text-slate-600 lg:max-w-lg lg:justify-self-end">
          Setiap paket mencakup pengadaan unit jalur resmi, pemetaan titik pemasangan di lokasi, hingga panduan pemakaian bagi tim Anda.
        </p>
      </div>

      <!-- 3-Column Visual Product Showcases -->
      <div class="mt-12 grid grid-cols-1 lg:grid-cols-3 gap-7 items-stretch">
        <article
          v-for="sys in coreSystems"
          :key="sys.id"
          class="rounded-2xl p-6 sm:p-7 flex flex-col transition-[transform,box-shadow,border-color] duration-200 hover:-translate-y-0.5"
          :class="
            sys.dark
              ? 'bg-[#0f172a] text-white border border-white/10 shadow-[0_14px_36px_rgba(11,16,27,0.22)]'
              : 'bg-white text-navy-900 border border-stone-200/90 shadow-[var(--shadow-subtle)] hover:shadow-[var(--shadow-card-hover)] hover:border-stone-300'
          "
        >
          <!-- Visual Leads Directly (No Stiff Table Header Strip) -->
          <div
            class="relative mb-6 overflow-hidden aspect-[4/3] flex items-center justify-center rounded-xl"
            :class="sys.dark ? 'bg-[#0f172a]' : 'bg-white'"
          >
            <img
              :src="sys.image"
              :alt="sys.imageAlt"
              class="w-full h-full object-cover"
              :class="sys.dark ? 'dark-kit-blend' : ''"
              loading="lazy"
              decoding="async"
            />
          </div>

          <p class="text-[13px] font-medium" :class="sys.dark ? 'text-gold-300' : 'text-gold-700'">
            {{ sys.category }}
          </p>

          <h3
            class="mt-1.5 text-[20px] font-semibold tracking-[-0.015em] leading-snug"
            :class="sys.dark ? 'text-white' : 'text-navy-900'"
          >
            {{ sys.title }}
          </h3>

          <p
            class="mt-2 text-[14.5px] leading-relaxed"
            :class="sys.dark ? 'text-slate-300' : 'text-slate-600'"
          >
            {{ sys.summary }}
          </p>

          <ul
            class="mt-5 pt-5 mb-7 space-y-2.5 flex-1 border-t"
            :class="sys.dark ? 'border-white/10' : 'border-stone-100'"
          >
            <li
              v-for="item in sys.highlights"
              :key="item"
              class="flex items-start gap-2.5 text-[14px] leading-snug"
              :class="sys.dark ? 'text-slate-200' : 'text-slate-600'"
            >
              <svg
                class="w-4 h-4 mt-0.5 shrink-0"
                :class="sys.dark ? 'text-gold-400' : 'text-gold-600'"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="1.8"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <polyline points="20 6 9 17 4 12"/>
              </svg>
              <span>{{ item }}</span>
            </li>
          </ul>

          <a
            :href="sys.ctaHref"
            class="h-11 w-full text-[14px]"
            :class="sys.dark ? 'btn-brass' : 'btn-outline-light'"
          >
            {{ sys.ctaLabel }}
          </a>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.dark-kit-blend {
  -webkit-mask-image: radial-gradient(ellipse 84% 84% at 50% 52%, #000 62%, transparent 100%);
  mask-image: radial-gradient(ellipse 84% 84% at 50% 52%, #000 62%, transparent 100%);
}
</style>
