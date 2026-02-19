<script setup>
const props = defineProps({
  handleChangeDisplay: Function,
  navigateToInfoPage: Function,
  theme: String,
  toggleTheme: Function,
})
</script>

<template>
  <div class="layout-wrapper">
    <div class="grid-overlay" aria-hidden="true" />

    <header>
      <nav class="header-nav">
        <template v-if="props.navigateToInfoPage">
          <button class="nav-btn" @click="props.navigateToInfoPage(4)">Rules</button>
          <button class="nav-btn" @click="props.navigateToInfoPage(5)">Tips</button>
        </template>
      </nav>

      <h1 class="logo">TRAIN DAILY</h1>

      <div class="header-right">
        <button
          v-if="props.toggleTheme"
          class="theme-toggle"
          :class="props.theme"
          :aria-label="`Switch to ${props.theme === 'dark' ? 'light' : 'dark'} mode`"
          :title="`Switch to ${props.theme === 'dark' ? 'light' : 'dark'} mode`"
          @click="props.toggleTheme"
        >
          <span class="btn-grid" aria-hidden="true" />
          <span class="icon-wrap">
            <svg v-if="props.theme === 'light'" xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
              <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
            </svg>
            <svg v-else xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <circle cx="12" cy="12" r="5"/>
              <line x1="12" y1="1" x2="12" y2="3"/><line x1="12" y1="21" x2="12" y2="23"/>
              <line x1="4.22" y1="4.22" x2="5.64" y2="5.64"/><line x1="18.36" y1="18.36" x2="19.78" y2="19.78"/>
              <line x1="1" y1="12" x2="3" y2="12"/><line x1="21" y1="12" x2="23" y2="12"/>
              <line x1="4.22" y1="19.78" x2="5.64" y2="18.36"/><line x1="18.36" y1="5.64" x2="19.78" y2="4.22"/>
            </svg>
          </span>
        </button>
      </div>
    </header>

    <main>
      <slot />
    </main>

    <footer>
      <small>Created by</small>
      <a href="https://github.com/Wanjiru-Julian-wambui" target="_blank" rel="noopener noreferrer">
        <img alt="Arsh26 profile picture" src="https://avatars.githubusercontent.com/u/160774991?v=4" />
        <p>Arsh26</p>
        <i class="fa-brands fa-github"></i>
      </a>
    </footer>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@800;900&family=Barlow:wght@400;500&family=Bebas+Neue&family=DM+Sans:wght@400;500;600&display=swap');
</style>

<style scoped>
/* ── Tokens ── */
.layout-wrapper {
  --orange:       #ff6a00;
  --orange-hover: #e55e00;
  --orange-glow:  rgba(255, 106, 0, 0.25);
  --dark:         #0e0f0a;
  --border-col:   rgba(255, 255, 255, 0.07);
  --text:         #ffffff;
  --muted:        rgba(255, 255, 255, 0.42);
  --font-display: 'Barlow Condensed', sans-serif;
  --font-body:    'Barlow', sans-serif;
  --font-label:   'Bebas Neue', sans-serif;
}

.layout-wrapper {
  position: relative;
  min-height: 100vh;
  background: var(--dark);
  color: var(--text);
  font-family: var(--font-body);
  display: flex;
  flex-direction: column;
  overflow-x: hidden;
}

.grid-overlay {
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(var(--border-col) 1px, transparent 1px),
    linear-gradient(90deg, var(--border-col) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
  z-index: 0;
}

header {
  position: relative;
  z-index: 1;
  padding: 1rem 1.5rem;
  width: 100%;
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  align-items: center;
  gap: 1rem;
  border-bottom: 1px solid var(--border-col);
  box-sizing: border-box;
}

.header-nav {
  display: flex;
  gap: 1.5rem;
  justify-content: flex-start;
  align-items: center;
}

.header-right {
  display: flex;
  justify-content: flex-end;
  align-items: center;
}

/* ── Nav buttons ── */
.nav-btn {
  all: unset;
  box-sizing: border-box;
  position: relative;
  font-family: var(--font-display);
  font-size: 1rem;
  font-weight: 800;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--muted);
  cursor: pointer;
  padding: 0.35rem 0;
  transition: color 0.18s ease;
}
.nav-btn::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0;
  width: 100%; height: 2px;
  background: var(--orange);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.nav-btn:hover { color: var(--orange); }
.nav-btn:hover::after { transform: scaleX(1); }

/* ── Theme toggle — MUST override global border-radius: 0 reset ── */
.theme-toggle {
  all: unset;
  box-sizing: border-box;
  position: relative;
  border-radius: 50% !important;  /* circular — fights global reset */
  width: 44px;
  height: 44px;
  display: flex !important;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  overflow: hidden;
  flex-shrink: 0;
  transition: transform 0.18s ease, box-shadow 0.18s ease;
}

.btn-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(rgba(255,255,255,0.07) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.07) 1px, transparent 1px);
  background-size: 8px 8px;
  pointer-events: none;
  border-radius: 50%;
}

