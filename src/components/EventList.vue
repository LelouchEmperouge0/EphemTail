<template>
  <div class="space-y-6">
    <div v-for="(event, index) in events" :key="index" class="border-b border-gray-200 pb-5 last:border-b-0">
      <div class="flex items-start mb-2">
        <div class="w-2 h-2 bg-blue-600 rounded-full mt-2 mr-3 flex-shrink-0"></div>
        <div>
          <div class="text-xl font-bold text-blue-600">{{ event.year }}</div>
          <p class="text-sm text-gray-600 mt-1">
            {{ getAgeText(event.year) }}
          </p>
        </div>
      </div>
      <p class="text-gray-800 mb-4">{{ event.text }}</p>

      <!-- Grille d'images -->
      <div v-if="event.pages && event.pages.length > 0" class="grid grid-cols-2 md:grid-cols-3 gap-2 mb-3">
        <div v-for="(page, i) in event.pages" :key="i" class="relative group">
          <img
            :src="page.thumbnail || 'https://upload.wikimedia.org/wikipedia/commons/thumb/8/80/Wikipedia-logo-v2.svg/120px-Wikipedia-logo-v2.svg.png'"
            :alt="page.title"
            class="w-full h-24 md:h-32 object-cover rounded border"
          />
          <div class="absolute bottom-0 left-0 right-0 bg-white/90 p-1 text-xs truncate opacity-0 group-hover:opacity-100 transition-opacity">
            {{ page.title }}
          </div>
        </div>
      </div>

      <!-- Lien Wikipédia -->
      <a
        v-if="event.pages?.[0]?.wiki_url"
        :href="event.pages[0].wiki_url"
        target="_blank"
        class="text-blue-600 text-sm font-medium hover:underline flex items-center"
      >
        Lire sur Wikipédia
        <svg xmlns="http://www.w3.org/2000/svg" class="h-3 w-3 ml-1" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />
        </svg>
      </a>
    </div>
  </div>
</template>

<script setup>
defineProps({
  events: { type: Array, required: true }
})

const getAgeText = (year) => {
  const now = new Date().getFullYear()
  const diff = now - year
  if (diff === 0) return 'cette année'
  if (diff === 1) return 'il y a 1 an'
  return `il y a ${diff} ans`
}
</script>