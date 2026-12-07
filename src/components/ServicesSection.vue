<script setup lang="ts">
import { ref, computed } from 'vue'

interface ServiceItem {
  id: string
  segment: 'residential' | 'office' | 'industrial'
  segmentLabel: string
  title: string
  desc: string
  highlights: string[]
  iconPath: string
}

const activeSegment = ref<'all' | 'residential' | 'office' | 'industrial'>('all')

const segments = [
  { id: 'all', label: 'Semua layanan' },
  { id: 'residential', label: 'Rumah & ruko' },
  { id: 'office', label: 'Kantor & gedung' },
  { id: 'industrial', label: 'Pabrik & armada' },
] as const

const services: ServiceItem[] = [
  {
    id: 'cctv',
    segment: 'residential',
    segmentLabel: 'Rumah, ruko & kantor',
    title: 'Kamera CCTV & pengawasan',
    desc: 'Pantau rumah, toko, dan area usaha dengan rekaman jelas siang maupun malam langsung melalui ponsel.',
    highlights: [
      'Kamera indoor, outdoor, dan putar 360 derajat',
      'Rekaman tersimpan rapi di NVR atau DVR',
      'Akses pantauan jarak jauh di Android dan iOS',
    ],
    iconPath: '<path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/>',
  },
  {
    id: 'doorlock',
    segment: 'residential',
    segmentLabel: 'Rumah & apartemen',
    title: 'Smart digital door lock',
    desc: 'Pengunci pintu digital tanpa anak kunci konvensional untuk hunian, apartemen, dan ruang pimpinan.',
    highlights: [
      'Pembukaan via sidik jari, PIN, kartu, dan kunci mekanis',
      'Mengunci otomatis saat daun pintu tertutup rapat',
      'Alarm peringatan ketika terjadi upaya buka paksa',
    ],
    iconPath: '<rect x="3" y="11" width="18" height="11" rx="2" ry="2"/><path d="M7 11V7a5 5 0 0 1 10 0v4"/>',
  },
  {
    id: 'access',
    segment: 'office',
    segmentLabel: 'Kantor & gedung',
    title: 'Access control & pintu akses',
    desc: 'Pengaturan hak masuk ruangan dan integrasi pintu gedung dengan sistem enterprise LenelS2 dan Genetec.',
    highlights: [
      'Mendukung kartu RFID, biometrik, dan akses mobile',
      'Terhubung ke kontrol lift serta gerbang lobi',
      'Catatan riwayat keluar-masuk tercatat per pengguna',
    ],
    iconPath: '<rect x="2" y="4" width="20" height="16" rx="2"/><path d="M7 15h0M2 9.5h20"/>',
  },
  {
    id: 'fire',
    segment: 'office',
    segmentLabel: 'Gedung & gudang',
    title: 'Fire alarm & deteksi dini',
    desc: 'Deteksi awal asap dan kenaikan suhu tidak wajar agar langkah penanganan darurat segera berjalan.',
    highlights: [
      'Sensor asap dan sensor panas sesuai tipe ruangan',
      'Panel kontrol zonasi dengan indikator alarm jelas',
      'Dirancang mengikuti standar keselamatan gedung',
    ],
    iconPath: '<path d="M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/><line x1="12" y1="9" x2="12" y2="13"/><line x1="12" y1="17" x2="12.01" y2="17"/>',
  },
  {
    id: 'installation',
    segment: 'industrial',
    segmentLabel: 'Layanan teknisi',
    title: 'Jasa instalasi & perawatan',
    desc: 'Pemasangan kabel terstruktur, konfigurasi jaringan keamanan, serta pengecekan berkala oleh teknisi kami.',
    highlights: [
      'Survey titik pemasangan sebelum pengadaan dimulai',
      'Kabel terlindung pipa conduit agar aman dan tahan lama',
      'Pendampingan purna jual dan perbaikan perangkat',
    ],
    iconPath: '<path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>',
  },
  {
    id: 'fleet-perimeter',
    segment: 'industrial',
    segmentLabel: 'Pabrik, tambang & armada',
    title: 'Kamera industri & kendaraan',
    desc: 'Solusi kamera tahan ledakan, kamera perimeter tanpa listrik tetap, serta sistem kamera 360 derajat kendaraan.',
    highlights: [
      'Kamera industri Siqura dan kamera taktis Reconyx/Bushnell',
      'Kamera 360 derajat dan MDVR armada dari Stonkam',
      'Tersedia kamera baca plat nomor untuk akses gerbang',
    ],
    iconPath: '<rect x="1" y="3" width="15" height="13"/><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"/><circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/>',
  },
]

const filteredServices = computed(() => {
  if (activeSegment.value === 'all') return services
  return services.filter(s => s.segment === activeSegment.value)
})
</script>

