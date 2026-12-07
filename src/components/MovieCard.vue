<script setup>
import UsersList from './UsersList.vue'

defineProps({
  users: Object,
  usersWhoLikedMovie: Array,
  movieInfo: Object,
})
</script>

<template>
  <div>
    <h2>{{ movieInfo.name }}</h2>

    <h3>Liked By:</h3>

    <UsersList :users-who-liked-movie="usersWhoLikedMovie" :users="users" />
  </div>
</template>
