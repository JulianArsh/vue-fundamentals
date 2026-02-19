<script setup>
import { ref } from 'vue'

const props = defineProps({ handleChangeDisplay: Function, previousDisplay: Number })

const categories = [
  {
    label: 'Nutrition',
    code: 'NTR',
    icon: '⬡',
    accent: '#00e5ff',
    accentDim: 'rgba(0,229,255,0.1)',
    tips: [
      { icon: '◈', label: 'PROT', title: 'Hit Your Protein',   body: 'Eat 1.6–2.2g of protein per kg of bodyweight daily. Prioritise chicken, eggs, fish, beef, and Greek yoghurt.' },
      { icon: '◈', label: 'FUEL', title: 'Pre-Workout Meal',   body: 'Eat a carb + protein meal 60–90 minutes before training. Oats + protein shake or rice + chicken works great.' },
      { icon: '◈', label: 'H₂O',  title: 'Hydration',          body: 'Drink at least 2–3L of water daily. Even mild dehydration tanks your strength and focus.' },
    ],
  },
  {
    label: 'Recovery',
    code: 'RCV',
    icon: '⬡',
    accent: '#b980ff',
    accentDim: 'rgba(185,128,255,0.1)',
    tips: [
      { icon: '◈', label: 'SLP', title: 'Sleep Is Non-Negotiable', body: 'Aim for 7–9 hours per night. Growth hormone peaks during deep sleep — this is when you actually grow.' },
      { icon: '◈', label: 'MOV', title: 'Active Recovery',          body: 'On rest days, go for walks, stretch, or do light mobility work. Sitting still slows recovery.' },
      { icon: '◈', label: 'DOM', title: 'Manage Soreness',          body: 'DOMS peaks 24–48hrs after training. Keep moving, stay warm, and stay hydrated.' },
    ],
  },
  {
    label: 'Mindset',
    code: 'MND',
    icon: '⬡',
    accent: '#ff6a00',
    accentDim: 'rgba(255,106,0,0.1)',
    tips: [
      { icon: '◈', label: 'LOG', title: 'Track Everything',     body: 'Log your weights every session. If you\'re not tracking, you\'re guessing. Progress requires data.' },
      { icon: '◈', label: 'PRO', title: 'Focus on the Process', body: 'Stop chasing the result. Fall in love with showing up. The physique is a byproduct of consistent effort.' },
      { icon: '◈', label: 'MAX', title: 'Embrace Hard Sets',    body: 'The reps that count most are the last 2–3 before failure. Push close to the limit on your final set each exercise.' },
    ],
  },
]

const active = ref(0)
</script>

