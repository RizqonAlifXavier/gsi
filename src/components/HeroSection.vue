<script setup lang="ts">
import { ref } from 'vue'
import heroBuildingImg from '@/assets/hero-corporate-security.jpg'

const quickForm = ref({
  name: '',
  phone: '',
  system: '',
  propertyType: '',
})

const formError = ref('')
const submittedNotice = ref('')

function validateQuickForm(): boolean {
  const name = quickForm.value.name.trim()
  const digits = quickForm.value.phone.replace(/[\s\-()+]/g, '')

  if (name.length < 2) {
    formError.value = 'Isi nama lengkap atau nama perusahaan Anda'
    return false
  }
  if (!/^\d{8,15}$/.test(digits)) {
    formError.value = 'Isi nomor telepon atau WhatsApp yang valid (8 hingga 15 angka)'
    return false
  }
  formError.value = ''
  return true
}

function buildQuickMessage(): string {
  return [
    'Halo PT Golden Solution Indonesia, saya ingin berkonsultasi dan bertanya mengenai produk sistem keamanan:',
    '',
    `Nama / Perusahaan: ${quickForm.value.name.trim()}`,
    `No. WhatsApp / Telepon: ${quickForm.value.phone.trim()}`,
    `Sistem Keamanan: ${quickForm.value.system || 'Konsultasi sistem'}`,
    `Jenis Lokasi: ${quickForm.value.propertyType || 'Belum ditentukan'}`,
  ].join('\n')
}

function submitConsultWhatsApp() {
  if (!validateQuickForm()) return
  const text = encodeURIComponent(buildQuickMessage())
  window.open(`https://wa.me/622126055968?text=${text}`, '_blank', 'noopener,noreferrer')
  submittedNotice.value = 'Pertanyaan Anda diarahkan ke WhatsApp tim sales kami.'
}

function submitConsultEmail() {
  if (!validateQuickForm()) return
  const subject = encodeURIComponent(
    `Konsultasi & Pertanyaan Produk (${quickForm.value.system || 'Sistem Keamanan'}) - ${quickForm.value.name.trim()}`
  )
  const body = encodeURIComponent(buildQuickMessage())
  window.location.href = `mailto:sales@gsindonesia.com?cc=sales1@gsindonesia.com&subject=${subject}&body=${body}`
  submittedNotice.value = 'Draf email diarahkan ke sales@gsindonesia.com dan sales1@gsindonesia.com.'
}
</script>

