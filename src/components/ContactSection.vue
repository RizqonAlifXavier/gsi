<script setup lang="ts">
import { ref, nextTick } from 'vue'

const form = ref({
  name: '',
  phone: '',
  city: '',
  service: '',
  message: '',
})

const fieldErrors = ref<{
  name?: string
  phone?: string
  service?: string
}>({})

const isSubmitting = ref(false)
const submittedChannel = ref<'whatsapp' | 'email' | null>(null)
const errorSummaryRef = ref<HTMLElement | null>(null)

function validateField(field: 'name' | 'phone' | 'service', allowEmpty = false) {
  const val = form.value[field].trim()
  if (allowEmpty && val === '') {
    delete fieldErrors.value[field]
    return
  }

  if (field === 'name') {
    if (val.length < 2) {
      fieldErrors.value.name = 'Isi nama lengkap atau nama perusahaan (minimal 2 karakter)'
    } else {
      delete fieldErrors.value.name
    }
  } else if (field === 'phone') {
    const digits = val.replace(/[\s\-()+]/g, '')
    if (!/^\d{8,15}$/.test(digits)) {
      fieldErrors.value.phone = 'Isi nomor telepon atau WhatsApp yang valid (8 hingga 15 angka)'
    } else {
      delete fieldErrors.value.phone
    }
  } else if (field === 'service') {
    if (!val) {
      fieldErrors.value.service = 'Pilih salah satu layanan yang dibutuhkan'
    } else {
      delete fieldErrors.value.service
    }
  }
}

async function validateAll(): Promise<boolean> {
  validateField('name', false)
  validateField('phone', false)
  validateField('service', false)

  if (Object.keys(fieldErrors.value).length > 0) {
    await nextTick()
    errorSummaryRef.value?.focus()
    return false
  }
  return true
}

function buildMessagePlain(): string {
  return [
    'Halo PT Golden Solution Indonesia, saya ingin konsultasi dan meminta penawaran:',
    '',
    `Nama / Perusahaan: ${form.value.name.trim()}`,
    `No. Telepon / WhatsApp: ${form.value.phone.trim()}`,
    `Lokasi / Kota: ${form.value.city.trim() || '-'}`,
    `Kebutuhan Layanan: ${form.value.service}`,
    `Catatan: ${form.value.message.trim() || '-'}`,
  ].join('\n')
}

async function submitViaWhatsApp() {
  if (isSubmitting.value) return
  if (!(await validateAll())) return

  isSubmitting.value = true
  const text = encodeURIComponent(buildMessagePlain())
  window.open(`https://wa.me/6281234567890?text=${text}`, '_blank', 'noopener,noreferrer')
  submittedChannel.value = 'whatsapp'
  isSubmitting.value = false
}

async function submitViaEmail() {
  if (isSubmitting.value) return
  if (!(await validateAll())) return

  isSubmitting.value = true
  const subject = encodeURIComponent(
    `Permintaan Penawaran (${form.value.service}) - ${form.value.name.trim()}`
  )
  const body = encodeURIComponent(buildMessagePlain())
  window.location.href = `mailto:sales@gsindonesia.com?cc=sales1@gsindonesia.com&subject=${subject}&body=${body}`
  submittedChannel.value = 'email'
  isSubmitting.value = false
}

const errorEntries = () => {
  const list: Array<{ id: string; label: string }> = []
  if (fieldErrors.value.name) list.push({ id: 'form-name', label: fieldErrors.value.name })
  if (fieldErrors.value.phone) list.push({ id: 'form-phone', label: fieldErrors.value.phone })
  if (fieldErrors.value.service) list.push({ id: 'form-service', label: fieldErrors.value.service })
  return list
}
</script>

