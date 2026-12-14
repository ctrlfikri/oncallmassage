<script setup lang="ts">
const stats = [
  { value: '500+', label: 'sessions completed in KL & PJ' },
  { value: '12–1', label: 'noon to 1 AM, every day' },
  { value: '30–60', label: 'minutes to your door, typically' },
  { value: '100%', label: 'confirmed by a person, not a bot' }
]
const whispers = ['Lights low', 'Hands warm', 'Phone off', 'Nowhere to be', 'Breathe out', 'Shoulders down', 'Stay a while']
</script>

<template>
  <section class="trust">
    <div class="marquee" aria-hidden="true">
      <div class="track"><span v-for="n in 2" :key="n"><b v-for="(w, i) in whispers" :key="w" :class="i % 2 ? 'serif-i' : 'outline'">{{ w }}<em>✦</em></b></span></div>
    </div>
    <div class="shell stats">
      <div v-for="s in stats" :key="s.label" class="stat"><p class="v">{{ s.value }}</p><p class="l">{{ s.label }}</p></div>
    </div>
  </section>
</template>

<style scoped>
.marquee { overflow: hidden; border-block: 1px solid var(--line); padding-block: 1.4rem; }
.track { display: flex; width: max-content; animation: slide 45s linear infinite; } .track span { display: flex; }
.track b { font-family: var(--font-display); font-weight: 200; font-size: clamp(2.4rem, 7vw, 6rem); letter-spacing: -.04em; white-space: nowrap; display: flex; align-items: center; gap: 2.5rem; padding-right: 2.5rem; font-variation-settings: 'SOFT' 100; }
.track b.serif-i { color: var(--gold-strong); } .track em { font-style: normal; font-size: .3em; color: var(--rose); }
@keyframes slide { to { transform: translateX(-50%); } }
.stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); padding-block: 4rem; }
.stat { padding: 1rem 1.5rem; border-left: 1px solid var(--line); }
.v { font-family: var(--font-display); font-size: clamp(2.6rem, 5vw, 4.6rem); font-weight: 200; letter-spacing: -.04em; color: var(--sand); line-height: 1; font-variant-numeric: tabular-nums; }
.l { margin-top: .6rem; font-family: var(--font-mono); font-size: .68rem; letter-spacing: .15em; text-transform: uppercase; color: var(--ink-faint); max-width: 22ch; }
</style>
