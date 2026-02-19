<script setup>
const props = defineProps({ handleChangeDisplay: Function, previousDisplay: Number })

const rules = [
  { number: '01', title: 'Progressive Overload',      body: 'Increase weight, reps, or sets each week. If it feels easy, push harder. Log your weights every session so you can track progress.' },
  { number: '02', title: 'Full Range of Motion',      body: 'Never half-rep. Lower the weight if you need to — a complete rep beats a heavy cheat every time. Quality over ego.' },
  { number: '03', title: 'Rest Between Sets',         body: 'Take 60–90 seconds for isolation work, 2–3 minutes for compound lifts (squat, bench, deadlift). Don\'t rush recovery.' },
  { number: '04', title: 'Warm Up Every Session',     body: 'Never skip the warmup. It prepares your joints, activates the target muscles, and reduces injury risk significantly.' },
  { number: '05', title: 'Mind-Muscle Connection',    body: 'Feel the muscle you\'re training contract and stretch. Slow the eccentric (lowering) phase down — 2–3 seconds minimum.' },
  { number: '06', title: 'Consistency Beats Perfection', body: 'A mediocre workout you actually do is worth more than a perfect workout you skip. Show up. Every. Single. Time.' },
]
</script>

<template>
  <section id="rules-page">
    <!-- Scanline overlay -->
    <div class="scanlines" aria-hidden="true" />
    <!-- Noise texture -->
    <div class="noise" aria-hidden="true" />
    <!-- Corner glow -->
    <div class="corner-glow tl" aria-hidden="true" />
    <div class="corner-glow br" aria-hidden="true" />
    <!-- Horizontal beam -->
    <div class="beam" aria-hidden="true" />

    <div class="page-inner">

      <!-- Back -->
      <button class="back-btn" @click="props.handleChangeDisplay(props.previousDisplay ?? 2)">
        <span class="back-arrow">
          <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24"
            fill="none" stroke="currentColor" stroke-width="3"
            stroke-linecap="round" stroke-linejoin="round">
            <path d="M19 12H5M12 5l-7 7 7 7"/>
          </svg>
        </span>
        <span>BACK</span>
      </button>

      <!-- Hero header -->
      <header class="page-header">
        <div class="header-tag">
          <span class="tag-dot" /><span class="tag-dot" /><span class="tag-dot" />
          <span class="tag-text">30-DAY PROTOCOL // ACTIVE</span>
        </div>
        <h1 class="page-title">THE<br/><em>RULES</em></h1>
        <p class="page-sub">Commit to these principles every session. <span class="highlight">No exceptions.</span></p>
      </header>

      <!-- Cards -->
      <ol class="cards-grid">
        <li
          class="rule-card"
          v-for="rule in rules"
          :key="rule.number"
          :style="{ '--i': parseInt(rule.number) }"
        >
          <!-- Top row: number + title -->
          <div class="card-top">
            <span class="card-num">{{ rule.number }}</span>
            <div class="card-divider" />
            <h3 class="card-title">{{ rule.title }}</h3>
          </div>
          <!-- Body text -->
          <p class="card-text">{{ rule.body }}</p>
          <!-- Corner bracket decoration -->
          <span class="bracket tl" aria-hidden="true" />
          <span class="bracket br" aria-hidden="true" />
          <!-- Hover glow layer -->
          <div class="card-glow" aria-hidden="true" />
        </li>
      </ol>

      <!-- Footer label -->
      <div class="page-footer-label">
        <span class="tag-dot" />
        <span>SYS.RULES.LOADED — {{ rules.length }} DIRECTIVES</span>
      </div>

    </div>
  </section>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Rajdhani:wght@500;600;700&family=Orbitron:wght@700;900&display=swap');

/* ── Tokens ── */
#rules-page {
  --cyan:        #00e5ff;
  --cyan-dim:    rgba(0, 229, 255, 0.08);
  --cyan-glow:   rgba(0, 229, 255, 0.18);
  --orange:      #ff6a00;
  --orange-glow: rgba(255, 106, 0, 0.2);
  --dark:        #060810;
  --surface:     #0b0e1a;
  --surface2:    #0f1220;
  --border:      rgba(0, 229, 255, 0.12);
  --border-hot:  rgba(0, 229, 255, 0.35);
  --text:        #e0f4ff;
  --muted:       rgba(180, 220, 240, 0.4);
  --font-mono:   'Share Tech Mono', monospace;
  --font-hud:    'Rajdhani', sans-serif;
  --font-display:'Orbitron', sans-serif;

  position: relative;
  min-height: 100svh;
  background: var(--dark);
  color: var(--text);
  font-family: var(--font-hud);
  overflow: hidden;
}

/* ── Atmospheric effects ── */
.scanlines {
  position: fixed;
  inset: 0;
  background: repeating-linear-gradient(
    to bottom,
    transparent 0px,
    transparent 3px,
    rgba(0, 0, 0, 0.08) 3px,
    rgba(0, 0, 0, 0.08) 4px
  );
  pointer-events: none;
  z-index: 0;
}

.noise {
  position: fixed;
  inset: 0;
  opacity: 0.025;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  background-size: 256px;
  pointer-events: none;
  z-index: 0;
}

.corner-glow {
  position: fixed;
  width: 50vw;
  height: 50vw;
  max-width: 600px;
  max-height: 600px;
  border-radius: 50%;
  pointer-events: none;
  z-index: 0;
}
.corner-glow.tl {
  top: -20%;
  left: -15%;
  background: radial-gradient(circle, rgba(0,229,255,0.1) 0%, transparent 65%);
}
.corner-glow.br {
  bottom: -20%;
  right: -15%;
  background: radial-gradient(circle, rgba(255,106,0,0.08) 0%, transparent 65%);
}

