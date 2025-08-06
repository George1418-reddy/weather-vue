<template>
  <div class="pt-4 mb-8 relative">
    <input
      type="text"
      v-model="searchQuery"
      @input="getSearchResults"
      placeholder="Search for a city or state"
      class="py-2 px-1 w-full bg-transparent border-b focus:border-blue-400 focus:outline-none focus:shadow-[0px_1px_0_0_#004E71]"
    />
  </div>
  <div
    v-if="weatherResult"
    class="mt-6 p-4 sm:p-6 max-w-md mx-auto rounded-2xl shadow-lg bg-gradient-to-br from-blue-500 to-blue-700 text-white"
  >
    <div class="flex items-center justify-between mb-4">
      <div>
        <h2 class="text-xl sm:text-2xl font-bold">
          {{ weatherResult.location.name }}, {{ weatherResult.location.region }}
        </h2>
        <p class="text-4xl sm:text-5xl font-semibold">
          {{ weatherResult.location.country }}
        </p>
        <p class="text-base sm:text-lg">
          Local Time: {{ weatherResult.location.localtime }}
        </p>
      </div>
      <img
        :src="'https:' + weatherResult.current.condition.icon"
        :alt="weatherResult.current.condition.text"
        class="w-16 h-16"
      />
    </div>

    <div class="mb-2">
      <p class="text-5xl font-semibold">{{ weatherResult.current.temp_c }}°C</p>
      <p class="text-lg">{{ weatherResult.current.condition.text }}</p>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 mt-4 text-sm">
      <p>
        <span class="font-medium">Feels Like:</span>
        {{ weatherResult.current.feelslike_c }}°C
      </p>
      <p>
        <span class="font-medium">Humidity:</span>
        {{ weatherResult.current.humidity }}%
      </p>
      <p>
        <span class="font-medium">Wind:</span>
        {{ weatherResult.current.wind_kph }} km/h
        {{ weatherResult.current.wind_dir }}
      </p>
      <p>
        <span class="font-medium">UV Index:</span>
        {{ weatherResult.current.uv }}
      </p>
      <p>
        <span class="font-medium">Visibility:</span>
        {{ weatherResult.current.vis_km }} km
      </p>
      <p>
        <span class="font-medium">Pressure:</span>
        {{ weatherResult.current.pressure_mb }} mb
      </p>
    </div>

    <div class="mt-4 text-xs text-white/70">
      <p>
        <span class="font-medium">AQI (PM2.5):</span>
        {{ weatherResult.current.air_quality.pm2_5 }}
      </p>
      <p>
        <span class="font-medium">EPA Index:</span>
        {{ weatherResult.current.air_quality['us-epa-index'] }}
      </p>
    </div>
  </div>
  <div v-else="weatherResult == null">
    <div
      class="animate-spin h-10 w-10 border-4 border-blue-500 border-t-transparent rounded-full mx-auto mb-4"
    ></div>
    <p class="text-gray-500">Waiting for the input...</p>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const searchQuery = ref('');
const queryTimeOut = ref(null);
const weatherResult = ref(null);

const getSearchResults = () => {
  clearTimeout(queryTimeOut.value);
  queryTimeOut.value = setTimeout(async () => {
    if (searchQuery.value !== '') {
      try {
        const response = await fetch(
          `https://api.weatherapi.com/v1/current.json?key=b610a36e888e408980c90224251206&q=${searchQuery.value}&aqi=yes`
        );
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        const data = await response.json();
        weatherResult.value = data;
        console.log(weatherResult.value);
      } catch (error) {
        console.error('Fetch error:', error);
        weatherResult.value = null;
      }
    } else {
      weatherResult.value = null;
    }
  }, 300);
};
</script>

<style lang="scss" scoped></style>
