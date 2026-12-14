<script setup lang="ts">
const areas = ['KLCC', 'Bukit Bintang', 'Pavilion KL', 'KL Sentral', 'Bangsar', 'Bangsar South', 'Mont Kiara', 'Sri Hartamas', 'Bukit Damansara', 'Ampang', 'Cheras', 'Bukit Jalil', 'Bandar Utama', 'Damansara Utama', 'Kota Damansara', 'Sunway']
const { buildQuickLink } = useWhatsapp()
const q = ref('')
const norm = (s: string) => s.toLowerCase().replace(/[^a-z0-9]/g, '')
const hit = (a: string) => q.value.trim().length > 1 && (norm(a).includes(norm(q.value)) || norm(q.value).includes(norm(a)))
const matched = computed(() => areas.some(hit))
const typed = computed(() => q.value.trim().length > 1)
</script>

<template>
  <section id="coverage" class="section">
    <div class="shell">
      <div class="section-head reveal"><p class="eyebrow">Coverage</p><h2>Wherever you're <span class="serif-i">staying.</span></h2></div>
      <div class="finder reveal">
        <label for="loc">Is your area covered?</label>
        <input id="loc" v-model="q" placeholder="Type a neighbourhood or hotel area…" autocomplete="off" />
        <p class="result" :class="{ ok: matched }">
          <template v-if="!typed">Try “Bangsar” or “Mont Kiara”.</template>
          <template v-else-if="matched">Yes. We come to you there.</template>
          <template v-else>Not on our list yet, but <a :href="buildQuickLink(`Hi, do you cover ${q}?`)" target="_blank" rel="noopener">ask us on WhatsApp →</a></template>
        </p>
      </div>
      <p class="cloud">
        <span v-for="(a, i) in areas" :key="a" :class="[{ lit: hit(a), dim: typed && !hit(a), it: i % 3 === 1 }]">{{ a }}<i> / </i></span>
      </p>
    </div>
  </section>
</template>

<style scoped>
.finder { display: grid; gap: .8rem; margin-bottom: 3.5rem; max-width: 640px; } label { font-family: var(--font-mono); font-size: .7rem; letter-spacing: .25em; text-transform: uppercase; color: var(--gold); }
input { background: transparent; border: 0; border-bottom: 1px solid var(--line-strong); color: var(--ink); font-family: var(--font-serif); font-style: italic; font-size: clamp(1.6rem, 4vw, 3rem); padding: .4rem 0; outline: none; width: 100%; } input:focus { border-color: var(--gold-strong); } input::placeholder { color: var(--ink-faint); }
.result { color: var(--ink-muted); min-height: 1.6rem; } .result.ok { color: var(--gold-strong); } .result a { color: var(--gold-strong); text-decoration: underline; text-underline-offset: 4px; }
.cloud { font-family: var(--font-display); font-weight: 200; font-size: clamp(2.2rem, 1rem + 6.5vw, 7rem); line-height: 1.02; letter-spacing: -.045em; font-variation-settings: 'SOFT' 100; }
.cloud span { transition: all .5s; cursor: default; } .cloud span.it { font-family: var(--font-serif); font-style: italic; letter-spacing: -.02em; color: var(--sand); }
.cloud i { font-style: normal; color: var(--rose); font-weight: 100; margin-inline: .1em; }
.cloud span:hover, .cloud .lit { color: var(--gold-strong); text-shadow: 0 0 40px rgba(240,168,119,.6); } .cloud .dim { opacity: .18; }
</style>
