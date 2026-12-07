<script setup lang="ts">
interface DeploymentCase {
  sector: string
  scope: string
  stack: string
  summary: string
}

const deploymentCases: DeploymentCase[] = [
  {
    sector: 'Pergudangan & kawasan industri',
    scope: 'Pengawasan perimeter dan area produksi',
    stack: 'Siqura · Genetec Omnicast',
    summary:
      'Kamera bodi tahan cuaca dan suhu tinggi untuk gerbang bongkar muat, area penyimpanan, serta ruang kontrol multi-lokasi.',
  },
  {
    sector: 'Perkantoran & gedung bertingkat',
    scope: 'Kontrol akses pintu dan deteksi dini',
    stack: 'LenelS2 OnGuard · Fire Alarm',
    summary:
      'Pengaturan akses pintu ruang server, lift karyawan, dan apartemen menggunakan kartu RFID, biometrik, atau kredensial ponsel.',
  },
  {
    sector: 'Armada logistik & area terpencil',
    scope: 'Pemantauan kendaraan dan objek luar ruang',
    stack: 'Stonkam 360° · Reconyx · Bushnell',
    summary:
      'Kamera blind spot truk dan alat berat, pembaca plat nomor otomatis di gerbang, serta kamera perimeter hemat baterai tanpa kabel.',
  },
]
</script>

<template>
  <section id="penerapan" class="section-block deployment" aria-label="Sektor penerapan sistem keamanan">
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Sektor penerapan</span>
        </div>
        <h2>Contoh konfigurasi untuk tiap jenis lokasi</h2>
        <p>
          Setiap lokasi memiliki kebutuhan perangkat yang berbeda—mulai dari skala bangunan residensial hingga kawasan operasi industri
        </p>
      </div>

      <div class="cases-grid">
        <article
          v-for="item in deploymentCases"
          :key="item.sector"
          class="case-card"
        >
          <span class="mono-meta case-scope">{{ item.scope }}</span>
          <h3>{{ item.sector }}</h3>
          <p class="case-summary">{{ item.summary }}</p>
          <div class="case-foot">
            <span class="mono-meta">Perangkat terkait</span>
            <span class="case-stack mono-meta">{{ item.stack }}</span>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.deployment {
  background: var(--bg-page);
  border-bottom: 1px solid var(--hairline);
}

.cases-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.case-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  display: flex;
  flex-direction: column;
  box-shadow: var(--shadow-sm);
  transition: border-color var(--dur-fast) var(--ease-out);
}

.case-card:hover {
  border-color: var(--gold-hairline);
}

.case-scope {
  display: block;
  margin-bottom: var(--space-2);
}

.case-card h3 {
  margin-bottom: var(--space-3);
}

.case-summary {
  font-size: 15px;
  line-height: 1.6;
  margin-bottom: var(--space-6);
  flex: 1;
}

.case-foot {
  padding-top: var(--space-4);
  border-top: 1px solid var(--hairline);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.case-stack {
  color: var(--accent);
  font-weight: 500;
}

@media (max-width: 960px) {
  .cases-grid {
    grid-template-columns: 1fr;
  }
}
</style>
