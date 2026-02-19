<script setup>
import { workoutProgram } from '../utils'

defineProps({
  handleSelectWorkout: Function,
  firstIncompleteWorkoutIndex: Number,
  handleResetPlan: Function
})

const workoutTypes = ['Push', 'Pull', 'Legs']

const IMAGES = {
  // Push: bench press / chest pressing motion
  push: 'https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=500&q=80',
  // Pull: pull-up / back pulling movement  
  pull: 'https://images.unsplash.com/photo-1532029837206-abbe2b7620e3?w=500&q=80',
  // Legs: squat / leg day
  legs: 'https://images.unsplash.com/photo-1434608519344-49d77a699e1d?w=500&q=80',
}

function getImage(idx) {
  const type = idx % 3
  if (type === 0) return IMAGES.push
  if (type === 1) return IMAGES.pull
  return IMAGES.legs
}
</script>

<template>
  <div class="grid-outer">

    <!-- ── 30-session grid ── -->
    <section id="grid">
      <button
        v-for="(workout, workoutIdx) in Object.keys(workoutProgram)"
        :key="workoutIdx"
        :disabled="workoutIdx > 0 && workoutIdx > firstIncompleteWorkoutIndex"
        @click="() => handleSelectWorkout(workoutIdx)"
        class="plan-card"
        :class="{
          'push-card': workoutIdx % 3 === 0,
          'pull-card': workoutIdx % 3 === 1,
          'legs-card': workoutIdx % 3 === 2,
        }"
      >
        <!-- BG image: one per type, shared across all cards of that type -->
        <div
          class="card-img"
          :style="{ backgroundImage: `url(${getImage(workoutIdx)})` }"
          aria-hidden="true"
        />
        <div class="card-overlay" aria-hidden="true" />

        <div class="card-content">
          <div class="card-top">
            <span class="day-num">{{ workoutIdx < 9 ? '0' + (workoutIdx + 1) : workoutIdx + 1 }}</span>
            <i class="fa-solid fa-dumbbell      card-icon" v-if="workoutIdx % 3 === 0" />
            <i class="fa-solid fa-weight-hanging card-icon" v-if="workoutIdx % 3 === 1" />
            <i class="fa-solid fa-bolt          card-icon" v-if="workoutIdx % 3 === 2" />
          </div>
          <h3 class="workout-type">{{ workoutTypes[workoutIdx % 3] }}</h3>
        </div>

        <div class="accent-strip" aria-hidden="true" />
        <span class="mini-bracket"  aria-hidden="true" />
      </button>
    </section>

    <!-- ── Reset — below the grid, fixed width ── -->
    <div class="reset-row">
      <button
        class="reset-card"
        :disabled="firstIncompleteWorkoutIndex !== -1"
        @click="handleResetPlan"
      >
        <i class="fa-solid fa-rotate-left" />
        <span>RESET PLAN</span>
      </button>
    </div>

  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Share+Tech+Mono&family=Orbitron:wght@700;900&display=swap');

/* ── Tokens ── */
.grid-outer {
  --push:        #ff4d00;
  --push-glow:   rgba(255, 77,  0,   0.55);
  --pull:        #00e5ff;
  --pull-glow:   rgba(0,  229, 255, 0.55);
  --legs:        #b980ff;
  --legs-glow:   rgba(185,128, 255, 0.55);
  --orange:      #ff6a00;
  --orange-glow: rgba(255,106,  0,   0.35);
  --surface:     #0b0e1a;
  --border:      rgba(0, 229, 255, 0.1);
  --text:        #e0f4ff;
  --muted:       rgba(180, 220, 240, 0.5);
  --font-mono:   'Share Tech Mono', monospace;
  --font-disp:   'Orbitron', sans-serif;

  display: flex;
  flex-direction: column;
  animation: fadeUp 0.5s 0.1s cubic-bezier(0.22,1,0.36,1) both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

/* ── Grid ── */
#grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1px;
  background: var(--border);
  border: 1px solid var(--border);
  border-bottom: none;
}

/* ── Plan card ── */
.plan-card {
  all: unset;
  box-sizing: border-box;
  position: relative;
  display: flex !important;
  flex-direction: column;
  justify-content: flex-end;
  min-height: 140px;
  cursor: pointer;
  overflow: hidden;
  background: var(--surface);
}
.plan-card:disabled { opacity: 0.28; cursor: not-allowed; }

/* ── Background image ── */
.card-img {
  position: absolute; inset: 0;
  background-size: cover;
  background-position: center top;
  filter: saturate(0.5) brightness(0.5);
  transition: transform 0.5s cubic-bezier(0.22,1,0.36,1), filter 0.4s;
}
.plan-card:not(:disabled):hover .card-img {
  transform: scale(1.07);
  filter: saturate(0.75) brightness(0.45);
}

/* ── Gradient overlay ── */
.card-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(
    to top,
    rgba(6,8,16,0.95) 0%,
    rgba(6,8,16,0.5)  45%,
    rgba(6,8,16,0.1)  100%
  );
  transition: background 0.3s;
}
.push-card:not(:disabled):hover .card-overlay {
  background: linear-gradient(to top, rgba(255,77,0,0.6) 0%, rgba(6,8,16,0.2) 65%, transparent 100%);
}
.pull-card:not(:disabled):hover .card-overlay {
  background: linear-gradient(to top, rgba(0,229,255,0.4) 0%, rgba(6,8,16,0.2) 65%, transparent 100%);
}
.legs-card:not(:disabled):hover .card-overlay {
  background: linear-gradient(to top, rgba(185,128,255,0.45) 0%, rgba(6,8,16,0.2) 65%, transparent 100%);
}

