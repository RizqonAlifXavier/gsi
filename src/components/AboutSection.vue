<script setup lang="ts">
</script>

<template>
  <section id="tentang" class="about" aria-label="Tentang PT Golden Solution Indonesia">
    <div class="container">
      <div class="about-grid">
        <div class="about-visual">
          <div class="image-composition">
            <div class="main-image-wrap">
              <img
                src="https://images.unsplash.com/photo-1581092160607-ee22621dd758?w=800&auto=format&fit=crop&q=80"
                alt="Teknisi Berpengalaman PT Golden Solution Indonesia Melakukan Instalasi Sistem Keamanan"
                class="about-img-main"
                loading="lazy"
                decoding="async"
                width="480"
                height="520"
              />
              <div class="image-gradient-overlay"></div>
            </div>

            <!-- Inset Image (Consultation & Trust) -->
            <div class="inset-image-wrap">
              <img
                src="https://images.unsplash.com/photo-1517048676732-d65bc937f952?w=400&auto=format&fit=crop&q=80"
                alt="Konsultasi Perencanaan Sistem Keamanan Properti dengan Tim PT Golden Solution Indonesia"
                class="about-img-inset"
                loading="lazy"
                decoding="async"
                width="240"
                height="180"
              />
            </div>

            <!-- Experience Badge -->
            <div class="about-badge-card">
              <span class="badge-num">10+</span>
              <span class="badge-lbl">Tahun Pengalaman Melindungi Properti di Indonesia</span>
            </div>
          </div>
        </div>

        <div class="about-content">
          <span class="section-label">Tentang Kami</span>
          <h2>
            Mitra Keamanan Terpercaya untuk
            <span class="text-gold">Bisnis, Pabrik & Hunian Modern</span>
          </h2>

          <p class="about-lead">
            <strong>PT Golden Solution Indonesia</strong> adalah perusahaan resmi penyedia produk
            dan jasa instalasi sistem proteksi terpadu. Kami memahami bahwa keamanan properti,
            aset bisnis, dan keselamatan orang tersayang adalah prioritas yang tak bisa dikompromikan.
          </p>

          <p class="about-desc">
            Didukung oleh tim teknisi bersertifikasi dan peralatan berstandar internasional,
            kami telah berhasil mengamankan lebih dari <strong>500+ titik proyek</strong> di perkantoran,
            gudang logistik, pusat perbelanjaan, kawasan industri, hingga perumahan elit di seluruh Indonesia.
          </p>

          <div class="about-highlights">
            <div class="highlight-item">
              <div class="highlight-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="20 6 9 17 4 12"/></svg>
              </div>
              <div>
                <strong>Distributor Resmi & Produk Asli</strong>
                <p>Jaminan produk 100% original bergaransi resmi dari prinsipal global.</p>
              </div>
            </div>

            <div class="highlight-item">
              <div class="highlight-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="20 6 9 17 4 12"/></svg>
              </div>
              <div>
                <strong>Instalasi Bersertifikat & Rapi</strong>
                <p>Pemasangan kabel terstruktur, rapi, dan sesuai standar keamanan kelistrikan.</p>
              </div>
            </div>

            <div class="highlight-item">
              <div class="highlight-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="20 6 9 17 4 12"/></svg>
              </div>
              <div>
                <strong>Survey & Desain Sistem Gratis</strong>
                <p>Konsultasi menyeluruh, pemetaan blind spot, dan penawaran transparan tanpa biaya tersembunyi.</p>
              </div>
            </div>
          </div>

          <div class="about-actions">
            <a href="#kontak" class="btn btn-primary">
              Jadwalkan Survey Lokasi
            </a>
            <a href="#layanan" class="btn btn-outline-dark">
              Eksplorasi Solusi →
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about {
  padding: var(--section-padding);
  background: var(--gsi-gray-50);
  position: relative;
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

/* Image Composition */
.image-composition {
  position: relative;
  padding-bottom: 40px;
  padding-right: 40px;
}

.main-image-wrap {
  position: relative;
  border-radius: var(--radius-xl);
  overflow: hidden;
  box-shadow: var(--shadow-xl);
  aspect-ratio: 4 / 4.6;
}

.about-img-main {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.6s ease;
}

.main-image-wrap:hover .about-img-main {
  transform: scale(1.03);
}

.image-gradient-overlay {
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(10, 22, 40, 0.45) 0%, transparent 60%);
}

.inset-image-wrap {
  position: absolute;
  bottom: 0;
  right: 0;
  width: 52%;
  aspect-ratio: 4 / 3;
  border-radius: var(--radius-lg);
  overflow: hidden;
  border: 4px solid var(--gsi-white);
  box-shadow: var(--shadow-xl);
}

.about-img-inset {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.about-badge-card {
  position: absolute;
  top: 30px;
  left: -20px;
  background: var(--gsi-navy);
  color: var(--gsi-white);
  border: 2px solid var(--gsi-gold);
  border-radius: var(--radius-md);
  padding: 18px 22px;
  box-shadow: var(--shadow-lg);
  display: flex;
  flex-direction: column;
  max-width: 190px;
  animation: float 6s ease-in-out infinite;
}

.badge-num {
  font-size: 2.4rem;
  font-weight: 800;
  color: var(--gsi-gold);
  line-height: 1;
  margin-bottom: 4px;
}

.badge-lbl {
  font-size: 0.78rem;
  line-height: 1.4;
  color: rgba(255, 255, 255, 0.85);
  font-weight: 500;
}

/* Content */
.about-content .section-label {
  text-align: left;
  display: block;
}

.about-content h2 {
  margin-bottom: 20px;
}

.text-gold {
  color: var(--gsi-gold);
}

.about-lead {
  font-size: 1.05rem;
  color: var(--gsi-gray-700);
  line-height: 1.8;
  margin-bottom: 14px;
}

.about-desc {
  font-size: 0.95rem;
  color: var(--gsi-gray-600);
  line-height: 1.8;
  margin-bottom: 28px;
}

.about-highlights {
  display: grid;
  gap: 18px;
  margin-bottom: 36px;
}

.highlight-item {
  display: flex;
  gap: 16px;
  align-items: flex-start;
}

.highlight-icon {
  width: 40px;
  height: 40px;
  background: rgba(212, 168, 67, 0.12);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  margin-top: 2px;
}

.highlight-item strong {
  display: block;
  font-size: 0.95rem;
  color: var(--gsi-navy);
  margin-bottom: 3px;
}

.highlight-item p {
  font-size: 0.85rem;
  color: var(--gsi-gray-600);
  line-height: 1.6;
  margin: 0;
}

.about-actions {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

@media (max-width: 968px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 50px;
  }

  .image-composition {
    max-width: 480px;
    margin: 0 auto;
    padding-right: 20px;
  }

  .about-badge-card {
    left: 10px;
    top: 20px;
  }
}
</style>
