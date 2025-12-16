<template>
  <div class="date-selector">
    <input type="date" :value="value" @change="handleChange" class="w-full p-2 border border-gray-300 rounded" />
  </div>
</template>

<script setup>
const props = defineProps({
  value: { type: String, required: true }
})
const emit = defineEmits(['update:date'])

const handleChange = (e) => {
  emit('update:date', e.target.value)
}
</script>