<template>
  <section id="kontak" class="section-block contact" aria-label="Kontak dan konsultasi">
    <div class="container contact-grid">
      <div class="contact-info">
        <div class="section-kicker">
          <span class="sig-dot" aria-hidden="true"></span>
          <span>Hubungi kami</span>
        </div>
        <h2>Konsultasikan kebutuhan keamanan Anda</h2>
        <p class="contact-desc">
          Kirim rincian lokasi Anda lewat formulir atau hubungi tim sales PT Golden Solution Indonesia langsung melalui email resmi di bawah
        </p>

        <div class="info-list">
          <div class="info-row">
            <span class="info-icon" aria-hidden="true">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
            </span>
            <div>
              <strong>Email penawaran resmi</strong>
              <div class="email-stack">
                <a href="mailto:sales@gsindonesia.com" class="contact-link">sales@gsindonesia.com</a>
                <a href="mailto:sales1@gsindonesia.com" class="contact-link">sales1@gsindonesia.com</a>
              </div>
            </div>
          </div>

          <div class="info-row">
            <span class="info-icon" aria-hidden="true">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
            </span>
            <div>
              <strong>Telepon &amp; WhatsApp</strong>
              <a href="tel:+6281234567890" class="contact-link tabular">+62 812-3456-7890</a>
              <span class="sub-note">Senin – Sabtu, 08:00 – 17:00 WIB</span>
            </div>
          </div>

          <div class="info-row">
            <span class="info-icon" aria-hidden="true">
              <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
            </span>
            <div>
              <strong>Area layanan</strong>
              <p class="area-note">Jakarta, Jabodetabek, dan proyek di seluruh Indonesia</p>
            </div>
          </div>
        </div>
      </div>

      <div class="contact-form-card">
        <template v-if="!submittedChannel">
          <h3>Kirim permintaan penawaran</h3>
          <p class="form-subtext">Isi data berikut, lalu pilih kirim lewat email atau WhatsApp</p>

          <div
            v-if="errorEntries().length > 0"
            ref="errorSummaryRef"
            class="error-summary"
            role="alert"
            tabindex="-1"
          >
            <strong>Mohon lengkapi bagian berikut</strong>
            <ul>
              <li v-for="err in errorEntries()" :key="err.id">
                <a :href="'#' + err.id">{{ err.label }}</a>
              </li>
            </ul>
          </div>

          <form @submit.prevent="submitViaEmail" novalidate>
            <div class="form-group">
              <label for="form-name">Nama lengkap atau perusahaan</label>
              <input
                id="form-name"
                v-model="form.name"
                type="text"
                autocomplete="name"
                placeholder="Nama Anda atau perusahaan"
                :aria-invalid="!!fieldErrors.name"
                :aria-describedby="fieldErrors.name ? 'err-name' : undefined"
                @blur="validateField('name', true)"
                @input="fieldErrors.name && validateField('name', false)"
              />
              <span v-if="fieldErrors.name" id="err-name" class="field-error">{{ fieldErrors.name }}</span>
            </div>

            <div class="form-row">
              <div class="form-group">
                <label for="form-phone">No. telepon atau WhatsApp</label>
                <input
                  id="form-phone"
                  v-model="form.phone"
                  type="tel"
                  autocomplete="tel"
                  placeholder="0812xxxxxxxx"
                  :aria-invalid="!!fieldErrors.phone"
                  :aria-describedby="fieldErrors.phone ? 'err-phone' : undefined"
                  @blur="validateField('phone', true)"
                  @input="fieldErrors.phone && validateField('phone', false)"
                />
                <span v-if="fieldErrors.phone" id="err-phone" class="field-error">{{ fieldErrors.phone }}</span>
              </div>

              <div class="form-group">
                <label for="form-city">Kota atau lokasi</label>
                <input
                  id="form-city"
                  v-model="form.city"
                  type="text"
                  autocomplete="address-level2"
                  placeholder="Kota lokasi pemasangan"
                />
              </div>
            </div>

            <div class="form-group">
              <label for="form-service">Layanan yang dibutuhkan</label>
              <select
                id="form-service"
                v-model="form.service"
                :aria-invalid="!!fieldErrors.service"
                :aria-describedby="fieldErrors.service ? 'err-service' : undefined"
                @blur="validateField('service', true)"
                @change="fieldErrors.service && validateField('service', false)"
              >
                <option value="" disabled>Pilih layanan</option>
                <option value="Kamera CCTV & Pengawasan">Kamera CCTV &amp; Pengawasan</option>
                <option value="Smart Digital Door Lock">Smart Digital Door Lock</option>
                <option value="Access Control Pintu (LenelS2 / Genetec)">Access Control Pintu (LenelS2 / Genetec)</option>
                <option value="Fire Alarm System">Fire Alarm System</option>
                <option value="Kamera Industri / Perimeter (Siqura / Reconyx / Bushnell)">Kamera Industri / Perimeter (Siqura / Reconyx / Bushnell)</option>
                <option value="Kamera Armada & Alat Berat (Stonkam)">Kamera Armada &amp; Alat Berat (Stonkam)</option>
                <option value="Jasa Instalasi & Perawatan Berkala">Jasa Instalasi &amp; Perawatan Berkala</option>
              </select>
              <span v-if="fieldErrors.service" id="err-service" class="field-error">{{ fieldErrors.service }}</span>
            </div>

            <div class="form-group">
              <label for="form-message">Keterangan tambahan</label>
              <textarea
                id="form-message"
                v-model="form.message"
                rows="3"
                placeholder="Jumlah titik, jenis bangunan, atau jadwal survey yang diinginkan"
              ></textarea>
            </div>

            <div class="submit-actions">
              <button type="submit" class="btn btn-primary btn-submit" :disabled="isSubmitting">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
                <span>Kirim via Email</span>
              </button>
              <button type="button" class="btn btn-secondary btn-submit" :disabled="isSubmitting" @click="submitViaWhatsApp">
                <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
                <span>Kirim via WhatsApp</span>
              </button>
            </div>
          </form>
        </template>

        <div v-else class="form-success" role="status">
          <div class="success-mark" aria-hidden="true">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>
          </div>
          <h3>Draf pesan siap dikirim</h3>
          <p v-if="submittedChannel === 'email'">
            Aplikasi email Anda telah diarahkan ke <strong>sales@gsindonesia.com</strong> dengan tembusan ke <strong>sales1@gsindonesia.com</strong>.
          </p>
          <p v-else>
            Jendela WhatsApp telah dibuka dengan pesan Anda. Bila belum terbuka otomatis, hubungi nomor yang tertera.
          </p>
          <button type="button" class="btn btn-secondary" @click="submittedChannel = null">
            Ubah atau kirim pesan lain
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.contact {
  background: var(--bg-page);
}

