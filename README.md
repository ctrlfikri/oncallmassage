# Geli-Geli Odyssey — "Slow the night down" (Nuxt 3)

    npm install && npm run dev

## Concept
Your hours (12 PM – 1 AM) become the page: scrolling moves a fixed edge clock from noon to 1 AM and the
background falls from dusk to black. Typography uses Fraunces' variable axes (weight/softness/wonk) so
letters "breathe" and react to the cursor. A drifting "candle" lights the hero photo.

## Features
- Hero with breathing/cursor-reactive type + candlelight that follows the pointer (drifts on touch screens)
- Manifesto that lights up word-by-word on scroll (CSS scroll-driven animation) + arch/circle photo crops
- "The Hours": pricing ledger — each row deep-links into /booking with experience + duration prefilled
- Ritual Composer: intention, pressure (the word itself gets heavier), focus, scent, duration → pre-fills the
  booking notes sent to WhatsApp
- Breath orb (3 breaths) → CTA, coverage finder (type an area), rotating testimonials

## Edit
- Business/WhatsApp/hours: nuxt.config.ts (runtimeConfig)
- Pricing: components/ServicesSection.vue, components/RitualComposer.vue AND pages/booking.vue (keep in sync)
- Scents/zones in the composer: components/RitualComposer.vue (placeholders — match real offerings)
- Testimonials: components/TestimonialsSection.vue (SAMPLE quotes — replace before launch)
- Colours/type tokens: assets/css/main.css
- Photos: only one photo exists; the three arch/circle details are crops of it. Add real photos to public/images/.
