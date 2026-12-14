<script setup lang="ts">
// Fixed edge clock: scroll = the evening passing, 12:00 PM → 1:00 AM (our real hours).
const p = ref(0)
const live = ref('')
function update() {
  const h = document.documentElement
  p.value = Math.min(1, window.scrollY / Math.max(1, h.scrollHeight - innerHeight))
  const kl = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Kuala_Lumpur' }))
  const hr = kl.getHours()
  live.value = hr >= 12 || hr < 1 ? 'Reserving now' : 'Opens 12 PM'
}
const label = computed(() => {
  const m = 12 * 60 + Math.round(p.value * 13 * 60 / 5) * 5
  const h24 = Math.floor(m / 60) % 24, mm = m % 60
  return `${((h24 + 11) % 12) + 1}:${String(mm).padStart(2, '0')} ${h24 >= 12 ? 'PM' : 'AM'}`
})
onMounted(() => { update(); addEventListener('scroll', update, { passive: true }) })
onBeforeUnmount(() => removeEventListener('scroll', update))
</script>

<template>
  <aside class="clock" aria-hidden="true">
    <span class="live"><i />{{ live }}</span>
    <div class="track"><b :style="{ height: p * 100 + '%' }" /></div>
    <span class="t">{{ label }}</span>
  </aside>
</template>

<style scoped>
.clock { position: fixed; left: 1.1rem; top: 50%; transform: translateY(-50%); z-index: 60; display: flex; flex-direction: column; align-items: center; gap: 1rem; font-family: var(--font-mono); font-size: .66rem; letter-spacing: .2em; text-transform: uppercase; color: var(--ink-muted); mix-blend-mode: difference; }
.live, .t { writing-mode: vertical-rl; transform: rotate(180deg); white-space: nowrap; }
.live i { display: inline-block; width: 6px; height: 6px; border-radius: 50%; background: #f0a877; margin-bottom: .6rem; animation: pulse 2.4s ease-in-out infinite; }
.track { width: 1px; height: 22vh; background: var(--line-strong); position: relative; } .track b { position: absolute; top: 0; left: 0; width: 1px; background: var(--gold-strong); box-shadow: 0 0 8px var(--gold-strong); }
@keyframes pulse { 50% { opacity: .25; transform: scale(.6); } }
@media (max-width: 1100px) { .clock { display: none; } }
</style>
