<script setup lang="ts">
import { ref, computed } from 'vue'

interface Product {
  category: string
  categoryName: string
  name: string
  brand: string
  idealFor: string
  desc: string
  specKey: string
  specVal: string
}

const activeCategory = ref('all')
const searchQuery = ref('')

const categories = [
  { id: 'all', name: 'Semua produk' },
  { id: 'cctv', name: 'CCTV & VMS' },
  { id: 'access', name: 'Access control' },
  { id: 'specialized', name: 'Perimeter & plat' },
  { id: 'fleet', name: 'Kamera kendaraan' },
]

const products: Product[] = [
  {
    category: 'cctv',
    categoryName: 'CCTV industri',
    name: 'Kamera tahan cuaca & thermal PTZ',
    brand: 'Siqura',
    idealFor: 'Pabrik, area migas, pertambangan, dan pelabuhan',
    desc: 'Bodi baja tahan karat 316L bersertifikasi tahan ledakan (ATEX/IECEx) dengan kamera optik dan sensor panas untuk pemantauan area berisiko tinggi.',
    specKey: 'Sertifikasi',
    specVal: 'ATEX / IECEx · Thermal + Optik',
  },
  {
    category: 'cctv',
    categoryName: 'Video management',
    name: 'Security Center Omnicast VMS',
    brand: 'Genetec',
    idealFor: 'Gedung bertingkat, kawasan bisnis, dan multi-cabang',
    desc: 'Perangkat lunak pengelolaan kamera IP terpusat untuk ratusan hingga ribuan titik pengawasan lengkap dengan failover otomatis.',
    specKey: 'Arsitektur',
    specVal: 'Multi-lokasi · Failover aktif',
  },
  {
    category: 'access',
    categoryName: 'Kontrol akses',
    name: 'OnGuard Access Control Platform',
    brand: 'Lenel (LenelS2)',
    idealFor: 'Perkantoran, bank, rumah sakit, dan apartemen',
    desc: 'Mengatur hak masuk pintu, lift, dan area terbatas melalui kartu akses, sensor biometrik, atau kredensial mobile BlueDiamond.',
    specKey: 'Kredensial',
    specVal: 'Kartu · Biometrik · BlueDiamond',
  },
  {
    category: 'access',
    categoryName: 'IP access',
    name: 'Synergis IP Access Control',
    brand: 'Genetec',
    idealFor: 'Kantor modern, ruang server, dan gudang logistik',
    desc: 'Kontrol pintu berbasis IP yang menyatukan log pembukaan pintu dengan tayangan kamera CCTV untuk verifikasi tamu secara langsung.',
    specKey: 'Keamanan',
    specVal: 'Enkripsi OSDP v2 · Verifikasi visual',
  },
  {
    category: 'specialized',
    categoryName: 'Kamera tersembunyi',
    name: 'HyperFire 2 Covert Security Camera',
    brand: 'Reconyx',
    idealFor: 'Pengamanan aset luar ruang dan area tanpa listrik tetap',
    desc: 'Kamera luar ruang dengan lampu inframerah tak terlihat mata (No-Glow) dan konsumsi daya rendah untuk pemantauan jangka panjang.',
    specKey: 'Respon',
    specVal: 'Trigger 0,2 dtk · IR No-Glow',
  },
  {
    category: 'specialized',
    categoryName: 'Plat nomor',
    name: 'HyperFire License Plate Capture (ALPR)',
    brand: 'Reconyx',
    idealFor: 'Gerbang masuk perumahan, area parkir, dan akses proyek',
    desc: 'Dirancang khusus menangkap tulisan plat nomor kendaraan melaju hingga 80 km/jam pada siang dan malam hari tanpa silau lampu.',
    specKey: 'Fungsi',
    specVal: 'Baca plat siang/malam · Opsi 4G',
  },
  {
    category: 'specialized',
    categoryName: 'Perimeter 4K',
    name: 'Core DS-4K Dual-Sensor Camera',
    brand: 'Bushnell',
    idealFor: 'Perkebunan, pagar gudang, dan lokasi terpencil',
    desc: 'Memakai dua lensa terpisah untuk siang dan malam dalam resolusi 4K dengan bodi tahan hujan dan panas ekstrem.',
    specKey: 'Optik',
    specVal: 'Dual sensor 4K · Trigger 0,15 dtk',
  },
  {
    category: 'fleet',
    categoryName: 'Armada 360',
    name: 'Kamera 360° & Deteksi Blind Spot AI',
    brand: 'Stonkam',
    idealFor: 'Truk logistik, bus, dan alat berat pertambangan',
    desc: 'Menampilkan pandangan menyeluruh di sekitar kendaraan dengan peringatan otomatis saat mendeteksi pejalan kaki di titik buta.',
    specKey: 'Ketahanan',
    specVal: 'Pandangan 360° · Tahan air IP69K',
  },
  {
    category: 'fleet',
    categoryName: 'Telematika MDVR',
    name: 'MDVR Armada 4G + Sensor Kantuk',
    brand: 'Stonkam',
    idealFor: 'Perusahaan ekspedisi dan pengawasan pengemudi',
    desc: 'Perekam video kendaraan tahan guncangan dilengkapi pelacakan GPS, siaran 4G, peringatan jarak aman (ADAS), dan deteksi kantuk.',
    specKey: 'Konektivitas',
    specVal: '8-CH HD · GPS + 4G · ADAS/DSM',
  },
]

