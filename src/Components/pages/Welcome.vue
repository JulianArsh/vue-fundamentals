<script setup>
import { onMounted, ref } from 'vue'

const props = defineProps({
  handleChangeDisplay: Function
})

const visible = ref(false)

onMounted(() => {
  setTimeout(() => (visible.value = true), 50)
})

const benefits = [
  'Follow a simple program with proven results.',
  'Get fit, healthy, strong, and absolutely shredded.',
  'Learn gym fundamentals — training, technique & more.',
]
</script>

<template>
  <section id="welcome" :class="{ visible }">

    <!-- Grid texture overlay -->
    <div class="grid-overlay" aria-hidden="true" />

    <!-- Radial glow -->
    <div class="glow" aria-hidden="true" />

    <!-- Hero -->
    <div class="hero">
      <p class="eyebrow">30–DAY TRAINING PROTOCOL</p>

      <div class="big-title">
        <span class="word">PUSH</span>
        <span class="word">PULL</span>
        <span class="word orange">LEGS</span>
      </div>

      <p class="tagline">30 workouts · 3 training types · Zero excuses</p>

      <div class="divider-line" aria-hidden="true" />

      <button class="cta-btn" @click="props.handleChangeDisplay(2)">
        START TRAINING
        <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24"
          fill="none" stroke="currentColor" stroke-width="2.5"
          stroke-linecap="round" stroke-linejoin="round">
          <path d="M5 12h14M12 5l7 7-7 7" />
        </svg>
      </button>
    </div>

    <!-- Benefits -->
    <div class="benefits">
      <p class="section-label">WHAT YOU GET</p>
      <ul>
        <li v-for="(b, i) in benefits" :key="b">
          <span class="b-text">{{ b }}</span>
        </li>
      </ul>
    </div>

  </section>
</template>

<!-- Google Fonts must live in an unscoped style block -->
<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@800;900&family=Barlow:wght@400;500&family=Oswald:wght@300;400;500;600&family=Bebas+Neue&family=DM+Sans:wght@400;500;600&display=swap');
</style>

<style scoped>
/* ── Tokens ── */
#welcome {
  --orange:       #ff6a00;
  --orange-hover: #e55e00;
  --orange-glow:  rgba(255, 106, 0, 0.25);
  --orange-dim:   rgba(255, 106, 0, 0.12);
  --dark:         #0e0f0a;
  --border-col:   rgba(255, 255, 255, 0.07);
  --text:         #ffffff;
  --muted:        rgba(255, 255, 255, 0.42);
  --font-display: 'Barlow Condensed', sans-serif;
  --font-body:    'Barlow', sans-serif;
  --font-benefits-label: 'Bebas Neue', sans-serif;
  --font-benefits-body:  'DM Sans', sans-serif;
}

/* ── Base ── */
#welcome {
  position: relative;
  font-family: var(--font-body);
  background: var(--dark);
  color: var(--text);
  display: flex;
  flex-direction: column;
  min-height: 100svh;
  overflow: hidden;
  opacity: 0;
  transition: opacity 0.5s ease;
}

#welcome.visible {
  opacity: 1;
}

/* ── Grid overlay ── */
.grid-overlay {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(var(--border-col) 1px, transparent 1px),
    linear-gradient(90deg, var(--border-col) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
  z-index: 0;
}

/* ── Radial glow ── */
.glow {
  position: absolute;
  top: 5%;
  right: -10%;
  width: 55vw;
  height: 55vw;
  max-width: 500px;
  max-height: 500px;
  background: radial-gradient(circle, rgba(180, 70, 0, 0.45) 0%, transparent 70%);
  pointer-events: none;
  z-index: 0;
}

/* ── Hero ── */
.hero {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 4rem 1.5rem 3rem;
  gap: 1.25rem;
  flex: 1;
}

.eyebrow {
  font-family: var(--font-display);
  font-size: clamp(0.65rem, 2vw, 0.8rem);
  font-weight: 800;
  letter-spacing: 0.22em;
  color: var(--orange);
  margin: 0;
}

/* ── Big stacked title ── */
.big-title {
  display: flex;
  flex-direction: column;
  align-items: center;
  line-height: 0.88;
  margin: 0.25rem 0;
}

.word {
  font-family: var(--font-display);
  font-size: clamp(5rem, 22vw, 9rem);
  font-weight: 900;
  letter-spacing: -0.01em;
  text-transform: uppercase;
  color: var(--text);
  opacity: 0;
  transform: translateY(20px);
  animation: slideUp 0.55s cubic-bezier(0.22, 1, 0.36, 1) forwards;
}

.word:nth-child(1) { animation-delay: 0.15s; }
.word:nth-child(2) { animation-delay: 0.28s; }
.word:nth-child(3) { animation-delay: 0.41s; }

.word.orange {
  color: var(--orange);
}

@keyframes slideUp {
  to { opacity: 1; transform: translateY(0); }
}

/* ── Tagline ── */
.tagline {
  font-family: var(--font-body);
  font-size: clamp(0.8rem, 2.5vw, 1rem);
  color: var(--muted);
  letter-spacing: 0.02em;
  margin: 0;
}

/* ── Divider ── */
.divider-line {
  width: 1px;
  height: 3.5rem;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.25), transparent);
  margin: 0.25rem 0;
}

