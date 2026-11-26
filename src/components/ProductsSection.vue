<script setup lang="ts">
import { ref, computed } from 'vue'

const activeCategory = ref('all')

const categories = [
  { id: 'all', name: 'Semua Kategori' },
  { id: 'cctv', name: 'CCTV & Industrial Surveillance' },
  { id: 'access', name: 'Enterprise Access Control' },
  { id: 'specialized', name: 'Tactical & Perimeter Security' },
  { id: 'fleet', name: 'Vehicle & Fleet Safety (MDVR)' },
]

const products = [
  {
    category: 'cctv',
    name: 'Industrial Explosion-Proof & Thermal PTZ Camera',
    brand: 'Siqura',
    image: 'https://images.unsplash.com/photo-1557597774-9d273605dfa9?w=600&auto=format&fit=crop&q=80',
    desc: 'Kamera CCTV industri heavy-duty stainless steel tahan ledakan (ATEX/IECEx) dan sensor thermal untuk area migas, pertambangan, pabrik kimia, dan maritim.',
    specs: ['ATEX / IECEx Certified', 'Thermal & Optical Dual', 'Stainless Steel 316L', 'Garansi Resmi'],
    tag: 'Industrial Grade',
  },
  {
    category: 'cctv',
    name: 'Security Center Omnicast Unified VMS',
    brand: 'Genetec',
    image: 'https://images.unsplash.com/photo-1563986768609-322da13575f3?w=600&auto=format&fit=crop&q=80',
    desc: 'Platform VMS terpadu kelas enterprise untuk manajemen terpusat ribuan kamera IP, analitik video cerdas AI, failover otomatis, dan integrasi multi-site.',
    specs: ['Unified Architecture', 'Failover Redundancy', 'AI Video Analytics', 'Cybersecurity Hardened'],
    tag: 'Enterprise VMS',
  },
  {
    category: 'access',
    name: 'OnGuard Enterprise Access Control Platform',
    brand: 'Lenel (LenelS2)',
    image: 'https://images.unsplash.com/photo-1584438784894-089d6a62b8fa?w=600&auto=format&fit=crop&q=80',
    desc: 'Standar global sistem kontrol akses gedung dan fasilitas vital dengan otentikasi multi-faktor, kredensial mobile BlueDiamond, dan integrasi elevator.',
    specs: ['Unlimited Doors Scale', 'BlueDiamond Mobile Credential', 'Biometric & Smart Card', 'Global Standard'],
    tag: 'Flagship Access',
  },
  {
    category: 'access',
    name: 'Synergis IP Access Control Management',
    brand: 'Genetec',
    image: 'https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=600&auto=format&fit=crop&q=80',
    desc: 'Sistem IP Access Control terbuka yang menyatukan pintu akses dengan pemantauan visual CCTV secara real-time untuk verifikasi keamanan instan.',
    specs: ['Open Architecture', 'Visual Event Verification', 'Encrypted OSDP v2', 'Cloud & Hybrid Ready'],
    tag: 'Unified Security',
  },
  {
    category: 'specialized',
    name: 'HyperFire 2 Covert Security Camera',
    brand: 'Reconyx',
    image: 'https://images.unsplash.com/photo-1549109926-58f039549485?w=600&auto=format&fit=crop&q=80',
    desc: 'Kamera pengintai taktis outdoor dengan kecepatan trigger 0.2 detik, No-Glow Covert Infrared tak terlihat mata, serta ketahanan baterai hingga 2 tahun.',
    specs: ['0.2s Trigger Speed', 'No-Glow Covert IR 45m', 'Ultra-Low Power', 'Made in USA'],
    tag: 'Tactical Recon',
  },
  {
    category: 'specialized',
    name: 'HyperFire License Plate Capture (ALPR)',
    brand: 'Reconyx',
    image: 'https://images.unsplash.com/photo-1508739773434-c26b3d09e071?w=600&auto=format&fit=crop&q=80',
    desc: 'Kamera spesialis penangkap plat nomor kendaraan bergerak hingga 80 km/jam pada siang dan malam hari tanpa silau sorot lampu.',
    specs: ['Dedicated Plate Capture', 'Day & Night Optical', 'Weatherproof Rugged', 'Cellular 4G Ready'],
    tag: 'ALPR Specialist',
  },
  {
    category: 'specialized',
    name: 'Core DS-4K High Performance Trail & Perimeter Camera',
    brand: 'Bushnell',
    image: 'https://images.unsplash.com/photo-1581092335397-9583fe92d232?w=600&auto=format&fit=crop&q=80',
    desc: 'Kamera surveillance dual-sensor beresolusi 4K dengan sensor siang & malam terpisah untuk pemantauan perimeter terpencil, perkebunan, dan aset off-grid.',
    specs: ['Dual Sensor 4K UHD', 'No-Glow High Output', '0.15s Trigger Speed', 'Tahan Cuaca Ekstrem'],
    tag: 'Perimeter Security',
  },
  {
    category: 'fleet',
    name: '360° Around View & AI BSD Heavy Equipment System',
    brand: 'Stonkam',
    image: 'https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=600&auto=format&fit=crop&q=80',
    desc: 'Sistem kamera 360 derajat tanpa blind spot dilengkapi deteksi pejalan kaki berbasis AI untuk truk tambang, alat berat, armada logistik, dan bus.',
    specs: ['360° Panoramic Bird View', 'AI Pedestrian Detection', 'Waterproof IP69K', 'Shock & Vibration Proof'],
    tag: 'Vehicle Safety AI',
  },
  {
    category: 'fleet',
    name: 'Waterproof AI MDVR & Telematics Fleet System',
    brand: 'Stonkam',
    image: 'https://images.unsplash.com/photo-1526374965328-7f61d4dc18c5?w=600&auto=format&fit=crop&q=80',
    desc: 'Perekam video armada tahan guncangan dilengkapi AI ADAS (anti-tabrakan) & DSM (deteksi kantuk pengemudi), streaming video 4G, dan GPS real-time.',
    specs: ['8-CH High Definition MDVR', 'AI ADAS & DSM Fatigue Sensor', '4G Live Stream & GPS', 'Anti-Vibration Aviation Plug'],
    tag: 'Fleet Telematics',
  },
]

