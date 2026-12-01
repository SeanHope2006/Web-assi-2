<script setup>
import { ref, onMounted, computed } from 'vue'
import { supabase } from './lib/supabaseClient'
import L from 'leaflet'
import 'leaflet/dist/leaflet.css'
import markerIcon from 'leaflet/dist/images/marker-icon.png'
import markerIcon2x from 'leaflet/dist/images/marker-icon-2x.png'
import markerShadow from 'leaflet/dist/images/marker-shadow.png'

const stations = ref([])
const errorMessage = ref('')
const selectedStation = ref('')
const fuelType = ref('petrol')
const newPrice = ref('')
const statusMessage = ref('')
const watchEmail = ref('')
const watchMessage = ref('')
const alertMessage = ref('')
const watched = ref(JSON.parse(localStorage.getItem('watched') || '[]'))

delete L.Icon.Default.prototype._getIconUrl
L.Icon.Default.mergeOptions({
  iconUrl: markerIcon,
  iconRetinaUrl: markerIcon2x,
  shadowUrl: markerShadow
})

let map = null
let markersLayer = null

const drawMarkers = () => {
  if (!map) return
  markersLayer.clearLayers()
  stations.value.forEach(station => {
    if (station.lat == null || station.lng == null) return
    L.marker([station.lat, station.lng])
      .addTo(markersLayer)
      .bindPopup(station.name)
      .on('click', () => {
        selectedStation.value = station.id
      })
  })
}

const loadStations = async () => {
  const { data, error } = await supabase
    .from('stations')
    .select('id, name, address, lat, lng, prices(fuel_type, price, created_at)')

  if (error) {
    errorMessage.value = error.message
    return
  }
  stations.value = data
  drawMarkers()
}
const stationsWithLatest = computed(() =>
  stations.value.map(station => {
    const byFuel = {}
    for (const fuel of ['petrol', 'diesel']) {
      const sorted = station.prices
        .filter(p => p.fuel_type === fuel)
        .sort((a, b) => new Date(b.created_at) - new Date(a.created_at))
      if (sorted.length > 0) {
        byFuel[fuel] = { latest: sorted[0], previous: sorted[1] || null }
      }
    }
    return { ...station, byFuel }
  })
)
const selectedName = computed(() =>
  stations.value.find(s => s.id === selectedStation.value)?.name
)

const submitPrice = async () => {
  statusMessage.value = ''
  errorMessage.value = ''

  if (!selectedStation.value || !newPrice.value) {
    errorMessage.value = 'Please choose a station and enter a price'
    return
  }
  if (newPrice.value < 1 || newPrice.value > 3) {
    errorMessage.value = 'Price must be between 1.00 and 3.00'
    return
  }

  const { error } = await supabase.from('prices').insert({
    station_id: selectedStation.value,
    fuel_type: fuelType.value,
    price: newPrice.value
  })

  if (error) {
    errorMessage.value = error.message
    return
  }
  statusMessage.value = 'Price submitted'
  newPrice.value = ''
  await loadStations()
}

const addWatch = async () => {
  if ('Notification' in window) Notification.requestPermission()
  watchMessage.value = ''
  errorMessage.value = ''

  const email = watchEmail.value.trim()
  if (!email.includes('@') || !selectedStation.value) {
    errorMessage.value = 'Enter a valid email and choose a station'
    return
  }

  const { error } = await supabase.from('watches').insert({
    user_email: email,
    station_id: selectedStation.value,                        
    fuel_type: fuelType.value
  })

  if (error) {
    errorMessage.value = error.message
    return
  }

  const already = watched.value.some(
    w => w.station_id === selectedStation.value && w.fuel_type === fuelType.value
  )
  if (!already) {
    watched.value.push({ station_id: selectedStation.value, fuel_type: fuelType.value })
    localStorage.setItem('watched', JSON.stringify(watched.value))
  }

  watchMessage.value = 'You are now watching this station'
  watchEmail.value = ''
}

