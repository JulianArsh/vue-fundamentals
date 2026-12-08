# TRAIN-DAILY

TRAIN-DAILY is a Vue 3 workout planner and progress tracker for a 30-session Push / Pull / Legs program. It guides you through each workout, lets you record exercise weights, and saves your progress in the browser so you can pick up where you left off.

![TRAIN-DAILY landing page](./src/assets/screenshot2.png)

![TRAIN-DAILY workout dashboard](./src/assets/screenshot.png)

**Live demo:** [Open TRAIN-DAILY](https://train-48pdz6xwb-wanjiru-julian-wambuis-projects.vercel.app/)

## Features

- A 30-session program that cycles through Push, Pull, and Legs days.
- Warmup and main-workout exercises with prescribed sets and reps.
- Exercise information with descriptions and relevant video links.
- Weight entry for each exercise, with workout completion tracking and a dashboard that points to the first incomplete session.
- Light and dark themes, including an option to follow the system theme on first visit.
- Rules and training tips pages, plus a responsive layout for smaller screens.
- Browser-based persistence for workout progress and theme preference.

## How it works

Start from the welcome page and open the dashboard to choose a session. Each workout presents its warmup and exercises; enter weights as you train and save the session to return to the dashboard. A session is considered complete when all of its main-workout weight fields have values. The dashboard identifies the first incomplete session so you can continue the program in order.

Workout progress is stored in `localStorage` under `workouts`. The selected theme is stored under `fanta-theme`. This means data remains in the current browser and is not synchronized between devices.

## Technology

- [Vue 3](https://vuejs.org/) with Composition API and Single-File Components
- [Vite](https://vite.dev/) for local development and production builds
- JavaScript ES modules
- CSS, including the project theme styles in `src/fanta.css`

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
    │   ├── Grid.vue            # Workout-session grid
    │   ├── Rules.vue           # Program guidance
    │   └── Tips.vue            # Training tips
    ├── utils/index.js          # Workout program data and exercise content
    └── assets/                 # Screenshots and other static assets
```

The workout plan and exercise-related content are maintained in `src/utils/index.js`. `src/App.vue` coordinates the current page, selected workout, weight data, completion state, and saved theme.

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