const filteredProducts = computed(() => {
  if (activeCategory.value === 'all') return products
  return products.filter(p => p.category === activeCategory.value)
})

function getWhatsAppUrl(productName: string) {
  const text = encodeURIComponent(`Halo PT Golden Solution Indonesia, saya ingin menanyakan penawaran harga dan stok produk: ${productName}`)
  return `https://wa.me/6281234567890?text=${text}`
}
</script>

<template>
  <section id="produk" class="products" aria-label="Katalog Produk Sistem Keamanan PT Golden Solution Indonesia">
    <div class="container">
      <div class="section-heading">
        <span class="section-label">Katalog Produk Resmi</span>
        <h2>
          Produk Keamanan Unggulan dari
          <span class="text-gold">Brand Kelas Dunia</span>
        </h2>
        <p>
          Kami hanya mendistribusikan perangkat keamanan asli, bergaransi resmi, dan telah teruji andal di berbagai iklim dan kondisi operasional.
        </p>
      </div>

      <!-- Filter Buttons -->
      <div class="filter-tabs" role="tablist" aria-label="Filter Kategori Produk">
        <button
          v-for="cat in categories"
          :key="cat.id"
          class="filter-tab"
          :class="{ active: activeCategory === cat.id }"
          @click="activeCategory = cat.id"
          role="tab"
          :aria-selected="activeCategory === cat.id"
        >
          {{ cat.name }}
        </button>
      </div>

      <!-- Products Grid -->
      <div class="products-grid">
        <article
          v-for="(product, i) in filteredProducts"
          :key="i"
          class="product-card"
        >
          <div class="product-media">
            <img
              :src="product.image"
              :alt="'Jual ' + product.name + ' ' + product.brand + ' - PT Golden Solution Indonesia'"
              class="product-img"
              loading="lazy"
              decoding="async"
              width="360"
              height="240"
            />
            <div class="product-tag" v-if="product.tag">
              {{ product.tag }}
            </div>
            <span class="product-brand-badge">{{ product.brand }}</span>
          </div>

          <div class="product-content">
            <h3>{{ product.name }}</h3>
            <p>{{ product.desc }}</p>

            <div class="specs-pills" aria-label="Spesifikasi Utama">
              <span v-for="spec in product.specs" :key="spec" class="spec-pill">
                {{ spec }}
              </span>
            </div>

            <div class="product-action-row">
              <a
                :href="getWhatsAppUrl(product.name)"
                target="_blank"
                rel="noopener noreferrer"
                class="product-quote-btn"
                :title="'Minta penawaran harga ' + product.name"
              >
                <span>Minta Penawaran</span>
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
              </a>
            </div>
          </div>
        </article>
      </div>

      <div class="products-brand-banner">
        <span class="brand-support-label">Authorized Partner & Solution Integrator:</span>
        <div class="brands-row">
          <span class="brand-item">SIQURA</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">GENETEC</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">LENEL</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">RECONYX</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">BUSHNELL</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">STONKAM</span>
          <span class="brand-divider">•</span>
          <span class="brand-item">& OTHERS</span>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.products {
  padding: var(--section-padding);
  background: var(--gsi-gray-50);
}

