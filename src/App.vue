<script setup>
import SiteHeader from './components/SiteHeader.vue'
import HeroBanner from './components/HeroBanner.vue'
import Beneficios from './components/Beneficios.vue'
import Incluye from './components/Incluye.vue'
import Equipos from './components/Equipos.vue'
import ContactoCta from './components/ContactoCta.vue'
import SiteFooter from './components/SiteFooter.vue'
</script>

<template>
  <SiteHeader />
  <main>
    <HeroBanner />
    <Beneficios />
    <Incluye />
    <Equipos />
    <ContactoCta />
  </main>
  <SiteFooter />
</template>
