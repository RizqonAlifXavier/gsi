<script setup lang="ts">
import { ref, computed, nextTick, onMounted, onUnmounted } from 'vue'

const isOpen = ref(false)
const copied = ref(false)
const triggerBtnRef = ref<HTMLButtonElement | null>(null)
const closeBtnRef = ref<HTMLButtonElement | null>(null)

const emailTo = 'sales@gsindonesia.com'
const emailCc = 'sales1@gsindonesia.com'
const emailSubject = 'Konsultasi & Pertanyaan Produk - PT Golden Solution Indonesia'

const emailBodyTemplate = `Yth. Tim Sales PT Golden Solution Indonesia,

Saya ingin berkonsultasi dan mengajukan pertanyaan mengenai produk sistem keamanan dengan rincian berikut:

1. Data Pemohon
   - Nama Lengkap / Perusahaan : 
   - No. WhatsApp / Telepon    : 
   - Kota / Lokasi Proyek      : 

2. Kebutuhan Sistem Keamanan:
   [ ] Fire Alarm & Deteksi Dini
   [ ] Paket IP CCTV & VMS
   [ ] Access Control & Smart Digital Door Lock
   [ ] Jasa Instalasi & Perawatan Sistem

3. Keterangan Tambahan:
   (Perkiraan jumlah titik kamera, tipe bangunan, atau pertanyaan mengenai spesifikasi produk)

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
  <div>
    <!-- Soft Pill Floating Email Button -->
    <button
      ref="triggerBtnRef"
      type="button"
      class="fixed bottom-[68px] sm:bottom-[72px] right-4 sm:right-5 z-40 w-11 h-11 sm:w-auto sm:h-10 sm:px-4 rounded-full bg-white border border-stone-300 text-navy-900 hover:bg-ivory-50 hover:border-stone-400 inline-flex items-center justify-center gap-2 text-[13.5px] font-medium shadow-[0_8px_24px_rgba(16,24,39,0.12)] transition-colors cursor-pointer"
      @click="toggleModal"
      aria-label="Kirim email atau salin template konsultasi produk"
      :aria-expanded="isOpen"
      aria-haspopup="dialog"
    >
      <svg class="w-[18px] h-[18px] sm:w-4 sm:h-4 text-gold-600" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
        <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
        <polyline points="22,6 12,13 2,6"/>
      </svg>
      <span class="hidden sm:inline">Email</span>
    </button>

    <!-- Backdrop -->
    <div
      v-if="isOpen"
      class="fixed inset-0 bg-navy-950/60 z-50"
      @click="closeModal"
    ></div>

    <!-- Email Template Modal -->
    <div
      v-if="isOpen"
      class="fixed bottom-3 right-3 left-3 sm:left-auto sm:bottom-5 sm:right-5 sm:w-[468px] max-h-[calc(100vh-32px)] bg-white rounded-2xl shadow-[var(--shadow-panel)] border border-stone-200 z-50 flex flex-col overflow-hidden"
      role="dialog"
      aria-modal="true"
      aria-labelledby="email-dialog-title"
    >
      <div class="flex items-center justify-between gap-3 px-5 py-4 bg-ivory-50 border-b border-slate-200">
        <div>
          <h3 id="email-dialog-title" class="text-[16px] font-semibold text-navy-900">
            Kirim email konsultasi produk
          </h3>
          <p class="text-[13px] text-slate-500 mt-0.5">
            Pilih aplikasi email atau salin format pesan resmi
          </p>
        </div>
        <button
          ref="closeBtnRef"
          type="button"
          class="w-9 h-9 rounded-lg border border-slate-200 bg-white text-slate-500 hover:text-navy-900 hover:bg-ivory-50 flex items-center justify-center cursor-pointer transition-colors"
          @click="closeModal"
          aria-label="Tutup dialog email"
        >
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <line x1="18" y1="6" x2="6" y2="18"/>
            <line x1="6" y1="6" x2="18" y2="18"/>
          </svg>
        </button>
      </div>

      <div class="px-5 py-3.5 border-b border-slate-200 space-y-1.5 text-[13px]">
        <div class="flex items-baseline gap-3">
          <span class="text-slate-500 w-14 shrink-0">Kepada</span>
          <span class="font-mono text-[12.5px] text-navy-900">{{ emailTo }}</span>
        </div>
        <div class="flex items-baseline gap-3">
          <span class="text-slate-500 w-14 shrink-0">CC</span>
          <span class="font-mono text-[12.5px] text-navy-900">{{ emailCc }}</span>
        </div>
        <div class="flex items-baseline gap-3 min-w-0">
          <span class="text-slate-500 w-14 shrink-0">Subjek</span>
          <span class="text-slate-700 truncate">{{ emailSubject }}</span>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 px-5 py-4">
        <a :href="mailtoUrl" class="btn-ink h-10 text-[13.5px]" @click="closeModal">
          Aplikasi email
        </a>
        <a
          :href="gmailWebUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="btn-brass h-10 text-[13.5px]"
          @click="closeModal"
        >
          Gmail web
        </a>
        <button
          type="button"
          class="sm:col-span-2 h-10 rounded-lg border text-[13.5px] font-medium transition-colors cursor-pointer"
          :class="
            copied
              ? 'border-emerald-600 bg-emerald-50 text-emerald-700'
              : 'border-slate-300 bg-white text-navy-900 hover:bg-ivory-50'
          "
          @click="copyTemplate"
        >
          {{ copied ? 'Template tersalin ke clipboard' : 'Salin template teks' }}
        </button>
      </div>

      <div class="px-5 pb-5 overflow-y-auto flex-1">
        <div class="text-[12px] font-medium text-slate-500 mb-2">
          Pratinjau isi email
        </div>
        <pre class="rounded-lg bg-ivory-50 border border-slate-200 p-3 font-mono text-[12px] leading-relaxed text-slate-700 whitespace-pre-wrap break-words max-h-[190px] overflow-y-auto">{{ emailBodyTemplate }}</pre>
      </div>
    </div>
  </div>
</template>
