<script setup lang="ts">
const currentYear = new Date().getFullYear()

const services = [
  { name: 'Kamera CCTV & Pengawasan', href: '#layanan' },
  { name: 'Smart Digital Door Lock', href: '#layanan' },
  { name: 'Access Control Pintu', href: '#layanan' },
  { name: 'Fire Alarm System', href: '#layanan' },
  { name: 'Kamera Industri & Armada', href: '#layanan' },
  { name: 'Jasa Instalasi & Maintenance', href: '#layanan' },
]

const quickLinks = [
  { name: 'Beranda', href: '#beranda' },
  { name: 'Layanan', href: '#layanan' },
  { name: 'Cara kerja', href: '#tentang' },
  { name: 'Katalog produk', href: '#produk' },
  { name: 'Sektor penerapan', href: '#penerapan' },
  { name: 'Tanya jawab', href: '#faq' },
  { name: 'Kontak', href: '#kontak' },
]
</script>

<template>
  <footer class="footer" aria-label="Footer PT Golden Solution Indonesia">
    <div class="container">
      <div class="footer-grid">
        <div class="footer-brand">
          <a href="#beranda" class="footer-logo" title="PT Golden Solution Indonesia">
            <svg width="28" height="28" viewBox="0 0 28 28" fill="none" aria-hidden="true">
              <rect width="28" height="28" rx="6" fill="#1a1e28"/>
              <path d="M14 6L8 8.7V13.6C8 17.8 10.6 21.5 14 22.8C17.4 21.5 20 17.8 20 13.6V8.7L14 6Z" stroke="#D4B26A" stroke-width="1.5"/>
              <circle cx="14" cy="14" r="2.2" fill="#C69C43"/>
            </svg>
            <span class="footer-wordmark">PT Golden Solution Indonesia</span>
          </a>

          <p class="footer-desc">
            Penyedia perangkat resmi dan jasa pemasangan sistem keamanan fisik untuk rumah, kantor, gudang, hingga kawasan industri dan armada di Indonesia.
          </p>
        </div>

        <div class="footer-col">
          <h4>Navigasi</h4>
          <ul>
            <li v-for="link in quickLinks" :key="link.name">
              <a :href="link.href">{{ link.name }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Layanan</h4>
          <ul>
            <li v-for="service in services" :key="service.name">
              <a :href="service.href">{{ service.name }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-col">
          <h4>Kontak resmi</h4>
          <ul class="contact-list">
            <li>
              <span class="icon-col" aria-hidden="true">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
              </span>
              <div class="mail-group">
                <a href="mailto:sales@gsindonesia.com">sales@gsindonesia.com</a>
                <a href="mailto:sales1@gsindonesia.com">sales1@gsindonesia.com</a>
              </div>
            </li>
            <li>
              <span class="icon-col" aria-hidden="true">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72"/></svg>
              </span>
              <a href="tel:+6281234567890" class="tabular">+62 812-3456-7890</a>
            </li>
            <li>
              <span class="icon-col" aria-hidden="true">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              </span>
              <span>Jakarta &amp; seluruh Indonesia</span>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer-bottom">
        <p>&copy; {{ currentYear }} PT Golden Solution Indonesia</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--dark-deep);
  color: var(--dark-text-primary);
  padding: var(--space-16) 0 0;
  border-top: 1px solid var(--gold-hairline-dark);
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 0.85fr 1.1fr 1.15fr;
  gap: var(--space-8);
  padding-bottom: var(--space-12);
  border-bottom: 1px solid var(--dark-hairline);
}

.footer-logo {
  display: inline-flex;
  align-items: center;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
}

.footer-wordmark {
  font-size: 16px;
  line-height: 1;
  font-weight: 600;
  color: var(--dark-text-primary);
}

.footer-desc {
  color: var(--dark-text-secondary);
  font-size: 14px;
  line-height: 1.65;
  max-width: 32ch;
}

.footer-col h4 {
  color: var(--dark-text-primary);
  font-size: 14px;
  font-weight: 500;
  margin-bottom: var(--space-4);
}

.footer-col ul li {
  margin-bottom: var(--space-2);
}

.footer-col ul li a {
  color: var(--dark-text-secondary);
  font-size: 14px;
}

.footer-col ul li a:hover {
  color: var(--gold-on-dark);
  text-decoration: underline;
}

.contact-list li {
  display: flex;
  align-items: flex-start;
  gap: var(--space-2);
  color: var(--dark-text-secondary);
  font-size: 14px;
  line-height: 20px;
}

.icon-col {
  width: 18px;
  height: 20px;
  display: inline-flex;
  align-items: center;
  color: var(--gold-on-dark);
  flex-shrink: 0;
}

.mail-group {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.footer-bottom {
  padding: var(--space-5) 0;
}

.footer-bottom p {
  color: var(--dark-text-muted);
  font-size: 13px;
}

@media (max-width: 960px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media (max-width: 580px) {
  .footer-grid {
    grid-template-columns: 1fr;
  }
}
</style>
