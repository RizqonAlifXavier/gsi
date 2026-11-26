<script setup lang="ts">
import { ref, computed } from 'vue'

const isOpen = ref(false)
const copied = ref(false)

const emailTo = 'sales@gsindonesia.com'
const emailCc = 'sales1@gsindonesia.com'
const emailSubject = 'Permintaan Penawaran Sistem Keamanan - PT Golden Solution Indonesia'

const emailBodyTemplate = `Yth. Tim Sales PT Golden Solution Indonesia,

Perkenalkan, saya ingin berkonsultasi dan mengajukan permintaan penawaran harga (RAB) serta informasi produk sistem keamanan dengan rincian sebagai berikut:

1. Data Pemohon
   - Nama Lengkap / Perusahaan : 
   - No. WhatsApp / Telepon    : 
   - Kota / Lokasi Proyek      : 

2. Kebutuhan Sistem Keamanan (pilih yang sesuai):
   [ ] Industrial & Enterprise CCTV (Siqura, Genetec VMS)
   [ ] Enterprise Access Control (LenelS2 OnGuard, Genetec Synergis)
   [ ] Tactical & Perimeter Surveillance (Reconyx, Bushnell)
   [ ] Vehicle & Heavy Equipment Fleet Camera (Stonkam MDVR)
   [ ] Smart Door Lock & Fire Alarm System
   [ ] Jasa Instalasi & Maintenance Berkala

3. Detail & Keterangan Tambahan:
   (Contoh: Estimasi jumlah titik kamera, tipe bangunan rumah/ruko/gudang, atau rencana jadwal survey lokasi)

Mohon untuk dapat dikirimkan brosur produk dan estimasi penawaran harga resmi.

Terima kasih.

Hormat saya,
[Nama Anda]`

const mailtoUrl = computed(() => {
  return `mailto:${emailTo}?cc=${encodeURIComponent(emailCc)}&subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBodyTemplate)}`
})

const gmailWebUrl = computed(() => {
  return `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(emailTo)}&cc=${encodeURIComponent(emailCc)}&su=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBodyTemplate)}`
})

function toggleModal() {
  isOpen.value = !isOpen.value
}

function closeModal() {
  isOpen.value = false
}

async function copyTemplate() {
  try {
    await navigator.clipboard.writeText(emailBodyTemplate)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2500)
  } catch {
    // Fallback if clipboard API unavailable
    const textarea = document.createElement('textarea')
    textarea.value = emailBodyTemplate
    document.body.appendChild(textarea)
    textarea.select()
    document.execCommand('copy')
    document.body.removeChild(textarea)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2500)
  }
}
</script>

