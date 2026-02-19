<script setup>
    import { ref, computed } from 'vue'
    import Portal from '../Portal.vue'
    import { workoutProgram, exerciseDescriptions, youtubeLink } from '../../utils'

    const workoutType = ['Push', 'Pull', 'Legs']

    const workoutTheme = {
        Push: {
            accent:     '#E8572A',
            accentSoft: 'rgba(232,87,42,0.12)',
            accentGlow: 'rgba(232,87,42,0.25)',
            heroImg:    'https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=1200&q=80',
            label:      'PUSH',
        },
        Pull: {
            accent:     '#3B82F6',
            accentSoft: 'rgba(59,130,246,0.12)',
            accentGlow: 'rgba(59,130,246,0.25)',
            heroImg:    'https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=1200&q=80',
            label:      'PULL',
        },
        Legs: {
            accent:     '#22C55E',
            accentSoft: 'rgba(34,197,94,0.12)',
            accentGlow: 'rgba(34,197,94,0.25)',
            heroImg:    'https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=1200&q=80',
            label:      'LEGS',
        },
    }

    const exerciseImages = {
        "Barbell bench press":    "https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?w=600&q=80",
        "Incline dumbbell press": "https://images.unsplash.com/photo-1571019614242-c5c5dee9f50b?w=600&q=80",
        "Dumbbell chest flies":   "https://images.unsplash.com/photo-1583454110551-21f2fa2afe61?w=600&q=80",
        "Dips":                   "https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=600&q=80",
        "Pushups":                "https://images.unsplash.com/photo-1598971861713-54ad16a7e72e?w=600&q=80",
        "Lat pull down":          "https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=600&q=80",
        "Cable row":              "https://images.unsplash.com/photo-1571019613454-1cb2f99b2d8b?w=600&q=80",
        "Barbell squat":          "https://images.unsplash.com/photo-1517836357463-d25dfeac3438?w=600&q=80",
        "Leg press":              "https://images.unsplash.com/photo-1574680096145-d05b474e2155?w=600&q=80",
        "Hip thrust":             "https://images.unsplash.com/photo-1581122584612-713f89daa8eb?w=600&q=80",
        "Romanian deadlifts":     "https://images.unsplash.com/photo-1599058945522-28d584b6f0ff?w=600&q=80",
        "Bulgarian split squat":  "https://images.unsplash.com/photo-1434682881908-b43d0467b798?w=600&q=80",
        "Walking lunges":         "https://images.unsplash.com/photo-1526506118085-60ce8714f8c5?w=600&q=80",
        "Hamstring curl":         "https://images.unsplash.com/photo-1611672585731-fa10603fb9e0?w=600&q=80",
        "Calf raises":            "https://images.unsplash.com/photo-1549476464-37392f717541?w=600&q=80",
    }

    const fallbackImg = "https://images.unsplash.com/photo-1534438327276-14e5300c3a48?w=600&q=80"

    function getExerciseImage(name) {
        return exerciseImages[name] || fallbackImg
    }

    const props = defineProps({
        data:              Object,
        selectedWorkout:   Number,
        handleSaveWorkout: Function,
        isWorkoutComplete: Boolean
    })

    // FIX 1: Guard against undefined workout index before destructuring
    const programEntry = computed(() => workoutProgram[props.selectedWorkout] ?? { workout: [], warmup: [] })
    const workout = computed(() => programEntry.value.workout)
    const warmup  = computed(() => programEntry.value.warmup)

    const selectedExercise    = ref(null)
    const exerciseDescription = computed(() => exerciseDescriptions[selectedExercise.value] || '')
    const exerciseYoutubeUrl  = computed(() => selectedExercise.value ? (youtubeLink(selectedExercise.value) || '') : '')
    const exerciseHeroImage   = computed(() => selectedExercise.value ? getExerciseImage(selectedExercise.value) : fallbackImg)

    function handleCloseModal() {
        selectedExercise.value = null
    }

    const currentType = computed(() => workoutType[props.selectedWorkout % 3])
    const theme       = computed(() => workoutTheme[currentType.value])
    const dayLabel    = computed(() =>
        props.selectedWorkout < 9
            ? '0' + (props.selectedWorkout + 1)
            : String(props.selectedWorkout + 1)
    )

    // FIX 2: Safe accessor for v-model to prevent crash when data slot is undefined
    function getWorkoutData(exerciseName) {
        return props.data?.[props.selectedWorkout]?.[exerciseName] ?? ''
    }

    function setWorkoutData(exerciseName, value) {
        if (props.data?.[props.selectedWorkout] != null) {
            props.data[props.selectedWorkout][exerciseName] = value
        }
    }