const notify = (text) => {
  alertMessage.value = text
  if ('Notification' in window && Notification.permission === 'granted') {
    new Notification('Fuel price alert', { body: text })
  }
}

const handleNewPrice = (row) => {
  const station = stations.value.find(s => s.id === row.station_id)
  if (!station) return

  const earlier = station.prices
    .filter(p => p.fuel_type === row.fuel_type &&
                 new Date(p.created_at) < new Date(row.created_at))
    .sort((a, b) => new Date(b.created_at) - new Date(a.created_at))[0]
  if (!earlier) return

  const oldPrice = Number(earlier.price)
  const newP = Number(row.price)
  if (oldPrice === newP) return

  const isWatched = watched.value.some(
    w => w.station_id === row.station_id && w.fuel_type === row.fuel_type
  )
  if (!isWatched) return

  const direction = newP > oldPrice ? 'went up' : 'went down'
  notify(`${station.name} ${row.fuel_type} ${direction}: €${oldPrice.toFixed(3)} → €${newP.toFixed(3)}`)
}

onMounted(async () => {
  map = L.map('map').setView([53.35, -6.26], 11)
  L.tileLayer('https://tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map)
  markersLayer = L.layerGroup().addTo(map)
  await loadStations()
    supabase
    .channel('price-changes')
    .on('postgres_changes',
        { event: 'INSERT', schema: 'public', table: 'prices' },
        payload => handleNewPrice(payload.new))
    .subscribe()
})
</script>

<template>
  <div class="app">
  <h1>Fuel Price Alerts</h1>
  <p v-if="alertMessage" class="alert">{{ alertMessage }}</p>
  <p v-if="errorMessage">{{ errorMessage }}</p>
  <p v-if="statusMessage">{{ statusMessage }}</p>
  <div id="map"></div>

<h2>Choose a station</h2>
<div class="price-form">
  <select v-model="selectedStation">
    <option value="" disabled>Choose a station</option>
    <option v-for="station in stations" :key="station.id" :value="station.id">
      {{ station.name }}
    </option>
  </select>
  <select v-model="fuelType">
    <option value="petrol">Petrol</option>
    <option value="diesel">Diesel</option>
  </select>
</div>
<p>{{ selectedName ? 'Selected: ' + selectedName : 'Click a pin or choose a station' }}</p>

<h2>Report a price</h2>
<div class="price-form">
  <input v-model.number="newPrice" type="number" step="0.001" placeholder="e.g. 1.899" />
  <button @click="submitPrice">Submit</button>
</div>

<h2>Get price alerts</h2>
<div class="price-form">
  <input v-model="watchEmail" type="email" placeholder="your@email.com" />
  <button @click="addWatch">Watch</button>
</div>
<p v-if="watchMessage">{{ watchMessage }}</p>

<div v-for="station in stationsWithLatest" :key="station.id" class="station">
  <h2>{{ station.name }}</h2>
  <p>{{ station.address }}</p>
  <ul>
    <li v-for="(entry, fuel) in station.byFuel" :key="fuel">
      {{ fuel }}: €{{ Number(entry.latest.price).toFixed(3) }}
      <span v-if="entry.previous">
        {{ entry.latest.price > entry.previous.price ? '▲' : entry.latest.price < entry.previous.price ? '▼' : '–' }}
      </span>
    </li>
  </ul>
</div>
  </div>
</template>

<style scoped>
.alert 
{
  position: sticky;
  top: 0;
  z-index: 1000;
  padding: 0.75rem 1rem;
  border-left: 4px solid orange;
  background: #3a2a00;
}
.app 
{
  width: 100%;
  max-width: 700px;
  margin: 0 auto;
  padding: 1rem;
}
.price-form 
{
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 2rem;
}
.price-form select,
.price-form input,
.price-form button 
{
  padding: 0.5rem;
}
.station 
{
  margin-bottom: 1.5rem;
}
#map 
{
  height: 350px;
  margin-bottom: 1rem;
}
</style>