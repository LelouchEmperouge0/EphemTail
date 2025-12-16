<template>
  <div class="space-y-6">
    <div v-for="(event, index) in events" :key="index" class="border-b border-gray-200 pb-4 last:border-b-0">
      <!-- Année -->
      <div class="flex items-center mb-2">
        <div class="w-2 h-2 bg-blue-600 rounded-full mr-3"></div>
        <span class="text-xl font-bold text-blue-600">{{ event.year }}</span>
      </div>
      
      <!-- Texte de l'événement -->
      <p class="text-sm text-gray-600 mb-3">
        {{ getAgeText(event.year) }}
      </p>
      <p class="text-base mb-3">{{ event.text }}</p>
      
      <!-- Grille d'images -->
      <div v-if="event.pages && event.pages.length > 0" class="grid grid-cols-2 gap-2 mb-3">
        <div v-for="(page, imgIndex) in event.pages.slice(0, 4)" :key="imgIndex" class="relative">
          <img
            :src="page.thumbnail || 'https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/Wikipedia-logo-v2.svg/120px-Wikipedia-logo-v2.svg.png'"
            :alt="page.title || 'Image par défaut'"
            class="w-full h-24 object-cover rounded"
          />
          <div class="absolute bottom-0 left-0 right-0 bg-white bg-opacity-90 p-1 text-xs truncate">
            {{ page.title }}
          </div>
        </div>
      </div>
      
      <!-- Indicateur de plus d'images -->
      <div v-if="event.pages && event.pages.length > 4" class="flex justify-center space-x-1 mt-2">
        <div v-for="i in 4" :key="i" class="w-2 h-2 rounded-full" :class="{ 'bg-blue-600': i === 1, 'bg-gray-300': i !== 1 }"></div>
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  events: { type: Array, required: true }
})

const getAgeText = (year) => {
  const currentYear = new Date().getFullYear()
  const age = currentYear - year
  if (age === 0) return "cette année"
  if (age === 1) return "il y a 1 an"
  return `il y a ${age} ans`
}
</script>