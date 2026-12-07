<script setup lang="ts">
import heroCameraImg from '@/assets/hero-security.jpg'

const systemColumns = [
  {
    domain: 'CCTV & VMS',
    brands: 'Siqura · Genetec',
    note: 'Kamera industri, thermal & kontrol terpusat',
  },
  {
    domain: 'Access & Door Lock',
    brands: 'LenelS2 · Genetec',
    note: 'Akses pintu kartu, biometrik & smart lock',
  },
  {
    domain: 'Perimeter & Plat',
    brands: 'Reconyx · Bushnell',
    note: 'Kamera luar ruang 4K & pembaca plat ALPR',
  },
  {
    domain: 'Armada & Fire Alarm',
    brands: 'Stonkam · Gedung',
    note: 'Kamera 360° kendaraan & deteksi kebakaran',
  },
]
</script>

<template>
  <section id="beranda" class="hero" aria-label="Pengenalan PT Golden Solution Indonesia">
    <div class="hero-stage">
      <!-- Scene Image positioned on the right with smooth background blend -->
      <div class="hero-scene" aria-hidden="true">
        <img
          :src="heroCameraImg"
          alt="Kamera pengawas dome dan bullet arsitektural terpasang rapi"
          class="hero-scene-img"
          width="1376"
          height="768"
          fetchpriority="high"
          decoding="async"
        />
        <div class="scene-fade-left"></div>
        <div class="scene-fade-bottom"></div>
      </div>

      <div class="container hero-inner">
        <div class="hero-copy">
          <div class="hero-kicker">
            <span class="sig-dot" aria-hidden="true"></span>
            <span>PT Golden Solution Indonesia</span>
          </div>

          <h1>Perangkat keamanan resmi dan jasa instalasi siap pakai</h1>

          <p class="hero-sub">
            Menjual dan memasang sistem CCTV, access door lock, fire alarm, kamera perimeter, dan kamera armada untuk rumah, kantor, hingga fasilitas industri
          </p>

          <div class="hero-actions">
            <a href="#kontak" class="btn btn-gold">Konsultasi &amp; survey</a>
            <a href="#produk" class="btn btn-secondary">Lihat katalog produk</a>
          </div>
        </div>
      </div>
    </div>

    <!-- Integrated Product Coverage Window rising along the bottom edge -->
    <div class="container hero-coverage-wrap">
      <div class="coverage-panel" role="region" aria-label="Ringkasan sistem keamanan dan partner resmi">
        <div class="coverage-bar">
          <span class="coverage-title">
            <span class="sig-dot sig-dot-live" aria-hidden="true"></span>
            <span>Sistem yang kami suplai &amp; pasang</span>
          </span>
          <span class="mono-meta">Jakarta &amp; seluruh Indonesia</span>
        </div>

        <div class="coverage-grid">
          <div v-for="col in systemColumns" :key="col.domain" class="coverage-cell">
            <span class="cell-domain">{{ col.domain }}</span>
            <strong class="cell-brands mono-meta">{{ col.brands }}</strong>
            <span class="cell-note">{{ col.note }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  position: relative;
  background: var(--bg-page);
  padding-top: 64px;
  padding-bottom: var(--space-12);
}

.hero-stage {
  position: relative;
  min-height: 540px;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero-scene {
  position: absolute;
  inset: 0;
  z-index: 0;
  pointer-events: none;
}

.hero-scene-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: right center;
}

.scene-fade-left {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to right,
    #f7f6f2 0%,
    #f7f6f2 38%,
    rgba(247, 246, 242, 0.88) 50%,
    rgba(247, 246, 242, 0.22) 66%,
    rgba(247, 246, 242, 0) 80%
  );
}

.scene-fade-bottom {
  position: absolute;
  inset: 0;
  background: linear-gradient(
    to top,
    #f7f6f2 0%,
    rgba(247, 246, 242, 0.72) 14%,
    rgba(247, 246, 242, 0) 36%
  );
}

.hero-inner {
  position: relative;
  z-index: 1;
  width: 100%;
  padding-top: var(--space-16);
  padding-bottom: var(--space-16);
}

.hero-copy {
  max-width: 580px;
}

.hero-kicker {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: 14px;
  line-height: 20px;
  font-weight: 500;
  color: var(--gold-ink);
  margin-bottom: var(--space-4);
}

.hero-copy h1 {
  margin-bottom: var(--space-4);
}

.hero-sub {
  font-size: 18px;
  line-height: 28px;
  color: var(--text-secondary);
  max-width: 34rem;
  margin-bottom: var(--space-6);
}

.hero-actions {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  flex-wrap: wrap;
}

/* Integrated Coverage Panel */
.hero-coverage-wrap {
  position: relative;
  z-index: 2;
  margin-top: -28px;
}

.coverage-panel {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-top: 2px solid var(--gold-fill);
  border-radius: var(--radius-xl);
  padding: var(--space-2);
  box-shadow: var(--shadow-float);
}

.coverage-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
  padding: var(--space-3) var(--space-4);
  border-bottom: 1px solid var(--hairline);
}

.coverage-title {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: 13px;
  font-weight: 500;
  color: var(--text-primary);
}

.coverage-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
}

.coverage-cell {
  padding: var(--space-4);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  border-right: 1px solid var(--hairline);
}

.coverage-cell:last-child {
  border-right: none;
}

.cell-domain {
  font-size: 15px;
  font-weight: 500;
  color: var(--text-primary);
}

.cell-brands {
  color: var(--accent);
}

.cell-note {
  font-size: 13px;
  line-height: 18px;
  color: var(--text-muted);
}

@media (max-width: 960px) {
  .hero-stage {
    min-height: auto;
    flex-direction: column-reverse;
  }

  .hero-scene {
    position: relative;
    width: calc(100% - 40px);
    max-width: 720px;
    aspect-ratio: 16 / 9;
    margin: 0 auto var(--space-6);
    border-radius: var(--radius-lg);
    overflow: hidden;
    border: 1px solid var(--hairline);
  }

  .scene-fade-left,
  .scene-fade-bottom {
    display: none;
  }

  .hero-inner {
    padding-top: var(--space-10);
    padding-bottom: var(--space-6);
  }

  .hero-coverage-wrap {
    margin-top: 0;
  }

  .coverage-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .coverage-cell:nth-child(2) {
    border-right: none;
  }

  .coverage-cell:nth-child(1),
  .coverage-cell:nth-child(2) {
    border-bottom: 1px solid var(--hairline);
  }
}

@media (max-width: 540px) {
  .hero-actions .btn {
    width: 100%;
  }

  .coverage-grid {
    grid-template-columns: 1fr;
  }

  .coverage-cell {
    border-right: none;
    border-bottom: 1px solid var(--hairline);
  }

  .coverage-cell:last-child {
    border-bottom: none;
  }
}
</style>