const filteredProducts = computed(() => {
  const q = searchQuery.value.trim().toLowerCase()
  return products.filter((p) => {
    const matchesCategory = activeCategory.value === 'all' || p.category === activeCategory.value
    if (!matchesCategory) return false
    if (!q) return true
    return (
      p.name.toLowerCase().includes(q) ||
      p.brand.toLowerCase().includes(q) ||
      p.desc.toLowerCase().includes(q) ||
      p.idealFor.toLowerCase().includes(q) ||
      p.specVal.toLowerCase().includes(q)
    )
  })
})

function resetFilters() {
  activeCategory.value = 'all'
  searchQuery.value = ''
}

function getWhatsAppUrl(productName: string, brand: string) {
  const text = encodeURIComponent(
    `Halo PT Golden Solution Indonesia, saya ingin menanyakan ketersediaan dan penawaran harga untuk ${productName} (${brand}).`
  )
  return `https://wa.me/6281234567890?text=${text}`
}
</script>

<template>
  <section id="produk" class="section-block products" aria-label="Katalog produk keamanan resmi">
    <div class="container">
      <div class="section-header">
        <div class="section-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Katalog perangkat</span>
        </div>
        <h2>Perangkat resmi dari brand keamanan global</h2>
        <p>
          Saring menurut jenis sistem atau cari langsung berdasarkan brand maupun kebutuhan
        </p>
      </div>

      <div class="catalog-toolbar">
        <div class="search-box">
          <label for="product-search" class="sr-only">Cari produk atau brand</label>
          <svg class="search-icon" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="11" cy="11" r="8"/>
            <line x1="21" y1="21" x2="16.65" y2="16.65"/>
          </svg>
          <input
            id="product-search"
            v-model="searchQuery"
            type="search"
            placeholder="Cari brand atau produk"
          />
          <button
            v-if="searchQuery"
            type="button"
            class="clear-search"
            @click="searchQuery = ''"
            aria-label="Hapus kata kunci pencarian"
          >
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <line x1="18" y1="6" x2="6" y2="18"/>
              <line x1="6" y1="6" x2="18" y2="18"/>
            </svg>
          </button>
        </div>

        <div class="filter-tabs" role="group" aria-label="Filter kategori produk">
          <button
            v-for="cat in categories"
            :key="cat.id"
            type="button"
            class="filter-tab"
            :class="{ active: activeCategory === cat.id }"
            :aria-pressed="activeCategory === cat.id"
            @click="activeCategory = cat.id"
          >
            {{ cat.name }}
          </button>
        </div>
      </div>

      <div v-if="filteredProducts.length === 0" class="empty-state">
        <p>Tidak ada perangkat yang cocok dengan pencarian "{{ searchQuery }}"</p>
        <button type="button" class="btn btn-secondary btn-sm" @click="resetFilters">
          Tampilkan semua produk
        </button>
      </div>

      <div v-else class="products-grid">
        <article
          v-for="product in filteredProducts"
          :key="product.name"
          class="product-card"
        >
          <div class="card-top-row">
            <span class="brand-code">{{ product.brand }}</span>
            <span class="mono-meta">{{ product.categoryName }}</span>
          </div>

          <h3>{{ product.name }}</h3>
          <p class="product-desc">{{ product.desc }}</p>

          <dl class="spec-table">
            <div class="spec-row">
              <dt>Cocok untuk</dt>
              <dd>{{ product.idealFor }}</dd>
            </div>
            <div class="spec-row">
              <dt>{{ product.specKey }}</dt>
              <dd class="mono-val">{{ product.specVal }}</dd>
            </div>
          </dl>

          <div class="product-foot">
            <a
              :href="getWhatsAppUrl(product.name, product.brand)"
              target="_blank"
              rel="noopener noreferrer"
              class="product-quote-link"
            >
              <span>Minta penawaran</span>
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <line x1="5" y1="12" x2="19" y2="12"/>
                <polyline points="12 5 19 12 12 19"/>
              </svg>
            </a>
          </div>
        </article>
      </div>

      <div class="products-brand-banner">
        <div class="banner-info">
          <strong class="banner-title">Membutuhkan tipe atau brand lain untuk spesifikasi proyek?</strong>
          <p class="banner-copy">
            Selain <span>Siqura</span>, <span>Genetec</span>, <span>Lenel</span>, <span>Reconyx</span>, <span>Bushnell</span>, dan <span>Stonkam</span>, kami juga melayani pengadaan dan integrasi perangkat keamanan lain sesuai kebutuhan proyek Anda.
          </p>
        </div>
        <a href="#kontak" class="btn btn-primary btn-sm">Konsultasikan spesifikasi</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.products {
  background: var(--bg-card);
  border-top: 1px solid var(--hairline);
  border-bottom: 1px solid var(--hairline);
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

.catalog-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-4);
  flex-wrap: wrap;
  margin-bottom: var(--space-8);
}