<template>
  <section id="tips-page">
    <div class="scanlines" aria-hidden="true" />
    <div class="noise"     aria-hidden="true" />
    <!-- Dynamic accent glow -->
    <div
      class="ambient-glow"
      :style="{ background: `radial-gradient(circle, ${categories[active].accentDim.replace('0.1','0.18')} 0%, transparent 65%)` }"
      aria-hidden="true"
    />
    <div class="corner-glow br" aria-hidden="true" />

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

      <!-- Header -->
      <header class="page-header">
        <div class="header-tag">
          <span class="tag-dot" /><span class="tag-dot" /><span class="tag-dot" />
          <span>PRO.KNOWLEDGE // LOADING</span>
        </div>
        <h1 class="page-title">
          TIPS &amp;<br/><em :style="{ color: categories[active].accent, textShadow: `0 0 30px ${categories[active].accentDim}` }">TRICKS</em>
        </h1>
        <p class="page-sub">The details that separate <span class="highlight">good</span> results from <span class="highlight">great</span> ones.</p>
      </header>

      <!-- Tab bar -->
      <div class="tab-bar" role="tablist">
        <button
          v-for="(cat, i) in categories"
          :key="cat.label"
          class="tab-btn"
          :class="{ active: active === i }"
          :style="active === i ? { '--acc': cat.accent } : {}"
          role="tab"
          :aria-selected="active === i"
          @click="active = i"
        >
          <span class="tab-code" :style="active === i ? { color: cat.accent } : {}">{{ cat.code }}</span>
          <span class="tab-sep">·</span>
          <span class="tab-label">{{ cat.label }}</span>
          <!-- active indicator bar -->
          <span v-if="active === i" class="tab-active-bar" :style="{ background: cat.accent }" />
        </button>
      </div>

      <!-- Tips grid -->
      <div class="tips-grid" :key="active" role="tabpanel">
        <div
          class="tip-card"
          v-for="(tip, i) in categories[active].tips"
          :key="tip.title"
          :style="{
            '--acc':     categories[active].accent,
            '--acc-dim': categories[active].accentDim,
            '--i':       i
          }"
        >
          <!-- HUD label row -->
          <div class="tip-header">
            <span class="tip-badge">{{ tip.label }}</span>
            <div class="tip-divider" />
            <span class="tip-icon">{{ tip.icon }}</span>
          </div>
          <!-- Title -->
          <h4 class="tip-title">{{ tip.title }}</h4>
          <!-- Body -->
          <p class="tip-text">{{ tip.body }}</p>

          <!-- Corner brackets -->
          <span class="bracket tl" aria-hidden="true" />
          <span class="bracket br" aria-hidden="true" />
          <!-- Accent strip -->
          <div class="tip-strip" aria-hidden="true" />
          <!-- Hover glow -->
          <div class="tip-glow"  aria-hidden="true" />
        </div>
      </div>

      <!-- Footer -->
      <div class="page-footer-label">
        <span class="tag-dot" />
        <span>MODULE.{{ categories[active].code }} // {{ categories[active].tips.length }} DIRECTIVES ACTIVE</span>
      </div>

    </div>
  </section>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Rajdhani:wght@500;600;700&family=Orbitron:wght@700;900&display=swap');

/* ── Tokens ── */
#tips-page {
  --cyan:        #00e5ff;
  --cyan-dim:    rgba(0, 229, 255, 0.08);
  --orange:      #ff6a00;
  --dark:        #060810;
  --surface:     #0b0e1a;
  --surface2:    #0f1220;
  --border:      rgba(0, 229, 255, 0.1);
  --border-hot:  rgba(0, 229, 255, 0.3);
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

/* ── Atmosphere ── */
.scanlines {
  position: fixed; inset: 0;
  background: repeating-linear-gradient(
    to bottom, transparent 0px, transparent 3px,
    rgba(0,0,0,0.08) 3px, rgba(0,0,0,0.08) 4px
  );
  pointer-events: none; z-index: 0;
}
.noise {
  position: fixed; inset: 0; opacity: 0.025;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  background-size: 256px; pointer-events: none; z-index: 0;
}
.ambient-glow {
  position: fixed; top: -10%; left: -10%;
  width: 70vw; height: 70vw;
  max-width: 700px; max-height: 700px;
  border-radius: 50%;
  pointer-events: none; z-index: 0;
  transition: background 0.5s ease;
}
.corner-glow.br {
  position: fixed; bottom: -20%; right: -15%;
  width: 45vw; height: 45vw;
  max-width: 500px; max-height: 500px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(185,128,255,0.06) 0%, transparent 65%);
  pointer-events: none; z-index: 0;
}

/* ── Layout ── */
.page-inner {
  position: relative; z-index: 1;
  max-width: 900px; margin: 0 auto;
  padding: 2rem 1.5rem 5rem;
  display: flex; flex-direction: column; gap: 2.5rem;
}

