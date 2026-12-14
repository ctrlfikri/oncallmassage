<script setup lang="ts">
// Visitors compose a ritual; it travels to the booking form as notes for the therapist.
// Scent options are placeholders — edit to match what your therapists actually carry.
const intents = ['Unwind', 'Restore', 'Awaken']
const pressures = ['Feather', 'Soft', 'Medium', 'Firm', 'Deep']
const zones = ['Neck & shoulders', 'Back', 'Legs & feet', 'Head & scalp']
const scents = ['Sandalwood', 'Citrus', 'Jasmine', 'Unscented']
const durations = ['60 min', '90 min', '120 min']
const pricing: Record<string, string> = { '60 min': 'RM150', '90 min': 'RM200', '120 min': 'RM300' }

const intent = ref('Unwind'), pressure = ref(2), picked = ref<string[]>(['Neck & shoulders']), scent = ref('Sandalwood'), duration = ref('90 min')
const toggle = (z: string) => (picked.value = picked.value.includes(z) ? picked.value.filter((x) => x !== z) : [...picked.value, z])
const wght = computed(() => 100 + pressure.value * 200)
const sentence = computed(() => `A ${duration.value} ${intent.value.toLowerCase()} ritual. ${pressures[pressure.value]} pressure${picked.value.length ? ', focused on ' + picked.value.join(', ').toLowerCase() : ''}. ${scent.value === 'Unscented' ? 'No scent.' : scent.value + ' in the air.'}`)
const query = computed(() => ({ experience: 'Solo', duration: duration.value, notes: `Ritual: ${intent.value} · ${pressures[pressure.value]} pressure · ${picked.value.join(', ') || 'no focus area'} · scent: ${scent.value}` }))
</script>

<template>
  <section id="ritual" class="section">
    <div class="shell">
      <div class="section-head reveal"><p class="eyebrow">Compose a ritual</p><h2>Tell us how it <span class="serif-i">should feel.</span></h2></div>
      <div class="grid">
        <div class="controls">
          <div class="grp"><p class="lab">Intention</p><div class="chips"><button v-for="i in intents" :key="i" :class="{ on: intent === i }" @click="intent = i">{{ i }}</button></div></div>
          <div class="grp"><p class="lab">Pressure — <b>{{ pressures[pressure] }}</b></p><input v-model.number="pressure" type="range" min="0" max="4" step="1" aria-label="Pressure" /></div>
          <div class="grp"><p class="lab">Where it's needed</p><div class="chips"><button v-for="z in zones" :key="z" :class="{ on: picked.includes(z) }" @click="toggle(z)">{{ z }}</button></div></div>
          <div class="grp"><p class="lab">In the air</p><div class="chips"><button v-for="s in scents" :key="s" :class="{ on: scent === s }" @click="scent = s">{{ s }}</button></div></div>
          <div class="grp"><p class="lab">Duration</p><div class="chips"><button v-for="d in durations" :key="d" :class="{ on: duration === d }" @click="duration = d">{{ d }}</button></div></div>
        </div>
        <div class="card">
          <p class="lab">Your ritual</p>
          <p class="word" :style="{ fontVariationSettings: `'wght' ${wght}, 'SOFT' ${100 - pressure * 25}, 'WONK' 1` }">{{ pressures[pressure] }}</p>
          <p class="sentence serif-i">{{ sentence }}</p>
          <div class="foot"><span class="price">{{ pricing[duration] }}<small> + transport</small></span>
            <NuxtLink :to="{ path: '/booking', query }" class="btn btn-primary">Reserve this ritual →</NuxtLink></div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: clamp(2rem, 5vw, 5rem); align-items: start; }
.grp { padding-block: 1.4rem; border-bottom: 1px solid var(--line); } .lab { font-family: var(--font-mono); font-size: .7rem; letter-spacing: .25em; text-transform: uppercase; color: var(--gold); margin-bottom: 1rem; } .lab b { color: var(--sand); font-weight: 500; }
.chips { display: flex; flex-wrap: wrap; gap: .6rem; }
.chips button { padding: .65rem 1.2rem; border-radius: 999px; border: 1px solid var(--line-strong); color: var(--ink-muted); font-size: .9rem; transition: all .3s; }
.chips button:hover { border-color: var(--gold); color: var(--ink); } .chips button.on { background: var(--rose); border-color: var(--rose); color: var(--ink); box-shadow: 0 0 36px -8px var(--rose); }
input[type=range] { width: 100%; -webkit-appearance: none; appearance: none; height: 2px; background: linear-gradient(90deg, var(--sand), var(--rose)); outline: none; }
input[type=range]::-webkit-slider-thumb { -webkit-appearance: none; width: 28px; height: 28px; border-radius: 50%; background: var(--bg); border: 2px solid var(--gold-strong); box-shadow: 0 0 22px var(--gold); cursor: grab; }
input[type=range]::-moz-range-thumb { width: 22px; height: 22px; border-radius: 50%; background: var(--bg); border: 2px solid var(--gold-strong); }
.card { position: sticky; top: 6rem; padding: clamp(1.5rem, 4vw, 3rem); border-radius: 220px 220px 28px 28px; background: radial-gradient(circle at 50% 0%, #3a1622, var(--surface) 70%); border: 1px solid var(--line-strong); text-align: center; overflow: hidden; }
.word { font-family: var(--font-display); font-size: clamp(3.6rem, 8vw, 7.5rem); letter-spacing: -.05em; line-height: 1; transition: font-variation-settings .5s; margin-block: .6rem 1rem; color: var(--sand); }
.sentence { font-size: 1.45rem; color: var(--ink-muted); line-height: 1.25; max-width: 28ch; margin-inline: auto; }
.foot { margin-top: 2rem; display: flex; flex-direction: column; align-items: center; gap: 1.2rem; } .price { font-family: var(--font-serif); font-style: italic; font-size: 2.4rem; color: var(--gold-strong); } .price small { font-family: var(--font-mono); font-style: normal; font-size: .65rem; letter-spacing: .15em; color: var(--ink-faint); text-transform: uppercase; }
@media (max-width: 860px) { .grid { grid-template-columns: 1fr; } .card { position: static; } }
</style>