.search-box {
  position: relative;
  width: 100%;
  max-width: 300px;
}

.search-icon {
  position: absolute;
  left: var(--space-3);
  top: 50%;
  transform: translateY(-50%);
  color: var(--text-muted);
  pointer-events: none;
}

.search-box input {
  width: 100%;
  height: 40px;
  padding: 0 36px 0 36px;
  border-radius: var(--radius-md);
  border: 1px solid var(--hairline-strong);
  background: var(--bg-page);
  color: var(--text-primary);
  font-size: 14px;
  transition: border-color var(--dur-fast) var(--ease-out), background-color var(--dur-fast) var(--ease-out);
}

.search-box input:focus {
  outline: none;
  border-color: var(--text-primary);
  background: var(--bg-card);
}

.clear-search {
  position: absolute;
  right: 4px;
  top: 50%;
  transform: translateY(-50%);
  width: 32px;
  height: 32px;
  border-radius: var(--radius-sm);
  border: none;
  background: transparent;
  color: var(--text-muted);
  display: flex;
  align-items: center;
  justify-content: center;
}

.clear-search:hover {
  color: var(--text-primary);
  background: var(--bg-raised);
}

.filter-tabs {
  display: flex;
  flex-wrap: wrap;
  gap: var(--space-2);
}

.filter-tab {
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

.filter-tab:hover {
  color: var(--text-primary);
  background: var(--bg-raised);
}

.filter-tab.active {
  background: var(--text-primary);
  border-color: var(--gold-fill-border);
  color: var(--bg-card);
  box-shadow: inset 0 -2px 0 var(--gold-fill);
}

.empty-state {
  text-align: center;
  padding: var(--space-10) var(--space-6);
  background: var(--bg-page);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
}

.empty-state p {
  margin-bottom: var(--space-4);
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--space-6);
}

.product-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  display: flex;
  flex-direction: column;
  box-shadow: var(--shadow-sm);
  transition: border-color var(--dur-fast) var(--ease-out);
}

.product-card:hover {
  border-color: var(--gold-hairline);
}

.card-top-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-2);
  margin-bottom: var(--space-3);
}

.brand-code {
  font-family: var(--font-mono);
  font-size: 12px;
  line-height: 16px;
  font-weight: 500;
  color: var(--accent);
  white-space: nowrap;
}

.product-card h3 {
  margin-bottom: var(--space-2);
}

.product-desc {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin-bottom: var(--space-5);
}

.spec-table {
  margin-top: auto;
  margin-bottom: var(--space-4);
  border-top: 1px solid var(--hairline);
}

.spec-row {
  display: grid;
  grid-template-columns: 88px 1fr;
  gap: var(--space-3);
  padding: var(--space-2) 0;
  border-bottom: 1px solid var(--hairline);
  font-size: 13px;
  line-height: 18px;
  align-items: start;
}

.spec-row:first-child {
  min-height: 52px;
}

.spec-row:last-child {
  min-height: 52px;
}

.spec-row dt {
  color: var(--text-muted);
  font-weight: 400;
}

.spec-row dd {
  color: var(--text-primary);
  font-weight: 400;
}

.mono-val {
  font-family: var(--font-mono);
  font-size: 12px;
  font-variant-numeric: tabular-nums;
}

.product-foot {
  padding-top: var(--space-1);
}

.product-quote-link {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  min-height: 36px;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
}

.product-quote-link:hover {
  color: var(--accent);
}

.products-brand-banner {
  margin-top: var(--space-8);
  background: var(--bg-page);
  border: 1px solid var(--gold-hairline);
  border-left: 3px solid var(--gold-fill);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--space-6);
  flex-wrap: wrap;
}

.banner-info {
  flex: 1;
  min-width: 260px;
}

.banner-title {
  display: block;
  font-size: 16px;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: var(--space-1);
}

.banner-copy {
  font-size: 14px;
  line-height: 1.6;
  color: var(--text-secondary);
  margin: 0;
}

.banner-copy span {
  color: var(--text-primary);
  font-weight: 500;
}

@media (max-width: 1024px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 720px) {
  .search-box {
    max-width: none;
  }

  .filter-tab {
    height: 40px;
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: 1fr;
  }

  .products-brand-banner {
    flex-direction: column;
    align-items: flex-start;
  }

  .products-brand-banner .btn {
    width: 100%;
  }
}
</style>