/* ── Back btn ── */
.back-btn {
  all: unset; box-sizing: border-box;
  display: inline-flex; align-items: center; gap: 0.6rem;
  font-family: var(--font-mono); font-size: 0.75rem;
  letter-spacing: 0.2em; color: var(--muted);
  cursor: pointer; transition: color 0.2s; width: fit-content;
}
.back-btn:hover { color: var(--cyan); }
.back-arrow {
  display: flex; align-items: center; justify-content: center;
  width: 26px; height: 26px;
  border: 1px solid var(--border); background: var(--surface);
  transition: border-color 0.2s, background 0.2s, transform 0.2s;
}
.back-btn:hover .back-arrow {
  border-color: var(--border-hot);
  background: var(--cyan-dim);
  transform: translateX(-3px);
}

/* ── Header ── */
.header-tag {
  display: flex; align-items: center; gap: 0.5rem;
  font-family: var(--font-mono); font-size: 0.7rem;
  letter-spacing: 0.18em; color: var(--cyan); opacity: 0.75;
}
.tag-dot {
  display: inline-block; width: 5px; height: 5px;
  border-radius: 50%; background: var(--cyan);
  animation: blink 1.8s ease-in-out infinite;
}
.tag-dot:nth-child(2) { animation-delay: 0.3s; }
.tag-dot:nth-child(3) { animation-delay: 0.6s; }
@keyframes blink {
  0%,100% { opacity: 1; } 50% { opacity: 0.25; }
}

.page-title {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 12vw, 7rem);
  font-weight: 900; line-height: 0.88;
  letter-spacing: -0.02em; text-transform: uppercase;
  color: var(--text); margin: 0.3rem 0 0;
  animation: slideIn 0.55s cubic-bezier(0.22,1,0.36,1) both;
}
.page-title em {
  font-style: normal;
  transition: color 0.4s, text-shadow 0.4s;
}

@keyframes slideIn {
  from { opacity: 0; transform: translateY(30px) skewY(1deg); }
  to   { opacity: 1; transform: translateY(0)     skewY(0); }
}

.page-sub {
  font-size: 0.95rem; font-weight: 500;
  color: var(--muted); margin: 0.4rem 0 0;
  letter-spacing: 0.03em;
}
.highlight { color: var(--orange); font-weight: 700; }

/* ── Tab bar ── */
.tab-bar {
  display: flex;
  gap: 0;
  border: 1px solid var(--border);
  width: fit-content;
  background: var(--surface);
  border-radius: 0;
}

.tab-btn {
  all: unset;
  box-sizing: border-box;
  position: relative;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-family: var(--font-hud);
  font-size: 0.9rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--muted);
  background: transparent;
  border-radius: 0 !important;
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  padding: 0.7rem 1.4rem;
  cursor: pointer;
  transition: color 0.2s, background 0.2s;
  overflow: hidden;
  border: none;
  outline: none;
  box-shadow: none;
}
.tab-btn + .tab-btn { border-left: 1px solid var(--border); }
.tab-btn.active { color: var(--acc); background: rgba(255,255,255,0.02); }
.tab-btn:not(.active):hover { color: var(--text); background: rgba(255,255,255,0.015); }
.tab-btn:focus { outline: none; box-shadow: none; }
.tab-btn:focus-visible { outline: none; box-shadow: none; }

.tab-code {
  font-family: var(--font-mono);
  font-size: 0.72rem; letter-spacing: 0.08em;
  color: var(--muted); transition: color 0.2s;
}
.tab-sep { color: var(--border-hot); font-size: 0.8rem; }
.tab-label { font-size: 0.88rem; }

.tab-active-bar {
  position: absolute; bottom: 0; left: 0;
  width: 100%; height: 2px;
  animation: barIn 0.3s cubic-bezier(0.34,1.56,0.64,1) both;
}
@keyframes barIn {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}

/* ── Tips grid ── */
.tips-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
}