<template>
  <section id="beranda" class="relative bg-ivory-50 pt-[72px]" aria-label="Pengenalan PT Golden Solution Indonesia">
    <!-- Twilight Architectural Hero Backdrop -->
    <div class="relative overflow-hidden bg-navy-950">
      <div class="absolute inset-0 z-0 pointer-events-none select-none" aria-hidden="true">
        <img
          :src="heroBuildingImg"
          alt="Gedung komersial modern dan teknisi memeriksa panel kontrol keamanan"
          class="w-full h-full object-cover object-center lg:object-right"
          width="1344"
          height="756"
          fetchpriority="high"
          decoding="async"
        />
        <div
          class="absolute inset-0"
          style="background: linear-gradient(96deg, rgba(11, 16, 27, 0.92) 0%, rgba(11, 16, 27, 0.82) 42%, rgba(11, 16, 27, 0.42) 70%, rgba(11, 16, 27, 0.30) 100%);"
        ></div>
        <div
          class="absolute inset-0"
          style="background: linear-gradient(180deg, rgba(11, 16, 27, 0.22) 0%, transparent 25%, transparent 80%, rgba(11, 16, 27, 0.56) 100%);"
        ></div>
      </div>

      <div class="container-site relative z-10 py-14 sm:py-16 lg:py-20">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-12 items-center">
          <!-- Left Natural Editorial Copy -->
          <div class="lg:col-span-7 text-left">
            <p class="text-[14px] font-medium text-gold-300">
              Sistem keamanan &amp; jasa instalasi resmi di Indonesia
            </p>

            <h1 class="mt-3.5 text-[34px] sm:text-[44px] lg:text-[48px] font-semibold leading-[1.1] tracking-[-0.025em] text-white">
              Perangkat keamanan resmi dengan instalasi yang rapi dan siap pakai
            </h1>

            <p class="mt-4 max-w-[530px] text-[16px] leading-[1.7] text-slate-200/90">
              Kami membantu pengadaan hingga pemasangan fire alarm, IP CCTV &amp; VMS, serta access control dan smart door lock untuk perkantoran, pabrik, gudang, maupun hunian.
            </p>

            <!-- Relaxed Inline Credentials (Replaces Rigid Bullet Checklist) -->
            <div class="mt-7 flex flex-wrap items-center gap-x-5 gap-y-2.5 text-[14px] text-slate-200">
              <span class="inline-flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-gold-400" aria-hidden="true"></span>
                <span>Unit jalur resmi bergaransi</span>
              </span>
              <span class="inline-flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-gold-400" aria-hidden="true"></span>
                <span>Teknisi internal berpengalaman</span>
              </span>
              <span class="inline-flex items-center gap-2">
                <span class="w-1.5 h-1.5 rounded-full bg-gold-400" aria-hidden="true"></span>
                <span>Konsultasi &amp; informasi produk</span>
              </span>
            </div>

            <div class="mt-8 flex flex-wrap items-center gap-4">
              <a href="#layanan" class="btn-outline-dark h-11 px-6 text-[14.5px]">
                Lihat layanan kami
              </a>
              <a
                href="tel:+622126055968"
                class="text-[14.5px] font-medium text-slate-200 hover:text-gold-300 transition-colors tabular"
              >
                (021) 26055968
              </a>
            </div>
          </div>

          <!-- Right Consultation & Product Inquiry Card -->
          <div id="konsultasi" class="lg:col-span-5 scroll-mt-24">
            <div class="rounded-2xl bg-white p-6 sm:p-8 shadow-[var(--shadow-panel)]">
              <h2 class="text-[20px] font-semibold tracking-[-0.015em] text-navy-900">
                Konsultasi &amp; pertanyaan produk
              </h2>
              <p class="mt-1.5 text-[14px] text-slate-500 leading-relaxed">
                Sampaikan kebutuhan atau pertanyaan seputar produk kami, tim kami siap memberikan informasi dan rekomendasi perangkat.
              </p>

              <form class="mt-6 space-y-4" @submit.prevent="submitConsultWhatsApp" novalidate>
                <div
                  v-if="formError"
                  class="rounded-xl bg-red-50 border border-red-200 px-3.5 py-2.5 text-[13px] text-red-700"
                  role="alert"
                >
                  {{ formError }}
                </div>

                <div
                  v-if="submittedNotice"
                  class="rounded-xl bg-emerald-50 border border-emerald-200 px-3.5 py-2.5 text-[13px] text-emerald-800"
                  role="status"
                >
                  {{ submittedNotice }}
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                  <div>
                    <label for="hero-name" class="block text-[13px] font-medium text-slate-700 mb-1.5">
                      Nama / perusahaan
                    </label>
                    <input
                      id="hero-name"
                      v-model="quickForm.name"
                      type="text"
                      autocomplete="name"
                      placeholder="Nama Anda"
                      class="w-full h-11 px-3.5 rounded-xl border border-stone-300 bg-white text-[14px] text-navy-900 placeholder:text-slate-400 focus:border-gold-600 focus:ring-2 focus:ring-gold-400/20 focus:outline-none transition-colors"
                    />
                  </div>
                  <div>
                    <label for="hero-phone" class="block text-[13px] font-medium text-slate-700 mb-1.5">
                      No. WhatsApp
                    </label>
                    <input
                      id="hero-phone"
                      v-model="quickForm.phone"
                      type="tel"
                      autocomplete="tel"
                      placeholder="0812xxxxxxxx"
                      class="w-full h-11 px-3.5 rounded-xl border border-stone-300 bg-white text-[14px] text-navy-900 placeholder:text-slate-400 focus:border-gold-600 focus:ring-2 focus:ring-gold-400/20 focus:outline-none transition-colors"
                    />
                  </div>
                </div>

                <div>
                  <label for="hero-system" class="block text-[13px] font-medium text-slate-700 mb-1.5">
                    Sistem yang dibutuhkan
                  </label>
                  <select
                    id="hero-system"
                    v-model="quickForm.system"
                    class="w-full h-11 px-3.5 rounded-xl border border-stone-300 bg-white text-[14px] text-navy-900 focus:border-gold-600 focus:ring-2 focus:ring-gold-400/20 focus:outline-none transition-colors"
                  >
                    <option value="">Pilih jenis sistem</option>
                    <option value="Fire alarm & deteksi dini">Fire alarm &amp; deteksi dini</option>
                    <option value="Paket IP CCTV & VMS">Paket IP CCTV &amp; VMS</option>
                    <option value="Access control & smart lock">Access control &amp; smart lock</option>
                    <option value="Beberapa sistem sekaligus">Beberapa sistem sekaligus</option>
                  </select>
                </div>

                <div>
                  <label for="hero-property" class="block text-[13px] font-medium text-slate-700 mb-1.5">
                    Jenis lokasi
                  </label>
                  <select
                    id="hero-property"
                    v-model="quickForm.propertyType"
                    class="w-full h-11 px-3.5 rounded-xl border border-stone-300 bg-white text-[14px] text-navy-900 focus:border-gold-600 focus:ring-2 focus:ring-gold-400/20 focus:outline-none transition-colors"
                  >
                    <option value="">Pilih jenis lokasi</option>
                    <option value="Kantor & gedung bertingkat">Kantor &amp; gedung bertingkat</option>
                    <option value="Pabrik, gudang & kawasan industri">Pabrik, gudang &amp; kawasan industri</option>
                    <option value="Rumah tinggal, ruko & apartemen">Rumah tinggal, ruko &amp; apartemen</option>
                  </select>
                </div>

                <button type="submit" class="btn-brass w-full h-11 text-[14.5px] mt-1">
                  Konsultasi via WhatsApp
                </button>

                <p class="pt-0.5 text-center text-[13px] text-slate-500">
                  Lebih nyaman lewat email?
                  <button
                    type="button"
                    class="font-medium text-gold-700 hover:text-navy-900 underline underline-offset-2 cursor-pointer ml-1"
                    @click="submitConsultEmail"
                  >
                    Kirim ke sales@gsindonesia.com
                  </button>
                </p>
              </form>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
