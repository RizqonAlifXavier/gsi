<script setup lang="ts">
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import ServicesSection from './components/ServicesSection.vue'
import AboutSection from './components/AboutSection.vue'
import ProductsSection from './components/ProductsSection.vue'
import StatsSection from './components/StatsSection.vue'
import WhyUsSection from './components/WhyUsSection.vue'
import TestimonialsSection from './components/TestimonialsSection.vue'
import FaqSection from './components/FaqSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
import WhatsAppFloat from './components/WhatsAppFloat.vue'
import EmailFloat from './components/EmailFloat.vue'
</script>

<template>
  <div class="app">
    <a href="#main-content" class="skip-link">Lewati ke konten utama</a>
    <NavBar />
    <main id="main-content">
      <HeroSection />
      <ServicesSection />
      <AboutSection />
      <ProductsSection />
      <StatsSection />
      <WhyUsSection />
      <TestimonialsSection />
      <FaqSection />
      <ContactSection />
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
