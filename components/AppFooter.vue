<script setup lang="ts">
const config = useRuntimeConfig()
const { buildQuickLink } = useWhatsapp()
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="shell">
      <p class="giant" aria-hidden="true">Goodnight<span class="serif-i">.</span></p>
      <div class="cols">
        <div><p class="lab">{{ config.public.businessName }}</p><p class="muted">Private on-call massage across {{ config.public.serviceCity }}.</p></div>
        <div><p class="lab">Hours</p><p>{{ config.public.operatingHours }}</p><p class="muted">Advance booking recommended.</p></div>
        <div><p class="lab">Contact</p><a :href="buildQuickLink()" target="_blank" rel="noopener">WhatsApp</a><br /><a href="#" target="_blank" rel="noopener">Instagram</a></div>
        <div><p class="lab">Book</p><NuxtLink to="/booking">Start a booking →</NuxtLink></div>
      </div>
      <hr class="rule" />
      <div class="bottom"><p class="muted">© {{ year }} {{ config.public.businessName }}. All rights reserved.</p><p class="muted">Professional massage only. No inappropriate service.</p></div>
    </div>
  </footer>
</template>

<style scoped>
.footer { padding-top: clamp(3rem, 8vw, 7rem); padding-bottom: 2rem; background: linear-gradient(to bottom, transparent, #050203); overflow: hidden; }
.giant { font-family: var(--font-display); font-weight: 100; font-size: clamp(4rem, 2rem + 19vw, 20rem); line-height: .8; letter-spacing: -.06em; font-variation-settings: 'SOFT' 100, 'WONK' 1; color: transparent; -webkit-text-stroke: 1px var(--line-strong); margin-bottom: 3rem; white-space: nowrap; }
.giant .serif-i { color: var(--gold); -webkit-text-stroke: 0; }
.cols { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 2rem; margin-bottom: 2.5rem; font-size: .92rem; }
.lab { font-family: var(--font-mono); font-size: .68rem; letter-spacing: .25em; text-transform: uppercase; color: var(--gold); margin-bottom: .6rem; }
.muted { color: var(--ink-faint); font-size: .85rem; } a:hover { color: var(--gold-strong); }
.bottom { display: flex; flex-wrap: wrap; justify-content: space-between; gap: .5rem; margin-top: 1.5rem; }
</style>