.contact-grid {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: var(--space-12);
  align-items: start;
}

.contact-info h2 {
  margin-bottom: var(--space-3);
}

.contact-desc {
  font-size: 16px;
  margin-bottom: var(--space-8);
}

.info-list {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  box-shadow: var(--shadow-sm);
  display: grid;
  gap: var(--space-5);
}

.info-row {
  display: grid;
  grid-template-columns: 24px 1fr;
  gap: var(--space-3);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--hairline);
}

.info-row:last-child {
  padding-bottom: 0;
  border-bottom: none;
}

.info-icon {
  width: 24px;
  height: 24px;
  display: inline-flex;
  align-items: center;
  color: var(--gold-ink);
}

.info-row strong {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: var(--space-1);
}

.email-stack {
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.contact-link {
  display: inline-block;
  font-size: 15px;
  font-weight: 500;
  color: var(--accent);
}

.contact-link:hover {
  text-decoration: underline;
}

.sub-note,
.area-note {
  display: block;
  font-size: 13px;
  line-height: 20px;
  color: var(--text-muted);
  margin: var(--space-1) 0 0;
}

/* Form Card */
.contact-form-card {
  background: var(--bg-card);
  border: 1px solid var(--hairline);
  border-top: 2px solid var(--gold-fill);
  border-radius: var(--radius-xl);
  padding: var(--space-8);
  box-shadow: var(--shadow-sm);
}

.contact-form-card h3 {
  font-size: 20px;
  margin-bottom: var(--space-1);
}

.form-subtext {
  font-size: 14px;
  color: var(--text-muted);
  margin-bottom: var(--space-6);
}

.error-summary {
  background: var(--negative-soft);
  border: 1px solid rgba(220, 38, 38, 0.25);
  color: var(--negative);
  border-radius: var(--radius-md);
  padding: var(--space-3) var(--space-4);
  margin-bottom: var(--space-5);
  font-size: 14px;
}

.error-summary strong {
  display: block;
  font-weight: 500;
  margin-bottom: var(--space-1);
}

.error-summary ul {
  list-style: disc;
  padding-left: var(--space-5);
}

.error-summary a {
  text-decoration: underline;
}

.form-group {
  margin-bottom: var(--space-4);
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-4);
}

label {
  display: block;
  font-size: 14px;
  line-height: 20px;
  font-weight: 500;
  color: var(--text-primary);
  margin-bottom: var(--space-2);
}

input,
select,
textarea {
  width: 100%;
  min-height: 44px;
  padding: 0 var(--space-3);
  border: 1px solid var(--hairline-strong);
  border-radius: var(--radius-md);
  background: var(--bg-page);
  color: var(--text-primary);
  font-size: 15px;
  transition: border-color var(--dur-fast) var(--ease-out), background-color var(--dur-fast) var(--ease-out);
}

textarea {
  padding: var(--space-3);
  resize: vertical;
  min-height: 92px;
}

input:focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--text-primary);
  background: var(--bg-card);
}

input[aria-invalid="true"],
select[aria-invalid="true"] {
  border-color: var(--negative);
}

.field-error {
  display: block;
  margin-top: var(--space-1);
  font-size: 13px;
  line-height: 18px;
  color: var(--negative);
}

select {
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg width='14' height='14' viewBox='0 0 24 24' fill='none' stroke='%236b7487' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round' xmlns='http://www.w3.org/2000/svg'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  padding-right: 36px;
}

.submit-actions {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-3);
  margin-top: var(--space-5);
}

.btn-submit {
  width: 100%;
}

.form-success {
  text-align: center;
  padding: var(--space-8) var(--space-4);
}

.success-mark {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--positive-soft);
  color: var(--positive);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto var(--space-4);
}

.form-success h3 {
  margin-bottom: var(--space-2);
}

.form-success p {
  font-size: 15px;
  margin-bottom: var(--space-5);
}

@media (max-width: 960px) {
  .contact-grid {
    grid-template-columns: 1fr;
    gap: var(--space-8);
  }
}

@media (max-width: 560px) {
  .contact-form-card {
    padding: var(--space-6);
  }

  .form-row,
  .submit-actions {
    grid-template-columns: 1fr;
  }
}
</style>
