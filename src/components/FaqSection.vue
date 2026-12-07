<script setup lang="ts">
import { ref } from 'vue'

const openIndex = ref<number | null>(0)

const faqs = [
  {
    q: 'Apa saja produk dan jasa yang disediakan PT Golden Solution Indonesia?',
    a: 'Kami menyediakan perangkat dan instalasi CCTV, Access Control pintu, Smart Digital Door Lock, Fire Alarm System, kamera perimeter dan plat nomor, serta kamera kendaraan atau alat berat dari brand Siqura, Genetec, Lenel, Reconyx, Bushnell, Stonkam, dan lainnya.',
  },
  {
    q: 'Apakah bisa konsultasi dan survey lokasi terlebih dahulu sebelum membeli?',
    a: 'Bisa. Anda dapat menjadwalkan konsultasi kebutuhan dan survey lokasi lebih dulu agar tim teknisi dapat memetakan sudut pemasangan serta menghitung rincian biaya secara jelas.',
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
  <section id="faq" class="section-block faq-section" aria-label="Pertanyaan umum">
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Tanya jawab</span>
        </div>
        <h2>Pertanyaan yang sering diajukan</h2>
        <p>
          Informasi singkat seputar pengadaan perangkat, jadwal survey, dan garansi pemasangan
        </p>
      </div>

      <div class="faq-layout">
        <div class="faq-list">
          <div
            v-for="(item, i) in faqs"
            :key="item.q"
            class="faq-item"
            :class="{ open: openIndex === i }"
          >
            <button
              type="button"
              class="faq-question"
              @click="toggleFaq(i)"
              :aria-expanded="openIndex === i"
              :aria-controls="'faq-panel-' + i"
              :id="'faq-trigger-' + i"
            >
              <span>{{ item.q }}</span>
              <svg class="faq-chevron" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <polyline points="6 9 12 15 18 9"/>
              </svg>
            </button>

            <div
              v-show="openIndex === i"
              :id="'faq-panel-' + i"
              role="region"
              :aria-labelledby="'faq-trigger-' + i"
              class="faq-answer"
            >
              <p>{{ item.a }}</p>
            </div>
          </div>
        </div>

        <div class="faq-aside">
          <h3>Butuh rekomendasi titik pasang</h3>
          <p>
            Kirim foto denah atau jelaskan kondisi bangunan Anda agar kami bantu menyusun estimasi perangkat yang dibutuhkan.
          </p>
          <a
            href="https://wa.me/6281234567890?text=Halo%20PT%20Golden%20Solution%20Indonesia,%20saya%20ingin%20konsultasi%20kebutuhan%20keamanan"
            target="_blank"
            rel="noopener noreferrer"
            class="btn btn-primary"
          >
            Chat via WhatsApp
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.faq-section {
  background: var(--bg-card);
  border-bottom: 1px solid var(--hairline);
}

.faq-layout {
  display: grid;
  grid-template-columns: 1.35fr 0.65fr;
  gap: var(--space-8);
  align-items: start;
}

.faq-list {
  display: grid;
  gap: var(--space-3);
}

.faq-item {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  overflow: hidden;
  transition: border-color var(--dur-fast) var(--ease-out);
}

.faq-item.open {
  border-color: var(--gold-hairline);
  border-left: 3px solid var(--gold-fill);
}

.faq-question {
  width: 100%;
  min-height: 52px;
  padding: var(--space-4) var(--space-5);
  background: none;
  border: none;
  text-align: left;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--space-4);
  font-size: 16px;
  font-weight: 500;
  color: var(--text-primary);
  transition: background-color var(--dur-fast) var(--ease-out);
}

.faq-question:hover {
  background: var(--bg-page);
}

.faq-chevron {
  flex-shrink: 0;
  color: var(--text-muted);
  transition: transform var(--dur-fast) var(--ease-out), color var(--dur-fast) var(--ease-out);
}

.faq-item.open .faq-chevron {
  transform: rotate(180deg);
  color: var(--gold-ink);
}

.faq-answer {
  padding: 0 var(--space-5) var(--space-5);
}

.faq-answer p {
  font-size: 15px;
  line-height: 1.65;
  color: var(--text-secondary);
  margin: 0;
}

.faq-aside {
  background: var(--bg-page);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
}

.faq-aside h3 {
  margin-bottom: var(--space-2);
}

.faq-aside p {
  font-size: 14px;
  margin-bottom: var(--space-5);
}

.faq-aside .btn {
  width: 100%;
}

@media (max-width: 900px) {
  .faq-layout {
    grid-template-columns: 1fr;
  }
}
</style>
