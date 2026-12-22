<script setup lang="ts">
import { ref, computed } from 'vue'
import kitFireAlarmImg from '@/assets/kit-fire-alarm.jpg'
import kitCctvImg from '@/assets/kit-cctv-system.jpg'
import kitAccessLockImg from '@/assets/kit-access-lock.jpg'

const emit = defineEmits<{
  (e: 'select-service', serviceName: string): void
}>()

interface SecuritySystem {
  id: string
  shortLabel: string
  category: string
  title: string
  summary: string
  serviceValue: string
  ctaLabel: string
  image: string
  imageAlt: string
  dark?: boolean
  specs: Array<{ label: string; detail: string }>
}

const systems: SecuritySystem[] = [
  {
    id: 'cctv-vms',
    shortLabel: 'IP CCTV & VMS',
    category: 'Pengawasan terpusat',
    title: 'Paket IP CCTV & VMS',
    summary:
      'Sistem pengawasan kamera beresolusi tinggi dengan pengelolaan rekaman terpusat untuk memantau area dalam maupun luar ruangan secara jernih sepanjang hari.',
    serviceValue: 'Paket IP CCTV & VMS',
    ctaLabel: 'Konsultasi CCTV & VMS',
    image: kitCctvImg,
    imageAlt: 'Kamera IP dome, bullet, NVR, dan monitor pengawasan multi-kamera',
    dark: true,
    specs: [
      { label: 'Jenis kamera', detail: 'Kamera IP 4K, thermal, dan unit tahan cuaca indoor/outdoor' },
      { label: 'Penyimpanan', detail: 'Pengelolaan rekaman terpusat melalui NVR maupun VMS' },
      { label: 'Akses pantau', detail: 'Tersedia untuk ruang kontrol gedung serta aplikasi ponsel' },
    ],
  },
  {
    id: 'fire-alarm',
    shortLabel: 'Fire alarm',
    category: 'Proteksi kebakaran',
    title: 'Fire alarm & deteksi dini',
    summary:
      'Deteksi awal asap dan kenaikan suhu untuk memberikan peringatan cepat sekaligus mendukung prosedur keselamatan penghuni gedung, kantor, serta gudang.',
    serviceValue: 'Fire alarm & deteksi dini',
    ctaLabel: 'Konsultasi fire alarm',
    image: kitFireAlarmImg,
    imageAlt: 'Panel kontrol fire alarm, detektor asap, detektor panas, dan manual call point',
    specs: [
      { label: 'Arsitektur', detail: 'Sistem conventional maupun addressable multi-zona' },
      { label: 'Sensor deteksi', detail: 'Detektor asap optik dan sensor panas sesuai fungsi ruangan' },
      { label: 'Pengujian', detail: 'Pemasangan panel zonasi lengkap hingga uji fungsi menyeluruh' },
    ],
  },
  {
    id: 'access-control',
    shortLabel: 'Access control',
    category: 'Kontrol pintu & akses',
    title: 'Access control & smart lock',
    summary:
      'Pengaturan hak masuk ruangan, gerbang lobi, dan lift tanpa bergantung pada anak kunci konvensional, lengkap dengan pencatatan riwayat akses.',
    serviceValue: 'Access control & smart lock',
    ctaLabel: 'Konsultasi access control',
    image: kitAccessLockImg,
    imageAlt: 'Smart digital door lock biometrik, terminal RFID, magnetic lock, dan turnstile lobi',
    specs: [
      { label: 'Metode akses', detail: 'Kartu RFID, sidik jari, pengenalan wajah, dan kredensial ponsel' },
      { label: 'Integrasi gedung', detail: 'Terhubung ke pintu ruangan, turnstile lobi, serta kontrol lift' },
      { label: 'Hunian & kantor', detail: 'Smart digital door lock untuk rumah, apartemen, dan ruang pimpinan' },
    ],
  },
]

const activeId = ref<string>('cctv-vms')

const activeSystem = computed(() => {
  return systems.find((s) => s.id === activeId.value) ?? systems[0]!
})

