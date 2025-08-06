<template>
  <div
    class="flex flex-col min-h-screen font-Roboto bg-gradient-to-br from-blue-300 via-blue-400 to-blue-500 text-white"
  >
    <Navbar />

    <main class="flex-grow container mx-auto max-w-screen-md px-4 py-6">
      <RouterView />
      <CurrentLocationWeather />
    </main>
  </div>
</template>

<script setup>
import { RouterView } from 'vue-router';
import Navbar from './components/Navbar.vue';
import CurrentLocationWeather from './components/CurrentLocationWeather.vue';
</script>
