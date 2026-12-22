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
    q: 'Bagaimana cara menanyakan detail produk untuk perusahaan atau hunian?',
    a: 'Anda dapat mengisi formulir konsultasi di bawah, menghubungi tim kami via WhatsApp dan telepon di (021) 26055968, atau mengirim email ke sales@gsindonesia.com dan sales1@gsindonesia.com.',
  },
]

function toggleFaq(index: number) {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<template>
  <section id="faq" class="bg-white py-20 lg:py-28 border-b border-line-light" aria-label="Pertanyaan umum">
    <div class="container-site grid grid-cols-1 lg:grid-cols-12 gap-10 lg:gap-16 items-start">
      <div class="lg:col-span-4 lg:sticky lg:top-28">
        <p class="text-[13.5px] font-medium text-gold-700">Tanya jawab</p>
        <h2 class="mt-2 text-[30px] sm:text-[36px] font-semibold tracking-[-0.028em] text-ink-900 leading-[1.12]">
          Pertanyaan yang sering diajukan
        </h2>
        <p class="mt-3.5 text-[15px] leading-relaxed text-ink-600">
          Hal-hal yang biasa ditanyakan sebelum memulai pengadaan unit maupun pemasangan perangkat.
        </p>

        <div class="mt-6 flex flex-col items-start gap-2.5">
          <a
            href="https://wa.me/622126055968?text=Halo%20PT%20Golden%20Solution%20Indonesia,%20saya%20ingin%20konsultasi%20kebutuhan%20keamanan"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-1.5 text-[14.5px] font-medium text-ink-900 hover:text-gold-700 transition-colors"
          >
            <span>Tanya langsung via WhatsApp</span>
            <svg class="w-4 h-4 text-ink-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="5" y1="12" x2="19" y2="12"/>
              <polyline points="12 5 19 12 12 19"/>
            </svg>
          </a>
        </div>
      </div>

      <div class="lg:col-span-8 border-t border-line-light divide-y divide-line-light">
        <div v-for="(item, i) in faqs" :key="item.q">
          <button
            type="button"
            class="w-full py-6 text-left flex items-center justify-between gap-6 text-[16.5px] font-medium transition-colors cursor-pointer"
            :class="openIndex === i ? 'text-ink-900' : 'text-ink-800 hover:text-ink-900'"
            @click="toggleFaq(i)"
            :aria-expanded="openIndex === i"
            :aria-controls="'faq-panel-' + i"
            :id="'faq-trigger-' + i"
          >
            <span>{{ item.q }}</span>
            <svg
              class="w-[18px] h-[18px] shrink-0 transition-[transform,color] duration-200"
              :class="openIndex === i ? 'rotate-45 text-ink-900' : 'text-ink-500'"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
              aria-hidden="true"
            >
              <line x1="12" y1="5" x2="12" y2="19"/>
              <line x1="5" y1="12" x2="19" y2="12"/>
            </svg>
          </button>

          <div
            v-show="openIndex === i"
            :id="'faq-panel-' + i"
            role="region"
            :aria-labelledby="'faq-trigger-' + i"
            class="pb-6 pr-8 sm:pr-10"
          >
            <p class="text-[15px] leading-[1.7] text-ink-600">{{ item.a }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
