<script setup lang="ts">
import { ref, onMounted } from 'vue'

const stats = [
  { value: 500, suffix: '+', label: 'Proyek Selesai' },
  { value: 1200, suffix: '+', label: 'Unit Terpasang' },
  { value: 50, suffix: '+', label: 'Klien Korporat' },
  { value: 10, suffix: '+', label: 'Tahun Pengalaman' },
]

const animatedValues = ref(stats.map(() => 0))
const sectionRef = ref<HTMLElement | null>(null)
let animated = false

function animateCounters() {
  if (animated) return
  animated = true

  stats.forEach((stat, index) => {
    const duration = 2000
    const steps = 60
    const increment = stat.value / steps
    let current = 0
    const interval = setInterval(() => {
      current += increment
      if (current >= stat.value) {
        animatedValues.value[index] = stat.value
        clearInterval(interval)
      } else {
        animatedValues.value[index] = Math.floor(current)
      }
    }, duration / steps)
  })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          animateCounters()
          observer.disconnect()
        }
      })
    },
    { threshold: 0.3 }
  )

  if (sectionRef.value) {
    observer.observe(sectionRef.value)
  }
})
</script>

<template>
  <section ref="sectionRef" class="stats">
    <div class="container">
      <div class="stats-grid">
        <div v-for="(stat, i) in stats" :key="i" class="stat-item">
          <div class="stat-value">
            {{ animatedValues[i] }}<span class="stat-suffix">{{ stat.suffix }}</span>
          </div>
          <div class="stat-label">{{ stat.label }}</div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.stats {
  padding: 80px 0;
  background: var(--gsi-white);
  border-top: 1px solid var(--gsi-gray-100);
  border-bottom: 1px solid var(--gsi-gray-100);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 40px;
  text-align: center;
}

.stat-value {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800;
  color: var(--gsi-navy);
  line-height: 1;
  margin-bottom: 8px;
}

.stat-suffix {
  color: var(--gsi-gold);
}

.stat-label {
  font-size: 0.9rem;
  color: var(--gsi-gray-500);
  font-weight: 500;
}

@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 32px;
  }
}
</style>

