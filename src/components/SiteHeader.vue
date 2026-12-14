<script setup>
import logos from '../assets/img/logos-color.webp'
</script>

<template>
  <header class="header">
    <div class="contenedor fila">
      <img :src="logos" alt="Laundry Brokers y Laundry Fix" width="360" height="40" />
      <a class="btn" href="#contacto">Cotizar</a>
    </div>
  </header>
</template>

<style scoped>
.header { background: #fff; box-shadow: 0 2px 12px rgb(0 0 0 / .06); position: sticky; top: 0; z-index: 10; }
.fila { display: flex; align-items: center; justify-content: space-between; padding: .7rem 0; gap: 1rem; }
img { height: 40px; width: auto; }
.btn { padding: .6rem 1.4rem; font-size: .95rem; }
@media (max-width: 520px) { img { height: 30px; } }
</style>
