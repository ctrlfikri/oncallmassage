<script setup lang="ts">
const config = useRuntimeConfig()
const { buildQuickLink } = useWhatsapp()
</script>

<template>
  <section class="cta">
    <div class="glow" />
    <div class="shell inner">
      <p class="eyebrow">{{ config.public.operatingHours }} · {{ config.public.serviceCity }}</p>
      <h2><BreatheText text="Your hour" :lo="120" :hi="700" /><br /><span class="serif-i">is waiting.</span></h2>
      <div class="actions">
        <NuxtLink to="/booking" class="btn btn-primary">Reserve a session →</NuxtLink>
        <a :href="buildQuickLink()" target="_blank" rel="noopener" class="btn btn-ghost">Message on WhatsApp</a>
      </div>
    </div>
  </section>
</template>

<style scoped>
.cta { position: relative; padding-block: clamp(6rem, 14vw, 14rem); overflow: hidden; text-align: center; border-top: 1px solid var(--line); }
.glow { position: absolute; left: 50%; top: 55%; width: 90vw; max-width: 1000px; aspect-ratio: 1; transform: translate(-50%, -50%); background: radial-gradient(circle, rgba(166,61,84,.45), rgba(217,130,91,.12) 40%, transparent 68%); filter: blur(30px); animation: glow 8s ease-in-out infinite; }
@keyframes glow { 50% { transform: translate(-50%, -50%) scale(1.15); opacity: .7; } }
.inner { position: relative; } .eyebrow { justify-content: center; }
h2 { font-size: clamp(3.6rem, 1rem + 15vw, 15rem); letter-spacing: -.055em; line-height: .84; } h2 .serif-i { color: var(--gold-strong); letter-spacing: -.03em; }
.actions { display: flex; justify-content: center; flex-wrap: wrap; gap: .9rem; margin-top: 3rem; }
</style>
