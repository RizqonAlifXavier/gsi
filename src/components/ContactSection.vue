<script setup lang="ts">
import { ref, watch, nextTick } from 'vue'

const props = defineProps<{
  preselectedService?: string
}>()

const form = ref({
  name: '',
  phone: '',
  city: '',
  service: '',
  message: '',
})

watch(
  () => props.preselectedService,
  (val) => {
    if (val) {
      form.value.service = val
      delete fieldErrors.value.service
    }
  }
)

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
    'Halo PT Golden Solution Indonesia, saya ingin berkonsultasi dan bertanya mengenai produk:',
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
  window.open(`https://wa.me/622126055968?text=${text}`, '_blank', 'noopener,noreferrer')
  submittedChannel.value = 'whatsapp'
  isSubmitting.value = false
}

async function submitViaEmail() {
  if (isSubmitting.value) return
  if (!(await validateAll())) return

  isSubmitting.value = true
  const subject = encodeURIComponent(
    `Konsultasi & Pertanyaan Produk (${form.value.service}) - ${form.value.name.trim()}`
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
  <section id="kontak" class="bg-ivory-50 py-20 lg:py-28" aria-label="Kontak dan konsultasi">
    <div class="container-site grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-start">
      <!-- Left Open Contact Directory -->
      <div class="lg:col-span-5">
        <p class="text-[13.5px] font-medium text-gold-700">Hubungi kami</p>
        <h2 class="mt-2 text-[30px] sm:text-[38px] font-semibold tracking-[-0.028em] text-ink-900 leading-[1.12]">
          Diskusikan kebutuhan keamanan bangunan Anda
        </h2>
        <p class="mt-4 text-[15.5px] leading-[1.68] text-ink-600 mb-9">
          Sampaikan pertanyaan perihal spesifikasi produk atau kebutuhan instalasi lewat formulir di samping, atau hubungi tim kami langsung melalui kontak resmi berikut.
        </p>

        <div class="border-t border-line-light divide-y divide-line-light">
          <div class="py-5 flex items-start gap-4">
            <svg class="w-[18px] h-[18px] text-ink-500 mt-1 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
              <polyline points="22,6 12,13 2,6"/>
            </svg>
            <div>
              <strong class="block text-[14px] font-medium text-ink-900 mb-1">Email resmi</strong>
              <div class="flex flex-col gap-0.5">
                <a href="mailto:sales@gsindonesia.com" class="text-[15px] font-medium text-ink-900 hover:text-gold-700 transition-colors">
                  sales@gsindonesia.com
                </a>
                <a href="mailto:sales1@gsindonesia.com" class="text-[15px] font-medium text-ink-900 hover:text-gold-700 transition-colors">
                  sales1@gsindonesia.com
                </a>
              </div>
            </div>
          </div>

          <div class="py-5 flex items-start gap-4">
            <svg class="w-[18px] h-[18px] text-ink-500 mt-1 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
            </svg>
            <div>
              <strong class="block text-[14px] font-medium text-ink-900 mb-1">Telepon &amp; WhatsApp</strong>
              <a href="tel:+622126055968" class="text-[15px] font-medium text-ink-900 hover:text-gold-700 transition-colors tabular">
                (021) 26055968
              </a>
              <span class="block text-[13.5px] text-ink-500 mt-0.5">Senin – Sabtu, 08:00 – 17:00 WIB</span>
            </div>
          </div>

          <div class="py-5 flex items-start gap-4">
            <svg class="w-[18px] h-[18px] text-ink-500 mt-1 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
              <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/>
              <circle cx="12" cy="10" r="3"/>
            </svg>
            <div>
              <strong class="block text-[14px] font-medium text-ink-900 mb-1">Area layanan</strong>
              <p class="text-[14.5px] text-ink-600">Jakarta, Jabodetabek, dan proyek di seluruh Indonesia</p>
            </div>
          </div>
        </div>
      </div>

      <!-- Right Single Authoritative Consultation Form Card -->
      <div class="lg:col-span-7 rounded-2xl bg-white border border-line-light p-7 sm:p-10 shadow-[var(--shadow-subtle)]">
        <template v-if="!submittedChannel">
          <h3 class="text-[22px] font-semibold tracking-[-0.015em] text-ink-900">
            Konsultasi &amp; pertanyaan produk
          </h3>
          <p class="mt-1.5 text-[14.5px] text-ink-500 mb-7">
            Lengkapi data singkat di bawah, lalu pilih kirim melalui email resmi atau WhatsApp.
          </p>

          <div
            v-if="errorEntries().length > 0"
            ref="errorSummaryRef"
            class="mb-6 rounded-lg bg-red-50 border border-red-200 px-4 py-3 text-[13.5px] text-red-700"
            role="alert"
            tabindex="-1"
          >
            <strong class="block font-medium mb-1">Mohon lengkapi bagian berikut</strong>
            <ul class="list-disc pl-5 space-y-0.5">
              <li v-for="err in errorEntries()" :key="err.id">
                <a :href="'#' + err.id" class="underline">{{ err.label }}</a>
              </li>
            </ul>
          </div>

          <form @submit.prevent="submitViaEmail" class="space-y-4.5" novalidate>
            <div>
              <label for="form-name" class="block text-[13.5px] font-medium text-ink-800 mb-1.5">
                Nama lengkap atau perusahaan
              </label>
              <input
                id="form-name"
                v-model="form.name"
                type="text"
                autocomplete="name"
                placeholder="Nama Anda atau nama perusahaan"
                class="w-full h-11 px-3.5 rounded-lg border bg-white text-[14.5px] text-ink-900 placeholder:text-ink-500/70 focus:border-ink-900 focus:ring-2 focus:ring-ink-900/10 focus:outline-none transition-colors"
                :class="fieldErrors.name ? 'border-red-500' : 'border-line-control'"
                :aria-invalid="!!fieldErrors.name"
                :aria-describedby="fieldErrors.name ? 'err-name' : undefined"
                @blur="validateField('name', true)"
                @input="fieldErrors.name && validateField('name', false)"
              />
              <span v-if="fieldErrors.name" id="err-name" class="block mt-1 text-[12.5px] text-red-600">
                {{ fieldErrors.name }}
              </span>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label for="form-phone" class="block text-[13.5px] font-medium text-ink-800 mb-1.5">
                  No. telepon atau WhatsApp
                </label>
                <input
                  id="form-phone"
                  v-model="form.phone"
                  type="tel"
                  autocomplete="tel"
                  placeholder="0812xxxxxxxx"
                  class="w-full h-11 px-3.5 rounded-lg border bg-white text-[14.5px] text-ink-900 placeholder:text-ink-500/70 focus:border-ink-900 focus:ring-2 focus:ring-ink-900/10 focus:outline-none transition-colors"
                  :class="fieldErrors.phone ? 'border-red-500' : 'border-line-control'"
                  :aria-invalid="!!fieldErrors.phone"
                  :aria-describedby="fieldErrors.phone ? 'err-phone' : undefined"
                  @blur="validateField('phone', true)"
                  @input="fieldErrors.phone && validateField('phone', false)"
                />
                <span v-if="fieldErrors.phone" id="err-phone" class="block mt-1 text-[12.5px] text-red-600">
                  {{ fieldErrors.phone }}
                </span>
              </div>

              <div>
                <label for="form-city" class="block text-[13.5px] font-medium text-ink-800 mb-1.5">
                  Kota atau lokasi proyek
                </label>
                <input
                  id="form-city"
                  v-model="form.city"
                  type="text"
                  autocomplete="address-level2"
                  placeholder="Jakarta, Bekasi, Surabaya"
                  class="w-full h-11 px-3.5 rounded-lg border border-line-control bg-white text-[14.5px] text-ink-900 placeholder:text-ink-500/70 focus:border-ink-900 focus:ring-2 focus:ring-ink-900/10 focus:outline-none transition-colors"
                />
              </div>
            </div>

            <div>
              <label for="form-service" class="block text-[13.5px] font-medium text-ink-800 mb-1.5">
                Layanan yang dibutuhkan
              </label>
              <select
                id="form-service"
                v-model="form.service"
                class="w-full h-11 px-3.5 rounded-lg border bg-white text-[14.5px] text-ink-900 focus:border-ink-900 focus:ring-2 focus:ring-ink-900/10 focus:outline-none transition-colors"
                :class="fieldErrors.service ? 'border-red-500' : 'border-line-control'"
                :aria-invalid="!!fieldErrors.service"
                :aria-describedby="fieldErrors.service ? 'err-service' : undefined"
                @blur="validateField('service', true)"
                @change="fieldErrors.service && validateField('service', false)"
              >
                <option value="" disabled>Pilih layanan</option>
                <option value="Fire alarm & deteksi dini">Fire alarm &amp; deteksi dini</option>
                <option value="Paket IP CCTV & VMS">Paket IP CCTV &amp; VMS</option>
                <option value="Access control & smart lock">Access control &amp; smart lock</option>
                <option value="Jasa instalasi & perawatan sistem">Jasa instalasi &amp; perawatan sistem</option>
              </select>
              <span v-if="fieldErrors.service" id="err-service" class="block mt-1 text-[12.5px] text-red-600">
                {{ fieldErrors.service }}
              </span>
            </div>

            <div>
              <label for="form-message" class="block text-[13.5px] font-medium text-ink-800 mb-1.5">
                Keterangan tambahan
              </label>
              <textarea
                id="form-message"
                v-model="form.message"
                rows="3"
                placeholder="Perkiraan jumlah titik kamera atau pintu, tipe bangunan, atau pertanyaan seputar produk"
                class="w-full p-3.5 rounded-lg border border-line-control bg-white text-[14.5px] text-ink-900 placeholder:text-ink-500/70 focus:border-ink-900 focus:ring-2 focus:ring-ink-900/10 focus:outline-none transition-colors resize-y min-h-[104px]"
              ></textarea>
            </div>

            <div class="pt-2 grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button type="submit" class="btn-ink h-11 w-full text-[14px]" :disabled="isSubmitting">
                <svg class="w-4 h-4 text-white/80" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/>
                  <polyline points="22,6 12,13 2,6"/>
                </svg>
                <span>Kirim via email</span>
              </button>
              <button type="button" class="btn-outline-light h-11 w-full text-[14px]" :disabled="isSubmitting" @click="submitViaWhatsApp">
                <svg class="w-4 h-4 text-ink-500" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <line x1="22" y1="2" x2="11" y2="13"/>
                  <polygon points="22 2 15 22 11 13 2 9 22 2"/>
                </svg>
                <span>Kirim via WhatsApp</span>
              </button>
            </div>
          </form>
        </template>

        <div v-else class="py-12 px-4 text-center" role="status">
          <div class="w-10 h-10 rounded-lg bg-emerald-50 text-emerald-700 border border-emerald-200 flex items-center justify-center mx-auto mb-4" aria-hidden="true">
            <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="20 6 9 17 4 12"/>
            </svg>
          </div>
          <h3 class="text-[20px] font-semibold text-ink-900 mb-2">Draf pesan siap dikirim</h3>
          <p v-if="submittedChannel === 'email'" class="text-[14.5px] text-ink-600 mb-6">
            Aplikasi email Anda telah diarahkan ke <strong class="font-medium text-ink-900">sales@gsindonesia.com</strong> dengan tembusan ke <strong class="font-medium text-ink-900">sales1@gsindonesia.com</strong>.
          </p>
          <p v-else class="text-[14.5px] text-ink-600 mb-6">
            Jendela WhatsApp telah dibuka dengan detail pertanyaan Anda. Bila belum terbuka otomatis, hubungi nomor yang tertera.
          </p>
          <button type="button" class="btn-outline-light h-11 px-6 text-[14px]" @click="submittedChannel = null">
            Ubah atau kirim pesan lain
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
