<script setup lang="ts">
// Typography that breathes: each letter swells in weight/softness in a slow wave,
// or (interactive) reacts to how close the pointer is.
const props = withDefaults(defineProps<{ text: string; tag?: string; interactive?: boolean; lo?: number; hi?: number }>(), { tag: 'span', interactive: false, lo: 160, hi: 760 })
const root = ref<HTMLElement | null>(null)
const chars = computed(() => Array.from(props.text))
function onMove(e: PointerEvent) {
  if (!props.interactive || !root.value) return
  root.value.querySelectorAll<HTMLElement>('.ch').forEach((el) => {
    const r = el.getBoundingClientRect()
    const d = Math.hypot(e.clientX - (r.left + r.width / 2), e.clientY - (r.top + r.height / 2))
    const p = Math.max(0, 1 - d / 260)
    el.style.fontVariationSettings = `"wght" ${props.lo + p * (props.hi - props.lo)}, "SOFT" ${p * 100}, "WONK" ${p > 0.4 ? 1 : 0}`
  })
}
function reset() { root.value?.querySelectorAll<HTMLElement>('.ch').forEach((el) => (el.style.fontVariationSettings = '')) }
</script>

<template>
  <component :is="tag" ref="root" class="bt" :class="{ wave: !interactive }" :aria-label="text" @pointermove="onMove" @pointerleave="reset">
    <span v-for="(c, i) in chars" :key="i" class="ch" aria-hidden="true" :style="{ '--i': i }">{{ c === ' ' ? '\u00A0' : c }}</span>
  </component>
</template>

<style scoped>
.bt { display: inline-block; }
.ch { display: inline-block; font-variation-settings: 'wght' 160, 'SOFT' 0, 'WONK' 0; transition: font-variation-settings .3s ease-out; }
.wave .ch { animation: breathe 6s ease-in-out infinite; animation-delay: calc(var(--i) * -0.4s); }
@keyframes breathe {
  0%, 100% { font-variation-settings: 'wght' 180, 'SOFT' 0, 'WONK' 0; }
  50% { font-variation-settings: 'wght' 640, 'SOFT' 100, 'WONK' 1; }
}
</style>
