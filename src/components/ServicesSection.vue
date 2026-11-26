<script setup lang="ts">
const services = [
  {
    image: 'https://images.unsplash.com/photo-1557597774-9d273605dfa9?w=600&auto=format&fit=crop&q=80',
    tag: 'Populer & Esensial',
    title: 'CCTV & Surveillance System',
    desc: 'Pengadaan dan instalasi kamera CCTV analog & IP Camera resolusi tinggi (2MP hingga 4K UHD) dengan AI Smart Detection, inframerah night vision warna, dan pemantauan live dari ponsel.',
    features: [
      'Kamera Dome & Bullet Outdoor/Indoor',
      'NVR / DVR Storage Kapasitas Besar',
      'Aplikasi Live Streaming iOS & Android',
      'AI Human & Vehicle Motion Detection'
    ],
    linkText: 'Konsultasi CCTV'
  },
  {
    image: 'https://images.unsplash.com/photo-1584438784894-089d6a62b8fa?w=600&auto=format&fit=crop&q=80',
    tag: 'Akses Kantor & Pabrik',
    title: 'Access Control & Time Attendance',
    desc: 'Sistem pembatasan akses pintu masuk gedung dan integrasi mesin absensi digital karyawan dengan teknologi sensor biometrik sidik jari, kartu proximity RFID, dan pengenalan wajah pintar.',
    features: [
      'Face Recognition Terminal (Anti-Mask)',
      'Fingerprint Scanner Presisi Tinggi',
      'Kartu Mifare / RFID Proximity Card',
      'Laporan Presensi Otomatis & Terpusat'
    ],
    linkText: 'Pilih Sistem Access'
  },
  {
    image: 'https://images.unsplash.com/photo-1558002038-1055907df827?w=600&auto=format&fit=crop&q=80',
    tag: 'Modern & Estetik',
    title: 'Smart Digital Door Lock',
    desc: 'Ganti kunci pintu konvensional Anda dengan smart lock otomatis berteknologi tinggi untuk rumah tinggal, villa, apartemen, dan ruang direksi dengan 5 metode pembukaan pintu terpercaya.',
    features: [
      'Akses Sidik Jari & Kode PIN Rahasia',
      'Koneksi Aplikasi WiFi & Remote Unlock',
      'Fitur Auto-Lock & Alarm Anti-Bongkar',
      'Baterai Awet & Port Darurat USB'
    ],
    linkText: 'Lihat Koleksi Door Lock'
  },
  {
    image: 'https://images.unsplash.com/photo-1582139329536-e7284fece509?w=600&auto=format&fit=crop&q=80',
    tag: 'Standar Keselamatan Gedung',
    title: 'Fire Alarm & Safety System',
    desc: 'Proteksi dini terhadap bahaya kebakaran dengan instalasi sistem alarm pemadam api konvensional dan addressable yang sensitif mendeteksi asap, kenaikan suhu panas, dan kobaran api.',
    features: [
      'Smoke & Heat Detector Sensitif',
      'Master Control Fire Alarm (MCFA)',
      'Manual Call Point & Bell Strobe',
      'Sertifikasi Kelayakan Damkar Gedung'
    ],
    linkText: 'Pasang Fire Alarm'
  },
  {
    image: 'https://images.unsplash.com/photo-1621905251189-08b45d6a269e?w=600&auto=format&fit=crop&q=80',
    tag: 'Teknisi Tersertifikasi',
    title: 'Jasa Instalasi & Maintenance',
    desc: 'Layanan pemasangan kabel data UTP, instalasi conduit pipa pelindung, setting konfigurasi jaringan keamanan, serta kontrak perawatan berkala (maintenance) pencegahan kerusakan sistem.',
    features: [
      'Pemasangan Rapi Sesuai SOP Standar',
      'Kabel Berkualitas Tinggi Tahan Cuaca',
      'Troubleshooting Cepat Siap 24/7',
      'Garansi Jasa Pemasangan Resmi'
    ],
    linkText: 'Panggil Teknisi'
  },
  {
    image: 'https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=600&auto=format&fit=crop&q=80',
    tag: 'Komunikasi Aman',
    title: 'Intercom & Video Doorphone',
    desc: 'Sistem komunikasi visual 2 arah untuk menyaring tamu sebelum membuka pintu pagar atau lobby gedung. Dilengkapi kamera sudut lebar, audio jernih, dan integrasi relay pembuka pintu pagar otomatis.',
    features: [
      'Layar Monitor Indoor Touchscreen HD',
      'Kamera Outdoor Anti Air (IP65)',
      'Terhubung ke Smartphone via Cloud',
      'Kompatibel Pagar & Barrier Gate'
    ],
    linkText: 'Konsultasi Intercom'
  }
]
</script>

