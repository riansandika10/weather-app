<script setup>
import { ref, onMounted, computed } from 'vue'

const allWeatherData = ref([])
const displayedData = ref([])
const loading = ref(true)

const selectedTime = ref('')
const showAll = ref(false)

const getWeather = async () => {
  try {
    const response = await fetch(
      'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
    )

    const data = await response.json()

    const time = data.hourly.time
    const temperature = data.hourly.temperature_2m

    const result = []

    for (let i = 0; i < time.length; i++) {
      result.push({
        time: time[i],
        temperature: temperature[i]
      })
    }

    allWeatherData.value = result
    displayedData.value = result.slice(0, 10)
  } catch (error) {
    console.log(error)
  } finally {
    loading.value = false
  }
}

const showAllData = () => {
  displayedData.value = allWeatherData.value
  showAll.value = true
}

const backToHome = () => {
  displayedData.value = allWeatherData.value.slice(0, 10)
  selectedTime.value = ''
  showAll.value = false
}

const searchByTime = () => {
  if (!selectedTime.value) {
    backToHome()
    return
  }

  displayedData.value = allWeatherData.value.filter(
    (item) => item.time === selectedTime.value
  )
}

const availableTimes = computed(() => {
  return allWeatherData.value.map((item) => item.time)
})

onMounted(() => {
  getWeather()
})
</script>

<template>
  <div class="app">
    <div class="background background-1"></div>
    <div class="background background-2"></div>

    <div class="container">
      <div class="header">
        <h1>Weather Dashboard</h1>
        <p>Jakarta Real-Time Temperature Monitoring System</p>
      </div>

      <div class="top-section">
        <div class="search-area">
          <select v-model="selectedTime">
            <option value="">Select Time Period</option>

            <option
              v-for="(time, index) in availableTimes"
              :key="index"
              :value="time"
            >
              {{ time }}
            </option>
          </select>

          <button class="search-btn" @click="searchByTime">
            Search
          </button>

          <button class="home-btn" @click="backToHome">
            Home
          </button>
        </div>

        <div>
          <button
            v-if="!showAll"
            class="show-btn"
            @click="showAllData"
          >
            Show All Data
          </button>
        </div>
      </div>

      <div v-if="loading" class="loading">
        Loading weather data...
      </div>

      <div v-else class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>No</th>
              <th>Time</th>
              <th>Temperature</th>
            </tr>
          </thead>

          <tbody>
            <tr v-for="(item, index) in displayedData" :key="index">
              <td>{{ index + 1 }}</td>
              <td>{{ item.time }}</td>
              <td>{{ item.temperature }} °C</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  background: #0b0f19;
}

.app {
  min-height: 100vh;
  background:
    radial-gradient(circle at top left, rgba(255, 115, 0, 0.18), transparent 30%),
    radial-gradient(circle at bottom right, rgba(255, 0, 128, 0.12), transparent 30%),
    linear-gradient(135deg, #0b0f19, #111827);
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 40px 20px;
  position: relative;
  overflow: hidden;
}

.background {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
}

.background-1 {
  width: 300px;
  height: 300px;
  background: rgba(255, 115, 0, 0.2);
  top: -50px;
  left: -50px;
}

.background-2 {
  width: 300px;
  height: 300px;
  background: rgba(255, 0, 128, 0.15);
  bottom: -50px;
  right: -50px;
}

.container {
  width: 100%;
  max-width: 1200px;
  background: rgba(17, 24, 39, 0.92);
  border: 1px solid rgba(255, 255, 255, 0.06);
  border-radius: 24px;
  padding: 35px;
  position: relative;
  z-index: 10;
  backdrop-filter: blur(10px);
  box-shadow:
    0 10px 40px rgba(0, 0, 0, 0.5),
    0 0 30px rgba(255, 115, 0, 0.08),
    0 0 30px rgba(255, 0, 128, 0.05);
}

.header {
  text-align: center;
  margin-bottom: 35px;
}

.header h1 {
  color: white;
  font-size: 42px;
  font-weight: 700;
  margin-bottom: 10px;
}

.header p {
  color: #cbd5e1;
  font-size: 15px;
}

.top-section {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
  margin-bottom: 30px;
}

.search-area {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
}

select {
  min-width: 280px;
  padding: 12px 15px;
  border-radius: 12px;
  border: 1px solid #334155;
  background: #1e293b;
  color: white;
  font-size: 14px;
  outline: none;
}

button {
  border: none;
  padding: 12px 18px;
  border-radius: 12px;
  font-weight: 600;
  color: white;
  cursor: pointer;
  transition: 0.3s ease;
}

.search-btn {
  background: linear-gradient(135deg, #ff7300, #ff4d6d);
}

.search-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(255, 115, 0, 0.35);
}

.home-btn {
  background: #334155;
}

.home-btn:hover {
  background: #475569;
}

.show-btn {
  background: linear-gradient(135deg, #ff4d6d, #ff7300);
}

.show-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(255, 77, 109, 0.35);
}

.loading {
  text-align: center;
  color: white;
  font-size: 20px;
  padding: 30px;
}

.table-wrapper {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  overflow: hidden;
  border-radius: 18px;
}

thead {
  background: linear-gradient(135deg, #ff7300, #ff4d6d);
}

th {
  color: white;
  padding: 18px;
  font-size: 15px;
  text-align: center;
}

td {
  padding: 16px;
  color: #f1f5f9;
  text-align: center;
  border-bottom: 1px solid rgba(255, 255, 255, 0.06);
}

tbody tr {
  background: rgba(255, 255, 255, 0.02);
  transition: 0.3s ease;
}

tbody tr:nth-child(even) {
  background: rgba(255, 255, 255, 0.04);
}

tbody tr:hover {
  background: rgba(255, 115, 0, 0.08);
}

@media (max-width: 768px) {
  .header h1 {
    font-size: 28px;
  }

  .container {
    padding: 20px;
  }

  .top-section {
    flex-direction: column;
    align-items: stretch;
  }

  .search-area {
    flex-direction: column;
  }

  select {
    width: 100%;
    min-width: unset;
  }
}
</style>