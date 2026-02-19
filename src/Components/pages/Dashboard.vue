<script setup>
import Grid from '../Grid.vue'
import { gymHealthFacts } from '../../utils'

const props = defineProps({
  handleSelectWorkout: Function,
  firstIncompleteWorkoutIndex: Number,
  handleResetPlan: Function
})

const randomNumber = Math.floor(Math.random() * gymHealthFacts.length)
const todaysFact   = gymHealthFacts[randomNumber]

const factEmoji = todaysFact.match(/^\S+/)?.[0] ?? '⚡'
const factText  = todaysFact.replace(/^\S+\s*/, '')
</script>

<template>
  <section id="dashboard">
    <div class="scanlines"    aria-hidden="true" />
    <div class="noise"        aria-hidden="true" />
    <div class="glow glow-tl" aria-hidden="true" />
    <div class="glow glow-br" aria-hidden="true" />

    <div class="dash-inner">

      <!-- ── Welcome card ── -->
      <div class="welcome-card">

        <!-- Status bar -->
        <div class="status-bar">
          <div class="status-left">
            <span class="pulse-dot" aria-hidden="true" />
            <span class="status-text">SYS.ONLINE</span>
            <span class="status-sep">·</span>
            <span class="status-text">TRAIN-DAILY v1.0</span>
          </div>
          <span class="status-text dim">30-DAY PROTOCOL</span>
        </div>

        <!-- Body -->
        <div class="card-body">

          <!-- Left -->
          <div class="card-left">
            <p class="eyebrow">WELCOME BACK,</p>
            <h2 class="card-title">WARRIOR<span class="cursor-blink">_</span></h2>

            <div class="fact-chip">
              <span class="fact-emoji" aria-hidden="true">{{ factEmoji }}</span>
              <div class="fact-content">
                <span class="fact-label">DAILY INTEL</span>
                <p class="fact-text">{{ factText }}</p>
              </div>
            </div>
          </div>

          <!-- Right: CTA -->
          <div class="card-right">
            <div class="session-counter">
              <span class="session-word">SESSION</span>
              <strong class="session-num">{{ firstIncompleteWorkoutIndex < 0 ? 30 : firstIncompleteWorkoutIndex + 1 }}</strong>
              <span class="session-of">/ 30</span>
            </div>

            <button
              class="start-btn"
              @click="() => handleSelectWorkout(firstIncompleteWorkoutIndex < 0 ? 0 : firstIncompleteWorkoutIndex)"
            >
              <span>INITIATE SESSION</span>
              <svg xmlns="http://www.w3.org/2000/svg" width="15" height="15" viewBox="0 0 24 24"
                fill="none" stroke="currentColor" stroke-width="2.5"
                stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                <path d="M5 12h14M12 5l7 7-7 7"/>
              </svg>
            </button>

            <p class="btn-hint">Push your limits. Every rep counts.</p>
          </div>
        </div>

        <!-- Corner bracket accents -->
        <span class="cbracket tl" aria-hidden="true" />
        <span class="cbracket br" aria-hidden="true" />
        <div class="card-glow"    aria-hidden="true" />
      </div>

      <!-- ── Grid section ── -->
      <div class="grid-section">
        <div class="section-header">
          <span class="sh-dot" /><span class="sh-dot" /><span class="sh-dot" />
          <span class="sh-label">WORKOUT.GRID // 30 SESSIONS</span>
        </div>
        <Grid v-bind="props" />
      </div>

    </div>
  </section>
</template>

<!-- ── Global button reset – kills all browser default chrome ── -->
<style>
*,
*::before,
*::after {
  box-sizing: border-box;
}

button {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  -webkit-appearance: none;
  -moz-appearance:    none;
  appearance:         none;
  border-radius:      0 !important;
  border:             none;
  outline:            none;
  box-shadow:         none;
  background:         transparent;
  font:               inherit;
  color:              inherit;
  text-align:         left;
  line-height:        normal;
}
button:focus,
button:focus-visible {
  outline:    none !important;
  box-shadow: none !important;
}
button:disabled {
  cursor: not-allowed;
}
</style>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Rajdhani:wght@500;600;700&family=Orbitron:wght@700;900&display=swap');

/* ── Tokens ── */
#dashboard {
  --cyan:        #00e5ff;
  --cyan-dim:    rgba(0, 229, 255, 0.07);
  --cyan-glow:   rgba(0, 229, 255, 0.2);
  --orange:      #ff6a00;
  --orange-dim:  rgba(255, 106, 0, 0.1);
  --orange-glow: rgba(255, 106, 0, 0.28);
  --dark:        #060810;
  --surface:     #0b0e1a;
  --surface2:    #0f1220;
  --border:      rgba(0, 229, 255, 0.1);
  --border-hot:  rgba(0, 229, 255, 0.32);
  --text:        #e0f4ff;
  --muted:       rgba(180, 220, 240, 0.42);
  --font-mono:   'Share Tech Mono', monospace;
  --font-hud:    'Rajdhani', sans-serif;
  --font-disp:   'Orbitron', sans-serif;

  position: relative;
  min-height: 100vh;
  background: var(--dark);
  color: var(--text);
  font-family: var(--font-hud);
}

