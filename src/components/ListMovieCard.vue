<script setup>
import MovieCard from './MovieCard.vue'

const props = defineProps({
  profiles: Array,
  movies: Object,
  users: Object,
})

const usersByMovie = {} //stores new map where the users(items) were arranged by movie(unique mapKey). The current profiles data is not in a map form. The users and movies is in a map form ;)

const { users, profiles, movies } = props

for (const { favoriteMovieID, userID } of profiles) {
  const movieID = favoriteMovieID

  if (usersByMovie[movieID]) {
    //if an index already exist that represent the movie, we push the new userID inside the array we have that represents what user(s) liked the movie eg: with 5 being the newuserID {2: ["4", "5"]}
    usersByMovie[movieID].push(userID)
  } else {
    usersByMovie[movieID] = [userID] //the index, dont exit, so we instatiate a new index and add this user as the first person to like the movie  eg: {5: ["4"]}
  }
}
</script>

<template>
  <div>
    <MovieCard
      v-for="id in Object.keys(movies)"
      :key="id"
      :users="users"
      :usersWhoLikedMovie="usersByMovie[id]"
      :movieInfo="movies[id]"
    />
  </div>
</template>
