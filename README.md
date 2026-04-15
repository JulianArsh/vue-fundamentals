# 💪 TRAIN-DAILY v1.0 — 30-Day Workout Protocol

![Train-Daily Landing Page](./src/assets/screenshot2.png)

![Train-Daily Dashboard](./src/assets/screenshot.png)

> *Push your limits. Every rep counts.*

---
# 💪 Train-Daily Live Page: https://train-48pdz6xwb-wanjiru-julian-wambuis-projects.vercel.app/

## Overview

**TRAIN-DAILY** is a structured 30-session Push / Pull / Legs workout tracker built with **Vue 3**. It guides users through a complete training protocol with exercise descriptions, curated YouTube tutorials, and weight logging — all in a sleek dark-themed UI.

---

## Features

- 🗓️ **30 pre-programmed sessions** cycling through Push, Pull, and Legs days
- 🏋️ **Warmup + main workout** sections per session with sets, reps, and weight logging
- 📖 **Exercise guide modal** with descriptions and direct YouTube video links for every movement
- 💾 **Save & complete** workflow with workout progress persistence
- 🎨 **Per-workout-type theming** — orange for Push, blue for Pull, green for Legs
- 🌙 **Light / dark mode** support
- 📱 **Mobile-first** responsive layout

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Vue 3 (Composition API, `<script setup>`) |
| Styling | Scoped CSS with CSS custom properties |
| Fonts | Bebas Neue, Syne, JetBrains Mono |
| Icons | Font Awesome 6 |
| Images | Unsplash |

---

## Project Structure

```
src/
├── components/
│   ├── Workout.vue     # Main workout session view
│   └── Portal.vue          # Exercise detail modal (slide-up sheet)
└── utils/
    └── index.js            # Workout data, descriptions, YouTube links, helpers
```

---

## Key Files

### `index.js`
Central data store exporting:
- `workoutProgram` — all 30 sessions with warmup and workout arrays
- `exerciseDescriptions` — how-to text for every exercise
- `youtubeVideos` — curated direct YouTube links per exercise
- `exerciseImages` — Unsplash thumbnail map
- `gymHealthFacts` — rotating daily intel facts
- Helper functions: `getImg()`, `getBadgeClass()`, `getDotClass()`

### `Workout.vue`
Displays a single workout session. Accepts:
| Prop | Type | Description |
|------|------|-------------|
| `data` | `Object` | Reactive weight log keyed by session → exercise name |
| `selectedWorkout` | `Number` | Index (0–29) of the active session |
| `handleSaveWorkout` | `Function` | Called on save or complete |
| `isWorkoutComplete` | `Boolean` | Enables the Complete button when all weights are logged |

### `Portal.vue`
Exercise info modal. Accepts:
| Prop | Type | Description |
|------|------|-------------|
| `exerciseName` | `String` | Name of the selected exercise |
| `description` | `String` | How-to description text |
| `heroImage` | `String` | Unsplash image URL |
| `youtubeUrl` | `String` | Direct YouTube watch link |
| `accent` | `String` | Hex colour matching the current workout type |
| `handleCloseModal` | `Function` | Closes the modal |

---

## Workout Split

```
Day 01 → Push   Day 02 → Pull   Day 03 → Legs
Day 04 → Push   Day 05 → Pull   Day 06 → Legs
...repeating for 30 days
```

Each session includes **2 warmup exercises** and **5 main lifts**.

---

## Getting Started

```bash
# Install dependencies
npm install

# Run dev server
npm run dev

# Build for production
npm run build
```

---

## Notes

- Weight inputs are **per-session** and keyed to exercise names — ensure `data[sessionIndex]` is pre-initialised as an object before passing to `Workout`
- The `exerciseImages` map in `index.js` is the single source of truth — do not redefine it locally in components
- YouTube links use direct `watch?v=` URLs; any exercise not in the map falls back to a YouTube search

---

*TRAIN-DAILY v1.0 — SYS.ONLINE*
