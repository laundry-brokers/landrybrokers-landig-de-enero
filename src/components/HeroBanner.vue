<script setup>
import banner from '../assets/img/banner.webp'
import bannerMovil from '../assets/img/banner-movil.webp'
</script>

<template>
  <section class="hero">
    <picture>
      <source media="(max-width: 768px)" :srcset="bannerMovil" />
      <img :src="banner" alt="Técnico de Laundry Fix realizando mantenimiento preventivo a equipos de lavandería" />
    </picture>
    <div class="contenedor">
      <div class="texto">
        <h1>Protege tu lavandería con mantenimiento preventivo</h1>
        <p>Evita paros inesperados, alarga la vida de tus equipos y reduce costos de reparación con un plan hecho por especialistas.</p>
        <a class="btn" href="#contacto">Quiero mi plan</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero { position: relative; display: flex; align-items: center; min-height: 560px; color: #fff; overflow: hidden; }
picture, picture img { position: absolute; inset: 0; width: 100%; height: 100%; }
picture img { object-fit: cover; object-position: right center; }
.contenedor { position: relative; }
.texto { max-width: 480px; }
h1 { font-size: clamp(1.9rem, 4vw, 3rem); }
p { font-size: 1.1rem; margin: 0 0 1.5rem; }
@media (max-width: 768px) {
  .hero { align-items: flex-start; min-height: 640px; padding: 2.5rem 0; }
  picture img { object-position: center bottom; }
  .hero::after { content: ""; position: absolute; inset: 0; background: linear-gradient(180deg, rgb(0 0 0 / .75), transparent 60%); }
  .contenedor { z-index: 1; }
}
</style>
