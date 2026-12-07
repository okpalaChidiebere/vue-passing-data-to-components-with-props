<script setup>
import logo from './assets/logo.svg'
import ListMovieCard from './components/ListMovieCard.vue'

const profiles = [
  {
    id: 1,
    userID: '1',
    favoriteMovieID: '1',
  },
  {
    id: 2,
    userID: '2',
    favoriteMovieID: '1',
  },
  {
    id: 3,
    userID: '4',
    favoriteMovieID: '5',
  },
  {
    id: 4,
    userID: '5',
    favoriteMovieID: '2',
  },
  {
    id: 5,
    userID: '3',
    favoriteMovieID: '5',
  },
  {
    id: 6,
    userID: '6',
    favoriteMovieID: '4',
  },
]

const users = {
  1: { name: 'Jane Cruz' },
  2: { name: 'Chris Smith' },
  3: { name: 'John Doe' },
  4: { name: 'Sarah Johnson' },
  5: { name: 'Michael Brown' },
  6: { name: 'Christy Wilson' },
}

const movies = {
  1: { name: 'Planet Earth 1' },
  2: { name: 'Interstellar' },
  3: { name: 'Titanic' },
  4: { name: 'The Matrix' },
  5: { name: 'Inception' },
}
const usersByMovie = {}

profiles.forEach((profile) => {
  const movieID = profile.favoriteMovieID

  if (usersByMovie[movieID]) {
    usersByMovie[movieID].push(profile.userID)
  } else {
    usersByMovie[movieID] = [profile.userID]
  }
})
</script>

<template>
  <div class="App">
    <header class="App-header">
      <img :src="logo" class="App-logo" alt="logo" />

      <h1 class="App-title">Vue - Coding Practice</h1>
    </header>

    <h2>How Popular is Your Favorite Movie?</h2>

    <!-- The colon (:) shorthand can be written as v-bind-->
    <!-- <ListMovieCard :profiles="profiles" :movies="movies" :users="users" /> -->

    <ListMovieCard v-bind:profiles="profiles" v-bind:movies="movies" v-bind:users="users" />
  </div>
</template>

<!-- for in-styles -->

<style scoped>
.App {
  font-family: sans-serif;
  text-align: center;
}

.App-header {
  background-color: #222;
  padding: 20px;
  color: white;
}

.App-logo {
  height: 80px;
}

.App-title {
  font-size: 1.5em;
}
</style>