</script>

<template>
    <div class="wc-root">

        <Portal
            v-if="selectedExercise"
            :handleCloseModal="handleCloseModal"
            :exerciseName="selectedExercise"
            :description="exerciseDescription"
            :heroImage="exerciseHeroImage"
            :youtubeUrl="exerciseYoutubeUrl"
            :accent="theme.accent"
        />

        <section
            id="workout-card"
            :style="{
                '--accent':      theme.accent,
                '--accent-soft': theme.accentSoft,
                '--accent-glow': theme.accentGlow,
            }"
        >
            <!-- Hero -->
            <div class="wc-hero" :style="{ '--hero': `url(${theme.heroImg})` }">
                <div class="wc-hero-overlay" />
                <div class="wc-hero-content">
                    <div class="wc-hero-eyebrow">
                        <span class="wc-day-chip">DAY {{ dayLabel }}</span>
                        <span class="wc-type-chip">{{ theme.label }}</span>
                    </div>
                    <h1 class="wc-hero-title">
                        {{ currentType }}<br/>
                        <span class="wc-hero-sub">Workout</span>
                    </h1>
                    <div class="wc-hero-rule" />
                </div>
            </div>

            <!-- Body -->
            <div class="wc-body">

                <!-- Warmup -->
                <div class="wc-section">
                    <div class="wc-section-label">
                        <span class="wc-section-tag">WARMUP</span>
                        <div class="wc-col-heads">
                            <span>SETS</span><span>REPS</span><span>WEIGHT</span>
                        </div>
                    </div>
                    <div class="wc-row-list">
                        <!-- FIX 3: warmup is now a computed ref, use warmup.value via template auto-unwrap -->
                        <div class="wc-row warmup-row" v-for="(w, idx) in warmup" :key="'wu-' + idx">
                            <div class="wc-row-name">
                                <img class="wc-row-thumb" :src="getExerciseImage(w.name)" :alt="w.name" loading="lazy" />
                                <span>{{ w.name }}</span>
                                <button class="wc-info-btn" @click="selectedExercise = w.name" :aria-label="'Info about ' + w.name">
                                    <i class="fa-regular fa-circle-question"></i>
                                </button>
                            </div>
                            <span class="wc-val">{{ w.sets }}</span>
                            <span class="wc-val">{{ w.reps }}</span>
                            <!-- FIX 4: disabled inputs show placeholder reliably with an explicit value="" -->
                            <input class="wc-weight" value="" placeholder="—" type="text" disabled />
                        </div>
                    </div>
                </div>

                <!-- Main workout -->
                <div class="wc-section wc-main-section">
                    <div class="wc-section-label">
                        <span class="wc-section-tag">MAIN WORKOUT</span>
                        <div class="wc-col-heads">
                            <span>SETS</span><span>REPS</span><span>WEIGHT</span>
                        </div>
                    </div>
                    <div class="wc-row-list">
                        <div class="wc-row" v-for="(w, idx) in workout" :key="'wo-' + idx">
                            <div class="wc-row-name">
                                <img class="wc-row-thumb" :src="getExerciseImage(w.name)" :alt="w.name" loading="lazy" />
                                <span class="wc-idx">{{ String(idx + 1).padStart(2, '0') }}</span>
                                <span>{{ w.name }}</span>
                                <button class="wc-info-btn" @click="selectedExercise = w.name" :aria-label="'Info about ' + w.name">
                                    <i class="fa-regular fa-circle-question"></i>
                                </button>
                            </div>
                            <span class="wc-val">{{ w.sets }}</span>
                            <span class="wc-val">{{ w.reps }}</span>
                            <!-- FIX 5: replaced direct v-model with safe getter/setter to prevent crash on undefined data slot -->
                            <input
                                :value="getWorkoutData(w.name)"
                                @input="setWorkoutData(w.name, $event.target.value)"
                                class="wc-weight"
                                placeholder="—"
                                type="text"
                            />
                        </div>
                    </div>
                </div>

                <!-- Actions -->
                <div class="wc-actions">
                    <button class="wc-btn-ghost" @click="handleSaveWorkout">
                        <i class="fa-solid fa-floppy-disk"></i> Save & Exit
                    </button>
                    <button class="wc-btn-solid" :disabled="!isWorkoutComplete" @click="handleSaveWorkout">
                        Complete <i class="fa-solid fa-flag-checkered"></i>
                    </button>
                </div>

            </div>
        </section>

    </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Syne:wght@400;600;800&family=JetBrains+Mono:wght@400;700&display=swap');

