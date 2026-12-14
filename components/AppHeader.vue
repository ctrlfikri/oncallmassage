<script setup lang="ts">
const open = ref(false)
const scrolled = ref(false)
const links = [{ n: '01', t: 'The Hours', h: '/#hours' }, { n: '02', t: 'Compose a ritual', h: '/#ritual' }, { n: '03', t: 'Why us', h: '/#why' }, { n: '04', t: 'Coverage', h: '/#coverage' }, { n: '05', t: 'Reserve', h: '/booking' }]
onMounted(() => { const f = () => (scrolled.value = scrollY > 40); f(); addEventListener('scroll', f, { passive: true }) })
watch(open, (v) => { if (import.meta.client) document.body.style.overflow = v ? 'hidden' : '' })
</script>

<template>
  <header class="header" :class="{ scrolled }">
    <div class="shell row">
      <NuxtLink to="/" class="mark" @click="open = false"><span class="serif-i">Geli-Geli</span> Odyssey</NuxtLink>
      <div class="right">
        <NuxtLink to="/booking" class="btn btn-ghost cta">Reserve</NuxtLink>
        <button class="toggle" :aria-expanded="open" @click="open = !open"><span>{{ open ? 'Close' : 'Menu' }}</span><i :class="{ x: open }" /></button>
      </div>
    </div>
    <Transition name="veil">
      <nav v-if="open" class="veil">
        <NuxtLink v-for="l in links" :key="l.n" :to="l.h" class="big" @click="open = false"><small>{{ l.n }}</small>{{ l.t }}</NuxtLink>
        <p class="foot">Professional massage only. No inappropriate service.</p>
      </nav>
    </Transition>
  </header>
</template>

<style scoped>
.header { position: fixed; inset: 0 0 auto 0; z-index: 80; padding-block: 1.1rem; transition: background .4s, padding .4s; }
.header.scrolled { background: linear-gradient(to bottom, rgba(13,7,9,.85), transparent); backdrop-filter: blur(6px); mask-image: linear-gradient(#000 70%, transparent); padding-block: .7rem; }
.row { display: flex; align-items: center; justify-content: space-between; position: relative; z-index: 2; }
.mark { font-family: var(--font-display); font-size: 1.15rem; letter-spacing: -.02em; } .mark .serif-i { color: var(--gold-strong); font-size: 1.3rem; }
.right { display: flex; align-items: center; gap: 1rem; }
.cta { padding: .7rem 1.3rem; background: rgba(13,7,9,.4); backdrop-filter: blur(8px); }
.toggle { display: flex; align-items: center; gap: .7rem; font-family: var(--font-mono); font-size: .72rem; letter-spacing: .25em; text-transform: uppercase; }
.toggle i { width: 28px; height: 8px; position: relative; } .toggle i::before, .toggle i::after { content: ''; position: absolute; left: 0; right: 0; height: 1px; background: var(--ink); transition: .3s; } .toggle i::before { top: 0; } .toggle i::after { bottom: 0; }
.toggle i.x::before { top: 4px; transform: rotate(20deg); } .toggle i.x::after { bottom: 3px; transform: rotate(-20deg); }
.veil { position: fixed; inset: 0; background: radial-gradient(circle at 80% 20%, #3a1622, #0d0709 65%); display: flex; flex-direction: column; justify-content: center; padding: 6rem var(--gutter) 3rem; z-index: 1; }
.big { font-family: var(--font-display); font-size: clamp(2.6rem, 9vw, 7rem); font-weight: 200; font-variation-settings: 'SOFT' 100, 'WONK' 1; line-height: 1.02; letter-spacing: -.04em; transition: all .4s; display: flex; align-items: baseline; gap: 1.2rem; }
.big small { font-family: var(--font-mono); font-size: .7rem; letter-spacing: .2em; color: var(--gold); }
.big:hover { font-weight: 700; padding-left: 1.5rem; color: var(--gold-strong); font-style: italic; }
.foot { margin-top: 2rem; font-family: var(--font-mono); font-size: .66rem; letter-spacing: .15em; color: var(--ink-faint); text-transform: uppercase; }
.veil-enter-active, .veil-leave-active { transition: clip-path .7s cubic-bezier(.7,0,.2,1); } .veil-enter-from, .veil-leave-to { clip-path: circle(0% at calc(100% - 3rem) 2.4rem); } .veil-enter-to, .veil-leave-from { clip-path: circle(150% at calc(100% - 3rem) 2.4rem); }
@media (max-width: 560px) { .cta { display: none; } }
</style>
