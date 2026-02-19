<script setup>
    // FIX 1: Don't destructure defineProps directly — destructured props lose Vue 3 reactivity.
    // Use props.x instead of const { x } = defineProps(...)
    const props = defineProps({
        handleCloseModal: Function,
        exerciseName:     String,
        description:      String,
        heroImage:        String,
        youtubeUrl:       String,
        accent:           { type: String, default: '#E8572A' }
    })
</script>

<template>
    <div class="portal-container">
        <div
            role="button"
            tabindex="0"
            @click="props.handleCloseModal"
            @keydown.enter="props.handleCloseModal"
            class="portal-underlay"
            aria-label="Close modal"
        />
        <!-- FIX 2: Use props.accent so the CSS variable stays reactive when accent prop changes -->
        <div class="portal-modal" :style="{ '--ex-accent': props.accent }">

            <div class="pm-hero" :style="{ '--hero-img': `url(${props.heroImage})` }">
                <div class="pm-hero-gradient" />
                <button class="pm-close-btn" @click="props.handleCloseModal" aria-label="Close">
                    <i class="fa-solid fa-xmark"></i>
                </button>
                <div class="pm-hero-bottom">
                    <div class="pm-accent-bar" />
                    <span class="pm-hero-tag">EXERCISE GUIDE</span>
                </div>
            </div>

            <div class="pm-body">
                <h2 class="pm-title">{{ props.exerciseName }}</h2>

                <div class="pm-description-block">
                    <div class="pm-block-header">
                        <i class="fa-solid fa-circle-dot pm-dot"></i>
                        <span class="pm-block-label">HOW TO PERFORM</span>
                    </div>
                    <p class="pm-description-text">{{ props.description }}</p>
                </div>

                <a
                    class="pm-yt-btn"
                    :href="props.youtubeUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                >
                    <span class="pm-yt-icon-wrap">
                        <i class="fa-brands fa-youtube"></i>
                    </span>
                    <span class="pm-yt-text">
                        <span class="pm-yt-label">Watch Demo</span>
                        <span class="pm-yt-sub">YouTube Tutorial</span>
                    </span>
                    <i class="fa-solid fa-arrow-up-right-from-square pm-yt-arrow"></i>
                </a>


                <button class="pm-dismiss" @click="props.handleCloseModal">
                    Dismiss <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

        </div>
    </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;600;800&family=JetBrains+Mono:wght@400;700&display=swap');

.portal-container {
    position: fixed;
    inset: 0;
    z-index: 1200;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    padding: 0 0 env(safe-area-inset-bottom, 0);
}

@media (min-width: 600px) {
    .portal-container {
        align-items: center;
        padding: 1.5rem;
    }
}

.portal-underlay {
    position: absolute;
    inset: 0;
    background: rgba(0,0,0,0.75);
    backdrop-filter: blur(8px);
    -webkit-backdrop-filter: blur(8px);
    cursor: pointer;
    border: none;
    z-index: 0;
}

.portal-modal {
    --ex-accent:    #E8572A;
    --pm-bg:        #111111;
    --pm-surface:   #191919;
    --pm-border-hi: rgba(255,255,255,0.14);
    --pm-text:      #F5F0E8;
    --pm-muted:     rgba(245,240,232,0.45);
    --pm-dim:       rgba(245,240,232,0.2);

    position: relative;
    z-index: 1;
    width: 100%;
    max-width: 520px;
    background: var(--pm-bg);
    border: 1px solid var(--pm-border-hi);
    border-radius: 12px 12px 0 0;
    overflow: hidden;
    box-shadow: 0 -4px 60px rgba(0,0,0,0.6), 0 0 0 1px rgba(255,255,255,0.04);
    animation: slideUp 0.3s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    font-family: 'Syne', sans-serif;
    color: var(--pm-text);
}

@media (min-width: 600px) {
    .portal-modal {
        border-radius: 12px;
        animation: popIn 0.28s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }
}

@keyframes slideUp {
    from { transform: translateY(100%); opacity: 0; }
    to   { transform: translateY(0);   opacity: 1; }
}
@keyframes popIn {
    from { transform: scale(0.93) translateY(16px); opacity: 0; }
    to   { transform: scale(1) translateY(0); opacity: 1; }
}

.pm-hero {
    position: relative;
    height: 200px;
    background: var(--hero-img) center/cover no-repeat;
    overflow: hidden;
}

