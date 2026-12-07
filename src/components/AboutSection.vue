<script setup lang="ts">
const steps = [
  {
    number: '01',
    title: 'Konsultasi dan survey lokasi',
    desc: 'Sampaikan kondisi bangunan atau armada Anda. Tim teknisi dapat menjadwalkan pengecekan lapangan untuk memetakan sudut kamera, jalur kabel, serta titik akses pintu.',
  },
  {
    number: '02',
    title: 'Rekomendasi dan rincian RAB tertulis',
    desc: 'Anda menerima daftar perangkat resmi yang disarankan beserta rincian biaya pemasangan secara jelas di awal sebelum pekerjaan dimulai.',
  },
  {
    number: '03',
    title: 'Instalasi rapi, uji fungsi, dan garansi',
    desc: 'Pemasangan kabel tertata dalam pelindung standar, disusul pengaturan akses ke ponsel atau ruang kontrol, serta panduan penggunaan untuk tim Anda.',
  },
]

const deliverables = [
  'Pemetaan titik kamera dan blind spot lokasi',
  'Spesifikasi perangkat sesuai anggaran dan iklim kerja',
  'Jadwal instalasi yang menyesuaikan jam operasional',
  'Dukungan purna jual melalui telepon, WhatsApp, dan email',
]
</script>

<template>
  <section id="tentang" class="section-block about" aria-label="Cara kerja dan tentang PT Golden Solution Indonesia">
    <div class="container about-grid">
      <div class="about-summary">
        <div class="section-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Cara kerja dan profil</span>
        </div>
        <h2>Proses yang jelas dari survey hingga serah terima</h2>
        <p class="about-intro">
          <strong>PT Golden Solution Indonesia</strong> menangani pengadaan perangkat dan pekerjaan instalasi secara langsung. Pendekatan kami dibuat sederhana agar pemilik rumah, pengelola gedung, maupun tim pengadaan proyek dapat langsung memahami apa yang dipasang dan alasannya.
        </p>

        <div class="deliverable-panel">
          <div class="panel-head">
            <span class="mono-meta">Cakupan sebelum instalasi</span>
          </div>
          <ul class="deliverable-list">
            <li v-for="item in deliverables" :key="item">
              <span class="icon-col" aria-hidden="true">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                  <polyline points="20 6 9 17 4 12"/>
                </svg>
              </span>
              <span>{{ item }}</span>
            </li>
          </ul>
        </div>

        <div class="about-actions">
          <a href="#kontak" class="btn btn-primary">Jadwalkan survey lokasi</a>
          <a href="#produk" class="btn btn-secondary">Buka katalog produk</a>
        </div>
      </div>

      <ol class="steps-panel">
        <li v-for="step in steps" :key="step.number" class="step-row">
          <span class="step-index tabular">{{ step.number }}</span>
          <div class="step-body">
            <h3>{{ step.title }}</h3>
            <p>{{ step.desc }}</p>
          </div>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.about {
  background: var(--bg-page);
}

.about-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.05fr;
  gap: var(--space-12);
  align-items: start;
}

.about-summary h2 {
  margin-bottom: var(--space-4);
}

.about-intro {
  font-size: 16px;
  margin-bottom: var(--space-6);
}

.about-intro strong {
  color: var(--text-primary);
  font-weight: 500;
}

.deliverable-panel {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-top: 2px solid var(--gold-fill);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  margin-bottom: var(--space-6);
  box-shadow: var(--shadow-sm);
}

.panel-head {
  padding-bottom: var(--space-3);
  margin-bottom: var(--space-3);
  border-bottom: 1px solid var(--hairline);
}

.panel-head .mono-meta {
  color: var(--gold-ink);
}

.deliverable-list {
  display: grid;
  gap: var(--space-2);
}

.deliverable-list li {
  display: flex;
  align-items: flex-start;
  gap: var(--space-2);
  font-size: 14px;
  line-height: 20px;
  color: var(--text-primary);
}

.icon-col {
  width: 18px;
  height: 20px;
  display: inline-flex;
  align-items: center;
  color: var(--text-muted);
  flex-shrink: 0;
}

.about-actions {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-3);
}

.steps-panel {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  box-shadow: var(--shadow-sm);
  display: grid;
  gap: var(--space-6);
}

.step-row {
  display: grid;
  grid-template-columns: 36px 1fr;
  gap: var(--space-4);
  padding-bottom: var(--space-6);
  border-bottom: 1px solid var(--hairline);
}

.step-row:last-child {
  padding-bottom: 0;
  border-bottom: none;
}

.step-index {
  font-family: var(--font-mono);
  font-size: 14px;
  line-height: 24px;
  font-weight: 500;
  color: var(--accent);
}

.step-body h3 {
  margin-bottom: var(--space-2);
}

.step-body p {
  font-size: 15px;
  margin: 0;
}

@media (max-width: 900px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: var(--space-8);
  }
}

@media (max-width: 520px) {
  .about-actions .btn {
    width: 100%;
  }
}
</style>
