<script setup lang="ts">
import { ref } from 'vue'

const openIndex = ref<number | null>(0)

const faqs = [
  {
    q: 'Apa saja produk dan jasa yang disediakan PT Golden Solution Indonesia?',
    a: 'Kami menyediakan perangkat dan jasa instalasi Fire Alarm & deteksi dini, paket IP CCTV & VMS, serta Access Control pintu & Smart Digital Door Lock untuk gedung, perkantoran, pabrik, gudang, dan hunian.',
  },
  {
    q: 'Apakah bisa berkonsultasi mengenai produk terlebih dahulu sebelum membeli?',
    a: 'Bisa. Anda dapat berkonsultasi dengan tim kami terlebih dahulu mengenai spesifikasi perangkat, kecocokan produk untuk bangunan Anda, dan kebutuhan instalasi.',
  },
  {
    q: 'Apakah perangkat dan jasa pemasangan disertai garansi?',
    a: 'Seluruh unit berasal dari jalur distribusi resmi dengan garansi pabrik, disertai garansi pengerjaan instalasi dan dukungan teknis purna jual.',
  },
  {
    q: 'Apakah rekaman CCTV dapat dipantau lewat ponsel dari luar kota?',
    a: 'Ya. Sistem CCTV dan perekam yang terhubung ke jaringan internet akan kami bantu konfigurasikan ke aplikasi ponsel Anda sehingga pemantauan langsung maupun pemutaran ulang rekaman bisa diakses dari jarak jauh.',
  },
  {
    q: 'Bagaimana cara meminta penawaran harga resmi untuk perusahaan atau rumah?',
    a: 'Anda dapat mengisi formulir kontak di bawah, menghubungi tim kami via WhatsApp, atau mengirim email ke sales@gsindonesia.com dan sales1@gsindonesia.com.',
  },
]

function toggleFaq(index: number) {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<template>
  <section id="faq" class="bg-white py-18 lg:py-24 border-b border-stone-200/80" aria-label="Pertanyaan umum">
    <div class="container-site grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-14 items-start">
      <div class="lg:col-span-4">
        <p class="text-[13.5px] font-semibold text-gold-700">Tanya jawab</p>
        <h2 class="mt-2 text-[28px] sm:text-[34px] font-semibold tracking-[-0.025em] text-navy-900 leading-[1.15]">
          Pertanyaan yang sering diajukan
        </h2>
        <p class="mt-3 text-[15px] leading-relaxed text-slate-600">
          Hal-hal yang biasa ditanyakan sebelum memulai pengadaan unit maupun pemasangan perangkat.
        </p>
        <a
          href="https://wa.me/622126055968?text=Halo%20PT%20Golden%20Solution%20Indonesia,%20saya%20ingin%20konsultasi%20kebutuhan%20keamanan"
          target="_blank"
          rel="noopener noreferrer"
          class="mt-6 inline-flex items-center gap-1.5 text-[14.5px] font-medium text-navy-900 hover:text-gold-700 transition-colors"
        >
          <span>Tanya langsung via WhatsApp</span>
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="5" y1="12" x2="19" y2="12"/>
            <polyline points="12 5 19 12 12 19"/>
          </svg>
        </a>
      </div>

      <div class="lg:col-span-8 border-y border-stone-200 divide-y divide-stone-200">
        <div v-for="(item, i) in faqs" :key="item.q">
          <button
            type="button"
            class="w-full py-5.5 text-left flex items-center justify-between gap-6 text-[16px] font-medium transition-colors cursor-pointer"
            :class="openIndex === i ? 'text-navy-900' : 'text-slate-700 hover:text-navy-900'"
            @click="toggleFaq(i)"
            :aria-expanded="openIndex === i"
            :aria-controls="'faq-panel-' + i"
            :id="'faq-trigger-' + i"
          >
            <span>{{ item.q }}</span>
            <svg
              class="w-[18px] h-[18px] shrink-0 transition-transform duration-200"
              :class="openIndex === i ? 'rotate-180 text-gold-600' : 'text-slate-400'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.6"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <polyline points="6 9 12 15 18 9"/>
            </svg>
          </button>

          <div
            v-show="openIndex === i"
            :id="'faq-panel-' + i"
            role="region"
            :aria-labelledby="'faq-trigger-' + i"
            class="pb-5.5 pr-8"
          >
            <p class="text-[15px] leading-relaxed text-slate-600">{{ item.a }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
