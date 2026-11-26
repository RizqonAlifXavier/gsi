<script setup lang="ts">
import { ref } from 'vue'

const form = ref({
  name: '',
  phone: '',
  email: '',
  city: '',
  service: '',
  message: '',
})

const isSubmitting = ref(false)
const isSubmitted = ref(false)

function handleSubmit() {
  isSubmitting.value = true
  setTimeout(() => {
    isSubmitting.value = false
    isSubmitted.value = true
    const messageBody = `Halo PT Golden Solution Indonesia, saya ingin mengajukan konsultasi & survey.%0A%0A*Nama:* ${form.value.name}%0A*No. WhatsApp:* ${form.value.phone}%0A*Email:* ${form.value.email || '-' }%0A*Kota / Lokasi Proyek:* ${form.value.city || 'Jabodetabek'}%0A*Layanan:* ${form.value.service}%0A*Detail Kebutuhan:* ${form.value.message || '-'}`
    window.open(`https://wa.me/6281234567890?text=${messageBody}`, '_blank')
  }, 600)
}
</script>

<template>
  <section id="kontak" class="contact" aria-label="Kontak dan Permintaan Survey Lokasi PT Golden Solution Indonesia">
    <div class="container">
      <div class="contact-grid">
        <div class="contact-info">
          <span class="section-label">Hubungi Kami</span>
          <h2>
            Amankan Properti Anda Bersama
            <span class="text-gold">Ahlinya</span>
          </h2>
          <p class="contact-desc">
            Dapatkan penawaran harga terbaik, survey lokasi gratis, dan konsultasi menyeluruh dengan konsultan keamanan <strong>PT Golden Solution Indonesia</strong>.
          </p>

          <div class="info-cards">
            <div class="info-card">
              <div class="info-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
              </div>
              <div>
                <strong>Kantor Pusat & Workshop</strong>
                <p>Jl. Jenderal Sudirman Kav. 25, Jakarta Pusat, DKI Jakarta 10220</p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
              </div>
              <div>
                <strong>Hotline WhatsApp & Telepon</strong>
                <p>+62 812-3456-7890 (Respon Cepat 24/7)</p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
              </div>
              <div>
                <strong>Email Penawaran Resmi</strong>
                <p>
                  <a href="mailto:sales@gsindonesia.com" class="contact-email-link">sales@gsindonesia.com</a><br>
                  <a href="mailto:sales1@gsindonesia.com" class="contact-email-link">sales1@gsindonesia.com</a>
                </p>
              </div>
            </div>

            <div class="info-card">
              <div class="info-icon">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
              </div>
              <div>
                <strong>Wilayah Operasional Layanan</strong>
                <p>Jabodetabek, Jawa Barat, Banten & Seluruh Kota di Indonesia</p>
              </div>
            </div>
          </div>
        </div>

        <div class="contact-form-wrapper">
          <form @submit.prevent="handleSubmit" class="contact-form" v-if="!isSubmitted">
            <div class="form-badge">Formulir Survey & Penawaran</div>
            <h3>Minta Penawaran Harga</h3>
            <p class="form-subtext">Isi formulir di bawah ini untuk terhubung langsung dengan tim sales engineer kami.</p>

            <div class="form-group">
              <label for="form-name">Nama Lengkap / Perusahaan *</label>
              <input
                id="form-name"
                v-model="form.name"
                type="text"
                placeholder="Contoh: Bpk. Hermawan / PT Multi Perkasa"
                required
              />
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="form-phone">No. WhatsApp Aktif *</label>
                <input
                  id="form-phone"
                  v-model="form.phone"
                  type="tel"
                  placeholder="0812xxxxxxx"
                  required
                />
              </div>
              <div class="form-group">
                <label for="form-city">Kota / Lokasi Proyek</label>
                <input
                  id="form-city"
                  v-model="form.city"
                  type="text"
                  placeholder="Contoh: Jakarta / Bekasi / Surabaya"
                />
              </div>
            </div>

            <div class="form-group">
              <label for="form-service">Pilih Layanan Utama *</label>
              <select id="form-service" v-model="form.service" required>
                <option value="" disabled>-- Pilih Kebutuhan Sistem Keamanan --</option>
                <option value="Industrial & Enterprise CCTV (Siqura / Genetec)">Industrial & Enterprise CCTV (Siqura / Genetec)</option>
                <option value="Enterprise Access Control (LenelS2 / Genetec)">Enterprise Access Control (LenelS2 / Genetec)</option>
                <option value="Tactical & Perimeter Surveillance (Reconyx / Bushnell)">Tactical & Perimeter Camera (Reconyx / Bushnell)</option>
                <option value="Vehicle & Heavy Equipment Fleet System (Stonkam MDVR)">Vehicle & Heavy Equipment System (Stonkam MDVR)</option>
                <option value="Smart Door Lock & Fire Alarm System">Smart Door Lock & Fire Alarm System</option>
                <option value="Jasa Instalasi & Maintenance Terpadu">Jasa Instalasi & Maintenance Terpadu</option>
              </select>
            </div>

            <div class="form-group">
              <label for="form-message">Catatan / Detail Lokasi (Opsional)</label>
              <textarea
                id="form-message"
                v-model="form.message"
                placeholder="Ceritakan jumlah titik kamera, tipe bangunan (ruko, rumah, kantor, pabrik), atau estimasi waktu pengerjaan..."
                rows="3"
              ></textarea>
            </div>

            <button type="submit" class="btn btn-primary btn-full" :disabled="isSubmitting">
              <span v-if="!isSubmitting">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
                Kirim via WhatsApp (Respon Cepat)
              </span>
              <span v-else>Memproses Permintaan...</span>
            </button>
          </form>

          <div v-else class="form-success">
            <div class="success-icon">✓</div>
            <h3>Permintaan Terkirim!</h3>
            <p>Terima kasih! Kami sedang mengarahkan Anda ke WhatsApp tim sales kami. Anda juga bisa langsung chat kami di <strong>+62 812-3456-7890</strong>.</p>
            <button @click="isSubmitted = false" class="btn btn-outline-dark">
              Kirim Formulir Lain
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  padding: var(--section-padding);
  background: var(--gsi-white);
}

