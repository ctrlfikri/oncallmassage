<script setup lang="ts">
const text = "You don't need a spa. You need an hour that belongs to you. We bring the quiet, the warmth and the hands, to the room you're already in."
const words = text.split(' ')
const details = [
  { cls: 'a', pos: '22% 62%', zoom: 2.4, cap: 'Candlelight' },
  { cls: 'b', pos: '62% 88%', zoom: 2.2, cap: 'Warm oils' },
  { cls: 'c', pos: '12% 70%', zoom: 2.6, cap: 'Brass & quiet' }
]
</script>

<template>
  <section class="section manifesto">
    <div class="shell">
      <p class="eyebrow">Manifesto</p>
      <p class="words"><span v-for="(w, i) in words" :key="i" class="w" :class="{ it: i % 7 === 3 }">{{ w }} </span></p>
      <div class="triptych">
        <figure v-for="d in details" :key="d.cap" :class="d.cls" class="reveal">
          <div class="frame"><img src="/images/hero-spa.jpg" :alt="d.cap" :style="{ objectPosition: d.pos, transform: `scale(${d.zoom})`, transformOrigin: d.pos }" /></div>
          <figcaption>{{ d.cap }}</figcaption>
        </figure>
      </div>
    </div>
  </section>
</template>

<style scoped>
.words { font-family: var(--font-display); font-weight: 200; font-size: clamp(2.2rem, 1rem + 5.6vw, 6.4rem); line-height: 1.02; letter-spacing: -.045em; max-width: 18ch; font-variation-settings: 'SOFT' 100, 'WONK' 1; }
.w.it { font-family: var(--font-serif); font-style: italic; color: var(--gold-strong); letter-spacing: -.01em; }
@supports (animation-timeline: view()) { .w { opacity: .1; animation: light linear both; animation-timeline: view(); animation-range: entry 55% cover 38%; } }
@keyframes light { to { opacity: 1; } }
.triptych { display: grid; grid-template-columns: 1.2fr 1fr 1.4fr; gap: clamp(1rem, 3vw, 3rem); align-items: end; margin-top: clamp(4rem, 9vw, 9rem); }
.frame { overflow: hidden; background: var(--surface); }
.a .frame { aspect-ratio: 3/4.6; border-radius: 999px 999px 0 0; }
.b .frame { aspect-ratio: 1; border-radius: 50%; margin-bottom: 4rem; }
.c .frame { aspect-ratio: 3/4; border-radius: 0 999px 0 0; }
.frame img { width: 100%; height: 100%; object-fit: cover; filter: saturate(1.15) brightness(.95); transition: transform 1.2s; }
figcaption { margin-top: 1rem; font-family: var(--font-mono); font-size: .68rem; letter-spacing: .25em; text-transform: uppercase; color: var(--ink-faint); }
@media (max-width: 760px) { .triptych { grid-template-columns: 1fr 1fr; } .c { grid-column: span 2; } .c .frame { aspect-ratio: 16/9; } .b .frame { margin-bottom: 0; } }
</style>