/* ── CTA ── */
.cta-btn {
  display: inline-flex !important;
  align-items: center !important;
  gap: 0.65rem !important;
  font-family: var(--font-display) !important;
  font-size: clamp(0.9rem, 3vw, 1.1rem) !important;
  font-weight: 800 !important;
  letter-spacing: 0.18em !important;
  background: var(--orange) !important;
  color: #ffffff !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 1rem 2.5rem !important;
  width: clamp(240px, 70vw, 420px) !important;
  justify-content: center !important;
  cursor: pointer !important;
  box-shadow: none !important;
  transition: background 0.18s ease, transform 0.15s ease, box-shadow 0.18s ease !important;
}

.cta-btn:hover {
  background: var(--orange-hover) !important;
  transform: translateY(-2px) !important;
  box-shadow: 0 8px 32px var(--orange-glow) !important;
}

.cta-btn:active {
  transform: translateY(0) !important;
  box-shadow: none !important;
}

.cta-btn svg {
  flex-shrink: 0;
  transition: transform 0.2s ease;
}

.cta-btn:hover svg {
  transform: translateX(4px);
}

/* ── Benefits ── */
.benefits {
  position: relative;
  z-index: 1;
  border-top: 1px solid var(--border-col);
  padding: 2.25rem 1.5rem 3rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.25rem;
}

/* ── Section label float animation ── */
@keyframes floatUpDown {
  0%   { transform: translateY(0px); }
  50%  { transform: translateY(-7px); }
  100% { transform: translateY(0px); }
}

.section-label {
  font-family: var(--font-benefits-label);
  font-size: clamp(1rem, 3vw, 1.3rem);
  letter-spacing: 0.28em;
  color: var(--orange);
  margin: 0 0 1rem;
  width: 100%;
  max-width: 520px;
  text-align: center;

  /* Float animation */
  animation: floatUpDown 2.8s ease-in-out infinite;
  display: inline-block;
}

.benefits ul {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  width: 100%;
  max-width: 520px;
}

.benefits li {
  display: flex;
  align-items: center;
  padding: 1.15rem 0;
  border-bottom: 1px solid var(--border-col);
}

.benefits li:last-child {
  border-bottom: none;
}

.b-text {
  font-family: var(--font-benefits-body);
  font-size: clamp(1rem, 3vw, 1.2rem);
  font-weight: 500;
  line-height: 1.5;
  color: var(--muted);
  letter-spacing: 0.01em;
  text-align: left;
}

/* ── Light mode ── */
@media (prefers-color-scheme: light) {
  :root:not([data-theme="dark"]) #welcome {
    --dark:       #f2f0eb;
    --border-col: rgba(0, 0, 0, 0.07);
    --text:       #0e0f0a;
    --muted:      rgba(14, 15, 10, 0.5);
  }

  :root:not([data-theme="dark"]) .glow {
    background: radial-gradient(circle, rgba(255, 106, 0, 0.12) 0%, transparent 70%);
  }

  :root:not([data-theme="dark"]) .grid-overlay {
    background-image:
      linear-gradient(rgba(0, 0, 0, 0.05) 1px, transparent 1px),
      linear-gradient(90deg, rgba(0, 0, 0, 0.05) 1px, transparent 1px);
    background-size: 48px 48px;
  }

  :root:not([data-theme="dark"]) .divider-line {
    background: linear-gradient(to bottom, rgba(0, 0, 0, 0.15), transparent);
  }
}

[data-theme="light"] #welcome {
  --dark:       #f2f0eb;
  --border-col: rgba(0, 0, 0, 0.07);
  --text:       #0e0f0a;
  --muted:      rgba(14, 15, 10, 0.5);
}

[data-theme="light"] .glow {
  background: radial-gradient(circle, rgba(255, 106, 0, 0.12) 0%, transparent 70%);
}

[data-theme="light"] .grid-overlay {
  background-image:
    linear-gradient(rgba(0, 0, 0, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0, 0, 0, 0.05) 1px, transparent 1px);
  background-size: 48px 48px;
}

[data-theme="light"] .divider-line {
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.15), transparent);
}

/* ── Responsive ── */
@media (min-width: 640px) {
  .hero {
    padding: 5rem 2rem 3.5rem;
  }

  .benefits {
    padding: 2.5rem 2rem 3rem;
  }
}
</style>