<template>
  <section id="layanan" class="section-block services" aria-label="Layanan PT Golden Solution Indonesia">
    <div class="container">
      <div class="services-top">
        <div class="section-header">
          <div class="section-kicker">
            <span class="sig-dot" aria-hidden="true"></span>
            <span>Layanan dan sistem</span>
          </div>
          <h2>Solusi keamanan sesuai kebutuhan lokasi</h2>
          <p>
            Pilih kelompok lokasi di bawah untuk melihat sistem dan jasa pemasangan yang paling relevan
          </p>
        </div>

        <div class="segment-filter" role="group" aria-label="Filter layanan menurut lokasi">
          <button
            v-for="seg in segments"
            :key="seg.id"
            type="button"
            class="segment-btn"
            :class="{ active: activeSegment === seg.id }"
            :aria-pressed="activeSegment === seg.id"
            @click="activeSegment = seg.id"
          >
            {{ seg.label }}
          </button>
        </div>
      </div>

      <div class="services-grid">
        <article
          v-for="service in filteredServices"
          :key="service.id"
          class="service-card"
        >
          <div class="service-head">
            <span class="icon-frame" aria-hidden="true">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" v-html="service.iconPath"></svg>
            </span>
            <span class="mono-meta">{{ service.segmentLabel }}</span>
          </div>

          <h3>{{ service.title }}</h3>
          <p class="service-desc">{{ service.desc }}</p>

          <ul class="service-highlights">
            <li v-for="item in service.highlights" :key="item">
              <span class="check-box" aria-hidden="true">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                  <polyline points="20 6 9 17 4 12"/>
                </svg>
              </span>
              <span>{{ item }}</span>
            </li>
          </ul>

          <div class="service-foot">
            <a href="#kontak" class="service-link">
              <span>Konsultasikan layanan ini</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <line x1="5" y1="12" x2="19" y2="12"/>
                <polyline points="12 5 19 12 12 19"/>
              </svg>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  background: var(--bg-card);
  border-top: 1px solid var(--hairline);
  border-bottom: 1px solid var(--hairline);
}

.services-top {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: var(--space-6);
  flex-wrap: wrap;
  margin-bottom: var(--space-10);
}

.services-top .section-header {
  margin-bottom: 0;
}

.segment-filter {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

.segment-btn {
  height: 36px;
  padding: 0 var(--space-4);
  border-radius: var(--radius-md);
  border: 1px solid var(--hairline-strong);
  background: var(--bg-page);
  color: var(--text-secondary);
  font-size: 14px;
  font-weight: 500;
  white-space: nowrap;
  transition:
    background-color var(--dur-fast) var(--ease-out),
    border-color var(--dur-fast) var(--ease-out),
    color var(--dur-fast) var(--ease-out);
}

.segment-btn:hover {
  color: var(--text-primary);
  background: var(--bg-raised);
}

.segment-btn.active {
  background: var(--text-primary);
  border-color: var(--gold-fill-border);
  color: var(--bg-card);
  box-shadow: inset 0 -2px 0 var(--gold-fill);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.service-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  display: flex;
  flex-direction: column;
  box-shadow: var(--shadow-sm);
  transition: border-color var(--dur-fast) var(--ease-out);
}

.service-card:hover {
  border-color: var(--gold-hairline);
}

.service-head {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  margin-bottom: var(--space-4);
}

.icon-frame {
  width: 24px;
  height: 24px;
  display: inline-flex;
  align-items: center;
  justify-content: flex-start;
  color: var(--gold-ink);
  flex-shrink: 0;
}

.service-card h3 {
  margin-bottom: var(--space-2);
}

.service-desc {
  font-size: 15px;
  color: var(--text-secondary);
  margin-bottom: var(--space-5);
}

.service-highlights {
  display: grid;
  gap: var(--space-2);
  padding-top: var(--space-4);
  margin-top: auto;
  margin-bottom: var(--space-5);
  border-top: 1px solid var(--hairline);
}

.service-highlights li {
  display: flex;
  align-items: flex-start;
  gap: var(--space-2);
  font-size: 14px;
  line-height: 20px;
  color: var(--text-primary);
}

.check-box {
  width: 18px;
  height: 20px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--text-muted);
  flex-shrink: 0;
}

.service-foot {
  padding-top: var(--space-3);
  border-top: 1px solid var(--hairline);
}

.service-link {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  min-height: 36px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
}

.service-link:hover {
  color: var(--accent);
}

@media (max-width: 1024px) {
  .services-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .services-grid {
    grid-template-columns: 1fr;
  }

  .segment-btn {
    height: 40px;
  }
}
</style>
