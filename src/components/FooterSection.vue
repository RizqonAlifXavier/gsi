<script setup lang="ts">
const currentYear = new Date().getFullYear()

const services = [
  { name: 'Kamera CCTV & AI Surveillance', href: '#layanan' },
  { name: 'Access Control & Time Attendance', href: '#layanan' },
  { name: 'Smart Digital Door Lock', href: '#layanan' },
  { name: 'Fire Alarm System & Smoke Detector', href: '#layanan' },
  { name: 'Jasa Instalasi & Kontrak Perawatan', href: '#layanan' },
  { name: 'Intercom & Video Doorphone', href: '#layanan' },
]

const quickLinks = [
  { name: 'Beranda', href: '#beranda' },
  { name: 'Tentang Kami', href: '#tentang' },
  { name: 'Solusi Layanan', href: '#layanan' },
  { name: 'Katalog Produk Resmi', href: '#produk' },
  { name: 'Testimoni Klien', href: '#testimoni' },
  { name: 'Tanya Jawab (FAQ)', href: '#faq' },
  { name: 'Hubungi & Survey Gratis', href: '#kontak' },
]
</script>

<template>
  <footer class="footer" aria-label="Footer PT Golden Solution Indonesia">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <a href="#beranda" class="footer-logo" title="PT Golden Solution Indonesia">
            <div class="logo-icon-footer">
              <svg width="34" height="34" viewBox="0 0 36 36" fill="none" aria-hidden="true">
                <rect width="36" height="36" rx="8" fill="url(#ft-logo-grad)"/>
                <path d="M18 7L9 11V17C9 22.5 12.8 27.6 18 29C23.2 27.6 27 22.5 27 17V11L18 7Z" stroke="#0A1628" stroke-width="2.5" fill="none"/>
                <path d="M15 17.5L17.5 20L21.5 15" stroke="#0A1628" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
                <defs>
                  <linearGradient id="ft-logo-grad" x1="0" y1="0" x2="36" y2="36">
                    <stop offset="0%" stop-color="#FDE68A"/>
                    <stop offset="100%" stop-color="#B8922F"/>
                  </linearGradient>
                </defs>
              </svg>
            </div>
            <div>
              <strong>GOLDEN SOLUTION</strong>
              <span>INDONESIA</span>
            </div>
          </a>

          <p class="footer-desc">
            <strong>PT Golden Solution Indonesia</strong> adalah perusahaan resmi penyedia produk dan jasa instalasi sistem keamanan terpadu (CCTV, Access Control, Smart Lock, Fire Alarm) dengan standar kualitas tinggi dan jaminan garansi resmi.
          </p>

          <div class="security-cert-badges">
            <span class="cert-pill">✓ Garansi Resmi Distributor</span>
            <span class="cert-pill">✓ Teknisi Bersertifikat</span>
          </div>
        </div>

        <div class="footer-col">
          <h4>Navigasi Halaman</h4>
          <ul>
            <li v-for="link in quickLinks" :key="link.name">
              <a :href="link.href">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Produk & Layanan</h4>
          <ul>
            <li v-for="service in services" :key="service.name">
              <a :href="service.href">{{ service.name }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Kontak & Kantor</h4>
          <ul class="contact-list">
            <li>
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              <span>Jl. Jend. Sudirman Kav. 25, Jakarta Pusat, DKI Jakarta 10220</span>
            </li>
            <li>
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72"/></svg>
              <a href="tel:+6281234567890" class="tel-link">+62 812-3456-7890</a>
            </li>
            <li>
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
              <div>
                <a href="mailto:sales@gsindonesia.com" class="mail-link">sales@gsindonesia.com</a><br>
                <a href="mailto:sales1@gsindonesia.com" class="mail-link">sales1@gsindonesia.com</a>
              </div>
            </li>
            <li>
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
              <span>Senin - Sabtu: 08:00 - 17:00 WIB<br><small style="color: #4ADE80;">(Emergency Support 24/7)</small></span>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <p>&copy; {{ currentYear }} <strong>PT Golden Solution Indonesia</strong>. All rights reserved. Solusi & Instalasi CCTV, Access Door Lock, dan Fire Alarm Terpercaya di Indonesia.</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--gsi-navy);
  padding: 80px 0 0;
  border-top: 1px solid rgba(212, 168, 67, 0.2);
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1.1fr 1.2fr;
  gap: 40px;
  padding-bottom: 50px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 16px;
  text-decoration: none;
}

.footer-logo strong {
  display: block;
  color: var(--gsi-white);
  font-size: 1.05rem;
  font-weight: 800;
  letter-spacing: 0.5px;
}

.footer-logo span {
  font-size: 0.65rem;
  color: var(--gsi-gold);
  letter-spacing: 2px;
  font-weight: 600;
}

.footer-desc {
  color: rgba(255, 255, 255, 0.65);
  font-size: 0.88rem;
  line-height: 1.75;
  margin-bottom: 20px;
}

.footer-desc strong {
  color: var(--gsi-white);
}

.security-cert-badges {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.cert-pill {
  font-size: 0.78rem;
  color: var(--gsi-gold-light);
  font-weight: 500;
}

.footer-col h4 {
  color: var(--gsi-white);
  font-size: 0.98rem;
  font-weight: 700;
  margin-bottom: 20px;
  position: relative;
  padding-bottom: 8px;
}

.footer-col h4::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 28px;
  height: 2px;
  background: var(--gsi-gold);
}

.footer-col ul li {
  margin-bottom: 11px;
}

.footer-col ul li a {
  color: rgba(255, 255, 255, 0.65);
  font-size: 0.88rem;
  transition: all var(--transition-fast);
  text-decoration: none;
}

.footer-col ul li a:hover {
  color: var(--gsi-gold);
  padding-left: 4px;
}

.contact-list li {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  color: rgba(255, 255, 255, 0.65);
  font-size: 0.86rem;
  line-height: 1.6;
}

.contact-list svg {
  flex-shrink: 0;
  margin-top: 3px;
}

.tel-link,
.mail-link {
  color: rgba(255, 255, 255, 0.85) !important;
  font-weight: 500;
}

.tel-link:hover,
.mail-link:hover {
  color: var(--gsi-gold) !important;
}

.footer-bottom {
  padding: 24px 0;
  text-align: center;
}

.footer-bottom p {
  color: rgba(255, 255, 255, 0.45);
  font-size: 0.82rem;
  line-height: 1.6;
}

.footer-bottom strong {
  color: rgba(255, 255, 255, 0.7);
}

@media (max-width: 1024px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
    gap: 36px;
  }
}

@media (max-width: 640px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
}
</style>