<template>
  <div class="email-float-wrapper">
    <!-- Floating Email Button -->
    <button
      class="email-float-btn"
      @click="toggleModal"
      aria-label="Kirim Email Penawaran Resmi"
      :aria-expanded="isOpen"
    >
      <svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
        <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
        <polyline points="22,6 12,13 2,6"/>
      </svg>
      <span class="email-pulse-badge"></span>
      <span class="email-tooltip">Email & Template</span>
    </button>

    <!-- Overlay backdrop -->
    <div
      v-if="isOpen"
      class="email-modal-backdrop"
      @click="closeModal"
    ></div>

    <!-- Modal Popup Template -->
    <div v-if="isOpen" class="email-template-card" role="dialog" aria-modal="true" aria-label="Template Pengiriman Email">
      <div class="template-header">
        <div class="header-title">
          <div class="header-icon">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#D4A843" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
              <polyline points="22,6 12,13 2,6"/>
            </svg>
          </div>
          <div>
            <h3>Kirim Email Penawaran</h3>
            <p>Pilih aplikasi atau salin template format resmi</p>
          </div>
        </div>
        <button class="close-btn" @click="closeModal" aria-label="Tutup popup">✕</button>
      </div>

      <div class="recipient-pills">
        <div class="pill-row">
          <span class="pill-label">Kepada:</span>
          <span class="pill-value">{{ emailTo }}</span>
        </div>
        <div class="pill-row">
          <span class="pill-label">CC:</span>
          <span class="pill-value">{{ emailCc }}</span>
        </div>
        <div class="pill-row">
          <span class="pill-label">Subjek:</span>
          <span class="pill-value subject-text">{{ emailSubject }}</span>
        </div>
      </div>

      <!-- Quick Action Buttons -->
      <div class="action-buttons-group">
        <a
          :href="mailtoUrl"
          class="action-btn btn-app"
          @click="closeModal"
          title="Buka langsung di aplikasi email bawaan (Outlook, Apple Mail, Mail Windows)"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
            <polyline points="22,6 12,13 2,6"/>
          </svg>
          <span>Buka Aplikasi Email</span>
        </a>

        <a
          :href="gmailWebUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="action-btn btn-gmail"
          @click="closeModal"
          title="Buka langsung di Gmail Web"
        >
          <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
            <path d="M24 5.457v13.909c0 .904-.732 1.636-1.636 1.636h-3.819V11.73L12 16.64l-6.545-4.91v9.273H1.636A1.636 1.636 0 0 1 0 19.366V5.457c0-2.023 2.309-3.178 3.927-1.964L5.455 4.64 12 9.548l6.545-4.91 1.528-1.145C21.69 2.28 24 3.434 24 5.457z"/>
          </svg>
          <span>Buka di Gmail Web</span>
        </a>

        <button
          class="action-btn btn-copy"
          @click="copyTemplate"
          :class="{ copied: copied }"
        >
          <svg v-if="!copied" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <rect x="9" y="9" width="13" height="13" rx="2" ry="2"/>
            <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>
          </svg>
          <svg v-else width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#10B981" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="20 6 9 17 4 12"/>
          </svg>
          <span>{{ copied ? 'Template Disalin!' : 'Salin Template Teks' }}</span>
        </button>
      </div>

      <!-- Preview Template Content -->
      <div class="template-preview-wrapper">
        <div class="preview-header">
          <span>Pratinjau Isi Template Email:</span>
        </div>
        <pre class="template-preview-content">{{ emailBodyTemplate }}</pre>
      </div>
    </div>
  </div>
</template>

<style scoped>
.email-float-wrapper {
  position: relative;
  z-index: 998;
}

/* Floating Email Button (Aligned above WhatsApp button) */
.email-float-btn {
  position: fixed;
  bottom: 98px;
  right: 28px;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, #1E4D8C 0%, #0A1628 100%);
  border: 2px solid var(--gsi-gold);
  border-radius: 50%;
  color: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 20px rgba(10, 22, 40, 0.4), 0 0 15px rgba(212, 168, 67, 0.3);
  cursor: pointer;
  z-index: 998;
  transition: all var(--transition-normal);
  animation: float 3s ease-in-out 1.5s infinite;
}

.email-float-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 8px 30px rgba(10, 22, 40, 0.5), 0 0 25px rgba(212, 168, 67, 0.5);
  border-color: #FDE68A;
}

.email-pulse-badge {
  position: absolute;
  top: 2px;
  right: 2px;
  width: 12px;
  height: 12px;
  background: var(--gsi-gold);
  border: 2px solid #0A1628;
  border-radius: 50%;
}

.email-tooltip {
  position: absolute;
  right: 72px;
  background: var(--gsi-navy);
  color: var(--gsi-white);
  padding: 8px 16px;
  border-radius: var(--radius-sm);
  font-size: 0.8rem;
  font-weight: 600;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: all var(--transition-normal);
  border: 1px solid rgba(212, 168, 67, 0.3);
  box-shadow: var(--shadow-md);
}

.email-float-btn:hover .email-tooltip {
  opacity: 1;
}

/* Modal Backdrop */
.email-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(10, 22, 40, 0.7);
  backdrop-filter: blur(4px);
  z-index: 1000;
  animation: fadeIn 0.2s ease;
}