<template>
  <section id="layanan" class="services" aria-label="Layanan Sistem Keamanan PT Golden Solution Indonesia">
    <div class="container">
      <div class="section-heading">
        <span class="section-label">Layanan Profesional</span>
        <h2>
          Solusi Keamanan Terlengkap untuk
          <span class="text-gold">Segala Skala Properti</span>
        </h2>
        <p>
          Mulai dari residensial, ruko, perkantoran, perbankan, pergudangan, hingga kawasan industri manufaktur berskala besar.
        </p>
      </div>

      <div class="services-grid">
        <article
          v-for="(service, i) in services"
          :key="i"
          class="service-card"
        >
          <div class="service-media">
            <img
              :src="service.image"
              :alt="'Layanan ' + service.title + ' - PT Golden Solution Indonesia'"
              class="service-img"
              loading="lazy"
              decoding="async"
              width="360"
              height="220"
            />
            <div class="media-tag">{{ service.tag }}</div>
          </div>

          <div class="service-body">
            <h3>{{ service.title }}</h3>
            <p>{{ service.desc }}</p>

            <ul class="service-features" aria-label="Fitur Unggulan">
              <li v-for="feature in service.features" :key="feature">
                <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="20 6 9 17 4 12"/></svg>
                <span>{{ feature }}</span>
              </li>
            </ul>

            <a href="#kontak" class="service-cta">
              {{ service.linkText }}
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="9 18 15 12 9 6"/></svg>
            </a>
          </div>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.services {
  padding: var(--section-padding);
  background: var(--gsi-white);
}

.text-gold {
  color: var(--gsi-gold);
}

.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 32px;
}

.service-card {
  background: var(--gsi-white);
  border: 1px solid var(--gsi-gray-200);
  border-radius: var(--radius-lg);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  transition: transform var(--transition-normal), box-shadow var(--transition-normal), border-color var(--transition-normal);
  position: relative;
}

.service-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 16px 40px rgba(10, 22, 40, 0.1);
  border-color: rgba(212, 168, 67, 0.4);
}

.service-media {
  position: relative;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  background: var(--gsi-navy);
}

.service-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
  display: block;
}

.service-card:hover .service-img {
  transform: scale(1.08);
}

.media-tag {
  position: absolute;
  top: 14px;
  left: 14px;
  background: rgba(10, 22, 40, 0.85);
  backdrop-filter: blur(8px);
  color: var(--gsi-gold-light);
  font-size: 0.75rem;
  font-weight: 700;
  padding: 5px 12px;
  border-radius: var(--radius-full);
  border: 1px solid rgba(212, 168, 67, 0.35);
  letter-spacing: 0.5px;
}

.service-body {
  padding: 28px 24px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.service-card h3 {
  font-size: 1.2rem;
  margin-bottom: 12px;
  color: var(--gsi-navy);
}

.service-card p {
  font-size: 0.9rem;
  line-height: 1.7;
  color: var(--gsi-gray-600);
  margin-bottom: 20px;
}

.service-features {
  display: grid;
  gap: 10px;
  margin-bottom: 24px;
  margin-top: auto;
  padding-top: 16px;
  border-top: 1px dashed var(--gsi-gray-200);
}

.service-features li {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  font-size: 0.85rem;
  color: var(--gsi-gray-700);
  line-height: 1.5;
}

.service-features svg {
  flex-shrink: 0;
  margin-top: 3px;
}

.service-cta {
  display: inline-flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 18px;
  border-radius: var(--radius-sm);
  background: var(--gsi-gray-50);
  border: 1px solid var(--gsi-gray-200);
  color: var(--gsi-navy);
  font-weight: 600;
  font-size: 0.88rem;
  transition: var(--transition-normal);
}

.service-card:hover .service-cta {
  background: var(--gsi-navy);
  color: var(--gsi-gold);
  border-color: var(--gsi-navy);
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
}
</style>
