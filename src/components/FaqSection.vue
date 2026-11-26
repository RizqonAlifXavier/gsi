<script setup lang="ts">
import { ref } from 'vue'

const openIndex = ref<number | null>(0)

const faqs = [
  {
    q: 'Apa saja sistem keamanan yang disediakan PT Golden Solution Indonesia?',
    a: 'Kami menyediakan solusi sistem keamanan enterprise & industri terpadu meliputi: CCTV & Thermal Industri (Siqura, Genetec Omnicast VMS), Enterprise Access Control (LenelS2 OnGuard, Genetec Synergis), Kamera Taktis & License Plate ALPR (Reconyx, Bushnell), Sistem Kamera Kendaraan & Alat Berat MDVR (Stonkam), serta integrasi sistem keamanan khusus lainnya.'
  },
  {
    q: 'Apakah melayani survey lokasi gratis dan konsultasi desain sistem?',
    a: 'Ya! Kami memberikan fasilitas survey lokasi gratis dan konsultasi teknis tanpa dipungut biaya untuk wilayah Jabodetabek dan proyek komersial di seluruh Indonesia. Tim kami akan memetakan titik blind spot dan memberikan rekomendasi sistem yang paling efisien sesuai anggaran Anda.'
  },
  {
    q: 'Berapa lama garansi produk dan instalasi yang diberikan?',
    a: 'Seluruh produk perangkat keras kami dijamin 100% original dengan garansi resmi distributor selama 1 hingga 3 tahun (ganti unit / perbaikan pabrik). Selain itu, kami memberikan garansi jasa instalasi dan kabel, serta dukungan teknisi darurat 24/7.'
  },
  {
    q: 'Apakah kamera CCTV bisa dipantau langsung dari HP dari luar kota/luar negeri?',
    a: 'Tentu bisa. Seluruh sistem CCTV IP maupun NVR/DVR yang kami pasang dikonfigurasikan dengan aplikasi mobile resmi (iOS & Android) berbasis cloud P2P. Anda dapat memantau rekaman langsung, memutar ulang rekaman (playback), dan menerima notifikasi deteksi pergerakan secara real-time dari mana saja selama ada koneksi internet.'
  },
  {
    q: 'Bagaimana cara pemesanan atau meminta penawaran harga resmi (quotation)?',
    a: 'Anda dapat langsung menghubungi kami melalui WhatsApp di +62 812-3456-7890, mengisi formulir di website ini, atau mengirimkan email ke sales@gsindonesia.com / sales1@gsindonesia.com. Tim sales kami akan merespon dalam waktu maksimal 15 menit pada jam kerja.'
  }
]

function toggleFaq(index: number) {
  openIndex.value = openIndex.value === index ? null : index
}
</script>

<template>
  <section id="faq" class="faq-section" aria-label="Pertanyaan Umum Seputar CCTV dan Sistem Keamanan">
    <div class="container">
      <div class="section-heading">
        <span class="section-label">Tanya Jawab (FAQ)</span>
        <h2>
          Pertanyaan yang Sering
          <span class="text-gold">Diajukan</span>
        </h2>
        <p>
          Temukan jawaban cepat seputar pengadaan, instalasi, dan garansi sistem keamanan kami.
        </p>
      </div>

      <div class="faq-list">
        <div
          v-for="(item, i) in faqs"
          :key="i"
          class="faq-item"
          :class="{ open: openIndex === i }"
        >
          <button
            class="faq-question"
            @click="toggleFaq(i)"
            :aria-expanded="openIndex === i"
          >
            <span>{{ item.q }}</span>
            <span class="faq-icon" aria-hidden="true">
              {{ openIndex === i ? '−' : '+' }}
            </span>
          </button>

          <div class="faq-answer" v-show="openIndex === i">
            <p>{{ item.a }}</p>
          </div>
        </div>
      </div>

      <div class="faq-cta-banner">
        <div class="cta-banner-text">
          <strong>Punya Pertanyaan Khusus Terkait Proyek Anda?</strong>
          <p>Tim ahli teknis kami siap berdiskusi dan memberikan rekomendasi teknis terbaik.</p>
        </div>
        <a
          href="https://wa.me/6281234567890?text=Halo%20PT%20Golden%20Solution%20Indonesia,%20saya%20ingin%20konsultasi%20mengenai%20kebutuhan%20keamanan"
          target="_blank"
          rel="noopener noreferrer"
          class="btn btn-primary"
        >
          Chat WhatsApp Langsung
        </a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.faq-section {
  padding: var(--section-padding);
  background: var(--gsi-gray-50);
}

.text-gold {
  color: var(--gsi-gold);
}

.faq-list {
  max-width: 860px;
  margin: 0 auto 50px;
  display: grid;
  gap: 16px;
}

.faq-item {
  background: var(--gsi-white);
  border: 1px solid var(--gsi-gray-200);
  border-radius: var(--radius-md);
  overflow: hidden;
  transition: all var(--transition-normal);
}

.faq-item.open {
  border-color: var(--gsi-gold);
  box-shadow: 0 8px 24px rgba(212, 168, 67, 0.12);
}

.faq-question {
  width: 100%;
  padding: 22px 28px;
  background: none;
  border: none;
  text-align: left;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  cursor: pointer;
  font-family: inherit;
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--gsi-navy);
  transition: color var(--transition-fast);
}

.faq-question:hover {
  color: var(--gsi-gold-dark);
}

.faq-icon {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: var(--gsi-gray-100);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.3rem;
  font-weight: 600;
  color: var(--gsi-navy);
  flex-shrink: 0;
  transition: all var(--transition-fast);
}

.faq-item.open .faq-icon {
  background: var(--gsi-navy);
  color: var(--gsi-gold);
}

.faq-answer {
  padding: 0 28px 24px 28px;
  animation: fadeIn 0.3s ease;
}

.faq-answer p {
  font-size: 0.95rem;
  line-height: 1.8;
  color: var(--gsi-gray-600);
  margin: 0;
}

/* Bottom CTA Banner */
.faq-cta-banner {
  max-width: 860px;
  margin: 0 auto;
  background: linear-gradient(135deg, var(--gsi-navy) 0%, var(--gsi-navy-mid) 100%);
  border-radius: var(--radius-lg);
  padding: 32px 40px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 24px;
  flex-wrap: wrap;
  border: 1px solid rgba(212, 168, 67, 0.3);
}

.cta-banner-text strong {
  display: block;
  color: var(--gsi-white);
  font-size: 1.15rem;
  margin-bottom: 6px;
}

.cta-banner-text p {
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.9rem;
  margin: 0;
}

@media (max-width: 768px) {
  .faq-question {
    padding: 18px 20px;
    font-size: 0.96rem;
  }

  .faq-answer {
    padding: 0 20px 20px 20px;
  }

  .faq-cta-banner {
    padding: 24px;
    flex-direction: column;
    text-align: center;
  }
}
</style>