.pm-hero-gradient {
    position: absolute;
    inset: 0;
    background: linear-gradient(to bottom, rgba(0,0,0,0.2) 0%, rgba(0,0,0,0.5) 60%, var(--pm-bg) 100%);
}

.pm-close-btn {
    position: absolute;
    top: 0.85rem;
    right: 0.85rem;
    z-index: 2;
    width: 32px;
    height: 32px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: rgba(0,0,0,0.55);
    border: 1px solid rgba(255,255,255,0.14);
    border-radius: 50%;
    color: rgba(255,255,255,0.8);
    font-size: 0.8rem;
    cursor: pointer;
    transition: background 0.18s, color 0.18s;
}
.pm-close-btn:hover {
    background: var(--ex-accent);
    color: #fff;
    border-color: transparent;
}

.pm-hero-bottom {
    position: absolute;
    bottom: 0; left: 0; right: 0;
    z-index: 2;
    display: flex;
    align-items: center;
    gap: 0.75rem;
    padding: 0.8rem 1.5rem;
}

.pm-accent-bar {
    width: 3px;
    height: 1.2rem;
    background: var(--ex-accent);
    border-radius: 2px;
    flex-shrink: 0;
}

.pm-hero-tag {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.6rem;
    font-weight: 700;
    letter-spacing: 0.24em;
    color: var(--ex-accent);
}

.pm-body {
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
    padding: 1.25rem 1.5rem 1.75rem;
}

.pm-title {
    font-family: 'Bebas Neue', sans-serif;
    font-size: clamp(2rem, 7vw, 2.8rem);
    letter-spacing: 0.04em;
    line-height: 1;
    color: var(--pm-text);
    margin: 0;
    text-transform: uppercase;
}

.pm-description-block {
    background: var(--pm-surface);
    border: 1px solid var(--pm-border-hi);
    border-left: 3px solid var(--ex-accent);
    border-radius: 4px;
    padding: 1rem 1.25rem;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
}

.pm-block-header {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.pm-dot { color: var(--ex-accent); font-size: 0.5rem; }

.pm-block-label {
    font-family: 'JetBrains Mono', monospace;
    font-size: 0.6rem;
    font-weight: 700;
    letter-spacing: 0.2em;
    color: var(--ex-accent);
}

.pm-description-text {
    font-size: 0.9rem;
    line-height: 1.7;
    color: var(--pm-muted);
    margin: 0;
    font-weight: 400;
}

.pm-yt-btn {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1rem 1.25rem;
    background: #FF0000;
    border-radius: 6px;
    text-decoration: none;
    color: #fff;
    transition: filter 0.18s ease, transform 0.15s ease;
    position: relative;
    overflow: hidden;
}
.pm-yt-btn::before {
    content: '';
    position: absolute;
    inset: 0;
    background: rgba(255,255,255,0.08);
    opacity: 0;
    transition: opacity 0.18s;
}
.pm-yt-btn:hover::before { opacity: 1; }
.pm-yt-btn:hover { transform: translateY(-1px); filter: brightness(1.08); }

.pm-yt-icon-wrap {
    width: 36px;
    height: 36px;
    background: rgba(255,255,255,0.2);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.1rem;
    flex-shrink: 0;
}

.pm-yt-text {
    display: flex;
    flex-direction: column;
    flex: 1;
    gap: 0.1rem;
}

.pm-yt-label { font-weight: 800; font-size: 0.9rem; letter-spacing: 0.04em; }
.pm-yt-sub  { font-size: 0.7rem; opacity: 0.75; font-weight: 400; }
.pm-yt-arrow { font-size: 0.75rem; opacity: 0.75; }

.pm-dismiss {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    align-self: flex-start;
    background: transparent;
    border: 1px solid var(--pm-border-hi);
    color: var(--pm-dim);
    font-family: 'Syne', sans-serif;
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    padding: 0.55rem 1.1rem;
    border-radius: 4px;
    cursor: pointer;
    transition: all 0.18s ease;
}
.pm-dismiss:hover {
    color: var(--pm-text);
    border-color: rgba(255,255,255,0.25);
    background: rgba(255,255,255,0.04);
}

[data-theme="light"] .portal-modal {
    --pm-bg:        #F5F0E8;
    --pm-surface:   #EDE8DF;
    --pm-border-hi: rgba(0,0,0,0.14);
    --pm-text:      #0A0A0A;
    --pm-muted:     rgba(10,10,10,0.55);
    --pm-dim:       rgba(10,10,10,0.3);
}
</style>