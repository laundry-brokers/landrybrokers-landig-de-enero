<script setup>
import equipos from '../assets/img/equipos.webp'
</script>

<template>
  <section class="equipos">
    <div class="contenedor grid">
      <img :src="equipos" alt="Lavadoras y secadoras comerciales instaladas en una lavandería" loading="lazy" />
      <div>
        <h2>Especialistas en lavanderías</h2>
        <p>Laundry Brokers te acompaña desde la planeación de tu lavandería, y Laundry Fix cuida tus equipos para que operen al máximo todos los días.</p>
        <a class="btn" href="#contacto">Hablar con un asesor</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.equipos { padding: 4rem 0; background: var(--fondo); }
.grid { display: grid; gap: 2.5rem; align-items: center; grid-template-columns: 1fr 1fr; }
img { border-radius: 24px; width: 100%; height: auto; }
h2 { font-size: clamp(1.6rem, 3vw, 2.2rem); color: var(--azul-oscuro); }
p { color: var(--suave); font-size: 1.1rem; margin-bottom: 1.5rem; }
@media (max-width: 768px) { .grid { grid-template-columns: 1fr; } }
</style>
