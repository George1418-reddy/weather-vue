<template>
  <div v-if="weatherResult" class="mt-6 p-6 rounded-2xl shadow-lg bg-gradient-to-br from-blue-500 to-blue-700 text-white">
    <div class="flex items-center justify-between mb-4">
      <div>
        <h2 class="text-2xl font-bold">
          {{ weatherResult.location.name }}, {{ weatherResult.location.region }}
        </h2>
        <p class="text-sm text-white/80">{{ weatherResult.location.country }}</p>
        <p class="text-xs mt-1">Local Time: {{ weatherResult.location.localtime }}</p>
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

    <div class="grid grid-cols-2 gap-4 mt-4 text-sm">
      <p><span class="font-medium">Feels Like:</span> {{ weatherResult.current.feelslike_c }}°C</p>
      <p><span class="font-medium">Humidity:</span> {{ weatherResult.current.humidity }}%</p>
      <p><span class="font-medium">Wind:</span> {{ weatherResult.current.wind_kph }} km/h {{ weatherResult.current.wind_dir }}</p>
      <p><span class="font-medium">UV Index:</span> {{ weatherResult.current.uv }}</p>
      <p><span class="font-medium">Visibility:</span> {{ weatherResult.current.vis_km }} km</p>
      <p><span class="font-medium">Pressure:</span> {{ weatherResult.current.pressure_mb }} mb</p>
    </div>

    <div class="mt-4 text-xs text-white/70">
      <p><span class="font-medium">AQI (PM2.5):</span> {{ weatherResult.current.air_quality.pm2_5 }}</p>
      <p><span class="font-medium">EPA Index:</span> {{ weatherResult.current.air_quality['us-epa-index'] }}</p>
    </div>
  </div>
</template>

<script setup>
defineProps({
  weatherResult: Object
});
</script>
