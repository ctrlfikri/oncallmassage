<script setup lang="ts">
const config = useRuntimeConfig()
const hero = ref<HTMLElement | null>(null)
let raf = 0, lastMove = 0
function set(x: number, y: number) { hero.value?.style.setProperty('--lx', x + 'px'); hero.value?.style.setProperty('--ly', y + 'px') }
function onMove(e: PointerEvent) { const r = hero.value!.getBoundingClientRect(); lastMove = performance.now(); set(e.clientX - r.left, e.clientY - r.top) }
onMounted(() => {
  const reduce = matchMedia('(prefers-reduced-motion: reduce)').matches
  const loop = (t: number) => { // idle: the "candle" drifts on its own (also for touch screens)
    if (!reduce && t - lastMove > 1800 && hero.value) { const w = hero.value.clientWidth, h = hero.value.clientHeight
      set(w * (0.62 + Math.sin(t / 2300) * 0.18), h * (0.55 + Math.cos(t / 1900) * 0.15)) }
    raf = requestAnimationFrame(loop) }
  set(innerWidth * 0.62, innerHeight * 0.55); raf = requestAnimationFrame(loop)
})
onBeforeUnmount(() => cancelAnimationFrame(raf))
</script>

<template>
  <section ref="hero" class="hero" @pointermove="onMove">
    <img src="/images/hero-spa.jpg" alt="Candlelight, warm oils and rolled towels beside a treatment bed" class="photo" fetchpriority="high" />
    <div class="dark" />

    <p class="vert">{{ config.public.serviceCity }} — by appointment</p>

    <div class="shell stack">
      <p class="eyebrow">Private on-call massage · {{ config.public.operatingHours }}</p>
      <h1>
        <BreatheText class="l1" text="Slow" interactive :lo="120" :hi="800" /><br />
        <span class="l2 serif-i">the night</span><br />
        <BreatheText class="l3 outline" text="down." interactive :lo="100" :hi="700" />
      </h1>
      <div class="bottom">
        <p class="lede">Lights low. Hands warm. A therapist at your door — hotel, home or suite — and nowhere else you need to be.</p>
        <div class="actions">
          <NuxtLink to="/booking" class="btn btn-primary">Reserve a session →</NuxtLink>
          <a href="#hours" class="btn btn-ghost">The hours</a>
        </div>
      </div>
    </div>
    <span class="cue">scroll · the evening begins</span>
  </section>
</template>

<style scoped>
.hero { --lx: 60vw; --ly: 55vh; position: relative; min-height: 100svh; display: flex; align-items: flex-end; overflow: hidden; padding-bottom: clamp(3rem, 6vw, 5rem); isolation: isolate; }
.photo { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; object-position: 50% 60%; z-index: -2; filter: saturate(1.1) contrast(1.05); }
/* darkness with a moving pool of candlelight */
.dark { position: absolute; inset: 0; z-index: -1; background:
  radial-gradient(circle clamp(180px, 24vw, 380px) at var(--lx) var(--ly), rgba(13,7,9,0) 0%, rgba(13,7,9,.55) 55%, rgba(13,7,9,.93) 100%),
  linear-gradient(to top, rgba(13,7,9,.95), transparent 45%); }
.stack { position: relative; }
h1 { font-size: clamp(5rem, 2rem + 24vw, 22rem); line-height: .78; margin-block: 1rem 2.5rem; letter-spacing: -.05em; }
.l1 { color: var(--ink); }
.l2 { font-size: .52em; margin-left: .9em; letter-spacing: -.02em; color: var(--gold-strong); display: inline-block; transform: translateY(.1em); }
.l3 { -webkit-text-stroke: 1.5px var(--sand); margin-left: 0.3em; }
.bottom { display: flex; flex-wrap: wrap; align-items: flex-end; justify-content: space-between; gap: 2rem; }
.lede { max-width: 34ch; color: var(--ink-muted); font-size: 1.05rem; }
.actions { display: flex; gap: .8rem; flex-wrap: wrap; }
.vert { position: absolute; right: 1.1rem; top: 50%; writing-mode: vertical-rl; font-family: var(--font-mono); font-size: .68rem; letter-spacing: .3em; text-transform: uppercase; color: var(--ink-muted); transform: translateY(-50%) rotate(180deg); }
.cue { position: absolute; left: 50%; bottom: 1.2rem; transform: translateX(-50%); font-family: var(--font-mono); font-size: .62rem; letter-spacing: .3em; text-transform: uppercase; color: var(--ink-faint); }
@media (max-width: 700px) { .vert, .cue { display: none; } .l2 { margin-left: .3em; } }
</style>
