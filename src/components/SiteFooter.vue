<script setup>
import logos from '../assets/img/logos-blanco.webp'
const anio = new Date().getFullYear()
</script>

<template>
  <footer>
    <div class="contenedor">
      <img :src="logos" alt="Laundry Brokers y Laundry Fix" width="360" height="40" loading="lazy" />
      <small>© {{ anio }} Laundry Brokers · Laundry Fix. Todos los derechos reservados.</small>
    </div>
  </footer>
</template>

<style scoped>
footer { background: var(--azul-oscuro); color: #fff; padding: 2rem 0; text-align: center; }
img { height: 40px; width: auto; margin: 0 auto 1rem; }
small { opacity: .8; }
</style>
