<template>
  <header
    class="sticky top-0 z-40 bg-gradient-to-r from-blue-400 to-blue-500 shadow-md"
  >
    <nav
      class="container mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 py-4 px-4 sm:px-6 text-white"
    >
      <RouterLink :to="{ name: 'home' }" class="flex items-center gap-3">
        <i class="fa-solid fa-sun text-3xl text-yellow-300 drop-shadow-sm"></i>
        <p class="text-xl sm:text-2xl font-semibold text-white drop-shadow-sm">
          The Local Weather
        </p>
      </RouterLink>

      <div class="flex gap-4 items-center text-white text-xl">
        <i
          class="fa-solid fa-map-pin hover:text-green-300 transition cursor-pointer"
          @click="fetchCurrentLocationWeather"
          title="Use My Location"
        ></i>
      </div>

      <BaseModel :modelActive="modelActive" @close-model="toggleActive">
        <CurrentLocationWeather :weatherResult="locationWeather" />
      </BaseModel>
    </nav>
  </header>
</template>
<script setup>
import { ref } from 'vue';
import { RouterLink } from 'vue-router';
import BaseModel from './BaseModel.vue';
import CurrentLocationWeather from './CurrentLocationWeather.vue';

const modelActive = ref(false);
const locationWeather = ref(null);

const toggleActive = () => {
  modelActive.value = !modelActive.value;
};

const fetchCurrentLocationWeather = () => {
  toggleActive();
  navigator.geolocation.getCurrentPosition(async (position) => {
    const { latitude, longitude } = position.coords;
    try {
      const res = await fetch(
        `https://api.weatherapi.com/v1/current.json?key=b610a36e888e408980c90224251206&q=${latitude},${longitude}&aqi=yes`
      );
      const data = await res.json();
      locationWeather.value = data;
    } catch (err) {
      console.error('Error fetching weather:', err);
    }
  });
};
</script>