function handleInquire(serviceValue: string) {
  emit('select-service', serviceValue)
  const el = document.getElementById('kontak')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <section id="layanan" class="bg-ivory-50 py-20 lg:py-24 border-y border-line-light" aria-label="Sistem keamanan utama PT Golden Solution Indonesia">
    <div class="container-site">
      <div class="flex flex-col lg:flex-row lg:items-end justify-between gap-6">
        <div class="max-w-xl">
          <p class="text-[13.5px] font-medium text-gold-700">Layanan &amp; sistem utama</p>
          <h2 class="mt-2 text-[28px] sm:text-[36px] font-semibold tracking-[-0.025em] text-ink-900 leading-[1.15]">
            Tiga sistem inti untuk perlindungan menyeluruh
          </h2>
        </div>

        <!-- Crisp Architectural Segmented Control (Nested Radii: 10px Outer -> 7px Inner) -->
        <div
          class="grid grid-cols-3 sm:inline-flex items-center gap-1 p-1 rounded-[10px] bg-white border border-line-light shadow-[var(--shadow-subtle)] w-full sm:w-auto"
          role="tablist"
          aria-label="Pilih sistem keamanan"
        >
          <button
            v-for="sys in systems"
            :key="sys.id"
            :id="'tab-' + sys.id"
            type="button"
            role="tab"
            :aria-selected="activeId === sys.id"
            :aria-controls="'panel-' + sys.id"
            class="h-9 px-2 sm:px-4 rounded-[7px] text-[12px] sm:text-[13.5px] font-medium transition-colors duration-150 cursor-pointer whitespace-nowrap text-center truncate"
            :class="
              activeId === sys.id
                ? 'bg-ink-900 text-white'
                : 'text-ink-600 hover:text-ink-900 hover:bg-ivory-50'
            "
            @click="activeId = sys.id"
          >
            {{ sys.shortLabel }}
          </button>
        </div>
      </div>

      <!-- Hardware Showcase Stage -->
      <div
        :id="'panel-' + activeSystem.id"
        role="tabpanel"
        :aria-labelledby="'tab-' + activeSystem.id"
        class="mt-8 rounded-2xl overflow-hidden border transition-colors duration-200"
        :class="
          activeSystem.dark
            ? 'bg-navy-900 border-white/10 text-white'
            : 'bg-white border-line-light text-ink-900 shadow-[var(--shadow-subtle)]'
        "
      >
        <div class="grid grid-cols-1 lg:grid-cols-12 items-center">
          <div
            class="lg:col-span-6 p-6 sm:p-10 lg:p-12 flex items-center justify-center"
            :class="activeSystem.dark ? 'bg-navy-900' : 'bg-white'"
          >
            <div class="w-full max-w-[460px] aspect-[4/3] overflow-hidden rounded-xl flex items-center justify-center">
              <img
                :key="activeSystem.id"
                :src="activeSystem.image"
                :alt="activeSystem.imageAlt"
                class="w-full h-full object-cover"
                :class="activeSystem.dark ? 'dark-kit-blend' : ''"
                decoding="async"
              />
            </div>
          </div>

          <div
            class="lg:col-span-6 p-7 sm:p-10 lg:p-12 lg:border-l"
            :class="activeSystem.dark ? 'border-white/10' : 'border-line-light'"
          >
            <p
              class="text-[13.5px] font-medium"
              :class="activeSystem.dark ? 'text-gold-300' : 'text-gold-700'"
            >
              {{ activeSystem.category }}
            </p>

            <h3
              class="mt-2 text-[26px] sm:text-[30px] font-semibold tracking-[-0.02em] leading-[1.15]"
              :class="activeSystem.dark ? 'text-white' : 'text-ink-900'"
            >
              {{ activeSystem.title }}
            </h3>

            <p
              class="mt-3 text-[15.5px] leading-[1.68]"
              :class="activeSystem.dark ? 'text-[#b8bcc6]' : 'text-ink-600'"
            >
              {{ activeSystem.summary }}
            </p>

            <dl
              class="mt-6 border-t divide-y"
              :class="activeSystem.dark ? 'border-white/10 divide-white/10' : 'border-line-light divide-line-light'"
            >
              <div
                v-for="spec in activeSystem.specs"
                :key="spec.label"
                class="py-3.5 grid grid-cols-1 sm:grid-cols-[132px_1fr] gap-1 sm:gap-4 text-[14px] leading-snug"
              >
                <dt
                  class="font-medium"
                  :class="activeSystem.dark ? 'text-[#a6abb8]' : 'text-ink-500'"
                >
                  {{ spec.label }}
                </dt>
                <dd :class="activeSystem.dark ? 'text-[#eef0f4]' : 'text-ink-900'">
                  {{ spec.detail }}
                </dd>
              </div>
            </dl>

            <div class="mt-7 flex flex-wrap items-center gap-4">
              <button
                type="button"
                class="h-11 px-5 text-[14px]"
                :class="activeSystem.dark ? 'btn-brass' : 'btn-ink'"
                @click="handleInquire(activeSystem.serviceValue)"
              >
                {{ activeSystem.ctaLabel }}
              </button>
              <a
                href="tel:+622126055968"
                class="inline-flex items-center gap-2 text-[14px] font-medium transition-colors tabular"
                :class="activeSystem.dark ? 'text-[#c8ccd6] hover:text-white' : 'text-ink-600 hover:text-ink-900'"
              >
                <svg
                  class="w-4 h-4 shrink-0"
                  :class="activeSystem.dark ? 'text-gold-300' : 'text-ink-500'"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="1.5"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  aria-hidden="true"
                >
                  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
                </svg>
                <span>Hubungi (021) 26055968</span>
              </a>
            </div>
          </div>
        </div>
      </div>

      <!-- Clean Open 3-Column Selector Bar (No Boxes, No Pill Dots, No Synthetic Numbers) -->
      <div class="mt-8 grid grid-cols-1 md:grid-cols-3 gap-6">
        <button
          v-for="sys in systems"
          :key="'idx-' + sys.id"
          type="button"
          class="text-left pt-4 border-t-2 transition-colors duration-150 cursor-pointer"
          :class="
            activeId === sys.id
              ? 'border-gold-500'
              : 'border-line-light hover:border-line-control'
          "
          @click="activeId = sys.id"
        >
          <p
            class="text-[15.5px] font-semibold transition-colors"
            :class="activeId === sys.id ? 'text-ink-900' : 'text-ink-600'"
          >
            {{ sys.title }}
          </p>
          <p class="mt-1 text-[13.5px] text-ink-500 leading-snug">
            {{ sys.category }}
          </p>
        </button>
      </div>
    </div>
  </section>
</template>

<style scoped>
.dark-kit-blend {
  -webkit-mask-image:
    linear-gradient(to right, transparent 0%, #000 11%, #000 89%, transparent 100%),
    linear-gradient(to bottom, transparent 0%, #000 16%, #000 84%, transparent 100%);
  -webkit-mask-composite: source-in;
  mask-image:
    linear-gradient(to right, transparent 0%, #000 11%, #000 89%, transparent 100%),
    linear-gradient(to bottom, transparent 0%, #000 16%, #000 84%, transparent 100%);
  mask-composite: intersect;
}
</style>