/* ── Atmosphere ── */
.scanlines {
  position: fixed; inset: 0;
  pointer-events: none; z-index: 0;
  background: repeating-linear-gradient(
    to bottom,
    transparent 0, transparent 3px,
    rgba(0,0,0,0.07) 3px, rgba(0,0,0,0.07) 4px
  );
}
.noise {
  position: fixed; inset: 0;
  pointer-events: none; z-index: 0; opacity: 0.025;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  background-size: 256px;
}
.glow {
  position: fixed; border-radius: 50%;
  pointer-events: none; z-index: 0;
}
.glow-tl {
  top: -18%; left: -12%;
  width: 60vw; height: 60vw;
  max-width: 640px; max-height: 640px;
  background: radial-gradient(circle, rgba(0,229,255,0.09) 0%, transparent 65%);
}
.glow-br {
  bottom: -18%; right: -12%;
  width: 50vw; height: 50vw;
  max-width: 520px; max-height: 520px;
  background: radial-gradient(circle, rgba(255,106,0,0.07) 0%, transparent 65%);
}

/* ── Main layout ── */
.dash-inner {
  position: relative; z-index: 1;
  max-width: 1100px; margin: 0 auto;
  padding: 2rem 1.5rem 5rem;
  display: flex; flex-direction: column; gap: 3rem;
}

