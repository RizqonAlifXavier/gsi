<script setup lang="ts">
import { ref, computed, nextTick, onMounted, onUnmounted } from 'vue'

const isOpen = ref(false)
const copied = ref(false)
const triggerBtnRef = ref<HTMLButtonElement | null>(null)
const closeBtnRef = ref<HTMLButtonElement | null>(null)

const emailTo = 'sales@gsindonesia.com'
const emailCc = 'sales1@gsindonesia.com'
const emailSubject = 'Permintaan Penawaran Sistem Keamanan - PT Golden Solution Indonesia'

const emailBodyTemplate = `Yth. Tim Sales PT Golden Solution Indonesia,

Saya ingin berkonsultasi dan meminta penawaran harga (RAB) sistem keamanan dengan rincian berikut:

1. Data Pemohon
   - Nama Lengkap / Perusahaan : 
   - No. WhatsApp / Telepon    : 
   - Kota / Lokasi Proyek      : 

2. Kebutuhan Sistem Keamanan:
   [ ] Kamera CCTV & Pengawasan (Siqura / Genetec VMS)
   [ ] Smart Digital Door Lock
   [ ] Access Control Pintu (LenelS2 / Genetec Synergis)
   [ ] Fire Alarm & Smoke Detector
   [ ] Kamera Perimeter & Plat Nomor (Reconyx / Bushnell)
   [ ] Kamera Kendaraan & Armada (Stonkam MDVR)
   [ ] Jasa Instalasi & Perawatan Berkala

3. Keterangan Tambahan:
   (Perkiraan jumlah titik kamera, tipe bangunan, atau rencana survey lokasi)

Terima kasih.

Hormat saya,
[Nama Anda]`

const mailtoUrl = computed(() => {
  return `mailto:${emailTo}?cc=${encodeURIComponent(emailCc)}&subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBodyTemplate)}`
})

const gmailWebUrl = computed(() => {
  return `https://mail.google.com/mail/?view=cm&fs=1&to=${encodeURIComponent(emailTo)}&cc=${encodeURIComponent(emailCc)}&su=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBodyTemplate)}`
})

async function openModal() {
  isOpen.value = true
  await nextTick()
  closeBtnRef.value?.focus()
}

async function closeModal() {
  isOpen.value = false
  await nextTick()
  triggerBtnRef.value?.focus()
}

