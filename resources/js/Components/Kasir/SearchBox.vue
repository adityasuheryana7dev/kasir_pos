<script setup>
import { ref } from 'vue'

const keyword = ref('')
</script>

<template>
  <input
    v-model="keyword"
    type="text"
    placeholder="Cari barang..."
    class="w-full p-4 text-lg border rounded mb-6"
  />
</template>