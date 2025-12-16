<template>
  <div id="ephemeride" class="min-h-screen bg-white text-gray-800 p-4 md:p-6 max-w-3xl mx-auto font-sans">
  
    <div class="mb-6 text-center md:text-left">
      <h1 class="text-2xl md:text-3xl font-bold">Ce jour là</h1>
      <div class="flex justify-center md:justify-start items-center mt-3">
        <span class="text-blue-600 text-xl font-bold">{{ jourFrancais }}</span>
        <button @click="showDatePicker = !showDatePicker" class="ml-2 text-blue-600 focus:outline-none">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
      </div>
      <p v-if="totalEvents > 0" class="mt-2 text-lg font-semibold">
        {{ totalEvents }} événements entre {{ rangeYears }}
      </p>
      <p v-else class="mt-2 text-lg font-semibold text-gray-500"></p>
    </div>

    
    <div v-if="showDatePicker" class="mb-6 text-center">
      <input
        type="date"
        :value="dateISO"
        @change="handleChangeDate"
        class="p-2 border border-gray-300 rounded shadow-sm"
        min="1000-01-01"
        max="9999-12-31"
      />
    </div>

    <!-- Messages -->
    <ErrorMessage v-if="erreur" :message="erreur" />
    <LoadingIndicator v-else-if="chargement" />
    <EmptyState v-else-if="vide" />
    <EventList v-else :events="allEvents" />
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import EventList from './components/EventList.vue'
import ErrorMessage from './components/ErrorMessage.vue'
import LoadingIndicator from './components/LoadingIndicator.vue'
import EmptyState from './components/EmptyState.vue'

const dateISO = ref('')
const donnees = ref({})
const chargement = ref(false)
const erreur = ref(null)
const showDatePicker = ref(false)

const moisNoms = [
  'janvier', 'février', 'mars', 'avril', 'mai', 'juin',
  'juillet', 'août', 'septembre', 'octobre', 'novembre', 'décembre'
]

const jourFrancais = computed(() => {
  const d = new Date(dateISO.value)
  if (isNaN(d.getTime())) return ''
  return `${d.getDate()} ${moisNoms[d.getMonth()]}`
})

const totalEvents = computed(() => {
  const d = donnees.value
  return (d.events?.length || 0) + (d.births?.length || 0) + (d.deaths?.length || 0)
})

const rangeYears = computed(() => {
  const allYears = [
    ...(donnees.value.events?.map(e => e.year) || []),
    ...(donnees.value.births?.map(e => e.year) || []),
    ...(donnees.value.deaths?.map(e => e.year) || [])
  ].filter(y => y && !isNaN(y))
  if (allYears.length === 0) return '—'
  const min = Math.min(...allYears)
  const max = Math.max(...allYears)
  return `${min}–${max}`
})

const allEvents = computed(() => {
  const events = (donnees.value.events || []).map(e => ({ ...e, type: 'event' }))
  const births = (donnees.value.births || []).map(e => ({ ...e, type: 'birth' }))
  const deaths = (donnees.value.deaths || []).map(e => ({ ...e, type: 'death' }))
  return [...events, ...births, ...deaths].sort((a, b) => b.year - a.year)
})

const vide = computed(() => totalEvents.value === 0)

const chargerDonnees = async (mm, dd) => {
  // Validation stricte
  if (mm < 1 || mm > 12 || dd < 1 || dd > 31) {
    erreur.value = 'Date invalide (ex: 31 avril)'
    donnees.value = {}
    return
  }

  chargement.value = true
  erreur.value = null
  donnees.value = {}

  try {
    const types = ['events', 'births', 'deaths']
    const result = {}

    for (const t of types) {
      const url = `https://fr.wikipedia.org/api/rest_v1/feed/onthisday/${t}/${mm}/${dd}`
      const res = await fetch(url)

      if (!res.ok) {
        result[t] = []
        continue
      }

      const data = await res.json()
      result[t] = (data[t] || [])
        .map(item => {
          const pages = (item.pages || []).map(page => ({
            title: page.title || '',
            thumbnail: page.thumbnail?.source || null,
            wiki_url: page.title ? `https://fr.wikipedia.org/wiki/${encodeURIComponent(page.title)}` : null
          })).filter(p => p.title)

          return {
            year: Number(item.year) || null,
            text: item.text || '',
            pages
          }
        })
        .filter(item => item.year && !isNaN(item.year))
    }

    donnees.value = result
  } catch (err) {
    erreur.value = 'Impossible de charger les données. Vérifie ta connexion.'
    console.error(err)
  } finally {
    chargement.value = false
  }
}

const handleChangeDate = (e) => {
  const newDate = e.target.value
  if (!newDate) return

  const d = new Date(newDate)
  if (isNaN(d.getTime())) {
    erreur.value = 'Date invalide'
    return
  }

  const mm = d.getMonth() + 1
  const dd = d.getDate()
  dateISO.value = newDate
  chargerDonnees(mm, dd)
  showDatePicker = false
}

onMounted(() => {
  const today = new Date()
  dateISO.value = today.toISOString().split('T')[0]
  chargerDonnees(today.getMonth() + 1, today.getDate())
})
</script>