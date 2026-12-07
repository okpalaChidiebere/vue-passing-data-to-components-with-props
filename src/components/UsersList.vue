<script setup>
defineProps({
  users: Object,
  usersWhoLikedMovie: Array,
})
</script>

<template>
  <p v-if="!usersWhoLikedMovie || usersWhoLikedMovie.length === 0">
    None of the current users liked this movie.
  </p>

  <ul v-else>
    <li v-for="id in usersWhoLikedMovie" :key="id">
      <p>{{ users[id].name }}</p>
    </li>
  </ul>
</template>
