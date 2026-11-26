<script setup lang="ts">
const reasons = [
  {
    icon: `<svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>`,
    title: 'Produk 100% Original & Bergaransi',
    desc: 'Kami adalah authorized partner & integrator resmi merek terkemuka dunia seperti Siqura, Genetec, Lenel, Reconyx, Bushnell, Stonkam, dan lainnya dengan jaminan garansi resmi.',
  },
  {
    icon: `<svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>`,
    title: 'Teknisi Tersertifikasi & Berpengalaman',
    desc: 'Pemasangan ditangani langsung oleh engineer & teknisi ahli bersertifikat resmi dengan standar kerapian instalasi kabel conduit terbaik.',
  },
  {
    icon: `<svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>`,
    title: 'Layanan Darurat & Support 24/7',
    desc: 'Bantuan teknis dan troubleshooting darurat siap melayani kapan saja saat terjadi kendala pada sistem pengawasan Anda.',
  },
  {
    icon: `<svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>`,
    title: 'Harga Bersaing & Transparansi RAB',
    desc: 'Penawaran harga terbaik langsung distributor tanpa biaya terselubung, lengkap dengan Rencana Anggaran Biaya (RAB) resmi.',
  },
]
</script>

<template>
  <section class="why-us" aria-label="Keunggulan PT Golden Solution Indonesia">
    <div class="container">
      <div class="why-us-grid">
        <div class="why-us-content">
          <span class="section-label">Mengapa Memilih Kami</span>
          <h2>
            Investasi Keamanan Jangka Panjang yang
            <span class="text-gold">Pasti & Bebas Khawatir</span>
          </h2>
          <p class="why-desc">
            Keamanan bukan sekadar memasang kamera atau kunci pintu. Di <strong>PT Golden Solution Indonesia</strong>, kami mengintegrasikan teknologi terkini dengan instalasi profesional untuk memberikan rasa aman seutuhnya bagi aset berharga Anda.
          </p>

          <div class="cert-proof">
            <div class="proof-number">
              <strong>99.8%</strong>
              <span>Tingkat Kepuasan Klien</span>
            </div>
            <div class="proof-divider"></div>
            <div class="proof-number">
              <strong>100%</strong>
              <span>Garansi Original Produk</span>
            </div>
          </div>
        </div>

        <div class="reasons-grid">
          <div v-for="(reason, i) in reasons" :key="i" class="reason-card">
            <div class="reason-icon" v-html="reason.icon"></div>
            <div class="reason-text">
              <h3>{{ reason.title }}</h3>
              <p>{{ reason.desc }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.why-us {
  padding: var(--section-padding);
  background: linear-gradient(135deg, var(--gsi-navy) 0%, var(--gsi-navy-mid) 100%);
  position: relative;
  overflow: hidden;
}

.why-us::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: radial-gradient(rgba(212, 168, 67, 0.08) 1px, transparent 1px);
  background-size: 24px 24px;
  pointer-events: none;
}

.why-us-grid {
  display: grid;
  grid-template-columns: 1fr 1.15fr;
  gap: 60px;
  align-items: center;
  position: relative;
  z-index: 1;
}

.why-us-content .section-label {
  text-align: left;
  display: block;
}

.why-us-content h2 {
  color: var(--gsi-white);
  margin-bottom: 20px;
  line-height: 1.3;
}

.text-gold {
  color: var(--gsi-gold);
}

.why-desc {
  color: rgba(255, 255, 255, 0.75);
  font-size: 1.02rem;
  line-height: 1.8;
  margin-bottom: 32px;
}

.why-desc strong {
  color: var(--gsi-white);
}

.cert-proof {
  display: flex;
  align-items: center;
  gap: 28px;
  padding: 20px 24px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(212, 168, 67, 0.25);
  border-radius: var(--radius-md);
  max-width: 420px;
}

.proof-number strong {
  display: block;
  font-size: 2rem;
  font-weight: 800;
  color: var(--gsi-gold);
  line-height: 1;
  margin-bottom: 4px;
}

.proof-number span {
  font-size: 0.8rem;
  color: rgba(255, 255, 255, 0.8);
}

.proof-divider {
  width: 1px;
  height: 40px;
  background: rgba(255, 255, 255, 0.15);
}

.reasons-grid {
  display: grid;
  gap: 18px;
}

.reason-card {
  display: flex;
  gap: 18px;
  padding: 22px 24px;
  background: rgba(255, 255, 255, 0.04);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: var(--radius-md);
  transition: all var(--transition-normal);
}

.reason-card:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(212, 168, 67, 0.35);
  transform: translateX(4px);
}

.reason-icon {
  width: 50px;
  height: 50px;
  background: rgba(212, 168, 67, 0.12);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  color: var(--gsi-gold);
}

.reason-text h3 {
  color: var(--gsi-white);
  font-size: 1.05rem;
  margin-bottom: 6px;
}

.reason-text p {
  color: rgba(255, 255, 255, 0.65);
  font-size: 0.88rem;
  line-height: 1.65;
  margin: 0;
}

@media (max-width: 968px) {
  .why-us-grid {
    grid-template-columns: 1fr;
    gap: 40px;
  }
}
</style>
