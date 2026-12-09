# TRAIN-DAILY

TRAIN-DAILY is a Vue 3 workout planner and progress tracker for a 30-session Push / Pull / Legs program. It guides you through each workout, lets you record exercise weights, and saves your progress in the browser so you can pick up where you left off.

![TRAIN-DAILY landing page](./src/assets/screenshot2.png)

![TRAIN-DAILY workout dashboard](./src/assets/screenshot.png)

**Live demo:** [Open TRAIN-DAILY](https://train-48pdz6xwb-wanjiru-julian-wambuis-projects.vercel.app/)

## Features

- A 30-session program that cycles through Push, Pull, and Legs days.
- Separate warmup and main-workout sections, with sets and reps shown for each exercise.
- Exercise guide dialogs with movement descriptions, imagery, and YouTube tutorial links.
- Weight entry for each main-workout exercise, with a completion state and dashboard session counter.
- A session grid that guides progress in order while allowing access to sessions up to the first incomplete session.
- Light and dark themes; the first visit follows the device color preference when available.
- Rules and training tips pages, a responsive layout, and a daily fitness fact on the dashboard.
- Browser-based persistence for workout progress and theme preference.

## Using the app

1. Open the welcome screen and continue to the dashboard.
2. Start the suggested session with **Initiate Session**, or select an available day from the 30-session grid. Later sessions remain locked until earlier sessions have been completed.
3. Review the warmup and main workout. Select an exercise's information button to read its guide and open its YouTube tutorial.
4. Enter a weight for every exercise in the main workout. Warmup exercises are displayed for reference and do not have editable weight fields.
5. Choose **Save & Exit** to save your current entries and return to the dashboard. This is available even when the workout is incomplete.
6. Once every main-workout weight field has a value, **Complete** becomes available. Completing the session saves it and updates the dashboard's suggested next session.

The dashboard's **Initiate Session** action opens the first incomplete session. The session grid also allows revisiting earlier sessions and opening the current first incomplete session.

## Progress and saved data

Workout entries are saved in the browser's `localStorage` under `workouts`; the theme preference is stored under `fanta-theme`. Data is local to the browser and site origin, is not synchronized to other devices, and may be lost if the browser's site data is cleared. No account or remote workout database is used.

The **Reset Plan** control is available after all 30 sessions have been marked complete. It clears the saved workout entries and starts the plan over; use it only if you intend to erase that browser's saved progress.

## Project structure

```text
.
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.vue                 # Application state, navigation, persistence, and theme
    ├── main.js                 # Creates and mounts the Vue application
    ├── fanta.css               # Base theme and global styles
    ├── style.css               # Additional global styles
    ├── Components/
    │   ├── layout/Layout.vue   # Shared page layout and navigation
    │   ├── pages/              # Welcome, dashboard, and workout views
    │   ├── Portal.vue          # Exercise information dialog
    │   ├── Grid.vue            # Workout-session grid and reset control
    │   ├── Rules.vue           # Program guidance
    │   └── Tips.vue            # Training tips
    ├── utils/index.js          # Workout data, exercise descriptions, and video links
    └── assets/                 # Screenshots and other static assets
```

### Updating the workout content

The session plan and exercise descriptions are maintained in `src/utils/index.js` (`workoutProgram` and `exerciseDescriptions`); exercise tutorial links are resolved by `youtubeLink`. The workout view also maps exercise names to images in `src/Components/pages/Workout.vue`. When changing an exercise name, update its related description, tutorial, and image entries as needed so the guide remains complete.

## Technology

- [Vue 3](https://vuejs.org/) with Composition API and Single-File Components
- [Vite](https://vite.dev/) for local development and production builds
- JavaScript ES modules and CSS

## Run locally

### Requirements

Use a Node.js version supported by the project: `^20.19.0` or `>=22.12.0`.

### Install and start

```bash
npm install
npm run dev
```

Vite prints a local development URL in the terminal.

### Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run build` | Create a production build in `dist/`. |
| `npm run preview` | Preview the production build locally. |

## Production build

Run `npm run build` to generate the static site in `dist/`. Deploy that directory with a static hosting provider; configure the provider to use the project's supported Node.js version when it runs the build.