.wc-root {
    width: 100%;
    min-height: 100svh;
}

#workout-card {
    --bg:           #0A0A0A;
    --surface:      #111111;
    --surface-2:    #191919;
    --border:       rgba(255,255,255,0.06);
    --border-hi:    rgba(255,255,255,0.14);
    --text:         #F5F0E8;
    --muted:        rgba(245,240,232,0.38);
    --dim:          rgba(245,240,232,0.18);
    --accent:       #E8572A;
    --accent-soft:  rgba(232,87,42,0.12);
    --accent-glow:  rgba(232,87,42,0.25);
    --font-display: 'Bebas Neue', sans-serif;
    --font-body:    'Syne', sans-serif;
    --font-mono:    'JetBrains Mono', monospace;
    --radius:       4px;
    background: var(--bg);
    min-height: 100svh;
    color: var(--text);
    font-family: var(--font-body);
    display: flex;
    flex-direction: column;
    overflow: hidden;
}

.wc-hero {
    position: relative;
    height: 280px;
    background: var(--hero) center/cover no-repeat;
    flex-shrink: 0;
    overflow: hidden;
}
.wc-hero-overlay {
    position: absolute;
    inset: 0;
    background:
        linear-gradient(to top, #0A0A0A 0%, rgba(10,10,10,0.5) 60%, transparent 100%),
        linear-gradient(to right, rgba(10,10,10,0.7) 0%, transparent 70%);
}
.wc-hero-content {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    height: 100%;
    padding: 2rem 1.75rem 1.5rem;
    gap: 0.6rem;
}
.wc-hero-eyebrow { display: flex; align-items: center; gap: 0.6rem; }

.wc-day-chip {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    color: var(--muted);
    background: rgba(255,255,255,0.07);
    border: 1px solid var(--border-hi);
    padding: 0.25rem 0.65rem;
    border-radius: var(--radius);
}

/* FIX 6: Use CSS variables for accent-colored chip border instead of hardcoded orange */
.wc-type-chip {
    font-family: var(--font-mono);
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    color: var(--accent);
    background: var(--accent-soft);
    border: 1px solid var(--accent-glow);
    padding: 0.25rem 0.65rem;
    border-radius: var(--radius);
}
.wc-hero-title {
    font-family: var(--font-display);
    font-size: clamp(3.5rem, 12vw, 6rem);
    line-height: 0.9;
    color: var(--text);
    margin: 0;
    text-shadow: 0 4px 32px rgba(0,0,0,0.8);
}
.wc-hero-sub { color: var(--muted); }
.wc-hero-rule { width: 3rem; height: 3px; background: var(--accent); border-radius: 2px; }

.wc-body { flex: 1; display: flex; flex-direction: column; padding: 0 0 6rem; overflow-y: auto; }

.wc-section { border-bottom: 1px solid var(--border); }
.wc-main-section { border-top: 3px solid var(--accent); }

.wc-section-label {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0.8rem 1.5rem;
    background: var(--surface-2);
    border-bottom: 1px solid var(--border);
}
.wc-section-tag {
    font-family: var(--font-mono);
    font-size: 0.6rem;
    font-weight: 700;
    letter-spacing: 0.22em;
    color: var(--accent);
}
.wc-col-heads { display: flex; gap: 0.75rem; align-items: center; }
.wc-col-heads span {
    font-family: var(--font-mono);
    font-size: 0.55rem;
    font-weight: 700;
    letter-spacing: 0.18em;
    color: var(--dim);
    min-width: 2.75rem;
    text-align: center;
}
.wc-col-heads span:last-child { min-width: 5rem; }

.wc-row-list { display: flex; flex-direction: column; }

.wc-row {
    display: grid;
    grid-template-columns: 1fr 2.75rem 2.75rem 5rem;
    gap: 0.5rem 0.75rem;
    align-items: center;
    padding: 0.7rem 1.5rem;
    border-bottom: 1px solid var(--border);
    transition: background 0.2s ease;
}
.wc-row:last-child { border-bottom: none; }
.wc-row:hover { background: var(--surface-2); }
.wc-row:hover .wc-info-btn { opacity: 1; pointer-events: all; }
.wc-row:hover .wc-row-thumb { opacity: 1; border-color: var(--accent); }

.wc-row-name {
    display: flex;
    align-items: center;
    gap: 0.65rem;
    min-width: 0;
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--text);
    overflow: hidden;
}
.wc-row-name > span:not(.wc-idx) {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
.warmup-row .wc-row-name > span:not(.wc-idx) { color: var(--muted); }

.wc-row-thumb {
    width: 38px;
    height: 38px;
    object-fit: cover;
    border-radius: var(--radius);
    flex-shrink: 0;
    opacity: 0.78;
    border: 1px solid var(--border-hi);
    transition: opacity 0.2s ease, border-color 0.2s ease;
}

.wc-idx {
    font-family: var(--font-mono);
    font-size: 0.7rem;
    font-weight: 700;
    color: var(--accent);
    flex-shrink: 0;
    min-width: 1.4rem;
}

.wc-val {
    font-family: var(--font-mono);
    font-size: 1rem;
    font-weight: 700;
    color: var(--text);
    text-align: center;
}

.wc-weight {
    background: var(--surface-2);
    border: 1px solid var(--border-hi);
    color: var(--text);
    font-family: var(--font-mono);
    font-size: 0.9rem;
    font-weight: 700;
    padding: 0.45rem 0.6rem;
    border-radius: var(--radius);
    text-align: center;
    width: 100%;
    outline: none;
    transition: border-color 0.18s, background 0.18s, box-shadow 0.18s;
}
.wc-weight::placeholder { color: var(--dim); }
.wc-weight:not(:disabled):focus {
    border-color: var(--accent);
    background: var(--accent-soft);
    box-shadow: 0 0 0 3px var(--accent-glow);
}
.wc-weight:disabled { opacity: 0.3; cursor: not-allowed; }

.wc-info-btn {
    opacity: 0;
    pointer-events: none;
    background: none;
    border: none;
    padding: 0;
    color: var(--muted);
    font-size: 0.85rem;
    cursor: pointer;
    line-height: 1;
    transition: color 0.18s, opacity 0.18s;
    flex-shrink: 0;
}
.wc-info-btn:hover { color: var(--accent); }

.wc-actions {
    position: fixed;
    bottom: 0; left: 0; right: 0;
    z-index: 10;
    display: flex;
    gap: 0.75rem;
    padding: 1rem 1.5rem;
    background: rgba(10,10,10,0.92);
    backdrop-filter: blur(12px);
    border-top: 1px solid var(--border-hi);
}

.wc-btn-ghost,
.wc-btn-solid {
    flex: 1;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.55rem;
    font-family: var(--font-body);
    font-size: 0.85rem;
    font-weight: 800;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    padding: 0.85rem 1.25rem;
    border-radius: var(--radius);
    cursor: pointer;
    transition: all 0.18s ease;
}
.wc-btn-ghost {
    background: transparent;
    border: 1px solid var(--border-hi);
    color: var(--muted);
}
.wc-btn-ghost:hover { border-color: rgba(255,255,255,0.3); color: var(--text); }

.wc-btn-solid {
    background: var(--accent);
    border: 1px solid var(--accent);
    color: #fff;
    box-shadow: 0 4px 20px var(--accent-glow);
}
.wc-btn-solid:hover:not(:disabled) {
    filter: brightness(1.1);
    transform: translateY(-1px);
    box-shadow: 0 8px 28px var(--accent-glow);
}
.wc-btn-solid:disabled { opacity: 0.3; cursor: not-allowed; box-shadow: none; }

/* Light mode */
[data-theme="light"] #workout-card {
    --bg:        #F5F0E8;
    --surface:   #EDE8DF;
    --surface-2: #E3DDD4;
    --border:    rgba(0,0,0,0.07);
    --border-hi: rgba(0,0,0,0.14);
    --text:      #0A0A0A;
    --muted:     rgba(10,10,10,0.45);
    --dim:       rgba(10,10,10,0.25);
}
[data-theme="light"] .wc-actions { background: rgba(245,240,232,0.92); }
</style>