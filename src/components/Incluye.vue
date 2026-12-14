<script setup>
import check from '../assets/img/check.webp'

const lista = [
  'Inspección general de lavadoras y secadoras',
  'Limpieza y lubricación de componentes críticos',
  'Revisión de sistemas eléctricos e hidráulicos',
  'Calibración y pruebas de funcionamiento',
  'Reporte técnico con recomendaciones',
  'Atención prioritaria en caso de falla'
]
</script>

<template>
  <section class="incluye">
    <div class="contenedor">
      <h2>¿Qué incluye el servicio?</h2>
      <ul>
        <li v-for="t in lista" :key="t">
          <img :src="check" alt="" width="28" height="28" />
          <span>{{ t }}</span>
        </li>
      </ul>
    </div>
  </section>
</template>

<style scoped>
.incluye { padding: 4rem 0; }
h2 { font-size: clamp(1.6rem, 3vw, 2.2rem); color: var(--azul-oscuro); text-align: center; margin-bottom: 2rem; }
ul { list-style: none; margin: 0 auto; padding: 0; max-width: 760px; display: grid; gap: 1rem; }
li { display: flex; gap: .9rem; align-items: center; font-size: 1.1rem; }
li img { width: 28px; height: 28px; flex: none; }
</style>