/* Modal Card */
.email-template-card {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: min(520px, calc(100vw - 32px));
  max-height: calc(100vh - 48px);
  background: var(--gsi-white);
  border-radius: var(--radius-lg);
  box-shadow: 0 25px 60px rgba(0, 0, 0, 0.3), 0 0 30px rgba(212, 168, 67, 0.15);
  border: 1px solid rgba(212, 168, 67, 0.3);
  z-index: 1001;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  animation: fadeInUp 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.template-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  background: linear-gradient(135deg, var(--gsi-navy) 0%, var(--gsi-navy-mid) 100%);
  color: var(--gsi-white);
}

.header-title {
  display: flex;
  align-items: center;
  gap: 12px;
}

.header-icon {
  width: 40px;
  height: 40px;
  background: rgba(212, 168, 67, 0.15);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.header-title h3 {
  color: var(--gsi-white);
  font-size: 1.05rem;
  margin: 0;
}

.header-title p {
  color: rgba(255, 255, 255, 0.7);
  font-size: 0.78rem;
  margin: 2px 0 0;
}

.close-btn {
  background: rgba(255, 255, 255, 0.1);
  border: none;
  color: var(--gsi-white);
  width: 32px;
  height: 32px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  transition: all var(--transition-fast);
}

.close-btn:hover {
  background: rgba(220, 38, 38, 0.8);
}

/* Recipient Pills */
.recipient-pills {
  background: var(--gsi-gray-50);
  padding: 12px 20px;
  border-bottom: 1px solid var(--gsi-gray-200);
  display: flex;
  flex-direction: column;
  gap: 6px;
  font-size: 0.82rem;
}

.pill-row {
  display: flex;
  align-items: center;
  gap: 8px;
}

.pill-label {
  font-weight: 700;
  color: var(--gsi-navy);
  min-width: 55px;
}

.pill-value {
  color: var(--gsi-blue);
  font-weight: 600;
  font-family: monospace;
}

.subject-text {
  font-family: inherit;
  color: var(--gsi-gray-800);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Action Buttons */
.action-buttons-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
  padding: 16px 20px;
}

.action-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 12px 14px;
  border-radius: var(--radius-sm);
  font-size: 0.84rem;
  font-weight: 600;
  cursor: pointer;
  text-decoration: none;
  transition: all var(--transition-fast);
  border: 1px solid transparent;
  font-family: inherit;
}

.btn-app {
  background: var(--gsi-navy);
  color: var(--gsi-white);
}

.btn-app:hover {
  background: var(--gsi-blue);
}

.btn-gmail {
  background: #EA4335;
  color: #FFFFFF;
}

.btn-gmail:hover {
  background: #D93025;
}

.btn-copy {
  grid-column: span 2;
  background: var(--gsi-gray-100);
  color: var(--gsi-navy);
  border: 1px solid var(--gsi-gray-300);
}

.btn-copy:hover {
  background: var(--gsi-gray-200);
  border-color: var(--gsi-gold);
}

.btn-copy.copied {
  background: rgba(16, 185, 129, 0.12);
  color: #065F46;
  border-color: #10B981;
}

/* Preview Area */
.template-preview-wrapper {
  padding: 0 20px 20px;
  overflow-y: auto;
  flex: 1;
}

.preview-header {
  font-size: 0.78rem;
  font-weight: 700;
  color: var(--gsi-gray-600);
  margin-bottom: 8px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.template-preview-content {
  background: var(--gsi-gray-50);
  border: 1px solid var(--gsi-gray-200);
  border-radius: var(--radius-sm);
  padding: 14px;
  font-family: 'Courier New', Courier, monospace;
  font-size: 0.78rem;
  line-height: 1.6;
  color: var(--gsi-gray-700);
  white-space: pre-wrap;
  word-break: break-word;
  max-height: 220px;
  overflow-y: auto;
}

@media (max-width: 580px) {
  .email-float-btn {
    bottom: 82px;
    right: 20px;
    width: 52px;
    height: 52px;
  }

  .email-tooltip {
    display: none;
  }

  .email-template-card {
    bottom: 12px;
    right: 12px;
    left: 12px;
    width: auto;
  }

  .action-buttons-group {
    grid-template-columns: 1fr;
  }

  .btn-copy {
    grid-column: span 1;
  }
}
</style>
