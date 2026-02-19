<script setup>
  import Welcome from './Components/pages/Welcome.vue'
  import Layout from './Components/layout/Layout.vue'
  import Dashboard from './Components/pages/Dashboard.vue'
  import Workout from './Components/pages/Workout.vue'
  import Rules from './Components/Rules.vue'
  import Tips from './Components/Tips.vue'

  import { ref, computed, onMounted, watch } from 'vue'
  import { workoutProgram } from './utils'

  // Theme management
  const theme = ref('light')

  onMounted(() => {
    // Theme initialization
    const saved = localStorage.getItem('fanta-theme');
    if (saved) {
      theme.value = saved;
    } else {
      const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
      theme.value = prefersDark ? 'dark' : 'light';
    }
    document.documentElement.setAttribute('data-theme', theme.value);

    // Workout data initialization
    if (!localStorage) {return}
    if (localStorage.getItem('workouts')) {
      // only enter the if block if we find some data saved to the key workouts in localstroage database
      const savedData = JSON.parse(localStorage.getItem('workouts'))
      data.value = savedData
      selectedDisplay.value = 2 // if they have data, then we dont want them landing on the welcome screen every time they enter the app
    }
  })

  watch(theme, (newTheme) => {
    document.documentElement.setAttribute('data-theme', newTheme);
    localStorage.setItem('fanta-theme', newTheme);
  });

  function toggleTheme() {
    theme.value = theme.value === 'dark' ? 'light' : 'dark';
  }

  const defaultData = {}
  for (let workoutIdx in workoutProgram) {
    const workoutData = workoutProgram[workoutIdx]
    //create a for loop where we iterate over every workout
    defaultData[workoutIdx] = {} // initialize the workout data obj

    // nested loop to loop over every exercise within a workout, and initialize it's input value to an empty string
    for (let e of workoutData.workout) {
      defaultData[workoutIdx][e.name] = ''
    }
  }

  const selectedDisplay = ref(1)
  const previousDisplay = ref(1)
  const data = ref(defaultData) // {1....30: {exercise_name: '', .....}}
  const selectedWorkout = ref(-1)

  const isWorkoutComplete = computed(() => {
    const currWorkout = data.value?.[selectedWorkout.value]
    if (!currWorkout) { return false } // guard clause to exit function

    const isCompleteCheck = Object.values(currWorkout).every(ex => !!ex)
    console.log('ISCOMPLETE: ', isCompleteCheck)
    return isCompleteCheck
  })

  const firstIncompleteWorkoutIndex = computed(() => {
    const allWorkouts = data.value
    if (!allWorkouts) { return -1 }

    // loop over every key value pair, and check if the workout is complete or not
    for (const [index, workout] of Object.entries(allWorkouts)) {
      const isComplete = Object.values(workout).every(ex => !!ex)
      if (!isComplete) {
        return parseInt(index)
      }
    }
    return -1 // all are complete
  })

  function handleChangeDisplay(idx) {
    selectedDisplay.value = idx
  }

  // Used by nav buttons: records where we came from before going to Rules (4) or Tips (5)
  function navigateToInfoPage(idx) {
    previousDisplay.value = selectedDisplay.value
    selectedDisplay.value = idx
  }

  function handleSelectWorkout(idx) {
    selectedDisplay.value = 3
    selectedWorkout.value = idx
  }

  function handleSaveWorkout() {
    // save the current data snapshot to localstorage so that we can retrieve it next time
    localStorage.setItem('workouts', JSON.stringify(data.value))

    // show the dashboard
    selectedDisplay.value = 2

    // deselect a workout
    selectedWorkout.value = -1
  }

  function handleResetPlan() {
    selectedDisplay.value = 2
    selectedWorkout.value = -1
    data.value = defaultData
    localStorage.removeItem('workouts')
  }

</script>

<template>
  <div>
    <Layout :handleChangeDisplay="handleChangeDisplay" :navigateToInfoPage="navigateToInfoPage" :theme="theme" :toggleTheme="toggleTheme">
      <!-- PAGE 1 -->
      <Welcome :handleChangeDisplay="handleChangeDisplay" v-if="selectedDisplay == 1" />
      <!-- PAGE 2 -->
      <Dashboard :handleResetPlan="handleResetPlan" :firstIncompleteWorkoutIndex="firstIncompleteWorkoutIndex" :handleSelectWorkout="handleSelectWorkout" v-if="selectedDisplay == 2"/>
      <!-- PAGE 3 -->
      <Workout :handleSaveWorkout="handleSaveWorkout" :isWorkoutComplete="isWorkoutComplete" :data="data" :selectedWorkout="selectedWorkout" v-if="selectedDisplay == 3 && workoutProgram?.[selectedWorkout]"/>
      <!-- PAGE 4 -->
      <Rules :handleChangeDisplay="handleChangeDisplay" :previousDisplay="previousDisplay" v-if="selectedDisplay == 4" />
      <!-- PAGE 5 -->
      <Tips :handleChangeDisplay="handleChangeDisplay" :previousDisplay="previousDisplay" v-if="selectedDisplay == 5" />
    </Layout>
  </div>
</template>