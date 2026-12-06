<script setup>
const props = defineProps({
  profiles: Array,
  movies: Object,
  users: Object,
})
</script>

<template>
  <ol>
    <li v-for="profile in props.profiles" :key="profile.userID">
      <p>
        {{ props.users[profile.userID].name }}'s favorite movie is
        {{ props.movies[profile.favoriteMovieID].name }}.
      </p>
    </li>
  </ol>
</template>
