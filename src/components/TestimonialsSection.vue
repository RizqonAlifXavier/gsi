<script setup lang="ts">
import { ref, computed } from 'vue'

interface Testimonial {
  name: string
  role: string
  company: string
  avatar: string
  text: string
  rating: number
  tag: string
}

const testimonials: Testimonial[] = [
  {
    name: 'Budi Santoso, S.T.',
    role: 'Operational Director',
    company: 'PT Maju Logistik Indonesia (Kawasan Industri MM2100)',
    avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=160&h=160&auto=format&fit=crop&q=80',
    text: 'Sangat puas dengan instalasi sistem pengawasan kamera industri Siqura dan integrasi platform Genetec di fasilitas pergudangan kami. Tim teknisi PT Golden Solution Indonesia bekerja sangat rapi, sistem failover berjalan stabil, dan pemantauan multi-site dapat diakses secara real-time tanpa kendala.',
    rating: 5,
    tag: 'Proyek Pergudangan & Logistik'
  },
  {
    name: 'Sari Dewi Wijaya',
    role: 'Estate General Manager',
    company: 'Apartemen Citra Grand Tower Jakarta',
    avatar: 'https://images.unsplash.com/photo-1573496359142-b8d87734a5a2?w=160&h=160&auto=format&fit=crop&q=80',
    text: 'Upgrade enterprise access control LenelS2 OnGuard dari PT Golden Solution Indonesia membuat manajemen akses kartu dan kredensial mobile gedung bertingkat kami jauh lebih aman, modern, dan tersentralisasi.',
    rating: 5,
    tag: 'Proyek Apartemen Residensial'
  },
  {
    name: 'H. Ahmad Fauzi',
    role: 'Owner & Founder',
    company: 'Fauzi Electronics Retail Chain',
    avatar: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?w=160&h=160&auto=format&fit=crop&q=80',
    text: 'Kami mempercayakan pengamanan 8 cabang toko retail kami kepada PT Golden Solution Indonesia. Mulai dari fire alarm system, smart door lock, hingga CCTV terkoneksi satu monitor sentral. Harga sangat transparan, resmi bergaransi, dan tidak ada biaya tersembunyi.',
    rating: 5,
    tag: 'Proyek Multi-Branch Retail'
  },
]

const currentSlide = ref(0)

const currentTestimonial = computed<Testimonial>(() => {
  return testimonials[currentSlide.value] ?? testimonials[0]!
})

function nextSlide() {
  currentSlide.value = (currentSlide.value + 1) % testimonials.length
}

function prevSlide() {
  currentSlide.value = (currentSlide.value - 1 + testimonials.length) % testimonials.length
}
</script>

<template>
  <section id="testimoni" class="testimonials" aria-label="Testimoni Klien PT Golden Solution Indonesia">
    <div class="container">
      <div class="section-heading">
        <span class="section-label">Testimoni Klien Nyata</span>
        <h2>
          Dipercaya Lebih dari
          <span class="text-gold">500+ Perusahaan & Properti</span>
        </h2>
        <p>
          Simak apa kata para pimpinan perusahaan dan pengelola properti yang telah mempercayakan sistem keamanannya kepada kami.
        </p>
      </div>

      <div class="testimonials-wrapper">
        <div class="testimonial-card">
          <div class="testi-header">
            <span class="testi-badge">{{ currentTestimonial.tag }}</span>
            <div class="testi-stars" aria-label="Rating 5 Bintang">
              <svg v-for="s in currentTestimonial.rating" :key="s" width="18" height="18" viewBox="0 0 24 24" fill="#D4A843" stroke="#D4A843" stroke-width="1" aria-hidden="true"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
            </div>
          </div>

          <blockquote class="testi-text">
            "{{ currentTestimonial.text }}"
          </blockquote>

          <div class="testi-author">
            <img
              :src="currentTestimonial.avatar"
              :alt="'Foto Klien ' + currentTestimonial.name"
              class="author-img"
              width="64"
              height="64"
              loading="lazy"
            />
            <div class="author-details">
              <strong>{{ currentTestimonial.name }}</strong>
              <span class="author-role">{{ currentTestimonial.role }}</span>
              <span class="author-comp">{{ currentTestimonial.company }}</span>
            </div>
          </div>
        </div>

        <div class="slider-controls">
          <button @click="prevSlide" class="slider-btn" aria-label="Testimoni sebelumnya">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="15 18 9 12 15 6"/></svg>
          </button>
          <div class="slider-dots">
            <button
              v-for="(_, i) in testimonials"
              :key="i"
              class="dot"
              :class="{ active: currentSlide === i }"
              @click="currentSlide = i"
              :aria-label="'Buka slide testimoni ke-' + (i + 1)"
            ></button>
          </div>
          <button @click="nextSlide" class="slider-btn" aria-label="Testimoni berikutnya">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="9 18 15 12 9 6"/></svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.testimonials {
  padding: var(--section-padding);
  background: var(--gsi-white);
}

