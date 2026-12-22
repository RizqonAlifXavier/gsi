<script setup lang="ts">
import { ref } from 'vue'
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import FaqSection from './components/FaqSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
import WhatsAppFloat from './components/WhatsAppFloat.vue'
import EmailFloat from './components/EmailFloat.vue'

const selectedService = ref('')

function handleSelectService(serviceName: string) {
  selectedService.value = serviceName
}
</script>

<template>
  <div class="app">
    <a href="#main-content" class="skip-link">Lewati ke konten utama</a>
    <NavBar />
    <main id="main-content">
      <HeroSection />
      <ServicesSection @select-service="handleSelectService" />
      <FaqSection />
      <ContactSection :preselected-service="selectedService" />
    </main>
    <FooterSection />
    <EmailFloat />
    <WhatsAppFloat />
  </div>
</template>

<style>
.app {
  overflow-x: clip;
  position: relative;
}
</style>