.beam {
  position: fixed;
  top: 42%;
  left: 0;
  width: 100%;
  height: 1px;
  background: linear-gradient(90deg, transparent 0%, var(--cyan) 30%, transparent 70%);
  opacity: 0.04;
  pointer-events: none;
  z-index: 0;
}

/* ── Layout ── */
.page-inner {
  position: relative;
  z-index: 1;
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1.5rem 5rem;
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

/* ── Back btn ── */
.back-btn {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-mono);
  font-size: 0.75rem;
  letter-spacing: 0.2em;
  color: var(--muted);
  cursor: pointer;
  transition: color 0.2s;
  width: fit-content;
}
.back-btn:hover { color: var(--cyan); }
.back-arrow {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border: 1px solid var(--border);
  background: var(--surface);
  transition: border-color 0.2s, background 0.2s, transform 0.2s;
}
.back-btn:hover .back-arrow {
  border-color: var(--border-hot);
  background: var(--cyan-dim);
  transform: translateX(-3px);
}

/* ── Header ── */
.header-tag {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-mono);
  font-size: 0.7rem;
  letter-spacing: 0.18em;
  color: var(--cyan);
  opacity: 0.75;
}
.tag-dot {
  display: inline-block;
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--cyan);
  animation: blink 1.8s ease-in-out infinite;
}
.tag-dot:nth-child(2) { animation-delay: 0.3s; }
.tag-dot:nth-child(3) { animation-delay: 0.6s; }
@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.25; }
}

.page-title {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 12vw, 7rem);
  font-weight: 900;
  line-height: 0.88;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  color: var(--text);
  margin: 0.3rem 0 0;
  animation: slideIn 0.55s cubic-bezier(0.22,1,0.36,1) both;
}
.page-title em {
  font-style: normal;
  color: var(--cyan);
  text-shadow: 0 0 30px var(--cyan-glow), 0 0 60px rgba(0,229,255,0.08);
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(30px) skewY(1deg); }
  to   { opacity: 1; transform: translateY(0) skewY(0); }
}

.page-sub {
  font-family: var(--font-hud);
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--muted);
  margin: 0.4rem 0 0;
  letter-spacing: 0.03em;
}
.highlight {
  color: var(--orange);
  font-weight: 700;
}

/* ── Cards grid ── */
.cards-grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
}

/* ── Single card ── */
.rule-card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1.75rem 1.5rem 2rem;
  background: var(--surface);
  overflow: hidden;
  animation: cardIn 0.5s cubic-bezier(0.22,1,0.36,1) both;
  animation-delay: calc(var(--i) * 0.06s);
  transition: background 0.25s;
  cursor: default;
}
.rule-card:hover {
  background: var(--surface2);
}

@keyframes cardIn {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* Top row */
.card-top {
  display: flex;
  align-items: center;
  gap: 1rem;
}
.card-num {
  font-family: var(--font-display);
  font-size: 1.75rem;
  font-weight: 900;
  color: var(--cyan);
  opacity: 0.85;
  line-height: 1;
  letter-spacing: 0.05em;
  transition: opacity 0.2s;
  text-shadow: 0 0 16px var(--cyan-glow);
}
.rule-card:hover .card-num { opacity: 1; }

.card-divider {
  flex-shrink: 0;
  width: 1px;
  height: 28px;
  background: var(--border-hot);
}

.card-title {
  font-family: var(--font-hud);
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text);
  margin: 0;
  line-height: 1.25;
}

/* Body */
.card-text {
  font-family: var(--font-hud);
  font-size: 0.85rem;
  font-weight: 500;
  line-height: 1.75;
  color: var(--muted);
  margin: 0;
}

/* Bracket corners */
.bracket {
  position: absolute;
  width: 12px;
  height: 12px;
  border-color: var(--border-hot);
  border-style: solid;
  opacity: 0;
  transition: opacity 0.25s;
}
.bracket.tl { top: 8px; left: 8px; border-width: 1px 0 0 1px; }
.bracket.br { bottom: 8px; right: 8px; border-width: 0 1px 1px 0; }
.rule-card:hover .bracket { opacity: 1; }

/* Hover glow */
.card-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(ellipse at 0% 0%, var(--cyan-dim) 0%, transparent 60%);
  opacity: 0;
  transition: opacity 0.35s;
  pointer-events: none;
}
.rule-card:hover .card-glow { opacity: 1; }

/* ── Footer label ── */
.page-footer-label {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-family: var(--font-mono);
  font-size: 0.65rem;
  letter-spacing: 0.2em;
  color: var(--muted);
}

/* ── Light mode ── */
[data-theme="light"] #rules-page {
  --dark:     #e8eef8;
  --surface:  #dde5f5;
  --surface2: #d4ddf0;
  --border:   rgba(0, 100, 180, 0.12);
  --border-hot: rgba(0, 100, 180, 0.3);
  --text:     #081828;
  --muted:    rgba(8, 24, 40, 0.5);
  --cyan:     #0077cc;
  --cyan-dim: rgba(0, 119, 204, 0.08);
  --cyan-glow:rgba(0, 119, 204, 0.2);
}
[data-theme="light"] .scanlines { display: none; }

/* ── Responsive ── */
@media (max-width: 560px) {
  .cards-grid { grid-template-columns: 1fr; }
  .page-title { font-size: clamp(3rem, 16vw, 4.5rem); }
}
</style>