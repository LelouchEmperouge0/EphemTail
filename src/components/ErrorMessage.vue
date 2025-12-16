<template>
  <div class="text-center py-8 text-red-600 font-medium">{{ message }}</div>
</template>
<script setup>
defineProps({ message: String })
</script>