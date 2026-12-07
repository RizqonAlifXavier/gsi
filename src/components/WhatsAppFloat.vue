<script setup lang="ts">
</script>

<template>
  <a
    href="https://wa.me/6281234567890?text=Halo%20PT%20Golden%20Solution%20Indonesia,%20saya%20ingin%20bertanya%20tentang%20produk%20keamanan"
    target="_blank"
    rel="noopener noreferrer"
    class="whatsapp-float"
    aria-label="Chat via WhatsApp"
  >
    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
      <path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"/>
    </svg>
    <span>WhatsApp</span>
  </a>
</template>

<style scoped>
.whatsapp-float {
  position: fixed;
  bottom: 20px;
  right: 20px;
  height: 40px;
  padding: 0 var(--space-4);
  background: var(--positive);
  color: #ffffff;
  border-radius: var(--radius-md);
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  font-size: 14px;
  font-weight: 500;
  box-shadow: var(--shadow-float);
  z-index: 990;
  transition: background-color var(--dur-fast) var(--ease-out);
}

.whatsapp-float:hover {
  background: #166534;
}

@media (max-width: 580px) {
  .whatsapp-float {
    bottom: 16px;
    right: 16px;
  }
}
</style>