function toggleModal() {
  if (isOpen.value) {
    closeModal()
  } else {
    openModal()
  }
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isOpen.value) {
    closeModal()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

async function copyTemplate() {
  try {
    await navigator.clipboard.writeText(emailBodyTemplate)
    copied.value = true
    setTimeout(() => {
      copied.value = false
    }, 2500)
  } catch {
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
    <button
      ref="triggerBtnRef"
      type="button"
      class="email-float-btn"
      @click="toggleModal"
      aria-label="Kirim email atau salin template penawaran"
      :aria-expanded="isOpen"
      aria-haspopup="dialog"
    >
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
        <polyline points="22,6 12,13 2,6"/>
      </svg>
      <span>Email</span>
    </button>

    <div
      v-if="isOpen"
      class="email-modal-backdrop"
      @click="closeModal"
    ></div>

    <div
      v-if="isOpen"
      class="email-template-card"
      role="dialog"
      aria-modal="true"
      aria-labelledby="email-dialog-title"
    >
      <div class="template-header">
        <div>
          <h3 id="email-dialog-title">Kirim email penawaran</h3>
          <p>Pilih aplikasi email atau salin format pesan</p>
        </div>
        <button
          ref="closeBtnRef"
          type="button"
          class="close-btn"
          @click="closeModal"
          aria-label="Tutup dialog email"
        >
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="18" y1="6" x2="6" y2="18"/>
            <line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div class="recipient-pills">
        <div class="pill-row">
          <span class="pill-label">Kepada</span>
          <span class="pill-value mono-meta">{{ emailTo }}</span>
        </div>
        <div class="pill-row">
          <span class="pill-label">CC</span>
          <span class="pill-value mono-meta">{{ emailCc }}</span>
        </div>
        <div class="pill-row">
          <span class="pill-label">Subjek</span>
          <span class="pill-value subject-text">{{ emailSubject }}</span>
        </div>
      </div>

      <div class="action-buttons-group">
        <a :href="mailtoUrl" class="btn btn-primary btn-sm" @click="closeModal">
          Aplikasi email
        </a>
        <a :href="gmailWebUrl" target="_blank" rel="noopener noreferrer" class="btn btn-secondary btn-sm" @click="closeModal">
          Gmail web
        </a>
        <button
          type="button"
          class="btn btn-secondary btn-sm btn-copy"
          :class="{ copied: copied }"
          @click="copyTemplate"
        >
          <span>{{ copied ? 'Template tersalin' : 'Salin template teks' }}</span>
        </button>
      </div>

      <div class="template-preview-wrapper">
        <div class="preview-header">Pratinjau isi email</div>
        <pre class="template-preview-content">{{ emailBodyTemplate }}</pre>
      </div>
    </div>
  </div>
</template>

<style scoped>
.email-float-btn {
  position: fixed;
  bottom: 72px;
  right: 20px;
  height: 40px;
  padding: 0 var(--space-4);
  background: var(--bg-card);
  border: 1px solid var(--gold-hairline);
  border-radius: var(--radius-md);
  color: var(--text-primary);
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: 14px;
  font-weight: 500;
  box-shadow: var(--shadow-float);
  z-index: 990;
  transition: background-color var(--dur-fast) var(--ease-out), border-color var(--dur-fast) var(--ease-out);
}

.email-float-btn svg {
  color: var(--gold-ink);
}

.email-float-btn:hover {
  background: var(--bg-raised);
  border-color: var(--gold-fill);
}

.email-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(11, 13, 20, 0.56);
  z-index: 1000;
}

.email-template-card {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: min(480px, calc(100vw - 32px));
  max-height: calc(100vh - 40px);
  background: var(--bg-card);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-float);
  border: 1px solid var(--hairline);
  z-index: 1001;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  animation: fadeInUp var(--dur-menu) var(--ease-out);
}

.template-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--space-4) var(--space-5);
  border-bottom: 1px solid var(--hairline);
  background: var(--bg-page);
}

.template-header h3 {
  font-size: 16px;
  margin: 0;
}

.template-header p {
  font-size: 13px;
  color: var(--text-muted);
  margin: 2px 0 0;
}

.close-btn {
  width: 36px;
  height: 36px;
  border-radius: var(--radius-md);
  border: 1px solid var(--hairline);
  background: var(--bg-card);
  color: var(--text-secondary);
  display: flex;
  align-items: center;
  justify-content: center;
}

.close-btn:hover {
  color: var(--text-primary);
  background: var(--bg-raised);
}

.recipient-pills {
  padding: var(--space-3) var(--space-5);
  border-bottom: 1px solid var(--hairline);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  font-size: 13px;
}

.pill-row {
  display: flex;
  align-items: baseline;
  gap: var(--space-3);
  min-width: 0;
}

.pill-label {
  color: var(--text-muted);
  min-width: 52px;
}

.pill-value {
  color: var(--text-primary);
}

.subject-text {
  color: var(--text-secondary);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.action-buttons-group {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-2);
  padding: var(--space-4) var(--space-5);
}

.btn-copy {
  grid-column: span 2;
}

.btn-copy.copied {
  border-color: var(--positive);
  color: var(--positive);
}

.template-preview-wrapper {
  padding: 0 var(--space-5) var(--space-5);
  overflow-y: auto;
  flex: 1;
}

.preview-header {
  font-size: 12px;
  font-weight: 500;
  color: var(--text-muted);
  margin-bottom: var(--space-2);
}

.template-preview-content {
  background: var(--bg-page);
  border: 1px solid var(--hairline);
  border-radius: var(--radius-md);
  padding: var(--space-3);
  font-family: var(--font-mono);
  font-size: 12px;
  line-height: 1.55;
  color: var(--text-secondary);
  white-space: pre-wrap;
  word-break: break-word;
  max-height: 200px;
  overflow-y: auto;
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(8px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 580px) {
  .email-float-btn {
    bottom: 68px;
    right: 16px;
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
