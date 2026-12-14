<script setup lang="ts">
// A 60-second pause before the CTA: breathe in 4s, out 6s, three cycles.
const running = ref(false), phase = ref('Ready when you are'), cycles = ref(0), done = ref(false)
let timers: ReturnType<typeof setTimeout>[] = []
function cycle(n: number) {
  if (n >= 3) { running.value = false; done.value = true; phase.value = 'There. Now let us carry the rest.'; return }
  cycles.value = n; phase.value = 'Breathe in'
  timers.push(setTimeout(() => (phase.value = 'Breathe out'), 4000), setTimeout(() => cycle(n + 1), 10000))
}
function begin() { timers.forEach(clearTimeout); timers = []; done.value = false; running.value = true; cycle(0) }
onBeforeUnmount(() => timers.forEach(clearTimeout))
</script>

<template>
  <section class="section breath">
    <div class="shell center">
      <p class="eyebrow reveal">Before you book</p>
      <h2 class="reveal">Take <span class="serif-i">one minute.</span></h2>
      <div class="orb" :class="{ run: running }" @click="!running && begin()">
        <i /><i /><i /><span class="label">{{ phase }}</span>
      </div>
      <div class="ctl">
        <button v-if="!running && !done" class="btn btn-ghost" @click="begin">Begin · 3 breaths</button>
        <NuxtLink v-if="done" to="/booking" class="btn btn-primary">Reserve your hour →</NuxtLink>
        <p v-if="running" class="count">{{ cycles + 1 }} / 3</p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.center { text-align: center; display: flex; flex-direction: column; align-items: center; } .eyebrow { justify-content: center; }
h2 { font-size: clamp(3rem, 1.5rem + 8vw, 9rem); }
.orb { position: relative; width: min(70vw, 420px); aspect-ratio: 1; margin-block: 3rem; display: grid; place-items: center; cursor: pointer; }
.orb i { position: absolute; inset: 0; border-radius: 50%; background: radial-gradient(circle at 35% 30%, rgba(240,168,119,.75), rgba(166,61,84,.55) 55%, transparent 72%); filter: blur(2px); transform: scale(.55); opacity: .75; animation: idle 7s ease-in-out infinite; }
.orb i:nth-child(2) { inset: 8%; animation-delay: -1.2s; opacity: .45; } .orb i:nth-child(3) { inset: 18%; animation-delay: -2.4s; opacity: .35; filter: blur(10px); }
.orb.run i { animation: breathe 10s ease-in-out infinite; } .orb.run i:nth-child(2) { animation-delay: .25s; } .orb.run i:nth-child(3) { animation-delay: .5s; }
@keyframes breathe { 0%, 100% { transform: scale(.45); } 40% { transform: scale(1); } }
@keyframes idle { 50% { transform: scale(.62); } }
.label { position: relative; font-family: var(--font-serif); font-style: italic; font-size: clamp(1.4rem, 3vw, 2.2rem); max-width: 12ch; text-align: center; line-height: 1.1; }
.ctl { min-height: 4rem; } .count { font-family: var(--font-mono); letter-spacing: .3em; color: var(--ink-faint); }
</style>
