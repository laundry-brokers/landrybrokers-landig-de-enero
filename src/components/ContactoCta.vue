<script setup>
import { reactive, ref } from 'vue'
import cta from '../assets/img/cta.webp'
import ctaMovil from '../assets/img/cta-movil.webp'

// Endpoint configurable por variable de entorno; solo se acepta HTTPS.
const ENDPOINT = import.meta.env.VITE_FORM_ENDPOINT || ''
const endpointValido = /^https:\/\//i.test(ENDPOINT)

const form = reactive({ nombre: '', telefono: '', correo: '', mensaje: '', web: '' }) // "web" = honeypot
const errores = reactive({})
const estado = ref('idle') // idle | enviando | ok | error
let ultimoEnvio = 0

// Elimina caracteres de control y recorta; Vue ya escapa el texto al renderizar (sin v-html).
const limpiar = (v, max) => String(v).replace(/[\u0000-\u001F\u007F<>]/g, '').trim().slice(0, max)

function validar() {
  Object.keys(errores).forEach(k => delete errores[k])
  const nombre = limpiar(form.nombre, 80)
  const tel = form.telefono.replace(/[^\d+]/g, '')
  const correo = limpiar(form.correo, 120)
  if (nombre.length < 2) errores.nombre = 'Escribe tu nombre.'
  if (!/^\+?\d{10,15}$/.test(tel)) errores.telefono = 'Teléfono de 10 a 15 dígitos.'
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(correo)) errores.correo = 'Correo no válido.'
  return Object.keys(errores).length === 0
    ? { nombre, telefono: tel, correo, mensaje: limpiar(form.mensaje, 500) }
    : null
}

async function enviar() {
  if (estado.value === 'enviando') return
  if (form.web) return // bot: se ignora en silencio
  if (Date.now() - ultimoEnvio < 15000) return // anti-spam básico en cliente
  const datos = validar()
  if (!datos) return
  if (!endpointValido) { estado.value = 'error'; return }
  estado.value = 'enviando'
  try {
    const r = await fetch(ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(datos),
      credentials: 'omit',
      referrerPolicy: 'no-referrer'
    })
    if (!r.ok) throw new Error('http')
    ultimoEnvio = Date.now()
    estado.value = 'ok'
    Object.assign(form, { nombre: '', telefono: '', correo: '', mensaje: '' })
  } catch {
    estado.value = 'error'
  }
}
</script>

<template>
  <section id="contacto" class="cta">
    <picture>
      <source media="(max-width: 768px)" :srcset="ctaMovil" />
      <img :src="cta" alt="" loading="lazy" />
    </picture>
    <div class="contenedor grid">
      <div class="texto">
        <h2>Agenda tu mantenimiento preventivo</h2>
        <p>Déjanos tus datos y un asesor te contactará para armar el plan ideal para tu lavandería.</p>
      </div>
      <form novalidate @submit.prevent="enviar" autocomplete="on">
        <label>Nombre
          <input v-model="form.nombre" type="text" name="nombre" maxlength="80" autocomplete="name" required />
          <small v-if="errores.nombre">{{ errores.nombre }}</small>
        </label>
        <label>Teléfono
          <input v-model="form.telefono" type="tel" name="telefono" maxlength="20" autocomplete="tel" required />
          <small v-if="errores.telefono">{{ errores.telefono }}</small>
        </label>
        <label>Correo
          <input v-model="form.correo" type="email" name="correo" maxlength="120" autocomplete="email" required />
          <small v-if="errores.correo">{{ errores.correo }}</small>
        </label>
        <label>Mensaje (opcional)
          <textarea v-model="form.mensaje" name="mensaje" rows="3" maxlength="500"></textarea>
        </label>
        <!-- Honeypot: oculto para personas -->
        <input v-model="form.web" class="hp" type="text" name="web" tabindex="-1" autocomplete="off" aria-hidden="true" />
        <button class="btn" type="submit" :disabled="estado === 'enviando'">
          {{ estado === 'enviando' ? 'Enviando…' : 'Enviar solicitud' }}
        </button>
        <p v-if="estado === 'ok'" class="msg ok" role="status">¡Gracias! Te contactaremos pronto.</p>
        <p v-if="estado === 'error'" class="msg err" role="alert">No pudimos enviar tu solicitud. Intenta de nuevo más tarde.</p>
      </form>
    </div>
  </section>
</template>

<style scoped>
.cta { position: relative; color: #fff; padding: 4rem 0; overflow: hidden; }
picture, picture img { position: absolute; inset: 0; width: 100%; height: 100%; }
picture img { object-fit: cover; }
.grid { position: relative; display: grid; gap: 2.5rem; align-items: center; grid-template-columns: 1fr 1fr; }
h2 { font-size: clamp(1.7rem, 3.2vw, 2.4rem); }
.texto p { font-size: 1.1rem; }
form { background: #fff; color: var(--texto); padding: 2rem; border-radius: var(--radio); display: grid; gap: 1rem; box-shadow: 0 10px 30px rgb(0 0 0 / .25); }
label { display: grid; gap: .3rem; font-weight: 600; font-size: .95rem; }
input, textarea { font: inherit; padding: .7rem .9rem; border: 1.5px solid #c9d5df; border-radius: 10px; }
input:focus, textarea:focus { border-color: var(--azul); outline: none; }
small { color: #c0392b; font-weight: 500; }
.hp { position: absolute; left: -9999px; width: 1px; height: 1px; opacity: 0; }
.msg { margin: 0; font-weight: 600; }
.ok { color: var(--verde-oscuro); }
.err { color: #c0392b; }
@media (max-width: 768px) { .grid { grid-template-columns: 1fr; } }
</style>