/* ── Tip card ── */
.tip-card {
  position: relative;
  display: flex; flex-direction: column; gap: 0.85rem;
  padding: 1.75rem 1.5rem 2rem;
  background: var(--surface);
  overflow: hidden;
  animation: cardIn 0.4s cubic-bezier(0.22,1,0.36,1) both;
  animation-delay: calc(var(--i) * 0.08s);
  transition: background 0.25s;
  cursor: default;
}
.tip-card:hover { background: var(--surface2); }

@keyframes cardIn {
  from { opacity: 0; transform: translateY(18px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* HUD header row */
.tip-header {
  display: flex; align-items: center; gap: 0.65rem;
}
.tip-badge {
  font-family: var(--font-mono);
  font-size: 0.68rem; letter-spacing: 0.15em;
  color: var(--acc, var(--cyan));
  background: var(--acc-dim, var(--cyan-dim));
  border: 1px solid var(--acc, var(--cyan));
  opacity: 0.9;
  padding: 0.15rem 0.45rem;
  line-height: 1;
  transition: opacity 0.2s;
}
.tip-card:hover .tip-badge { opacity: 1; }
.tip-divider {
  flex: 1; height: 1px;
  background: var(--border);
}
.tip-icon {
  font-style: normal;
  color: var(--acc, var(--cyan));
  font-size: 1rem; opacity: 0.5;
  transition: opacity 0.2s;
}
.tip-card:hover .tip-icon { opacity: 1; }

.tip-title {
  font-family: var(--font-hud);
  font-size: 1.05rem; font-weight: 700;
  letter-spacing: 0.08em; text-transform: uppercase;
  color: var(--text); margin: 0;
}
.tip-text {
  font-size: 0.85rem; font-weight: 500;
  line-height: 1.75; color: var(--muted); margin: 0;
}

/* Corner brackets */
.bracket {
  position: absolute;
  width: 12px; height: 12px;
  border-color: var(--acc, var(--cyan));
  border-style: solid; opacity: 0;
  transition: opacity 0.25s;
}
.bracket.tl { top: 8px; left: 8px; border-width: 1px 0 0 1px; }
.bracket.br { bottom: 8px; right: 8px; border-width: 0 1px 1px 0; }
.tip-card:hover .bracket { opacity: 0.6; }

/* Left accent strip */
.tip-strip {
  position: absolute; top: 0; left: 0;
  width: 2px; height: 100%;
  background: var(--acc, var(--cyan));
  transform: scaleY(0); transform-origin: bottom;
  transition: transform 0.35s cubic-bezier(0.34,1.56,0.64,1);
}
.tip-card:hover .tip-strip { transform: scaleY(1); }

/* Hover glow */
.tip-glow {
  position: absolute; inset: 0;
  background: radial-gradient(ellipse at 0% 100%, var(--acc-dim, var(--cyan-dim)) 0%, transparent 60%);
  opacity: 0; transition: opacity 0.35s; pointer-events: none;
}
.tip-card:hover .tip-glow { opacity: 1; }

/* ── Footer label ── */
.page-footer-label {
  display: flex; align-items: center; gap: 0.6rem;
  font-family: var(--font-mono); font-size: 0.65rem;
  letter-spacing: 0.2em; color: var(--muted);
}

/* ── Light mode ── */
[data-theme="light"] #tips-page {
  --dark:       #e8eef8;
  --surface:    #dde5f5;
  --surface2:   #d4ddf0;
  --border:     rgba(0,100,180,0.12);
  --border-hot: rgba(0,100,180,0.3);
  --text:       #081828;
  --muted:      rgba(8,24,40,0.5);
  --cyan:       #0077cc;
  --cyan-dim:   rgba(0,119,204,0.08);
}
[data-theme="light"] .scanlines { display: none; }

/* ── Responsive ── */
@media (max-width: 640px) {
  .tips-grid { grid-template-columns: 1fr; }
  .page-title { font-size: clamp(3rem,16vw,4.5rem); }
  .tab-btn { padding: 0.6rem 0.9rem; font-size: 0.82rem; }
}
</style>