.text-gold {
  color: var(--gsi-gold);
}

.testimonials-wrapper {
  max-width: 820px;
  margin: 0 auto;
}

.testimonial-card {
  background: linear-gradient(135deg, var(--gsi-white) 0%, var(--gsi-gray-50) 100%);
  border: 1px solid var(--gsi-gray-200);
  border-radius: var(--radius-xl);
  padding: 44px;
  box-shadow: 0 14px 40px rgba(10, 22, 40, 0.06);
  position: relative;
  transition: all 0.4s ease;
}

.testi-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
  flex-wrap: wrap;
  gap: 12px;
}

.testi-badge {
  background: rgba(212, 168, 67, 0.12);
  color: var(--gsi-gold-dark);
  font-size: 0.8rem;
  font-weight: 700;
  padding: 5px 14px;
  border-radius: var(--radius-full);
}

.testi-stars {
  display: flex;
  gap: 4px;
}

.testi-text {
  font-size: 1.15rem;
  line-height: 1.85;
  color: var(--gsi-gray-800);
  margin-bottom: 32px;
  font-style: normal;
}

.testi-author {
  display: flex;
  align-items: center;
  gap: 18px;
  padding-top: 24px;
  border-top: 1px solid var(--gsi-gray-200);
}

.author-img {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  object-fit: cover;
  border: 3px solid var(--gsi-gold);
  box-shadow: 0 4px 12px rgba(212, 168, 67, 0.25);
  flex-shrink: 0;
}

.author-details strong {
  display: block;
  font-size: 1.05rem;
  color: var(--gsi-navy);
}

.author-role {
  display: block;
  font-size: 0.84rem;
  color: var(--gsi-gold-dark);
  font-weight: 600;
}

.author-comp {
  display: block;
  font-size: 0.8rem;
  color: var(--gsi-gray-500);
}

/* Slider Controls */
.slider-controls {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 20px;
  margin-top: 36px;
}

.slider-btn {
  width: 46px;
  height: 46px;
  border-radius: 50%;
  border: 1px solid var(--gsi-gray-300);
  background: var(--gsi-white);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--gsi-navy);
  transition: all var(--transition-normal);
}

.slider-btn:hover {
  border-color: var(--gsi-gold);
  background: var(--gsi-navy);
  color: var(--gsi-gold);
}

.slider-dots {
  display: flex;
  gap: 8px;
}

.dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--gsi-gray-300);
  border: none;
  cursor: pointer;
  transition: all var(--transition-normal);
  padding: 0;
}

.dot.active {
  background: var(--gsi-gold);
  width: 32px;
  border-radius: 5px;
}

@media (max-width: 640px) {
  .testimonial-card {
    padding: 28px 20px;
  }

  .testi-text {
    font-size: 0.98rem;
  }
}
</style>