.icon-wrap {
  position: relative;
  z-index: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform 0.25s cubic-bezier(0.34, 1.56, 0.64, 1);
}

.theme-toggle.dark {
  background: #0e0f0a;
  color: #ff6a00;
  box-shadow: 0 0 0 1px rgba(255,106,0,0.35), 0 4px 20px rgba(255,106,0,0.15);
}
.theme-toggle.dark:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 0 1px rgba(255,106,0,0.6), 0 8px 28px rgba(255,106,0,0.3);
}

.theme-toggle.light {
  background: #f2f0eb;
  color: #ff6a00;
  box-shadow: 0 0 0 1px rgba(255,106,0,0.25), 0 4px 16px rgba(14,15,10,0.12);
}
.theme-toggle.light .btn-grid {
  background-image:
    linear-gradient(rgba(14,15,10,0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(14,15,10,0.06) 1px, transparent 1px);
  background-size: 8px 8px;
}
.theme-toggle.light:hover {
  transform: translateY(-2px);
  box-shadow: 0 0 0 1px rgba(255,106,0,0.5), 0 8px 24px rgba(255,106,0,0.2);
}
.theme-toggle:active { transform: translateY(0) scale(0.95); }
.theme-toggle:hover .icon-wrap { transform: rotate(20deg) scale(1.1); }

/* ── Logo ── */
@keyframes slideInLeft {
  from { opacity: 0; transform: translateX(-30px); }
  to   { opacity: 1; transform: translateX(0); }
}
@keyframes float {
  0%,100% { transform: translateY(0); }
  50%      { transform: translateY(-8px); }
}

.logo {
  font-family: var(--font-display);
  font-size: clamp(1.5rem, 5vw, 2rem);
  font-weight: 900;
  letter-spacing: 0.15em;
  color: var(--text);
  margin: 0;
  text-transform: uppercase;
  position: relative;
  animation: slideInLeft 0.6s cubic-bezier(0.22,1,0.36,1) forwards,
             float 3s ease-in-out 0.6s infinite;
}
.logo::after {
  content: '';
  position: absolute;
  bottom: -4px; left: 0;
  width: 100%; height: 3px;
  background: var(--orange);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.3s cubic-bezier(0.34,1.56,0.64,1);
}
.logo:hover::after { transform: scaleX(1); }

/* ── Main ── */
main {
  position: relative;
  z-index: 1;
  flex: 1;
  width: 100%;
  max-width: 1200px;
  margin: 0 auto;
  padding: 1rem;
}

/* ── Footer ── */
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}

footer {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  align-items: center;
  padding: 2rem 1rem 3rem;
  border-top: 1px solid var(--border-col);
  margin-top: 2rem;
}

footer small {
  font-family: var(--font-body);
  font-size: 0.8rem;
  color: var(--muted);
  letter-spacing: 0.05em;
  text-transform: uppercase;
  animation: fadeUp 0.5s cubic-bezier(0.22,1,0.36,1) 0.2s both,
             float 2.5s ease-in-out 0.7s infinite;
}

footer a {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding: 0.4rem 0.75rem 0.4rem 0.4rem;
  background: rgba(255,255,255,0.03);
  border: 1px solid var(--border-col);
  border-radius: 2rem;
  text-decoration: none;
  color: var(--text);
  transition: border-color 0.2s, background 0.2s, box-shadow 0.2s;
  animation: fadeUp 0.5s cubic-bezier(0.22,1,0.36,1) 0.35s both,
             float 2.8s ease-in-out 0.85s infinite;
}
footer a:hover {
  border-color: var(--orange);
  background: rgba(255,106,0,0.08);
  box-shadow: 0 4px 16px var(--orange-glow);
  animation-play-state: paused;
}
footer a img {
  width: 32px; height: 32px;
  border-radius: 50%;
  border: 2px solid var(--border-col);
  transition: border-color 0.2s;
}
footer a:hover img { border-color: var(--orange); }
footer a p {
  font-family: var(--font-body);
  font-size: 0.95rem; font-weight: 500;
  margin: 0; letter-spacing: 0.02em;
}
footer a i {
  font-size: 1.1rem;
  color: var(--muted);
  transition: color 0.2s;
}
footer a:hover i { color: var(--orange); }

/* ── Light mode ── */
[data-theme="light"] .layout-wrapper {
  --dark:       #f2f0eb;
  --border-col: rgba(0,0,0,0.07);
  --text:       #0e0f0a;
  --muted:      rgba(14,15,10,0.5);
}
[data-theme="light"] .grid-overlay {
  background-image:
    linear-gradient(rgba(0,0,0,0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.05) 1px, transparent 1px);
}
[data-theme="light"] footer a { background: rgba(14,15,10,0.03); }
[data-theme="light"] footer a:hover { background: rgba(255,106,0,0.08); }

/* ── Responsive ── */
@media (min-width: 640px) {
  header { padding: 1.25rem 2rem; }
  main   { padding: 1.5rem; }
  footer { padding: 2.5rem 1.5rem 3.5rem; }
}
</style>