/* ── Welcome card ── */
.welcome-card {
  position: relative;
  border: 1px solid var(--border);
  background: var(--surface);
  overflow: hidden;
  animation: fadeUp 0.55s cubic-bezier(0.22,1,0.36,1) both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Status bar */
.status-bar {
  display: flex; align-items: center;
  justify-content: space-between;
  padding: 0.5rem 1.25rem;
  border-bottom: 1px solid var(--border);
  background: rgba(0,229,255,0.025);
}
.status-left { display: flex; align-items: center; gap: 0.5rem; }
.status-text {
  font-family: var(--font-mono);
  font-size: 0.8rem; letter-spacing: 0.15em;
  color: var(--cyan); opacity: 0.72;
}
.status-text.dim { color: var(--muted); }
.status-sep { color: var(--border-hot); font-size: 0.75rem; }
.pulse-dot {
  width: 6px; height: 6px; border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 6px var(--cyan);
  animation: pulse 2s ease-in-out infinite;
  flex-shrink: 0;
}
@keyframes pulse {
  0%,100% { opacity: 1; transform: scale(1); }
  50%      { opacity: 0.25; transform: scale(0.65); }
}

/* Card body: two-column */
.card-body {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 3rem;
  align-items: center;
  padding: 2.5rem 2rem 2.5rem;
}

/* Left column */
.card-left {
  display: flex; flex-direction: column; gap: 1.5rem;
  min-width: 0;
}
.eyebrow {
  font-family: var(--font-mono);
  font-size: 0.85rem; letter-spacing: 0.22em;
  color: var(--cyan); opacity: 0.65; margin: 0;
}
.card-title {
  font-family: var(--font-disp);
  font-size: clamp(3.5rem, 9vw, 6.5rem);
  font-weight: 900; line-height: 0.9;
  letter-spacing: -0.02em;
  color: var(--text); margin: 0;
}
.cursor-blink {
  color: var(--cyan);
  text-shadow: 0 0 16px var(--cyan-glow);
  animation: cblink 1.1s step-end infinite;
}
@keyframes cblink { 0%,100%{opacity:1} 50%{opacity:0} }

/* Fact chip */
.fact-chip {
  display: flex; align-items: flex-start; gap: 1rem;
  padding: 1rem 1.25rem;
  border: 1px solid var(--border);
  background: var(--surface2);
  max-width: 540px;
  position: relative;
}
.fact-chip::before {
  content: '';
  position: absolute; top: 0; left: 0;
  width: 2px; height: 100%;
  background: var(--cyan);
}
.fact-emoji { font-size: 1.35rem; line-height: 1; flex-shrink: 0; margin-top: 3px; }
.fact-content { display: flex; flex-direction: column; gap: 0.25rem; }
.fact-label {
  font-family: var(--font-mono);
  font-size: 0.78rem; letter-spacing: 0.2em;
  color: var(--cyan); opacity: 0.65;
}
.fact-text {
  font-size: 1.05rem; font-weight: 500;
  line-height: 1.65; color: var(--muted); margin: 0;
}

/* Right column */
.card-right {
  display: flex; flex-direction: column;
  align-items: flex-end; gap: 1.1rem;
  flex-shrink: 0; min-width: 200px;
}
.session-counter {
  display: flex; flex-direction: column;
  align-items: flex-end; gap: 0;
}
.session-word {
  font-family: var(--font-mono);
  font-size: 0.82rem; letter-spacing: 0.22em;
  color: var(--muted);
}
.session-num {
  font-family: var(--font-disp);
  font-size: 4.5rem; font-weight: 900; line-height: 1;
  color: var(--orange);
  text-shadow: 0 0 24px var(--orange-glow);
}
.session-of {
  font-family: var(--font-mono);
  font-size: 0.85rem; color: var(--muted);
  align-self: flex-end; margin-top: 2px;
}

/* Start button */
.start-btn {
  all: unset;
  box-sizing: border-box;
  display: inline-flex !important;
  align-items: center !important;
  gap: 0.75rem;
  font-family: var(--font-disp);
  font-size: 0.95rem;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  background: var(--orange) !important;
  color: #fff !important;
  padding: 0.9rem 1.6rem;
  cursor: pointer !important;
  border: none !important;
  border-radius: 0 !important;
  outline: none !important;
  box-shadow: 0 0 0 1px rgba(255,106,0,0.45) !important;
  transition: background 0.18s, transform 0.18s, box-shadow 0.18s;
  white-space: nowrap;
}
.start-btn:hover {
  background: #e55e00 !important;
  transform: translateY(-2px);
  box-shadow: 0 10px 36px var(--orange-glow), 0 0 0 1px rgba(255,106,0,0.6) !important;
}
.start-btn:active { transform: translateY(0); }
.start-btn svg { transition: transform 0.2s; flex-shrink: 0; }
.start-btn:hover svg { transform: translateX(4px); }

.btn-hint {
  font-family: var(--font-mono);
  font-size: 0.75rem; letter-spacing: 0.12em;
  color: var(--muted); margin: 0;
  text-align: right; text-transform: uppercase;
}

/* Corner brackets */
.cbracket {
  position: absolute;
  width: 14px; height: 14px;
  border-color: var(--border-hot);
  border-style: solid;
  pointer-events: none;
}
.cbracket.tl { top: 10px; left: 10px; border-width: 1px 0 0 1px; }
.cbracket.br { bottom: 10px; right: 10px; border-width: 0 1px 1px 0; }

.card-glow {
  position: absolute; inset: 0; pointer-events: none;
  background: radial-gradient(ellipse at 0% 0%, rgba(0,229,255,0.04) 0%, transparent 60%);
}

/* ── Grid section ── */
.grid-section {
  display: flex; flex-direction: column; gap: 1rem;
  animation: fadeUp 0.55s 0.12s cubic-bezier(0.22,1,0.36,1) both;
}
.section-header {
  display: flex; align-items: center; gap: 0.45rem;
  font-family: var(--font-mono);
  font-size: 0.67rem; letter-spacing: 0.18em; color: var(--muted);
}
.sh-dot {
  width: 5px; height: 5px; border-radius: 50%;
  background: var(--cyan);
  animation: pulse 1.8s ease-in-out infinite;
}
.sh-dot:nth-child(2) { animation-delay: 0.3s; }
.sh-dot:nth-child(3) { animation-delay: 0.6s; }
.sh-label { margin-left: 0.2rem; }

/* ── Light mode ── */
[data-theme="light"] #dashboard {
  --dark:       #e8eef8;
  --surface:    #dde5f5;
  --surface2:   #d4ddf0;
  --border:     rgba(0, 100, 180, 0.12);
  --border-hot: rgba(0, 100, 180, 0.3);
  --text:       #081828;
  --muted:      rgba(8, 24, 40, 0.5);
  --cyan:       #0077cc;
  --cyan-dim:   rgba(0, 119, 204, 0.08);
  --cyan-glow:  rgba(0, 119, 204, 0.2);
}
[data-theme="light"] .scanlines { display: none; }
[data-theme="light"] .glow-tl {
  background: radial-gradient(circle, rgba(0,119,204,0.07) 0%, transparent 65%);
}

/* ── Responsive ── */
@media (max-width: 640px) {
  .card-body {
    grid-template-columns: 1fr;
    gap: 2rem;
    padding: 1.75rem 1.25rem;
  }
  .card-right { align-items: flex-start; min-width: unset; }
  .session-counter { align-items: flex-start; }
  .btn-hint { text-align: left; }
}
</style>