/* ── Card content ── */
.card-content {
  position: relative; z-index: 1;
  padding: 0.9rem 0.85rem 1.1rem;
  display: flex; flex-direction: column; gap: 0.3rem;
}
.card-top {
  display: flex; align-items: center; justify-content: space-between;
}
.day-num {
  font-family: var(--font-mono);
  font-size: 0.65rem; letter-spacing: 0.1em; color: var(--muted);
}
.card-icon { font-size: 0.85rem; }
.push-card .card-icon { color: var(--push); }
.pull-card .card-icon { color: var(--pull); }
.legs-card .card-icon { color: var(--legs); }

.workout-type {
  font-family: var(--font-disp);
  font-size: clamp(0.85rem, 1.8vw, 1.2rem);
  font-weight: 700; letter-spacing: 0.06em;
  text-transform: uppercase; margin: 0;
  color: var(--text);
  text-shadow: 0 2px 10px rgba(0,0,0,0.9);
  transition: text-shadow 0.25s;
}
.push-card:not(:disabled):hover .workout-type { text-shadow: 0 0 22px var(--push-glow); }
.pull-card:not(:disabled):hover  .workout-type { text-shadow: 0 0 22px var(--pull-glow); }
.legs-card:not(:disabled):hover  .workout-type { text-shadow: 0 0 22px var(--legs-glow); }

/* ── Accent strip ── */
.accent-strip {
  position: absolute; bottom: 0; left: 0; right: 0;
  height: 2px; z-index: 2;
  transform: scaleX(0); transform-origin: left;
  transition: transform 0.35s cubic-bezier(0.34,1.56,0.64,1);
}
.push-card .accent-strip { background: var(--push); box-shadow: 0 0 8px var(--push-glow); }
.pull-card .accent-strip { background: var(--pull); box-shadow: 0 0 8px var(--pull-glow); }
.legs-card .accent-strip { background: var(--legs); box-shadow: 0 0 8px var(--legs-glow); }
.plan-card:not(:disabled):hover .accent-strip { transform: scaleX(1); }

/* ── Corner bracket ── */
.mini-bracket {
  position: absolute; top: 7px; right: 7px;
  width: 9px; height: 9px;
  border-style: solid; border-width: 1px 1px 0 0;
  opacity: 0; z-index: 2;
  transition: opacity 0.25s;
}
.push-card .mini-bracket { border-color: var(--push); }
.pull-card .mini-bracket { border-color: var(--pull); }
.legs-card .mini-bracket { border-color: var(--legs); }
.plan-card:not(:disabled):hover .mini-bracket { opacity: 0.85; }

/* ── Reset row ── */
.reset-row {
  border: 1px solid var(--border);
  display: flex;
  background: var(--surface);
}

.reset-card {
  all: unset;
  box-sizing: border-box;
  display: inline-flex !important;
  align-items: center;
  gap: 0.6rem;
  width: 160px;
  min-height: 54px;
  padding: 0 1.25rem;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  border-right: 1px solid var(--border);
  transition: background 0.2s;
}
.reset-card::after {
  content: '';
  position: absolute; bottom: 0; left: 0; right: 0; height: 2px;
  background: var(--orange); box-shadow: 0 0 8px var(--orange-glow);
  transform: scaleX(0); transform-origin: left;
  transition: transform 0.35s cubic-bezier(0.34,1.56,0.64,1);
}
.reset-card:not(:disabled):hover { background: rgba(255,106,0,0.07); }
.reset-card:not(:disabled):hover::after { transform: scaleX(1); }
.reset-card:disabled { opacity: 0.28; cursor: not-allowed; }
.reset-card i {
  font-size: 0.9rem; color: var(--orange); opacity: 0.8;
  transition: opacity 0.2s, transform 0.35s cubic-bezier(0.34,1.56,0.64,1);
}
.reset-card:not(:disabled):hover i { opacity: 1; transform: rotate(-45deg); }
.reset-card span {
  font-family: var(--font-disp);
  font-size: 0.55rem; font-weight: 700;
  letter-spacing: 0.18em; text-transform: uppercase;
  color: var(--muted);
}

/* ── Light mode ── */
[data-theme="light"] .grid-outer {
  --surface:     #dde5f5;
  --border:      rgba(0, 100, 180, 0.15);
  --text:        #f0f8ff;
  --muted:       rgba(8, 24, 40, 0.6);
  --orange:      #d94f00;
  --orange-glow: rgba(217,79,0,0.35);
  --push:        #cc3d00;
  --push-glow:   rgba(204,61,0,0.45);
  --pull:        #0077bb;
  --pull-glow:   rgba(0,119,187,0.45);
  --legs:        #7c3aed;
  --legs-glow:   rgba(124,58,237,0.45);
}
[data-theme="light"] .reset-card span { color: rgba(8,24,40,0.65); }
[data-theme="light"] .reset-card i    { color: var(--orange); }
[data-theme="light"] .reset-card:not(:disabled):hover { background: rgba(217,79,0,0.08); }

/* ── Responsive ── */
@media (min-width: 540px)  {
  #grid { grid-template-columns: repeat(4, 1fr); }
  .plan-card { min-height: 148px; }
}
@media (min-width: 768px)  {
  #grid { grid-template-columns: repeat(5, 1fr); }
  .plan-card { min-height: 155px; }
}
@media (min-width: 1024px) {
  #grid { grid-template-columns: repeat(6, 1fr); }
  .plan-card { min-height: 165px; }
  .reset-card { width: 180px; }
}
</style>