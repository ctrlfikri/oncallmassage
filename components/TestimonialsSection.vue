<script setup lang="ts">
// SAMPLE content — replace with real, permissioned reviews before launch.
const quotes = [
  { text: 'Booked from my hotel room after a long flight and someone arrived within the hour. Easiest part of the whole trip.', meta: 'Business traveller, Bukit Bintang' },
  { text: 'The WhatsApp confirmation made it feel properly organised, not like messaging a random number and hoping.', meta: 'Local guest, Bangsar' },
  { text: 'We booked the couple session for our anniversary. Two therapists, right on time, no fuss.', meta: 'Couple, Mont Kiara' }
]
const i = ref(0)
let t: ReturnType<typeof setInterval>
onMounted(() => (t = setInterval(() => (i.value = (i.value + 1) % quotes.length), 7000)))
onBeforeUnmount(() => clearInterval(t))
</script>

<template>
  <section class="section">
    <div class="shell">
      <p class="eyebrow">In guests' words</p>
      <span class="mark serif-i" aria-hidden="true">“</span>
      <div class="stage">
        <Transition name="fade" mode="out-in">
          <blockquote :key="i"><p>{{ quotes[i].text }}</p><footer>{{ quotes[i].meta }}</footer></blockquote>
        </Transition>
      </div>
      <div class="dots"><button v-for="(q, n) in quotes" :key="n" :class="{ on: n === i }" :aria-label="`Review ${n + 1}`" @click="i = n" /></div>
    </div>
  </section>
</template>

<style scoped>
.mark { position: absolute; right: 6vw; top: 4rem; font-size: clamp(14rem, 34vw, 38rem); line-height: .7; color: rgba(166,61,84,.28); pointer-events: none; }
.stage { min-height: clamp(16rem, 30vw, 24rem); position: relative; }
blockquote p { font-family: var(--font-serif); font-style: italic; font-size: clamp(2rem, 1rem + 4.4vw, 5rem); line-height: 1.02; letter-spacing: -.02em; max-width: 20ch; }
footer { margin-top: 1.8rem; font-family: var(--font-mono); font-size: .72rem; letter-spacing: .25em; text-transform: uppercase; color: var(--gold); }
.dots { display: flex; gap: .6rem; margin-top: 2rem; } .dots button { width: 34px; height: 2px; background: var(--line-strong); transition: all .4s; } .dots button.on { background: var(--gold-strong); width: 70px; }
.fade-enter-active, .fade-leave-active { transition: all .8s cubic-bezier(.2,.7,.2,1); } .fade-enter-from { opacity: 0; transform: translateY(24px); filter: blur(8px); } .fade-leave-to { opacity: 0; transform: translateY(-24px); filter: blur(8px); }
</style>
