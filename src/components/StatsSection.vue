<script setup lang="ts">
const standards = [
  {
    code: '01',
    title: 'Survey lokasi',
    detail: 'Penjadwalan cek lapangan sebelum pembelian agar jumlah dan sudut titik tepat guna',
  },
  {
    code: '02',
    title: 'Unit jalur resmi',
    detail: 'Perangkat asli dengan garansi distributor dan dukungan suku cadang resmi',
  },
  {
    code: '03',
    title: 'Instalasi terstruktur',
    detail: 'Pemasangan kabel terlindung pipa conduit dan penamaan tiap jalur secara rapi',
  },
  {
    code: '04',
    title: 'Dukungan purna jual',
    detail: 'Pendampingan setting aplikasi, pengecekan kendala, dan opsi perawatan berkala',
  },
]
</script>

<template>
  <section class="standards" aria-label="Standar layanan PT Golden Solution Indonesia">
    <div class="container">
      <div class="standards-grid">
        <div v-for="item in standards" :key="item.code" class="standard-item">
          <span class="mono-meta">{{ item.code }}</span>
          <h3>{{ item.title }}</h3>
          <p>{{ item.detail }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.standards {
  padding: var(--space-12) 0;
  background: var(--bg-page);
}

.standards-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: var(--space-5);
}

.standard-item {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  box-shadow: var(--shadow-sm);
}

.standard-item .mono-meta {
  display: inline-block;
  color: var(--gold-ink);
  padding-bottom: var(--space-1);
  border-bottom: 2px solid var(--gold-fill);
  margin-bottom: var(--space-3);
}

.standard-item h3 {
  font-size: 16px;
  margin-bottom: var(--space-2);
}

.standard-item p {
  font-size: 14px;
  line-height: 1.55;
  margin: 0;
}

@media (max-width: 960px) {
  .standards-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 520px) {
  .standards-grid {
    grid-template-columns: 1fr;
  }
}
</style>
