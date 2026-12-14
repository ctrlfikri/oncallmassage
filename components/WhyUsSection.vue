<script setup lang="ts">
const reasons = [
  { term: 'No travel', detail: 'Skip the traffic and the studio. We come to your hotel, home or office instead.' },
  { term: 'Real recovery', detail: 'Deep tissue and traditional technique aimed at genuine muscle tension, not just relaxation.' },
  { term: 'Trained therapists', detail: 'Every therapist is experienced and briefed on your preferences before arrival.' },
  { term: 'Confirmed, not automated', detail: 'A person reviews and confirms your booking on WhatsApp, so you always know who is coming.' },
  { term: 'Built for circulation', detail: 'Techniques are chosen to improve blood flow and ease chronic tension, not just for feel.' },
  { term: 'Privacy first', detail: 'Sessions happen entirely in your own space. No shared waiting areas, no other guests.' }
]
</script>

<template>
  <section id="why" class="section why">
    <div class="shell">
      <div class="section-head reveal"><p class="eyebrow">Why guests choose us</p><h2>The convenience <span class="serif-i">is</span> the treatment.</h2></div>
      <ol class="list">
        <li v-for="(r, i) in reasons" :key="r.term" class="item reveal" :class="i % 2 ? 'right' : 'left'">
          <span class="num outline">{{ String(i + 1).padStart(2, '0') }}</span>
          <div class="txt"><h3>{{ r.term }}</h3><p>{{ r.detail }}</p></div>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.list { list-style: none; padding: 0; display: flex; flex-direction: column; gap: clamp(1rem, 3vw, 2.5rem); }
.item { display: flex; align-items: center; gap: clamp(1rem, 3vw, 3rem); width: min(100%, 880px); }
.item.right { margin-left: auto; flex-direction: row-reverse; text-align: right; }
.num { font-family: var(--font-display); font-weight: 100; font-size: clamp(5rem, 13vw, 12rem); line-height: .8; letter-spacing: -.06em; -webkit-text-stroke: 1px var(--gold-dim); transition: all .6s; }
.item:hover .num { -webkit-text-stroke-color: var(--gold-strong); color: rgba(217,130,91,.18); transform: scale(1.06); }
h3 { font-size: clamp(1.6rem, 3.4vw, 3rem); font-weight: 300; letter-spacing: -.03em; line-height: 1; transition: font-variation-settings .5s; } .item:hover h3 { font-variation-settings: 'wght' 700, 'SOFT' 100, 'WONK' 1; }
p { color: var(--ink-muted); margin-top: .7rem; max-width: 40ch; } .right p { margin-left: auto; }
@media (max-width: 640px) { .item, .item.right { flex-direction: column; align-items: flex-start; text-align: left; } .right p { margin-left: 0; } }
</style>
