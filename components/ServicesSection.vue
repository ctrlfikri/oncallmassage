<script setup lang="ts">
// Pricing lives here AND in pages/booking.vue (`pricing`) — keep both in sync.
const packages = [
  { name: 'Solo', italic: false, description: 'One therapist, one guest. Our most-booked format.',
    rows: [{ duration: '60 min', price: 'RM150', note: '+ transport' }, { duration: '90 min', price: 'RM200', note: '+ transport' }, { duration: '120 min', price: 'RM300', note: 'transport included, KL centre' }] },
  { name: 'Couple', italic: true, description: 'Two therapists, two beds, side by side.',
    rows: [{ duration: '60 min', price: 'RM400', note: 'transport included, KL centre' }, { duration: '90 min', price: 'RM500', note: 'transport included, KL centre' }, { duration: '120 min', price: 'RM600', note: 'transport included, KL centre' }] }
]
</script>

<template>
  <section id="hours" class="section">
    <div class="shell">
      <div class="section-head reveal"><p class="eyebrow">The hours</p><h2>Choose how <span class="serif-i">long</span> to disappear.</h2></div>
      <div v-for="pkg in packages" :key="pkg.name" class="pkg">
        <div class="name reveal"><h3 :class="{ 'serif-i': pkg.italic }">{{ pkg.name }}</h3><p>{{ pkg.description }}</p></div>
        <ul class="rows">
          <li v-for="row in pkg.rows" :key="row.duration">
            <NuxtLink :to="{ path: '/booking', query: { experience: pkg.name, duration: row.duration } }" class="row">
              <span class="dur">{{ row.duration.replace(' min', '') }}<small>min</small></span>
              <span class="note">{{ row.note }}</span>
              <span class="price">{{ row.price }}</span>
              <span class="go">→</span>
            </NuxtLink>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>

<style scoped>
.pkg { display: grid; grid-template-columns: minmax(220px, 1fr) 2fr; gap: 2rem; padding-block: 2.5rem; border-top: 1px solid var(--line-strong); }
.name h3 { font-size: clamp(4rem, 9vw, 9rem); letter-spacing: -.05em; line-height: .8; font-weight: 200; } .name h3.serif-i { font-weight: 400; color: var(--gold-strong); }
.name p { margin-top: 1.4rem; color: var(--ink-muted); max-width: 26ch; }
.rows { list-style: none; padding: 0; }
.row { display: grid; grid-template-columns: 1.1fr 1.6fr auto 2rem; align-items: baseline; gap: 1rem; padding-block: 1.3rem; border-bottom: 1px solid var(--line); position: relative; transition: all .45s cubic-bezier(.2,.7,.2,1); }
.row::before { content: ''; position: absolute; inset: 0 -1.5rem; background: linear-gradient(90deg, rgba(166,61,84,.28), transparent); opacity: 0; transition: opacity .4s; z-index: -1; }
.dur { font-family: var(--font-display); font-size: clamp(2.4rem, 5vw, 4.4rem); font-weight: 200; letter-spacing: -.05em; line-height: 1; font-variation-settings: 'SOFT' 100; transition: font-variation-settings .5s, color .4s; }
.dur small { font-family: var(--font-mono); font-size: .65rem; letter-spacing: .2em; text-transform: uppercase; color: var(--ink-faint); margin-left: .6rem; }
.note { font-family: var(--font-mono); font-size: .68rem; letter-spacing: .12em; text-transform: uppercase; color: var(--ink-faint); }
.price { font-family: var(--font-serif); font-style: italic; font-size: clamp(1.8rem, 3.4vw, 3rem); color: var(--sand); }
.go { color: var(--gold); transition: transform .4s; }
.row:hover { padding-left: 1.5rem; } .row:hover::before { opacity: 1; } .row:hover .dur { font-variation-settings: 'wght' 800, 'SOFT' 100; color: var(--gold-strong); } .row:hover .go { transform: translateX(.6rem); }
@media (max-width: 800px) { .pkg { grid-template-columns: 1fr; } .row { grid-template-columns: 1fr auto 1.5rem; } .note { grid-column: 1 / -1; order: 5; } }
</style>
