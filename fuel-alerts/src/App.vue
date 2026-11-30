<script setup>
import { ref, onMounted } from 'vue'
import { supabase } from './lib/supabaseClient'

const stations = ref([])
const errorMessage = ref('')

onMounted(async () => {
  const { data, error } = await supabase
    .from('stations')
    .select('id, name, address, prices(fuel_type, price, created_at)')

  if (error) {
    errorMessage.value = error.message
    return
  }
  stations.value = data
})
</script>

<template>
  <h1>Fuel Price Alerts</h1>
  <p v-if="errorMessage">{{ errorMessage }}</p>

  <div v-for="station in stations" :key="station.id">
    <h2>{{ station.name }}</h2>
    <p>{{ station.address }}</p>
    <ul>
      <li v-for="p in station.prices" :key="p.created_at + p.fuel_type">
        {{ p.fuel_type }}: €{{ p.price }}
      </li>
    </ul>
  </div>
</template>