.text-gold {
  color: var(--gsi-gold);
}

/* Filter Tabs */
.filter-tabs {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 48px;
  flex-wrap: wrap;
}

.filter-tab {
  padding: 11px 24px;
  border-radius: var(--radius-full);
  border: 1px solid var(--gsi-gray-300);
  background: var(--gsi-white);
  color: var(--gsi-gray-700);
  font-weight: 600;
  font-size: 0.9rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  font-family: inherit;
}

.filter-tab:hover {
  border-color: var(--gsi-gold);
  color: var(--gsi-navy);
}

.filter-tab.active {
  background: var(--gsi-navy);
  color: var(--gsi-white);
  border-color: var(--gsi-navy);
  box-shadow: 0 4px 14px rgba(10, 22, 40, 0.2);
}

/* Products Grid */
.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.product-card {
  background: var(--gsi-white);
  border-radius: var(--radius-lg);
  overflow: hidden;
  border: 1px solid var(--gsi-gray-200);
  display: flex;
  flex-direction: column;
  transition: transform var(--transition-normal), box-shadow var(--transition-normal), border-color var(--transition-normal);
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 16px 36px rgba(10, 22, 40, 0.08);
  border-color: rgba(212, 168, 67, 0.35);
}

.product-media {
  position: relative;
  aspect-ratio: 16 / 10;
  overflow: hidden;
  background: var(--gsi-navy);
}

.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.6s ease;
}

.product-card:hover .product-img {
  transform: scale(1.06);
}

.product-tag {
  position: absolute;
  top: 12px;
  right: 12px;
  padding: 4px 12px;
  border-radius: var(--radius-full);
  font-size: 0.72rem;
  font-weight: 700;
  background: linear-gradient(135deg, var(--gsi-gold), var(--gsi-gold-dark));
  color: var(--gsi-navy);
  box-shadow: var(--shadow-sm);
}

.product-brand-badge {
  position: absolute;
  bottom: 12px;
  left: 12px;
  background: rgba(10, 22, 40, 0.85);
  color: var(--gsi-gold-light);
  font-size: 0.7rem;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 4px;
  letter-spacing: 1px;
  text-transform: uppercase;
  backdrop-filter: blur(6px);
}

.product-content {
  padding: 24px;
  display: flex;
  flex-direction: column;
  flex: 1;
}

.product-content h3 {
  font-size: 1.1rem;
  margin-bottom: 8px;
  color: var(--gsi-navy);
  line-height: 1.4;
}

.product-content p {
  font-size: 0.86rem;
  line-height: 1.6;
  color: var(--gsi-gray-600);
  margin-bottom: 18px;
}

.specs-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-bottom: 20px;
  margin-top: auto;
}

.spec-pill {
  font-size: 0.74rem;
  background: var(--gsi-gray-100);
  color: var(--gsi-gray-700);
  padding: 4px 10px;
  border-radius: var(--radius-full);
  font-weight: 500;
}

.product-action-row {
  padding-top: 14px;
  border-top: 1px solid var(--gsi-gray-100);
}

.product-quote-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  width: 100%;
  padding: 10px 16px;
  border-radius: var(--radius-sm);
  background: rgba(212, 168, 67, 0.12);
  color: var(--gsi-gold-dark);
  font-weight: 600;
  font-size: 0.86rem;
  transition: all var(--transition-normal);
}

.product-quote-btn:hover {
  background: var(--gsi-gold);
  color: var(--gsi-navy);
}

/* Brands Banner */
.products-brand-banner {
  margin-top: 50px;
  background: var(--gsi-navy);
  border-radius: var(--radius-lg);
  padding: 24px 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  flex-wrap: wrap;
  border: 1px solid rgba(212, 168, 67, 0.2);
}

.brand-support-label {
  color: var(--gsi-gold);
  font-size: 0.88rem;
  font-weight: 600;
  letter-spacing: 0.5px;
}

.brands-row {
  display: flex;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}

.brand-item {
  color: rgba(255, 255, 255, 0.85);
  font-weight: 700;
  font-size: 0.85rem;
  letter-spacing: 1.5px;
}

.brand-divider {
  color: var(--gsi-gold);
  opacity: 0.5;
}

@media (max-width: 1024px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 640px) {
  .products-grid {
    grid-template-columns: 1fr;
  }

  .products-brand-banner {
    flex-direction: column;
    text-align: center;
  }

  .brands-row {
    justify-content: center;
  }
}
</style>
