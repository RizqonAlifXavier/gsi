<script setup lang="ts">
const reasons = [
  {
    icon: '<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="M9 12l2 2 4-4"/>',
    title: 'Perangkat resmi dan bergaransi',
    desc: 'Pengadaan langsung untuk brand Siqura, Genetec, Lenel, Reconyx, Bushnell, Stonkam, serta perlengkapan pendukung asli.',
  },
  {
    icon: '<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>',
    title: 'Teknisi internal berpengalaman',
    desc: 'Pemasangan di lapangan ditangani oleh tim yang memahami kelistrikan arus lemah, jaringan IP, dan struktur bangunan.',
  },
  {
    icon: '<circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/>',
    title: 'Dukungan teknis berkelanjutan',
    desc: 'Saat perlu penyesuaian sudut kamera, pindah perangkat, atau pengecekan error, tim support dapat langsung dihubungi.',
  },
  {
    icon: '<rect x="2" y="5" width="20" height="14" rx="2"/><line x1="2" y1="10" x2="22" y2="10"/>',
    title: 'RAB jelas sebelum pekerjaan',
    desc: 'Rincian harga unit, panjang kabel, dan biaya instalasi disepakati di awal tanpa tambahan mendadak di akhir proyek.',
  },
]
</script>

<template>
  <section class="section-block why-us" aria-label="Keunggulan PT Golden Solution Indonesia">
    <div class="container why-us-grid">
      <div class="why-us-copy">
        <div class="why-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Standar pengerjaan</span>
        </div>
        <h2>Dirancang agar sistem tetap stabil setelah serah terima</h2>
        <p class="why-desc">
          Keandalan CCTV, access control, maupun fire alarm bergantung pada kecocokan perangkat dan kerapian instalasi kabel di lapangan. Itu sebabnya kami mendampingi mulai dari pemilihan unit hingga perawatan berkala.
        </p>
      </div>

      <div class="reasons-grid">
        <article v-for="reason in reasons" :key="reason.title" class="reason-card">
          <span class="reason-icon" aria-hidden="true">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" v-html="reason.icon"></svg>
          </span>
          <h3>{{ reason.title }}</h3>
          <p>{{ reason.desc }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.why-us {
  background: var(--dark-page);
  color: var(--dark-text-primary);
  border-top: 1px solid var(--gold-hairline-dark);
  border-bottom: 1px solid var(--gold-hairline-dark);
}

.why-us-grid {
  display: grid;
  grid-template-columns: 0.85fr 1.15fr;
  gap: var(--space-12);
  align-items: start;
}

.why-kicker {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: 13px;
  line-height: 20px;
  font-weight: 500;
  color: var(--gold-on-dark);
  margin-bottom: var(--space-3);
}

.why-kicker .sig-dot {
  background: var(--gold-on-dark);
}

.why-us-copy h2 {
  color: var(--dark-text-primary);
  margin-bottom: var(--space-4);
}

.why-desc {
  color: var(--dark-text-secondary);
  font-size: 16px;
}

.reasons-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4);
}

.reason-card {
  background: var(--dark-card);
  border: 1px solid var(--dark-hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  box-shadow: inset 0 1px 0 rgba(212, 178, 106, 0.08);
  transition: border-color var(--dur-fast) var(--ease-out);
}

.reason-card:hover {
  border-color: var(--gold-hairline-dark);
}

.reason-icon {
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  width: 24px;
  height: 24px;
  color: var(--gold-on-dark);
  margin-bottom: var(--space-3);
}

.reason-card h3 {
  color: var(--dark-text-primary);
  font-size: 16px;
  margin-bottom: var(--space-2);
}

.reason-card p {
  color: var(--dark-text-secondary);
  font-size: 14px;
  line-height: 1.6;
  margin: 0;
}

@media (max-width: 960px) {
  .why-us-grid {
    grid-template-columns: 1fr;
    gap: var(--space-8);
  }
}

@media (max-width: 600px) {
  .reasons-grid {
    grid-template-columns: 1fr;
  }
}
</style>