.text-gold {
  color: var(--gsi-gold);
}

.contact-grid {
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: 60px;
  align-items: start;
}

.contact-info .section-label {
  text-align: left;
  display: block;
}

.contact-info h2 {
  margin-bottom: 16px;
}

.contact-desc {
  font-size: 1.05rem;
  margin-bottom: 32px;
  line-height: 1.8;
}

.info-cards {
  display: grid;
  gap: 16px;
}

.info-card {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 18px 20px;
  background: var(--gsi-gray-50);
  border-radius: var(--radius-md);
  border: 1px solid var(--gsi-gray-200);
  transition: all var(--transition-normal);
}

.info-card:hover {
  border-color: var(--gsi-gold);
  background: var(--gsi-white);
  box-shadow: 0 8px 20px rgba(212, 168, 67, 0.1);
}

.info-icon {
  width: 48px;
  height: 48px;
  background: rgba(212, 168, 67, 0.12);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.info-card strong {
  display: block;
  color: var(--gsi-navy);
  font-size: 0.92rem;
  margin-bottom: 3px;
}

.info-card p {
  font-size: 0.85rem;
  margin: 0;
  color: var(--gsi-gray-600);
}

.contact-email-link {
  color: var(--gsi-navy);
  font-weight: 500;
  text-decoration: none;
  transition: color var(--transition-fast);
}

.contact-email-link:hover {
  color: var(--gsi-gold-dark);
  text-decoration: underline;
}

/* Form */
.contact-form-wrapper {
  position: sticky;
  top: 100px;
}

.contact-form {
  background: var(--gsi-white);
  border-radius: var(--radius-xl);
  padding: 36px;
  box-shadow: 0 20px 50px rgba(10, 22, 40, 0.08);
  border: 1px solid var(--gsi-gray-200);
}

.form-badge {
  display: inline-block;
  font-size: 0.74rem;
  font-weight: 700;
  text-transform: uppercase;
  color: var(--gsi-gold-dark);
  background: rgba(212, 168, 67, 0.12);
  padding: 4px 12px;
  border-radius: var(--radius-full);
  margin-bottom: 12px;
  letter-spacing: 1px;
}

.contact-form h3 {
  margin-bottom: 6px;
  font-size: 1.35rem;
}

.form-subtext {
  font-size: 0.86rem;
  color: var(--gsi-gray-500);
  margin-bottom: 22px;
}

.form-group {
  margin-bottom: 16px;
}

.form-group label {
  display: block;
  font-size: 0.84rem;
  font-weight: 600;
  color: var(--gsi-navy);
  margin-bottom: 6px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
}

input,
select,
textarea {
  width: 100%;
  padding: 12px 14px;
  border: 1px solid var(--gsi-gray-300);
  border-radius: var(--radius-sm);
  font-family: inherit;
  font-size: 0.9rem;
  color: var(--gsi-gray-700);
  transition: var(--transition-normal);
  background: var(--gsi-gray-50);
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--gsi-gold);
  box-shadow: 0 0 0 3px rgba(212, 168, 67, 0.15);
  background: var(--gsi-white);
}

textarea {
  resize: vertical;
}

select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%2394A3B8' stroke-width='2' stroke-linecap='round' stroke-linejoin='round' xmlns='http://www.w3.org/2000/svg'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 14px center;
}

.btn-full {
  width: 100%;
  justify-content: center;
  margin-top: 8px;
  padding: 15px;
}

.btn-full:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* Success State */
.form-success {
  background: var(--gsi-white);
  border-radius: var(--radius-xl);
  padding: 50px 36px;
  text-align: center;
  box-shadow: var(--shadow-lg);
  border: 1px solid var(--gsi-gray-200);
}

.success-icon {
  width: 64px;
  height: 64px;
  background: rgba(22, 163, 74, 0.12);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  font-size: 1.6rem;
  font-weight: 800;
  color: var(--gsi-green);
}

@media (max-width: 968px) {
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .contact-form-wrapper {
    position: static;
  }
}

@media (max-width: 500px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .contact-form {
    padding: 24px 18px;
  }
}
</style>
