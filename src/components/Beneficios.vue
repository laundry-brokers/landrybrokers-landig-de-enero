<script setup>
import planeacion from '../assets/img/icono-planeacion.webp'
import solido from '../assets/img/icono-solido.webp'
import soporte from '../assets/img/icono-soporte.webp'

const items = [
  { icono: planeacion, titulo: 'Planeación', texto: 'Calendario de visitas y rutinas según el uso y la marca de tus equipos.' },
  { icono: solido, titulo: 'Respaldo sólido', texto: 'Revisión completa y reporte de estado para tomar decisiones a tiempo.' },
  { icono: soporte, titulo: 'Soporte técnico', texto: 'Personal certificado y refacciones disponibles cuando las necesites.' }
]
</script>

<template>
  <section class="beneficios">
    <div class="contenedor">
      <h2>Menos fallas, más ingresos</h2>
      <div class="grid">
        <article v-for="i in items" :key="i.titulo" class="card">
          <img :src="i.icono" alt="" width="72" height="72" />
          <h3>{{ i.titulo }}</h3>
          <p>{{ i.texto }}</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.beneficios { padding: 4rem 0; background: var(--fondo); text-align: center; }
h2 { font-size: clamp(1.6rem, 3vw, 2.2rem); color: var(--azul-oscuro); margin-bottom: 2rem; }
.grid { display: grid; gap: 1.5rem; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }
.card { background: #fff; padding: 2rem 1.5rem; border-radius: var(--radio); box-shadow: 0 6px 20px rgb(11 61 110 / .08); }
.card img { margin: 0 auto 1rem; width: 72px; height: 72px; }
.card p { color: var(--suave); margin: 0; }
</style>
